# Developer Reference

Contents: input layer, settings, DerpFS.

## Input: events, hooks, Ctrl+C and raw mode

Keys and the pointer reach DerpOS through one layer, `kernel/src/input/`. Drivers do not keep their own character
queues; they submit events. Everything that wants input (the shell, a program, the desktop) reads from a queue of
this layer, and the kernel itself can look at every event first (hooks).

### The path of an event

```
PS/2 controller ─┐  keyboard.rs, gui/mouse.rs   (scancode set 1, packets)
USB HID, tablet  ├─> input::submit(Event) ─> hooks (may consume) ─> queue of the target ─> consumer
COM1 terminal    ┘  usb/, serial.rs                                  (keys: focused target, pointer: desktop)
```

- `Event::Key(KeyEvent)`: `source` (Ps2, Usb, Serial), `code` (the physical key: PS/2 set 1 make code, plus 0x100
  for the 0xE0 keys; the HID usage for USB), `key` (what it means with layout and modifiers: a character, a control
  code such as 0x03 for Ctrl+C or 0x1B for Esc, or a `text::` constant for cursor and function keys), `pressed`
  (releases are events too), `repeat` (auto repeat) and `mods` (shift, ctrl, alt, altgr).
- `Event::Mouse(MouseEvent)`: movement (or, from a tablet, the absolute position) and the left button. Pointer reports are only kept while the desktop runs
  (`wanted_mouse`), and a report that follows another with the same button is added to it.
- Queues are bounded (256 events). When one is full the oldest event is dropped and counted, so a program that never
  reads or a hostile device cannot use up memory. There are at most 16 queues. The shell command `input` shows the
  focus, the length and dropped count of each queue and the number of hooks.
- Polling: nothing runs on an interrupt yet. `next_event(target)` looks at the queue first and only reads the hardware
  (`poll`) when it is empty.

### Hooks (like `WH_KEYBOARD_LL`)

`input::hook::register(fn(&Event) -> Action)` adds a function that sees every event before it reaches any queue and
returns `Pass` or `Consume`. Hooks run in the context of whoever polls the hardware: they must be short, must not
wait and must not poll input themselves. They are copied out of the table before they run, so one may register
another. Windows' `SetWindowsHookEx(WH_KEYBOARD_LL)` is the same idea (a low level hook that sees the event before
the thread queue and can swallow it); the difference is that these hooks are kernel code only, and there are no hooks
for programs.

Hooks in the kernel today:

| Hook | Where | Does |
|---|---|---|
| Ctrl+C | `input/builtin.rs` | interrupts the program that reads the focused target (`process::interrupt`); passes the key on when there is none or the program turned the signal keys off |
| Ctrl+Alt+Del | `input/builtin.rs` | the emergency stop: ends the program that reads the focused target with exit code 130, also one that handles, ignores or blocks SIGINT or has turned the signal keys off (`process::kill`); passes the key on when there is no such program |
| Ctrl+C for scripts | `input/builtin.rs` | while a DerpScript runs and no program took the key: `script::request_interrupt()`; the engine polls input every 64 steps and while it sleeps |
| Layout switch | `input/builtin.rs` | Alt+Shift (on release) or Super+Space: `keymap::next()`; the modifier events pass on, only the space is consumed; PS/2 only (USB reports no modifier-only events) |
| Ctrl+Alt+Q | `gui/focus.rs`, registered while the desktop runs | asks the desktop to leave; compares the physical key, so it is the same on every layout |

Planned users: global shortcuts. Ctrl+Alt+Del does not reboot: the way out of a stuck program is the emergency stop, and `reboot` is a shell command.

### Targets and focus

A `Target` is a consumer with its own queue: `CONSOLE` (the shell and the program it runs in the foreground),
`DESKTOP`, and `Target::job(id)` for a program in a terminal window. Keys go to the focused target. The shell
and the text mode run with the console focused; the desktop takes the focus and gives it to the program of the
terminal window on top (`gui/focus.rs`), so that program reads its keys directly. A target that ends is closed
(`input::close`) and its queued events are dropped.

