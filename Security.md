# Security



DerpOS reads the disks of other operating systems and runs their programs. That makes almost everything it
touches untrusted: a disk image can be crafted, a program can be malicious, a network packet can be forged.
Security is a design goal, not a feature: as little attack surface as possible, and every input is hostile until
checked.

### Threat model

| Input | Who controls it | What the attacker wants |
|---|---|---|
| Disk structures (partition tables, FAT/exFAT/NTFS/ext4/XFS/btrfs/HFS+ metadata) | whoever made the disk or USB stick | crash the kernel, read memory, run code in the kernel |
| Programs (ELF, PE) and their system calls | the program | leave its sandbox, read other processes or the kernel, run code in the kernel |
| Network packets, TLS peers | anyone on the network | crash or take over the network stack, spoof servers |
| USB, PCI and firmware tables (ACPI) | the device | same as disks |
| File names and paths | the disk, the program | escape a folder, collide with special names |

### The main goal: DerpOS must not be an attack vector

DerpOS reads and writes the data of other systems without the login of those systems. That makes DerpOS itself
the weakest door to them: whoever gets a session in DerpOS (at the keyboard, over the network, through a program
it runs, through a USB stick it boots from) would get every file on every mounted disk, and could plant code on
the guest systems. The hardening therefore has two halves:

- **Keep strangers out of DerpOS**: no network service listens by default; nothing runs automatically from a
  foreign disk (no autorun, no execution of programs found on a volume unless the user starts them); Secure
  Boot with a signed image where available; a session in DerpOS is protected by its own login, and mounting a
  foreign volume, mounting it with `-w`, and running programs need that session (the optional login, see below).
- **Respect what the guest protects**: encrypted volumes (BitLocker, LUKS, FileVault) are not bypassed, they are
  opened only with the key from the user; when the guest's own rules are known, a session acts as one guest user
  (uid/gid or SID, mode bits and ACLs) after that user has proven themselves with the guest's own credentials.

Planned order: (1) an optional DerpOS login (off by default so that tests and the first start work; set on the
ESP or with a command), checked before `mount`, `mount -w`, `run` and the desktop; (2) a clear refusal to open
encrypted volumes without a key, then support for unlocking with the key; (3) guest identities (section below).

### Guest identities and rights (requirement)

Every guest system has its own user management and its own rules for what a user may read, write, create, delete
and start. When DerpOS works on a mounted guest system it must act as a real user of that system, log in with
that user's real credentials, and keep to that system's rules for every action: listing, reading, writing,
creating, deleting, renaming, and starting programs.

Acceptance scenario:

- *Setup.* A Windows guest has a user `test`. By the guest's own rules, `test` may read and write only in the
  folders `xy` and `cc` on drive D, and may start only the program `test.exe`.
- *Expected.* After `test` logs in to DerpOS with the correct password, everything inside `D:\xy` and `D:\cc` works
  as it does in Windows (list, read, write, create, delete). Every other path is refused with the answer Windows
  would give ("Access is denied"). `test.exe` starts; any other program is refused, as Windows would refuse it.
- *Counter checks.* A wrong password gives no session and no data. A different user gets that user's rights, not
  those of `test`. The result is the same as a session of `test` in Windows itself, even though DerpOS could
  technically read and write everything on the disk.

Design:

- **Identity store per guest.** Linux: `/etc/passwd`, `/etc/group`, `/etc/shadow` (password hashes: sha512crypt,
  later yescrypt), uid, gid and supplementary groups. Windows: the SAM and SYSTEM registry hives (NT hashes,
  boot key), SIDs and group membership, domain or Microsoft-account users only as far as cached verifiers allow
  (an account that cannot be verified offline gets no guest login; the user can still choose the unverified
  mode below, never silently). macOS later.
