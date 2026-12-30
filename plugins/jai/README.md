# Jai

Jai support for Winc: run and build programs, with the
[Jails](https://github.com/SogoCZE/Jails) language server. Winc already highlights Jai itself.

## Requirements

- Winc 0.4.0 or later, on macOS or Linux
- The Jai compiler in `PATH`, as `jai`, `jai-macos` or `jai-linux`. A shell alias is not enough.
- `jails` in `PATH`

For example, with the compiler and `jails` in `~/jai/bin`:

```sh
export PATH="$HOME/jai/bin:$PATH"
```

The plugin starts `sh`, which runs the compiler and your program, and `jails`.

## Commands

| Command | What it does |
| --- | --- |
| Jai: Run File | Compiles the file into a temporary folder and runs it (`ctrl+alt+n`) |
| Jai: Build File | `jai <file>` |
| Jai: Build Project | Compiles `build.jai`, or `first.jai`, in the project root |

The compiler also writes its `.build` folder next to the source.

## Configuration

Put `jails.json` in the project root to configure Jails.