### Desktop windows with widgets

The desktop receives translated characters plus the `text::UP/DOWN/LEFT/RIGHT/HOME/END/PAGE_UP/PAGE_DOWN/DELETE` constants; a window of native widgets (the Settings app) gets them through `native::key_input`. Tab (`'\t'`) moves the focus, Space and Enter activate, an open drop-down list captures the keys until Esc or a choice.

### Ctrl+C, Esc, Ctrl+D

- **Esc kills nothing.** It is an ordinary key (0x1B).
- **Ctrl+C** is turned into an interrupt by the hook above, if the program has not asked for it differently.
  Every process of the program gets SIGINT (`process/tty.rs`): a Linux program with a handler runs it (a blocked
  `read` returns EINTR, there is no restart), without one the program ends with exit status 130; a Windows program
  ends with 130 (a console control handler function is not called yet; `SetConsoleCtrlHandler(NULL, TRUE)`
  ignores the key). What was typed ahead is thrown away and `^C` is echoed. At the prompt of the shell or a terminal
  window, Ctrl+C gives up the line. Ctrl+Z is not implemented.
- **Ctrl+D** on the program's input ends it (EOF), as before; in raw mode it is the byte 4.

### Cooked and raw mode

The line discipline sits between the focused target and the program's standard input (`process/tty.rs`).

- **Cooked** (the default): the kernel edits the line (Backspace, echo) and hands it over at Enter. Esc becomes a byte
  of the line without echo.
- **Raw**: a Linux program that clears `ICANON` in `c_lflag` with ioctl `TCSETS`/`TCSETSW`/`TCSETSF` (after reading
  the old state with `TCGETS`, which gives back what it set) gets every key at once. `ECHO` off stops the echo,
  `ISIG` off turns Ctrl+C into the byte 3 instead of SIGINT, `VMIN` 0 makes a read return at once (a timeout in
  `VTIME` is not honored), `FIONREAD` tells how much waits. A Windows program does the same with `SetConsoleMode` on
  its standard input: `ENABLE_PROCESSED_INPUT` (1), `ENABLE_LINE_INPUT` (2), `ENABLE_ECHO_INPUT` (4).
- The bytes in raw mode are what an xterm sends (`input/encode.rs`): UTF-8 for characters, 0x1B for Esc, 0x7F for
  Backspace, CR for Enter, `ESC [ A/B/C/D` for the arrows, `ESC [ H`/`F` for Home and End, `ESC [ 2~ 3~ 5~ 6~` for
  Insert, Delete and Page Up/Down, `ESC O P` to `S` and `ESC [ 15~` ... `24~` for F1 to F12. A serial terminal's
  sequences are decoded the other way round.
- Only the standard input of a program that has not redirected it is a terminal (`isatty(0)`); standard output and
  error are not (programs print the same as before). Window size ioctls (`TIOCGWINSZ`) answer ENOTTY.

### Comparison with other systems

| | Windows | Linux | DerpOS |
|---|---|---|---|
| Source of events | raw input, then the window manager | evdev (`/dev/input/event*`): `struct input_event` with type, code, value (0 release, 1 press, 2 repeat) | one `Event` per press or release with `repeat` |
| Looking at all input | hooks: `WH_KEYBOARD_LL` / `WH_MOUSE_LL` | evdev grabs; the kernel's input handlers | kernel hooks (`input::hook`) |
| Text keys | `WM_CHAR` after translation, console input records | the keymap makes characters; the tty reads them | `KeyEvent::key` is already translated; `code` is the physical key |
| Terminal | console: `SetConsoleMode`, `ReadConsoleInput`, `SetConsoleCtrlHandler` | tty line discipline: termios (ICANON, ECHO, ISIG, VMIN), SIGINT | the same flags, emulated for programs of both kinds |
| Ctrl+C | CTRL_C_EVENT to the console's processes | SIGINT to the foreground process group | SIGINT to the foreground program (all its processes) |