- **The gate is DerpOS's own login.** Anyone who can boot a Linux live stick reaches every unencrypted file on a
  disk, so DerpOS does not pretend to be stricter than that. What protects the data is that a session in DerpOS
  needs the DerpOS user's login (and that encrypted volumes need their key). Within that session the user chooses:
  *guest login* (act as one guest user and keep to that guest's rules, where the credentials can be checked
  offline) or *unverified mode* (no guest identity, full access, like today). Fail open is therefore allowed
  when the DerpOS user asks for it; it is never the silent default for programs.
- **Remote guests need nothing from DerpOS.** A guest that runs elsewhere (a server, a machine on the network) is
  reached over its own protocols (SSH, SMB), and its own account service decides what a user may do. DerpOS
  never offers a login service of its own (no SSH server, no remote access: that would be attack surface).
- **Authentication.** The password is checked against the guest's own hash, offline and read-only; the typed
  password and keys are never stored or logged. Without a successful login no foreign volume is opened for
  data (listing the partition table stays possible).
- **Access checks in one place.** Every path operation of the shell, the desktop and every guest program goes
  through one function `access(identity, path, right)` before a driver is called. Linux: owner/group/other
  mode bits, POSIX ACLs, setuid/sticky rules, `noexec`. Windows: the access check of the NT security model on the
  file's security descriptor (owner, DACL with allow and deny entries, inheritance, token groups, privileges
  such as backup). A refusal gives the error the guest system would give (permission denied, access denied).
- **Program start.** The execute right of the file, then the guest's own program rules: on Windows the software
  restriction and AppLocker rules in the registry (path and hash rules: "only `test.exe`"), on Linux the `x` bit
  and mount options. A program started by a session has that session's identity for everything it does.
- **Maintenance mode.** Today's behavior (no identity, everything allowed) stays available as an explicit,
  clearly marked administrator mode that needs the DerpOS login; it is the only way to touch a volume without a
  guest identity, and it is off for programs.
- **Writers keep metadata**: owner, mode, ACL and security descriptor stay as they are when a file is changed
  (new files get the owner and inherited rights of the session user).

Order: Linux guests first (the file system drivers and the hash format are simple, and `ext4` is complete), then
Windows (NT security descriptors from NTFS `$Secure`, SAM and boot key, AppLocker rules), then macOS.

Out of scope for now: physical attacks, side channels between processes on one CPU, a malicious firmware.

### What is in place

- **Programs run in ring 3** with their own page tables; a system call argument that points outside the program's
  window is refused (`accessible`, checked arithmetic on address and length), also across page boundaries.
- **No-execute pages**: every mapping has its own write and execute permission (`map(write, execute)`); data pages are not executable. Whether a program may ask for both at once (`mmap` with RWX) is not restricted yet.
- **Kernel write protect (CR0.WP) and SMEP** are switched on where the CPU has them (`security` shell
  command shows what is active). UMIP stays off: guest programs may read the descriptor tables.
- **Random numbers** come from a ChaCha20 generator seeded by RDSEED/RDRAND; without them TLS refuses to start
  (`rng.rs`). Seeds from timing jitter are flagged as not secure.
