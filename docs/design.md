# openkal-uefi: design notes

How this package is built and why: the details the README points to.

## Two arrangements

| | entry | initialisers | `main` |
|---|---|---|---|
| beneath a C library (`standalone`, 0.10.0) | `efi_main` records the firmware's tables and the arguments | the C library's (`.ctors`, through `__libc_start_main`) | called by the C library |
| alone (no C library) | `efi_main` | read from the image's own `.ctors` and `.CRT` sections | called here |

openkal-musl selects `standalone` on `cfg(os = "uefi")`. A program that wants no
C library states `c-abi = false` for the row and calls openkal directly.

## What a program receives

The firmware calls `efi_main`; this implementation records its tables, turns off
the boot manager's watchdog, runs the program's static initialisers (read from
the image's own `.ctors` and `.CRT` sections, there being no C runtime) and calls
`main(argc, argv, envp)`.

The arguments (0.11.0) are the UEFI Shell's where the Shell started the program:
it installs `EFI_SHELL_PARAMETERS_PROTOCOL` on the image handle with the command
line already divided, its quotes and its escape character `^` removed, and each
argument is made UTF-8. Started otherwise, the arguments are the image's load
options divided by the same rules: spaces and tabs separate, a double quote opens
or closes a part in which they do not, `^` takes the next character as it is.
0.10.0 divided the load options at spaces alone, so `"a b"` arrived as two
arguments with their quotes. Firmware that gave none gives one empty name.

From 0.11.2 the implementation is compiled with `-fno-builtin`. On the release
profile the compiler replaced the loop that measures a UTF-16 name by a call of
`wcslen`, which the C library above defines for a `wchar_t` of thirty-two bits:
a listing gave `f2.` for `f2.txt`, and the firmware refused a rename
(`EFI_ACCESS_DENIED`). The C library example runs on both profiles in CI.

From 0.11.1 the arguments after the name are divided from the load options where
the Shell started the program too. The Shell of edk2 9.2.4 was measured to hand
over a shortened argument where it has ten or more characters and a run of three
or more blanks (`"two   words"` arrives without its end), and the load options of
the same image hold the line as written. The Shell's division is what remains
where the load options are not text or divide into another number of arguments;
the name is the Shell's in both cases.

0.12.0 is written against openkal 0.26, and nothing but the specification's
version changes. What 0.26 requires is of `openkal.process`, which this
implementation did not provide until 0.13.0: a start bounded by the environment
alone (clause 7.6) and a unit claimed only where a reference can be made
(clause 7.18). The side of clause 7.6 that is here already holds: the arguments a
program receives are kept in pool memory of their measured size, whether the
Shell divided them or the load options are divided here, so no table bounds
their number or their length.

| openkal | UEFI |
|---|---|
| `stream` | `SIMPLE_TEXT_OUTPUT_PROTOCOL` (UCS-2, `\n` as CR LF); input reports its end |
| `memory` | `AllocatePool` / `FreePool`, over-allocated for an alignment below a page; pages for a page or more, placed at the alignment from the memory map (0.10.0) |
| `env` | the load options divided with quotes, the name from the Shell's `EFI_SHELL_PARAMETERS_PROTOCOL` (0.11.1); the variables a starter of this implementation gave (0.13.0), none otherwise; no image, loader or system name (absent) |
| `process` | `LoadImage` and `StartImage` of a program found through `fs`, run to its end before the start returns (0.13.0) |
| `fs` | `SIMPLE_FILE_SYSTEM_PROTOCOL` of the volume the image was loaded from (`LoadedImage->DeviceHandle`), its root the one directory supplied, named `/`; `FILE_PROTOCOL` for opening, transfers, `GetInfo`/`SetInfo` (size, time, rename), `Delete`, and a directory's reads for a listing (0.11.0) |
| `random` | `RNG_PROTOCOL` (`LocateProtocol`, the source's default algorithm); firmware without one answers `kal_err_not_supported` (0.11.0) |
| `time` | `GetTime` for the wall clock; the processor's counter, measured against `Stall`, for the monotonic one; `Stall` for a sleep |
| `abort` | `Exit` with the status as a warning code, so a starter reads the number |

## The board's exit

A status leaves an application through `Exit`, to whoever started it. A board on
which it must leave the machine --- an emulator running it as a test --- defines
`okuefi_board_exit(int)` in its platform package, and `kal_exit` calls it first;
the definition here does nothing. openkal-platform's (board/qemu-exit.S) writes the status to
QEMU's debug-exit port, only when the processor names QEMU as its hypervisor.

Standard error is the firmware's `StdErr`. A board on which that console reaches
nothing a reader sees defines `okuefi_board_errors_to_console()` to return
nonzero, and standard error is then `ConOut` (0.10.0): under OVMF in QEMU,
`StdErr` writes nothing to the serial console a runner reads, and a program's
diagnostics and the message of an abort were lost. openkal-platform's board, and
this repository's (examples/board), define it.

## The table offsets are checked, not trusted

These structures are ABI. A field one slot out reads a neighbouring function
pointer, which calls something that exists with the wrong arguments. Every member
this implementation reaches is pinned by a `static_assert` on its offset, the file
system, file, RNG and Shell parameters protocols of 0.11.0 included, with their
GUIDs from the UEFI and UEFI Shell specifications.

## Verified

`examples/hello`, built with mcpp 2026.11.12.1 and booted by dirun as
`EFI/BOOT/BOOTX64.EFI` under QEMU's q35 with the edk2 firmware (0.45 s, KVM):
a static initialiser ran, the arguments are counted, an over-aligned allocation,
a 20 ms sleep measured as such, the wall clock reads the present; status 42
returned through the board's exit. 0.10.0 adds an allocation aligned to 16 MiB,
which is pages placed at that alignment and no more than its size.

0.10.0 beneath openkal-musl 0.29.6 and openkal-llvm-runtime 0.20.3 (mcpp
2026.11.13.1, `--release`): a program of `import std` that prints with
`std::println` and sorts with `std::ranges::sort` is a 1.2 MB EFI application;
under OVMF it prints, counts one argument (the empty name) and returns 42 in
0.8 s. An ok image carried by such an application (openkal-platform's carrier,
the core runner placing it through `openkal.exec`) prints, writes to standard
error, throws and catches, and returns its status in 0.4 s with 1 GiB or more:
the carrier's allocator and the image's each place a 32 MiB arena at a 256 MiB
alignment.

0.11.0, measured with mcpp 2026.11.15.1 under QEMU's q35 with the edk2 firmware
(the same steps run in CI with Ubuntu's OVMF). Booted as `BOOTX64.EFI` from a
read-only volume, `examples/hello` lists the volume's root and reads its own
image through a file's stream; the firmware had no RNG protocol there, and the
source answered `kal_err_not_supported`. Started by the UEFI Shell from
`startup.nsh` as `hello.efi --shell "a b" c` on a writable FAT volume with a
virtual random device, it receives four arguments with `a b` whole; makes,
opens, lists and removes a directory; writes a file and reads it back, at an
offset and through its stream, shortens it, renames it within a directory and
into another, refuses a rename that does not replace and an exclusive create
onto names that exist, sets and reads a modification time, reads the volume's
capacity, and leaves `okfs/kept.txt`, which the host reads; the random source
fills bytes. `examples/std`, `import std` beneath openkal-musl 0.29.6 and
openkal-llvm-runtime 0.20.3 on openkal-platform 0.28.0's row (0.31.2's from 0.13.0, the group of openkal 0.26) with this
implementation in place of the released one, receives the Shell's arguments in
`main`, reports `/` as its working directory, lists it through
`std::filesystem`, writes and reads a file through `std::ofstream` and
`std::ifstream`, and draws from `std::random_device`; mimalloc's warning that it
is "unable to use secure randomness", printed above 0.10.0, is absent, and
appears again, with `std::random_device` failing, on firmware with no source.

0.13.0, measured with mcpp 2026.11.22.1 under QEMU's q35 with the edk2 firmware
9.2.4 (the same steps run in CI with Ubuntu's OVMF). `examples/starts`, with no
C library, started by the Shell from a writable FAT volume, starts copies of
itself: one receives 1208 arguments, among them `a b`, `"quoted"`, `^caret^`,
an empty one and one with a tab, and 1200 variables, unaltered, and returns 7;
one aborts and is reported ended with 134; one runs in `okp`, finds it as its
first preopen named `/okp` and writes a file there, which its starter finds; one
reads the preference `economy`; twenty each take 128 MiB without freeing it; an
absent name, a directory, a file that is no image, a placed stream and an entry
without `=` are refused by their reasons. `examples/spawn`, C beneath
openkal-musl 0.30.0 on openkal-platform 0.31.2's row with this implementation in
place of the released one, sets a variable with `setenv`, moves its directory
with `chdir`, starts itself by `posix_spawn` with `a b` and an empty argument,
and reads the copy's status 3 with `waitpid`; `posix_spawn` of an absent name is
`ENOENT`.

[kal]: https://github.com/openkal-org/openkal
[plat]: https://github.com/openkal-org/openkal-platform