Gaps: programs cannot read press and release events themselves (an evdev style device, Windows console input
records, `ReadConsoleW` with `GetConsoleMode` on the input handle), `ConsoleCtrlHandler` functions are not called,
Ctrl+Z and job control are missing, `TIOCGWINSZ` is not answered, there is no key repeat for USB keyboards, and a
USB keyboard reports no events for the modifier keys alone.

## Settings, clock and keyboard API (kernel)

For the Settings dialog and the taskbar. Everything is plain Rust inside the kernel crate; no function blocks or
needs the heap lock for long. Nothing here writes to the screen.

The keyboard layout list is a set (bit mask): add and remove work (`kbd enable|disable`, `Settings::layouts`);
there is no user-defined order, `next` follows the table order.

Principle: nobody has to edit a file by hand. Every setting can be changed with a command (`settings set/get/
list/reset`, `tz`, `kbd`, `locale`, `ntp`) and, later, in the Settings dialog; the Settings dialog calls the same
functions. Editing `derpos.conf` by hand stays allowed (as on Linux). Without a file, or with a damaged or too
large one, the system starts with sensible defaults; bad lines are reported and ignored.

### `settings` (`kernel/src/settings/`)

One value holds it all:

    pub struct Settings {
        language: usize,            // index into LANGUAGES (en, de, fr, ...)
        region: usize,              // index into REGIONS (en_US, de_DE, ...)
        formats: [Option<usize>; 6],// per Category: region whose formats apply; None = follow `region`
        layout: usize, layouts: u32,// active keyboard layout; bit mask of layouts to switch between
        shortcut: keymap::Shortcut, // None | AltShift | SuperSpace | Both
        zone: usize, rtc_local: bool,
        hour24: Option<bool>,       // Some(true) 24 h, Some(false) AM/PM, None = by the time format's region
        show_weekday: bool, show_date: bool, show_seconds: bool, show_week: bool,
        auto_time: bool,            // `clock::sync` sets the clock from the time servers (default on)
        time_servers: Vec<String>,  // at most 4, `name` or `name:port`, asked in this order
        auto_zone: bool,            // stored only (no location service): show the switch greyed
        dst_auto: bool,             // "Adjust for daylight saving time automatically" (default on)
    }

| Function | Meaning |
|---|---|
| `settings::get() -> Settings` | all settings as they are now (keyboard and clock state included) |
| `settings::set(Settings)` | applies a changed value (clamps invalid numbers), raises `generation()` |
| `settings::update(\|s\| ...)` | `get`, change, `set` |
| `settings::generation() -> u32` | changes with every `set`; poll it (with `keymap::generation()`) to know when to redraw |
| `Settings::region_for(Category) -> &Region` | the region that rules a category (Numbers, Dates, Time, Currency, Units, FirstWeekday) |
| `Settings::is_hour24()` | effective 24 h flag |
| `LANGUAGES: [(code, name); 15]`, `REGIONS: [Region; 18]` | lists for the dialog; `Region` has id (`de_DE`), name, decimal and group characters, currency symbol and code, date order and separator, hour24, metric, first weekday (0 Sunday), default keyboard and zone |
| `find_region("de_DE")`, `find_language("de")` | lookup |
| `settings::clock_text() -> String` | the taskbar clock for now by the display flags, e.g. `Mon 07.12.2026 14:05`; empty if no clock |
| `settings::clock_text_at(&Settings, utc) -> String` | the same for an instant |
| `time_text(&Settings, &Civil)`, `date_text(&Settings, &Civil)` | `14:05[:09]` or `2:05 PM`; `07.12.2026`, `12/07/2026`, `2026-12-07` |
| `format_number(&Settings, scaled, decimals)`, `format_currency(&Settings, cents)` | `12.345,67`, `1.234,50 €` |
| `to_text(&Settings) -> String`, `parse(bytes, &mut Settings) -> Result<Report, &str>`, `load_text(bytes)` | the file format below; `Report` has `applied`, `ignored`, `problems` (line number and reason), `keys` |
| `try_set(&mut Settings, key, value) -> Result<(), &str>`, `set_key(..) -> bool` | one key; `Err("unknown key")` or the allowed values |
| `settings::table() -> Vec<Row>` | every key with `value` and `source` (`file`, `default`, `changed-not-saved`) |
| `settings::keys::{KEYS, CATEGORY_NAMES, find, value_of}` | names, categories, help texts |
| `settings::reset()` | back to the defaults (not saved) |
| `settings::auto_time()`, `time_servers()` | cheap reads |
| `settings::location() -> String` | where the file lives |
| `load_boot_volume() -> Result<Option<Report>, &str>`, `save_boot_volume() -> Result<&str, &str>` | `/derpos.conf` on the partition the kernel was started from; saving needs it writable and nothing mounted by the shell. Loading runs at shell start |