- **DerpOS login (step 1, first slice)**: optional and off while no account exists, so tests and the first start
  work as before. `user add <name>` (password typed twice, not echoed) creates the first account; from then on,
  also at the next boot, the gate is on. Details:
  - *Store*: `derpos.users` in the root of the boot volume (next to `derpos.conf`): `user=<name>:<rounds>:<salt>:<hash>`
    per line, hashes only. An account is created only if the file could be written and read back identical;
    otherwise `user add` says the boot volume cannot be written and refuses. Changing accounts needs no volume
    mounted by the shell (`umount` first). The file is parsed as hostile input: at most 8 KiB, 16 accounts, strict
    syntax and name charset, round count limited to 10,000 .. 2,000,000, no panics; a file that is there but
    unusable keeps the system locked (nobody can log in; delete the file from another system to recover).
  - *Hash*: PBKDF2-HMAC-SHA256 (`crypto/pbkdf2.rs`, RFC 7914 vectors in the selftest), 16 random salt bytes from
    `rng`, rounds measured once per boot for about 100 ms on this CPU (at least 10,000), stored per account.
    Compared in constant time. Unknown names do the same work as wrong passwords and get the same message.
  - *Passwords* are read without echo into a fixed buffer (`session/secret.rs`, wiped on drop by volatile
    writes: the only `unsafe` of the module), never stored, printed or put in the history.
  - *Backoff*: after a wrong try the next try is refused unchecked for 1, 2, 4 ... up to 30 s (one counter for
    all names; reset by a success or a reboot).
  - *Gate*: `session::policy::allow_line`, called by `shell::execute_expanded` for every command of a line
    (typed, from scripts, from desktop terminals, from `bench`); redirects need file access. It is an allowlist in
    ONE place (`session/policy.rs`): help, lsblk, login/logout/whoami, security, date/tz/locale/kbd/settings
    (read-only forms), cpus, mem, selftest, input, echo/set, sleep, hardware lists, shutdown/reboot work without a
    session; everything else (mount in all forms, mkfs, run, `ds` and `./x.ds`, gui, file commands, network, clock
    and settings changes, `user`, `passwd`) needs one. Pipe filters count as file commands. `logout` unmounts.
  - *Desktop*: `gui` needs a session. If the session ends inside the desktop (`logout` in a terminal window), a
    login screen (`gui/login.rs`) covers it until a login works. Start menu windows, the explorer's mounting and
    `run` in a terminal check the right again. Passwords cannot be typed into a desktop terminal: `user add`,
    `passwd` and `login` there say so (use the text console or the login screen).
  - *Limits, honestly*: it protects against someone at the prompt, not against physical access (a stick that boots
    earlier, or one that comes with its own or no `derpos.users`, deletes the gate; the boot volume is the partition
    the kernel was started from, or the first FAT32 with `/EFI` if the firmware does not say); the gate is DerpOS's own and does not unlock encrypted volumes (they still need their key);
    Secure Boot protects the image, not the account file; background programs and program windows keep running
    after `logout` (known gap); the backoff counter resets at reboot; there is no remote access and none was added.
- **Secure Boot** is possible with a signed image (`docs/secureboot.md`).
- **Volumes mount read-only** unless `-w` is given; the writers check the file system state before they change it.
- **Parsers return errors**: the file system drivers read fields through checked helpers (`le(...)?`) and refuse
  damaged structures instead of trusting sizes, counts and offsets. Tools: `derptool fuzz` damages images at
  random and checks that mounting and walking never panics.
- **TLS**: certificate chains are verified against built-in roots (`tls.rs`, `crypto/`); the crypto code has self
  tests with known vectors (`crypto/selftest.rs`).
- **No third-party code**: the kernel has no external crates, so there is no supply chain below the compiler.

### Known gaps (worked on in this order)

1. **SMAP is not used**: the kernel reads and writes user memory directly in system calls. Needs `stac`/`clac`
   around every user access (or copies through one checked function).
2. **No address space randomization**: programs and the window base are at fixed addresses (a program can still
   be linked as PIE). Stack canaries and a hardened allocator inside the kernel are missing.
3. **Fuzzing is shallow**: random byte damage finds shallow bugs; structure-aware mutation per file system and
   coverage guidance would find more. Network input (IP/TCP/TLS/DNS/DHCP) and PE/ELF loaders are not fuzzed yet.
4. **Limits on work done for untrusted input**: recursion depth, directory sizes and allocation sizes taken from
   disk data need one audit pass (`mem::file_limit()` exists for file reads).
