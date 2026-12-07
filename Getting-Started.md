# Getting Started

## Requirements (Windows)
- QEMU with the bundled EDK2 firmware (default `F:\qemu`, override with `QEMU_DIR`)
- [rustup](https://rustup.rs), then `rustup target add x86_64-unknown-uefi x86_64-unknown-none`
- derptool, the test and image tool (Rust, std only):
  `cargo build --release --manifest-path tools/derptool/Cargo.toml`

## Run
| Command | What you get |
|---|---|
| `run.bat` | like an installed system: `build-rs\system.img` keeps its files (`derpos.conf`) between runs. Delete it to start over |
| `run-live.bat` | like booted from an install stick: a fresh USB stick at every start, the system disk attached beside it |

Both give QEMU a USB tablet, so the pointer follows the host's one to one. Type `gui` for the desktop;
Ctrl+Alt+Q returns to text mode. Extra arguments go to QEMU.

To attach a test disk (FAT32 and an empty Linux partition):

    tools/derptool/target/release/derptool mkdisk disk.img
    run.bat -drive format=raw,file=disk.img,if=none,id=data -device ide-hd,drive=data,bus=ide.1

Then in DerpOS: `lsblk`, `mount d1p1 -w`, `ls` (d0 is the system disk).

## Test
    tools/derptool/target/release/derptool regress        (--list, --only <group>, --jobs N)
    tools/derptool/target/release/derptool drive --work <empty dir> "cmd:cpus" "type:gui" "shot:desktop"

`regress` boots headless in QEMU and checks shell, file systems, network, desktop and more. `drive` types commands,
sends keys and mouse and takes screenshots. `derptool sbtest` tests Secure Boot.

## Contribute
Branches start from `development`, are tested locally and merged with `--no-ff`; `master` holds releases only.
Formatting: `derptool fmt` (install the hook once with `derptool fmt --install-hook`). All rules:
[CONTRIBUTING.md](https://github.com/Ultraporing/derpos/blob/development/CONTRIBUTING.md).

## License
GPL version 2 or later. The font is GNU Unifont (SIL Open Font License 1.1).