The partition is the one the firmware loaded the kernel from (device path of the loaded image: partition number,
start, signature); only if the firmware does not say, the first FAT32 volume with an `/EFI` folder is used. It must
be FAT32. There is no UEFI variable storage; unsaved settings are lost at reboot (show the user the error of
`save_boot_volume`).

### Editing derpos.conf by hand

One file with categories (not one file per area: FAT has no journal or atomic rename, and one small write cannot
leave the settings half saved). Names are not case sensitive; `#` or `;` starts a comment line. Saving keeps
comments and unknown lines. After editing run `settings load` (with nothing mounted): bad lines are listed with
their number and ignored, the rest applies. Limits: 8 KiB, 200 lines. Files of the older flat format
(`timezone=Europe/Berlin`) are still read and are rewritten in this format when saved (their `time.auto=no`,
which 0.14 wrote by default, is not taken over: automatic time is on).

    # DerpOS settings
    [Region]
    Language = en
    Region = de_DE
    Numbers = default
    [Keyboard]
    Layout = de
    Layouts = de,us
    SwitchShortcut = both
    [DateTime]
    Timezone = Europe/Berlin
    AutoTime = yes
    TimeServers = time.cloudflare.com,pool.ntp.org
    DstAuto = yes
    Hour24 = auto
    [Clock]
    ShowSeconds = no
    ShowWeek = no

| Category.Key | Values (default) |
|---|---|
| Region.Language | language code (en) |
| Region.Region | `de_DE` ... (de_DE) |
| Region.Numbers, Dates, Time, Currency, Units, FirstWeekday | a region or `default` (default) |
| Keyboard.Layout | layout code (de) |
| Keyboard.Layouts | comma list of layouts the shortcut switches between (de) |
| Keyboard.SwitchShortcut | altshift, supspace, both, none (both) |
| DateTime.Timezone | zone name (Europe/Berlin) |
| DateTime.AutoZone | yes/no, stored only (no) |
| DateTime.DstAuto | yes/no (yes) |
| DateTime.RtcLocal | yes: RTC keeps local time, no: UTC (no) |
| DateTime.AutoTime | yes/no (yes) |
| DateTime.TimeServers | up to 4 `name[:port]`, or `default` (time.cloudflare.com, pool.ntp.org, time.windows.com, time.google.com) |
| DateTime.Hour24 | yes, no, auto (auto) |
| Clock.ShowWeekday, ShowDate, ShowSeconds, ShowWeek | yes/no (yes, yes, no, no) |

### Time synchronisation (`clock::sync`, for the Date & time page)

