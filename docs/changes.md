# openkal-uefi: what each version changed

Newest first, as the README kept them before it was shortened; the README states the current release.

## What 0.14.0 changes (openkal 0.27)

openkal 0.27 converges the surface (its `docs/model.md` is the model, `docs/migration/0.27.md` the
names), and this implementation follows it: what it provided behaves as before under the new names, and what is
new is stated here. `src/general.cpp` holds the
general operations: `kal_close` and `kal_stream_of` dispatch on a handle's kind, `kal_props` on an
interface's position, to the unit that implements each. What 0.26.3 added to `openkal.process` and this
implementation does not claim --- the terminal's foreground --- is refused with `kal_err_not_supported`. A file with no name (`KAL_OPEN_ANONYMOUS`) is a new file in the directory the caller holds, deleted
when its handle is released (`EFI_FILE_PROTOCOL.Delete`): the firmware has no memory a handle reaches
without a name.

## Starting a program (0.13.0)

`openkal.process` is provided. A program found by name beneath a directory
(`openkal.fs`) is loaded by `LoadImage`, from the device path of the volume with
a media file path node naming it, and run by `StartImage`, which returns when
the started image calls `Exit`. The firmware has one task, so
`kal_process_spawn` returns after the started program has ended and
`kal_process_wait` answers its status at once (`KAL_PROCESS_PROP_RUNS_TO_END`,
openkal clause 7.19); `TERMINATE` and `CHANNEL` are not claimed, and
`BOUND_LIFETIME` is, a started program being unable to outlive its starter.
`EXIT_STATUS` and `ONE_STRING` are claimed.

| what a start gives | how it reaches the started image |
|---|---|
| the vector | its load options: each element that holds a blank, a double quote or `^`, or is empty, is quoted, its `"` and `^` preceded by `^`, so the division above recovers it; `KAL_SPAWN_ONE_STRING` joins the elements after the first as they are |
| the variables | the start record, installed on the started image's handle under a GUID of this implementation before `StartImage` and removed after it; a program of this implementation reads its variables there, one of another kind receives its load options alone |
| the directory it runs in | the start record: the started program's first preopen, named by its path from the root (`/okp`), with the root after it |
| the resource preference | `KAL_RESOURCES` among the variables, which `kal_env_resources` reads |
| its status | `Exit`'s status: a program of this implementation ends with its status as a warning code; an abort is `EFI_ABORTED`, reported as an end the program did not choose, with 134 |

The three streams are the firmware's consoles, which `StartImage` gives every
image: a stream placed at another position and the null device are refused with
`kal_err_not_supported`, as are grants, a unit and confinement, none of which
is claimed. A start that cannot happen is refused by its reason before the
firmware is asked: a name that is not there, a directory, a file that is not an
image (`EFI_LOAD_ERROR`, `kal_err_not_program`), an entry without `=`.

Nothing bounds a start but the firmware's load options, whose size is thirty-two
bits (clause 7.6): the command line, the record and the table of started
programs are sized by what a start gives.

AT ITS END A PROGRAM RETURNS WHAT IT HOLDS. The firmware frees an application's
image when it exits and nothing the application allocated, so every program's
pool and pages stayed taken until the machine restarted: measured with 1 GiB, a
program that started copies of itself which each reserved 128 MiB, as the C
library's allocator reserves an arena, could start six. Every block of the pool
is now preceded by its link in a list and every range of pages is a row of a
table; `kal_exit` and `kal_abort` close the files and directories still open and
return both, and twenty such starts succeed. Pages of code are made writable
and not executable again before they are returned. The board's exit
(`okuefi_board_exit`) is the session's: a program another program started ends
into its starter, and only one the firmware or the Shell started carries its
status off the machine.

From 0.13.0 the arguments are the program's own memory too, and a program for
whose arguments there is none ends with that reason; before, it ran with none
and was not told.

## The volume (0.11.0)

A name is openkal's, `/`-separated UTF-8, and becomes the firmware's,
`\`-separated UCS-2, one unit at a time; `.` is the directory itself. A handle is a
slot of a table and a generation, so a released word and a word never issued are
refused (clause 7.2); the table holds the firmware's file handle and what the
firmware has no place for (how a file was opened, a directory's name from the
root, which a rename names its destination by).

What the firmware has no service for is answered before it is asked (clause 6.2).
`kal_fs_props` claims `MODIFIED_TIME`, `CAPACITY` and `RENAME_NO_REPLACE`, and no
other position: a FAT volume compares names without regard to case and has no
links, locks, executable property or identity of a node. Links, hard links,
locks, the executable property, the resolved name and attenuation report
`kal_err_not_supported`, and an identity is left clear in `present`. A rename
over an existing name removes it first, so a rename is not claimed atomic; the
firmware runs one task, and nothing comes between the two, which is also what
makes an exclusive create, an append and a rename that does not replace one act
each. A name removed while another handle holds it is removed at once and the
held file then fails its transfers, so `REMOVE_OPEN` is not claimed. FAT records
a modification time to two seconds.

The firmware's source of random bytes is a protocol a driver installs, over the
processor's instruction or a virtual device, so whether there is one is known
only when the program runs. Clause 6.1 states an absent source as an absent
interface, which an application built once for every machine cannot be; the
interface is provided, and firmware without the protocol answers
`kal_err_not_supported` and fills nothing --- neither `kal_err_again`, which
states a source that will fill later, nor bytes from a clock.

## Interfaces (0.11.0)

`[kernel-abi] provides-interfaces` states `openkal.abort`, `openkal.env`,
`openkal.exec`, `openkal.fs`, `openkal.memory`, `openkal.process` (0.13.0),
`openkal.random`, `openkal.stream` and `openkal.time`, and `kal_interfaces()`
answers the same
(0.9.0 stated the list as a key of `[package]`, where the engine does not read
it; 0.11.0 adds `openkal.fs` and `openkal.random`). `openkal.exec` is pages of
type `EfiLoaderCode`, protected through the memory attribute protocol where the
firmware offers it: what a loader of images (the ok-image runner carried as a
UEFI application) places code in. The firmware maps no file, so
`KAL_EXEC_PROP_FILE` is not claimed and `kal_exec_map_part` answers not
supported; a loader reads the file through `openkal.fs` and copies it.

The sources are compiled without stack probes (0.11.0): the firmware's stack is
committed in whole and nothing beneath this implementation defines `__chkstk`,
which a frame larger than a page otherwise calls on a row that does not state
`-mno-stack-arg-probe` for the program.