5. **Process isolation inside Windows/Linux layers**: handles, registry, window messages and the `ranged` file
   access added for big files need an audit for confused-deputy cases (a program naming another program's path).
6. **Interrupt handlers and DMA**: devices can write anywhere in memory (no IOMMU use). Needs VT-d/AMD-Vi
   (not usable on the development PC: virtualization is off there) or bounce buffers only.
7. **No code signing of programs, and no privilege levels between programs** (see "Guests keep working": they
   must follow the guest's own permissions, not a DerpOS invention).
8. **The `run` of foreign programs trusts the installed system**: when real Windows or Linux libraries are used,
   they are code from the disk. They run in user mode only, never in the kernel.

### Guests keep working

Protection sits between the guest and the kernel; it must not change what a correctly configured guest system or
program can do. A guest that is configured to write to its disk writes to it (the volume is mounted with `-w`
by whoever configures it); a program that needs to generate code at run time (JIT) can. Restrictions that could
make guest reads or writes fail are therefore opt-in per guest, never a default, and never a silent change: a
warning at `mount -w` (disk not cleanly unmounted) informs, it does not refuse.

A guest program that has write permission on its own system's desktop or folders keeps it: DerpOS adds no
permission layer of its own on top of the guest's. Today it enforces none (a program may touch everything on a
volume that was mounted with `-w`) and its writers keep the guest's permission data (owner, mode, security
descriptor) when they change a file. Gap: honoring the guest's own rules the other way round (a program that had
no right in its system should not gain one here) needs a mapping of the guest's users and groups (uid/gid, SID)
to the program; that is planned, and it must default to what the guest configured.

### Rules for new code

- Every length, count and offset that comes from outside is checked (`checked_add`, `get(..)`) before it is used,
  and allocations from such values have an upper bound.
- No `unwrap` or unchecked indexing on data from disk, network or programs.
- User pointers only through the checked copy functions.
- A new feature is off or read-only until it has a test; a short threat note goes into the commit message.

## Secure Boot

State of research and tests: December 2026. Everything marked "tested" was tested in QEMU
only (EDK2 SMM firmware, `edk2-x86_64-secure-code.fd`). **Nothing here has been tried on a
real PC.**

### What DerpOS provides
- The kernel is one UEFI application and loads no further code from disk, so one
  signature covers all of it.
- `derptool sign-efi` (`tools/derptool`, Rust, std only) signs it (Authenticode, SHA-256, RSA). `kernel\build.bat` signs automatically when `SB_KEY` and `SB_CERT` are set.
- An `.sbat` section (`derpos,1`), which shim requires. Raise the generation number in
  `kernel/src/secureboot.rs` only to revoke older builds after a security fix.
- The boot screen and the `secureboot` command show the firmware's `SecureBoot` and
  `SetupMode` variables. This is information only, not a security check.
- PE layout: 4 KiB section alignment, no section both writable and executable,
  `NX_COMPAT` set (the linker default). These match Microsoft's static
  [memory mitigation requirements][mitig]. The behaviour behind the `NX_COMPAT` claim has
  not been checked on firmware that enforces memory protection.

### Keys
Keys never belong in the repository (`.gitignore` excludes the usual extensions, which is
a safety net, not a guarantee). Create a signing key outside of it, for example with the
OpenSSL that comes with Git:

    openssl req -x509 -newkey rsa:2048 -sha256 -days 3650 -nodes -subj "/CN=DerpOS signing/" -keyout db.key -out db.pem
    openssl x509 -in db.pem -outform DER -out derpos.cer

    set SB_KEY=D:\keys\db.key
    set SB_CERT=D:\keys\db.pem
    kernel\build.bat

`-nodes` leaves the key unencrypted, which `derptool sign-efi` needs. Whoever obtains it can sign
code that every PC trusting `derpos.cer` will start: keep it offline or on an encrypted
drive. `derptool sign-efi` is not hardened against timing attacks and adds no timestamp.

### Test in QEMU
    cargo build --release --manifest-path tools\derptool\Cargo.toml
    tools\derptool\target\release\derptool sbtest kernel\target\x86_64-unknown-uefi\release\derpos.efi <empty work dir outside the repository>

The test needs `openssl` and edits the variable store itself (`derptool varstore <vars.fd>` lists one). From cmd or PowerShell Git's copy is usually not on `PATH`;
then name it, for example `set OPENSSL=C:\Program Files\Git\usr\bin\openssl.exe`.