| Function | Meaning |
|---|---|
| `clock::sync::status() -> Status` | `running`, `last_success_utc`, `server`, `offset_ms`, `stepped`, `last_error`, `last_attempt_utc`, `attempts`, `failures_in_a_row`, `next_in_s` |
| `clock::sync::sync_now() -> Result<(), &str>` | "Sync now": returns at once, the background thread does the work; poll `status().running` |
| `clock::sync::sync_blocking(Option<&str>)` | in the calling thread (the `ntp sync` command); do not call it from the GUI thread |
| "Set the time automatically" | `settings::update(\|s\| s.auto_time = on)` |
| "Change" (manual date and time) | `clock::set_time(utc)`, with `clock::local::local_to_utc` for wall clock input |
| Time zone list | `clock::zones::ZONES` with `zones::label(&zone)` (`(UTC+01:00) Berlin`); set `Settings::zone` |

Behaviour: with `auto_time` and a network link the clock is synchronised about 2 s after boot, then hourly; after a
failure after 64 s, doubling to 30 minutes; one server is asked at most once per 64 s (manual too); `DENY`/`RSTR`
drops a server until reboot. Answers are checked (mode, version, originate = our random nonce, stratum 1..15, leap,
date 2024..2099, round trip under 5 s). The RTC is written only when it is off by more than 0.5 s (it counts whole
seconds, so about 1 s). The synchronisation is unauthenticated (no NTS): an on-path attacker can set a wrong time
within the plausible range. DNS resolution of the names uses the DHCP DNS server. Nothing is printed.

### `clock` (`kernel/src/clock/`)

| Function | Meaning |
|---|---|
| `clock::now() -> Option<i64>` | seconds since 1970-01-01 UTC (RTC read under a lock, bounded waits; `None` if there is no working RTC) |
| `clock::unix_time() -> u64` | the same, 0 on failure (used by file systems and system calls) |
| `clock::set_time(utc: i64) -> Result<(), &str>` | writes the RTC (years 2000..2099); open to the terminal user, to be covered by the login gate later |
| `clock::local::local(utc) -> (Civil, Offset)` | wall clock in the chosen zone and the offset (`seconds`, `dst`, `abbreviation`) |
| `clock::local::local_time()` | the same for now |
| `local::zone_index()`, `set_zone(i)`, `rtc_is_local()`, `set_rtc_local(b)` | the chosen zone and the RTC mode (UTC like Linux by default) |
| `local::local_to_utc(&Zone, wall) -> i64`, `offset_at(&Zone, utc)`, `is_dst(&Zone, utc)` | zone arithmetic |
| `clock::zones::ZONES: [Zone; 80]`, `zones::find("Berlin")`, `zones::get(i)` | the compact zone table: name, standard offset in minutes, rule (None, Eu, Us, AuSouth, Nz), abbreviations. Not the full tz database: no history, irregular zones (Egypt, Morocco, Israel, Chile ...) are left out |
| `clock::civil::{Civil, to_unix, from_unix, days_from_civil, civil_from_days, weekday_of_days, is_leap, days_in_month}` | calendar arithmetic, checked, years 1970..9999 |
| `clock::format::format(pattern, &Civil, &Offset, utc) -> String` | `%Y %y %m %d %e %H %I %M %S %p %a %A %b %B %h %j %u %w %Z %z %s %F %T %R %D %c %n %t %%` (English names) |
| `clock::sntp::query(server, timeout_ms) -> Result<Sample, Refused>` | one checked SNTP request (use `clock::sync` instead) |
| `local::dst_auto()`, `set_dst_auto(b)`, `is_dst_with(&Zone, utc, flag)` | daylight saving switch (change it through `settings`) |
| `cpu::ticks()`, `cpu::TIMER_HZ` | the monotonic tick counter (100 Hz) |

For tests `derptool ntpd <mode> <unix-time>` is a fake time server (modes `good`, `badorigin`, `kiss`, `past`,
`future`, `unsync`, `stratum16`, `short`); the regress group `ntp` uses it through QEMU's user network.

### `keymap` (`kernel/src/keymap/`)

