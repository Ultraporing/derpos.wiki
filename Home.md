# DerpOS

**DERP** stands for **D**isk **E**xchange **R**untime **P**latform: an own x86-64 operating system, written in Rust,
that boots through UEFI, reads the disks of other operating systems and runs their programs.

> **Experimental.** Tested in QEMU only. Do not give it write access to disks with data you care about.

![Desktop](https://raw.githubusercontent.com/Ultraporing/derpos/development/docs/screenshots/desktop.png)

## Where to go
| Page | For |
|---|---|
| [Getting Started](Getting-Started) | build it, run it in QEMU, test it, contribute |
| [User Guide](User-Guide) | desktop, shell commands, settings, login, scripts |
| [Security](Security) | threat model, hardening, login, Secure Boot |
| [Developer Reference](Developer-Reference) | input layer, settings API, DerpFS |
| [Hardware and Performance](Hardware-and-Performance) | hardware notes and performance research |

Open work is tracked in the [milestones](https://github.com/Ultraporing/derpos/milestones) and
[issues](https://github.com/Ultraporing/derpos/issues); the long-term direction is in
[ROADMAP.md](https://github.com/Ultraporing/derpos/blob/development/ROADMAP.md).

| Text mode | Start menu |
|---|---|
| ![Text mode](https://raw.githubusercontent.com/Ultraporing/derpos/development/docs/screenshots/text-mode.png) | ![Start menu](https://raw.githubusercontent.com/Ultraporing/derpos/development/docs/screenshots/start-menu.png) |
| **Date and time** | **Time zone** |
| ![Date and time](https://raw.githubusercontent.com/Ultraporing/derpos/development/docs/screenshots/settings-date-time.png) | ![Time zone map](https://raw.githubusercontent.com/Ultraporing/derpos/development/docs/screenshots/settings-time-zone.png) |