It creates throwaway PK, KEK and db keys, writes them into a copy of the QEMU variable
store and checks: signed image boots; `reboot` and `shutdown` work; unsigned, tampered and
wrongly signed images are refused with `Access Denied`; the image still boots in setup
mode and on firmware without Secure Boot.

#### shim and MOK (tested by hand, not part of the script)
With Debian 13's `shim-signed` 1.51~1+deb13u1 (shim 16.1-2~deb13u1) and its MokManager,
package hashes checked against Debian's package index (fetched over HTTPS; the index's
GPG signature was not checked), and only Microsoft's UEFI CA in db:

| Case | Result |
|---|---|
| DerpOS signed with a key in MOK; db has only the 2011 CA | boots, reboot and shutdown work |
| same, db has only the 2023 CA | boots |
| key not enrolled | refused (`Verification failed: (0x1A) Security Violation`) |
| unsigned DerpOS | refused |
| signed, but `.sbat` section renamed | refused (the same file boots without shim) |
| enrolling `derpos.cer` in MokManager ("Enroll key from disk"), then reboot | boots |

That shim carries two Microsoft signatures (2011 and 2023 CA). `signtool verify` showed
only the first. Its header does **not** set `NX_COMPAT`.

### Booting on a real PC

#### Before any of it
- Save the BitLocker recovery key of every encrypted volume somewhere outside the PC
  (`manage-bde -protectors -get C:` shows it, and whether PCR 7 is used).
- Know how to reach the firmware setup and how to restore the factory keys there.
- Try from a USB stick, selected in the one-time boot menu. Changing the permanent boot
  order can by itself trigger BitLocker recovery ([BitLocker FAQ][blfaq]).

#### Option A: shim from a Linux distribution plus MOK (recommended)
The firmware keeps its factory keys. Microsoft's CA vouches for shim, and shim also
accepts what you enrolled as Machine Owner Key.

USB stick (FAT32):

    EFI\BOOT\BOOTX64.EFI   shimx64.efi.signed from Debian's shim-signed
    EFI\BOOT\mmx64.efi     mmx64.efi.signed from shim-helpers-amd64-signed
    EFI\BOOT\grubx64.efi   DerpOS, signed with your key (shim starts this name)
    derpos.cer             your certificate

Get the two Debian files from official packages and check their hashes.

First start: `Verification failed` -> OK -> press a key within 10 seconds -> *Enroll key
from disk* -> choose the volume -> `derpos.cer` -> *Continue* -> *Yes* -> *Reboot*.
Check the certificate you are enrolling. Later builds signed with the same key need no
further enrollment.

Things to consider:
- The firmware must trust the CA that signed this shim. Some PCs, notably "Secured-core"
  ones, ship with the third-party CA disabled ([Lenovo example][lenovo]). Enabling it
  changes db, so suspend BitLocker first.
- MOK is stored in the PC's NVRAM and remains until removed. Any shim-based system on that
  PC will then accept binaries signed with your key.
- shim may update its revocation level (`SbatLevel`) in NVRAM. This can stop old shim or
  GRUB installations on the same PC from starting. (From general knowledge of shim; not
  verified for this version.)
- MOK enrollment does not change PK, KEK or db, so it should not affect the BitLocker
  measurements of Windows' own boot path. This is reasoning, not tested.
- Firmware that insists on `NX_COMPAT` could refuse this shim. Not verified.

#### Option B: add your certificate to the firmware's db
Many firmware setups can *append* a certificate or file hash to db. Then no shim is
needed: put the signed DerpOS at `EFI\BOOT\BOOTX64.EFI`. Menus and accepted file formats
differ between vendors (not verified for any particular PC).

- **Append only.** Do not delete or replace the existing entries.
- Changing db changes PCR 7. Suspend BitLocker first
  (`Suspend-BitLocker -MountPoint C: -RebootCount 0`), make the change, start Windows once,
  then `Resume-BitLocker -MountPoint C:`. Microsoft's [BitLocker FAQ][blfaq] says manual
  db updates without suspending lead to recovery mode when BitLocker uses PCR 7. With
  `-RebootCount 0` protection stays off until you resume it.