| Function | Meaning |
|---|---|
| `keymap::layouts() -> &[Layout]` | 19 layouts: `code` (`de`, `us-intl`, `pt-br`), `name`, `short` (EN, DE, FR, ...) |
| `keymap::current() -> usize`, `current_layout()`, `current_code() -> &str` | the active layout and its two letters for the taskbar |
| `keymap::set_current(i) -> bool`, `next() -> usize`, `find(code) -> Option<usize>` | change layout; `next` goes through the enabled ones |
| `keymap::enabled_mask()`, `set_enabled_mask(mask)` | layouts the shortcut switches between (the active one stays in) |
| `keymap::order() -> Vec<usize>`, `set_order(&[usize])` | the switching order of the enabled layouts (`Settings::layout_order`, stored in `keyboard.layouts` as the list order) |
| `keymap::shortcut()`, `set_shortcut(Shortcut)`; `Shortcut::parse/name` | Alt+Shift, Super+Space, both or none |
| `keymap::drawable(&Layout) -> bool` | can the kernel font draw all its characters? (`kbd` refuses layouts that fail) |
| `keymap::generation() -> u32` | changes with every layout change |
| `keymap::translate(&Layout, scancode_set1, Mods, &mut dead) -> Option<Typed>` | pure translation: `Mods { shift, altgr, caps_lock, num_lock }`; `dead` keeps a pending accent between calls; `Typed { first, second }` (two characters when an accent could not be combined) |
| `keymap::control(&Layout, scancode) -> Option<char>` | the control code of Ctrl plus a key (Ctrl+C is 0x03) |
| `keymap::compose(dead, base)`, `usage_to_scancode(hid_usage)`, `Switcher::feed(extended, code, down, shortcut)` | for the input layer: dead key table, USB usage to scancode, the switch shortcut logic |

The PS/2 keyboard (`keyboard.rs`) calls `translate` and submits the result as the `key` of the input layer's event; the switch shortcut is the hook `layout_switch` in `input/builtin.rs`. The tray (`gui/tray.rs`) shows `settings` time and `current_code()`, a click on the layout slot calls `next()`. The USB keyboard still has its own German table; wiring it
means `usage_to_scancode` then `translate`.

### The Settings app (`kernel/src/gui/settings/`)

The desktop's Settings window (start menu, a click on the tray clock opens Date & Time, a click on the layout slot opens Keyboard) only uses this API: `settings::get/update`, `keymap`, `clock`. Pages: Region & Language, Keyboard (languages and layouts, enabled layouts with order, shortcut, test field), Date & Time (Windows 10 style: large clock, automatic time, manual change, time zone picker with a map, synchronisation, clock display tab, hardware clock mode) and About. Every change is applied and written to `derpos.conf` at once; the status line shows "Saved to derpos.conf" or "Cannot save: <reason>; applies until restart" (a mounted volume, a running command or a read-only boot volume stop the write). Every page has "Reset to defaults". On the first start without a settings file on a writable boot volume the window opens by itself with a Done button (the shell variable `GUI_SETUP` forces it).

The page reaches the time backend (`clock::sync`, server list, `dst_auto`) through `gui/settings/timeapi.rs`. The server chosen there is asked first and the others stay as fallbacks. The widgets (`gui/widgets/`: label, button, checkbox, radio, toggle, segmented, dropdown, listbox, textfield, spin, tooltip) are reusable.

### Shell commands on top of it

`date`, `uptime`, `tz`, `timedatectl`, `locale`, `kbd`, `settings`, `ntp`: `kernel/src/shellcmd/`. They call only the
functions above, so the Settings dialog can do the same.

## DerpFS

DerpFS is the native filesystem of DerpOS. Its design goals:

- **Crash consistency without fsck.** All metadata lives in a single
  copy-on-write (COW) B+tree. Each operation (write, mkdir, remove) is one
  transaction. A transaction writes only to free blocks, then switches
  atomically to the new state by writing one of two alternating superblocks.
  After a crash, the volume is always in either the old state or the new one.
