
### Description

Aqua binaries are located in the bin folder and are available in 32-bit and 64-bit versions.

The compiler is MSVC(cl.exe) for Windows 32bit and g++ for the rest.

There are two Aqua binaries: `aqua` and `aqua.exe`.

`aqua` is for Ubuntu and `aqua.exe` is for Windows. The source code for each is the same.


***

### Format

Aqua can be executed in the following format

```bash
$ aqua [options] [filename]
```

### Option

Options are as follows

- `--no-style` Disables all command line decorations. Does not affect execution.
- `--yes` Allows all using. (Not recommended.)

### File

There are no restrictions on file extensions. (`.aqua` is preferred).

Both relative and absolute paths can be used for `[filename]`.

> **Info**
> Characters larger than 2 bytes can be used, but are not guaranteed.