#### Option C: replace PK, KEK and db with your own (not recommended)
This gives full control and the highest risk.

- Graphics cards, network and storage adapters carry option ROMs, usually signed by
  Microsoft's third-party CAs. Without those CAs the firmware refuses them: possibly no
  picture (and DerpOS needs the GOP framebuffer), no way into setup, or a machine that no
  longer starts. The [sbctl manual][sbctl] warns that this can brick devices.
- Without Microsoft's Windows CAs in db Windows will not boot. Without Microsoft's KEK,
  Windows Update can no longer update db and dbx.
- If you do it anyway, keep all Microsoft certificates (2011 and 2023) next to your own;
  the current set is in [microsoft/secureboot_objects][objects].
- BitLocker will ask for recovery unless suspended. Firmware updates or "restore factory
  keys" remove your keys again.

#### Option D: get DerpOS or an own shim signed by Microsoft (not realistic now)
According to the [UEFI signing requirements][req] (version 9.0, effective 20 October 2025):
only production quality, publicly available code; an own shim first has to pass the
[shim review][review], use shim 15.8 or newer and protect its key in a hardware module;
an independent security audit at least every 12 months; a signed SPDX SBOM in an `.sbom`
section (DerpOS has none); NX compatibility; no GPLv3. An EV certificate is recommended.
A hobby kernel that can write to any disk is unlikely to be accepted (a judgement, not a
quoted rule).

### The 2023 certificate transition
From Microsoft's [expiry notice][expiry] and [guidance for Linux distributions][linux]:

| 2011 certificate | Expired / expires | Successor |
|---|---|---|
| Corporation KEK CA 2011 | 24 June 2026 | KEK 2K CA 2023 |
| Corporation UEFI CA 2011 | 27 June 2026 | UEFI CA 2023; Option ROM UEFI CA 2023 |
| Windows Production PCA 2011 | 19 October 2026 | Windows UEFI CA 2023 |

- Existing signed boot loaders keep working while the 2011 CA stays in db and they are not
  revoked. (QEMU's firmware also booted the Debian shim with only the expired 2011 CA.)
- Since 26 June 2026 Microsoft signs new third-party binaries with the 2023 CAs only.
- A PC trusting only the 2011 CA will not start a shim signed only with 2023, and the
  reverse. The dual-signed Debian shim above covers both today; a future one may not.
- Check a PC in an administrator PowerShell (read-only; not run for this document):
  `[Text.Encoding]::ASCII.GetString((Get-SecureBootUEFI db).bytes) -match 'Microsoft Corporation UEFI CA 2011|Microsoft UEFI CA 2023'`

  `False` means the third-party CA is absent (the Secured-core case above).

### Limits
- Secure Boot only checks what the firmware (or shim) starts. DerpOS does not measure
  anything into the TPM, does not consult db/dbx/MOK itself, and gives whoever sits at the
  shell full disk access.
- Every build signed with a trusted key stays trusted. SBAT revocation only applies when
  starting through shim, and only if a revocation policy names `derpos`. Without shim,
  revoke by dbx entry or by removing the certificate.

[mitig]: https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/uefi-ca-memory-mitigation-requirements
[req]: https://techcommunity.microsoft.com/blog/hardware-dev-center/updated-microsoft-uefi-signing-requirements/1062916
[expiry]: https://support.microsoft.com/en-us/servicing/os/secure-boot/2025/06/windows-secure-boot-certificate-expiration-and-ca-updates
[linux]: https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/linux-distribution-guidance-handling-2023keys
[blfaq]: https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/faq
[sbctl]: https://man.archlinux.org/man/extra/sbctl/sbctl.8.en
[objects]: https://github.com/microsoft/secureboot_objects
[review]: https://github.com/rhboot/shim-review
[lenovo]: https://download.lenovo.com/pccbbs/mobiles_pdf/Enable_Secure_Boot_for_Linux_Secured-core_PCs.pdf

