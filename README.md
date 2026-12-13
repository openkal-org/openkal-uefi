# openkal-uefi

An implementation of [openkal](https://github.com/openkal-org/openkal) on UEFI Boot Services, for
applications the firmware loads before an operating system exists.

A program names the target and nothing else: the row `x86_64-uefi`, its conventions and its
runner are [openkal-platform](https://github.com/openkal-org/openkal-platform)'s, with openkal-musl
and openkal-llvm-runtime above this implementation, so a UEFI application is C++23 with
`import std`.

```toml
[target.x86_64-uefi]
platform = "openkal-platform@0.33.0"
```

```sh
mcpp build --target x86_64-uefi      # hello.efi: PE32+, subsystem EFI application
mcpp run   --target x86_64-uefi      # booted by dirun under QEMU with xim's OVMF
```

| | |
|---|---|
| Release | 0.14.0, for openkal 0.27 |
| Entry | `efi_main` records the firmware's tables, turns off the watchdog, runs the static initialisers and calls `main` |
| Arguments | the UEFI Shell's where it started the program, otherwise the image's load options divided by the same rules |
| Arrangements | beneath a C library (`standalone`, which openkal-musl selects), or alone with `c-abi = false` |

## Documentation

- [Design notes](docs/design.md): the two arrangements, what a program receives, and the rest of
  the details.
- [Changes](docs/changes.md): what each release added or changed.

## License

Apache-2.0.