- **Checksums everywhere.** Every metadata block (superblock, tree node,
  bitmap block) carries a CRC32C over itself, its own block number and the
  generation that wrote it. Parent pointers also store the expected generation
  of the child, which catches lost or misdirected writes. Each data extent
  stores a CRC32C of its blocks.
- **Small and boring.** One tree holds everything. Keys are fixed-size.
  Free space is a bitmap. Files are written as a whole, so no extent is ever
  partially overwritten.

GPT partition type GUID: **`2B19E5D2-438F-4091-BCD7-4EAB682C685D`** ("DerpFS").
Detection does not depend on it: the superblock magic decides.

All integers are little-endian. The block size is 4096 bytes. Block *n* starts
at byte *n*·4096 of the partition.

CRC32C is the Castagnoli CRC (reflected polynomial 0x82F63B78, initial value
and final XOR 0xFFFFFFFF). `crc32c("123456789") = 0xE3069283`.

### Volume layout

| Blocks | Content |
|---|---|
| 0 | reserved, zero |
| 1 | superblock slot 0 |
| 2 | superblock slot 1 |
| 3 – 15 | reserved, zero |
| 16 … 16+B−1 | bitmap area 0 (B blocks) |
| 16+B … 16+2B−1 | bitmap area 1 |
| 16+2B … total−1 | tree nodes and file data, allocated from the bitmap |

- `total = (partition_sectors − 1) / 8`, so the last sector of the partition
  is never used.
- `mkfs` zeroes blocks 0–15 and the last sector, so stale FAT, NTFS or ext4
  signatures cannot match anymore.
- B = ⌈total / 32512⌉.

### Common block header

Every metadata block starts with this 32-byte header:

| Off | Size | Field |
|---|---|---|
| 0 | 4 | magic `DRPF` (0x46505244) |
| 4 | 4 | CRC32C of the whole 4096-byte block, computed with this field set to 0 |
| 8 | 8 | own block number |
| 16 | 8 | generation (the transaction that wrote the block) |
| 24 | 1 | type: 1 = superblock, 2 = tree node, 3 = bitmap |
| 25 | 1 | level (tree node: 0 = leaf) |
| 26 | 2 | nitems (tree node) |
| 28 | 4 | reserved, 0 |

### Superblock (type 1)

The fields follow the header.

| Off | Size | Field |
|---|---|---|
| 32 | 8 | `DerpFS\0\0` |
| 40 | 4 | version = 1 |
| 44 | 4 | block size = 4096 |
| 48 | 8 | total blocks |
| 56 | 8 | first block of bitmap area 0 |
| 64 | 8 | first block of bitmap area 1 |
| 72 | 4 | B, blocks per bitmap area |
| 76 | 4 | slot (0 or 1); must equal own block − 1 |
| 80 | 8 | root node block |
| 88 | 8 | root node generation |
| 96 | 4 | tree height (1 = root is a leaf, at most 8) |
| 100 | 4 | bitmap summary: CRC32C over the B block CRCs of this slot's area (u32 LE, in order) |
| 104 | 8 | next object id |
| 112 | 8 | used blocks (set bits) |
| 120 | 16 | volume UUID |
| 136 | 32 | label, NUL-padded |

**Mount.** Read both slots. A slot is valid if its magic, CRC, block number,
version and geometry check out. Use the valid slot with the higher generation.
If neither block has the magic, the volume is "not recognized". If one has the
magic but neither is valid, the volume is damaged.

**Commit** of generation g+1 goes to slot s = (g+1) mod 2:

1. Write the file data, while the operation runs.
2. Write all dirty tree nodes.
3. Write the bitmap blocks of area s whose content changed.
4. Write superblock slot s.

Each slot owns its own bitmap area. Overwriting area s therefore never touches
the state described by the current superblock, g.

### Bitmap block (type 3)

Bytes 32–4095 hold 32512 bits. Bit *j* of byte *k* in area block *i* stands
for block i·32512 + k·8 + j. A set bit means the block is in use. Blocks 0
through 16+2B−1 are always set. Bits at or past `total` are 0.

