# User Guide

## Desktop
`gui` starts it: movable windows, terminals, file explorer, text editor, Settings, start menu (Start button, Win key or
Ctrl+Esc). The file explorer mounts volumes read-only; writing needs the tick box "Mount read-write".

## Settings
Open Settings from the start menu, the taskbar clock or the layout indicator. Changes apply and are saved at once to
`derpos.conf` on the partition DerpOS was booted from. The file format and all keys are in the
[Developer Reference](Developer-Reference).

![Keyboard settings](https://raw.githubusercontent.com/Ultraporing/derpos/development/docs/screenshots/settings-keyboard.png)

## Login (optional)
There is no login until the first account exists: `user add <name>`. From then on mounting, running programs,
scripts, the desktop, file and network commands need `login <name>`; `logout` ends the session, `passwd` changes the
password. Details and limits: [Security](Security).

## Shell commands
| Command | Purpose |
|---|---|
| `help`, `clear`, `echo` | basics |
| `mem`, `memtest`, `uptime` | memory and time since boot |
| `date [-u] [+FORMAT]`, `date -s "YYYY-MM-DD HH:MM[:SS]"` | local date and time with zone (`Mon 07 Dec 2026 04:12:09 CET`), UTC, `%`-formats, set the clock |
| `tz`, `tz list [filter]`, `tz set <zone|number>`, `tz dst on|off`, `tz auto on|off`, `tz rtc utc|local`, `timedatectl` | time zone (compact built-in table of 80 zones with daylight saving rules), hardware clock mode |
| `locale`, `locale list`, `locale set <region>`, `locale format <category> <region>`, `locale hours 24|12` | language, region and a region per format category |
| `kbd`, `kbd list`, `kbd set <name>`, `kbd next`, `kbd enable|disable <name>`, `kbd shortcut <name>` | keyboard layouts (19, dead keys, AltGr), switch with Alt+Shift or Super+Space |
| `settings`, `settings get [Category] [Key]`, `settings list`, `settings set <Category.Key> <value>`, `settings save|load [file]`, `settings reset`, `settings path` | all settings, stored in `derpos.conf` (INI style) on the boot partition; no hand editing needed, but allowed |
| `ntp`, `ntp sync [server]`, `ntp auto on|off`, `ntp server list|add|del|set|reset` | time from NTP servers; automatic after boot and hourly (default on) |
| `ds <file.ds> [args]`, `./name.ds`, `run name.ds`, `test`, `sleep` | DerpScript: scripts with variables, `if`, `repeat`, exit codes; see [DerpScript](User-Guide#derpscript) |
| `lspci`, `lsusb`, `lsblk` | list hardware, disks and partitions |
| `input` | the input layer: where keys go, queues, dropped events, hooks (see [docs/input.md](Developer-Reference)) |
| `mount <volume> [-w]`, `umount` | mount (read-only unless `-w`) |
| `mkfs <volume> [--force]` | format a partition as DerpFS (destroys it) |
| `ls`, `cd`, `pwd`, `cat`, `sum` | browse and read |
| `write [-a] [-x] [-o <offset> [-i]] <file> <data>`, `cut <file> <offset> <length>` | `-o` overwrites from a byte offset (a gap behind the end is zero-filled), `-o -i` inserts there and moves the rest back, `cut` removes a range and closes the gap (`-a` and `-o` exclude each other; insert and cut work in 64 KiB blocks, are not atomic: a crash in the middle leaves the file half moved; `poke` and `truncate` stay). Write bytes to a file, no newline is added; `-a` appends (creates the file if missing), `-x` takes the data as hex digits (pairs, spaces allowed); in text the escapes `\n` `\r` `\t` `\\` and `\xHH` count, any other backslash stays |
| `cp`, `mkdir`, `rm` | change files |
| `crc32`, `sha256`, `sha512 <file>` | checksums and hashes of a file |
| `selftest` | known-answer tests of the checksum and compression code |
| `gui` | start the desktop (Ctrl+Alt+Q returns to text mode; Esc belongs to the program in the window; the start menu's power button, entry Shell, does too). `gui trace` also reports menus, mounts, messages and the clock on the serial port, for the tests |
| `cpus`, `threadtest` | CPU cores; run threads on all of them |
| `run <file> [args]` | start a Linux (ELF) or Windows (PE `.exe`, small kernel32 subset) program from the mounted volume (Ctrl+C stops it, exit code 130; Ctrl+Alt+Del stops it for sure; Ctrl+D ends its input; programs that switch the terminal to raw mode get every key at once, Esc as byte 0x1B) |
| `acpi`, `poweroff-acpi` | show ACPI tables and CPUs; power off through ACPI |
| `secureboot` | show the firmware's Secure Boot state |
| `int3`, `crash` | test exception handling |
| `user add|list|del`, `passwd`, `login <name>`, `logout`, `whoami` | optional DerpOS login, off until the first account exists |
| `reboot`, `shutdown` | power |


## Limitations
- Programs get line input from the keyboard (not inside the desktop); files are loaded or
  replaced as a whole (up to 16 MiB); dynamically linked binaries run only if
  their libraries are found by musl's `ld.so` (`/lib`, `/usr/lib`; `mmap` copies file contents, nothing is shared or written back), and non-PIE ones only if the firmware leaves 2 MiB up to at least 6 MiB free (`memmap` says); no thread priorities; one built-in command at a time (programs started with `run` in the desktop run side by side), and it cannot
  be cancelled; the file browser ignores input while it runs; devices are polled
- No USB hubs, hot plug or key repeat
- One mounted volume at a time; disks with 4 KiB sectors show no partitions
- The kernel occupies the low addresses of every address space; ACPI tables are read, but the
  IOAPIC is not used yet
- With Secure Boot on, a signed build and an enrolled key (or shim with MOK) are needed;
  not yet tried on a real PC

## DerpScript

A DerpScript is a text file ending in `.ds` with one shell command per line, like `.sh`, `.bat` or `.ps1`.
It is small on purpose: it has the rights of the commands you type and nothing more.

### Running

    ds [-q] [-n steps] <file.ds> [arguments]
    ./name.ds [arguments]          (a command that ends in .ds)
    run name.ds [arguments]        (run picks by extension: .ds is a script, anything else a program)
    source <file> [arguments]      (the same engine, the lines are not shown)

The file is read from the mounted volume (`mount d0p1`, then `ds hello.ds`). `scripts/` in the repository holds
examples (`hello.ds`, `count.ds`, `sysinfo.ds`, `checks.ds`); `kernel\build.bat` copies them to the ESP folder `scripts`.
The extension is matched in any case (FAT shows `HELLO.DS`).

`-q` does not show the commands, `-n N` lowers the step limit for this run.

### Language

- One command per line. Empty lines and lines starting with `#` are ignored (no comments at the end of a line,
  since `#` may be part of an argument).
- Every line is a shell command: pipes, redirection, quotes and `$NAME` work as at the prompt.
- Variables: `set NAME=value`, then `$NAME` or `${NAME}`. Variables are global (a script can leave one for the
  next). `$1` .. `$9` are the arguments of the script, `$0` its name, `$#` the number of arguments, `$?` the status of
  the last command. The arguments are restored when a script ends, so a nested script does not change the caller's.
- Shown commands: a script prints each command before it runs it (`> echo hi`) unless the line starts with `@`
  or `trace off` was given (`trace on` turns it back on). `source` does not show them.
- Failure: a command that fails (status not 0) stops the script with `file: line N failed (status S)`. A line that
  starts with `-` may fail; the script goes on and `$?` holds the status. `@` and `-` can be combined (`@-cmd`).
- `if <command>` ... `else` ... `end`: runs the command; status 0 is true. `then` after the command is allowed. The
  condition may fail without stopping the script. Blocks nest up to 16 deep.
- `repeat N [VAR]` ... `end`: the body N times (N up to 1,000,000); `VAR` gets 1, 2, 3, ...
- `exit [code]`: ends the script with that status (default 0); `ds` leaves it in `$?`.
- `test`, `[ ... ]`, `true`, `false` (also usable at the prompt):
  `test -z|-n TEXT`, `test A = B`, `test A != B`, `test A -eq|-ne|-lt|-le|-gt|-ge B` (whole numbers),
  `test -e|-f|-d PATH`, and `!` in front negates. Quote or use variables carefully: an empty `$X` disappears.
  `test` with one word is true if the word is not empty.
- `sleep 2`, `sleep 0.5`, `sleep 250ms` (also `wait`): up to an hour.
- `source file [args]`: runs another script. Total nesting of scripts: 8.

The whole file is parsed before anything runs: a missing `end`, a stray `else` or a line over 1000 characters is
reported with its line number and nothing has happened yet. A file may have 10,000 lines and 256 KiB.

### Limits and safety

- At most 1,000,000 steps per run (a command, a condition and every round of a `repeat` is one step), shared by
  nested scripts. The step limit message is `file: stopped after N steps (limit)`.
- Ctrl+C: a hook in `input/builtin.rs` calls `script::request_interrupt()` while a script runs; the engine checks `script::interrupted()` before every step and while it sleeps (that call also polls the keyboard every 64th time). A script then ends with status 130.
- Scripts run through `shell::execute_expanded`, the one dispatcher of the shell. A login gate or permission check
  put there covers typed lines and scripts alike.
- Status: the commands that print an error mark themselves failed (`script::fail()`): everything that goes through
  the file commands (`error:`), unknown commands, `run`, `http`, `fetch`, `ping`, `dns`, `trust`, `play`, `beep`,
  `kill`, and the new commands. A few older built-ins that only print a message may still report success.

### Example

    # hello.ds
    @trace off
    set WHO=world
    if test $# -gt 0
      set WHO=$1
    end
    echo Hello, $WHO!
    date