**Allocator rule.** A block may be allocated only if it is free in the working
bitmap **and** in both on-disk areas. Blocks freed by a transaction become
free only when it commits. As a result, neither superblock's tree or data is
ever overwritten while that superblock is the newest or second-newest.

The older slot's area counts as stale when its summary CRC does not match.
That happens when a crash hit while the area was being rewritten. The older
slot is then ignored, both for protection and by the checker.

### The tree

There is one B+tree. Each key is 16 bytes: `u64 oid`, then `u64 x`, where
`x = type << 56 | offset` (56-bit offset). Keys are ordered by (oid, x),
unsigned. The height is at most 8.

**Leaf (level 0).** After the header come `nitems` records, packed and sorted
with no gaps:

| Size | Field |
|---|---|
| 16 | key |
| 2 | value length L (at most 1100) |
| L | value |

**Internal node.** After the header come `nitems` (1–127) entries of 32 bytes
each: `key[16]`, `u64 child block`, `u64 child generation`.

#### Invariants

- Keys are strictly increasing within a node and across the tree.
- Every key in child *i* is ≥ key *i* and < key *i*+1. For the last entry, the
  upper bound is the bound the node itself inherited from its parent.
- A child has level = parent level − 1. Its header generation equals the
  generation stored in the parent, and is ≤ the superblock generation.
- No block is referenced twice. The set of blocks in use is exactly the fixed
  area plus every tree node plus every extent block, and it matches the bitmap.
- Only the root may be empty, and only as a leaf. Nodes are not rebalanced on
  delete: a leaf is merged with a neighbour when both fit into one leaf, empty
  nodes are freed, and a root with a single child is collapsed.

#### Item types

| type | key | value |
|---|---|---|
| 1 INODE | (oid, 1, 0) | `u16 kind` (1 = file, 2 = dir), `u16 flags` = 0, `u32 nlink` = 1, `u64 size`, `u64 parent oid`, `u64 ctime_ns`, `u64 mtime_ns`, `u64 generation` (48 bytes) |
| 2 DIRENT | (dir oid, 2, h + p) | `u64 child oid`, `u8 kind`, `u8 name length n` (1–255), `name[n]` |
| 3 INLINE | (oid, 3, 0) | the file's bytes. Used when size ≤ 1024; the length equals the inode size |
| 4 EXTENT | (oid, 4, file byte offset, a multiple of 4096) | `u64 first block`, `u32 block count` (1–256), `u32 CRC32C of all count·4096 bytes on disk` |

- **Dirent hash.** h = FNV-1a-64(name) & 0x00FFFFFFFFFFFFF8, and the probe p is
  0–7. An insert takes the first free slot. A lookup checks all 8 slots and
  compares names.
- **Names** are UTF-8, 1–255 bytes, and contain no `/`, no NUL and no control
  characters. `.` and `..` are not allowed.
- **Root directory.** oid 256, with parent 256. New objects get oid
  `next_oid`, which is then incremented.
- **Extents** of a file cover [0, ⌈size/4096⌉·4096) without overlap. Each one
  ends at or before that bound, and padding bytes are zero. A file with size 0
  has no data items.
- **Timestamps** (`ctime_ns`, `mtime_ns`) are 0 until DerpOS has a clock. The
  inode's `generation` records the transaction that last changed it.

### Limits of this implementation

- The Rust kernel flushes the disk cache before and after writing the superblock.
  The old C kernel (tag `c-reference`) did not flush; there the ordering guarantee depends on the drive.
- Files are written whole (no append or seek), up to MAX_FILE (32 MiB).
- There are no hard links, symlinks or permissions yet. The inode format
  leaves room for them.
- All three bitmaps (the working copy plus the two areas) are kept in memory,
  each about 32 KiB per GiB.
- The kernel's `mkfs` does not change the GPT type.
  `derptool mkderpfs format --set-type` does.

