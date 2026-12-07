# Hardware and Performance

## DerpOS hardware and interrupt reference

> **Status of this file:** written from memory by a research agent, not checked against the sources, except for the
> points listed here, which were read in the QEMU source (master): ICH9 AHCI supports MSI with one vector (`hw/ide/ich.c`,
> `msi_init` at config offset 0x80, INTx fallback); xHCI (`qemu-xhci`) supports MSI (default off) and MSI-X (default auto)
> (`hw/usb/hcd-xhci-pci.c`); Intel HDA supports MSI (`msi=auto`, one vector, config offset 0x60); NVMe `msix_qsize`
> defaults to 65 (QEMU docs); on i440fx the SCI is attached to GSI 9, level, active high, and on q35 the PCI interrupt
> links use GSI 0x10 to 0x17 (`hw/i386/acpi-build.c`). Everything marked "(verify)" below is still unchecked.


Compiled from knowledge of QEMU, Linux and the OSDev wiki. Not every claim was re-verified against current
sources; items marked (verify) deserve a check before relying on them.

### 1. QEMU x86 machine types

Sources: https://www.qemu.org/docs/master/system/i386/pc.html , https://www.qemu.org/docs/master/system/i386/microvm.html ,
https://www.qemu.org/docs/master/specs/ (pci-ids, pvpanic, vmgenid), https://gitlab.com/qemu-project/qemu (hw/i386/pc_q35.c, pc_piix.c, hw/ide/ich.c).

#### 1.1 Chipset and always-present devices

| Item | q35 (`-M q35`) | i440fx (`-M pc`) |
|---|---|---|
| Chipset | Q35 host bridge (8086:29c0) + ICH9 LPC (8086:2918) | 440FX (8086:1237) + PIIX3 (8086:7000) |
| PCIe | Yes, root ports / pcie-pci-bridge, ECAM MMIO config | No, PCI only, CF8/CFC |
| IDE/SATA | ICH9 AHCI 00:1f.2 (8086:2922), 6 ports, built in | PIIX3 IDE (legacy, no AHCI by default) |
| SMBus/PM | ICH9 SMBus 1f.3, ACPI PM in LPC | PIIX4 PM (8086:7113) at 01.3 |
| IOAPIC | 24 pins, MMIO 0xFEC00000 | same |
| PIC/PIT | 8259 pair, 8254 (IRQ0 -> GSI2 via ISO) | same |
| RTC | MC146818 CMOS, IRQ8 | same |
| HPET | present (-no-hpet to disable), 3 timers, IRQ via IOAPIC | same |
| i8042 | PS/2 kbd IRQ1, mouse IRQ12, edge | same |
| Serial | 16550A COM1 0x3F8 IRQ4 via `-serial`; `isa-serial` extra ports | same |
| fw_cfg | I/O 0x510/0x511 + DMA, optionally MMIO | same |
| VGA | std VGA 1234:1111 (default `-vga std`) | same |
| ACPI | FADT, MADT, MCFG(q35), DSDT with _PRT, HPET, SRAT; PM1a_CNT at 0x604 (q35 and pc since 2.x; verify per FADT) | PM base 0x600 (verify per FADT) |
| Reset | port 0xCF9 (q35 ICH9 RCR), 0x64 pulse also works | same |

Always read the PM1a_CNT_BLK, SLP_TYP and reset register from FADT; do not hardcode the above.
ACPI shutdown: `-device isa-debug-exit` is a separate test device. Standard poweroff = write
`SLP_TYPa<<10 | SLP_EN(1<<13)` to PM1a_CNT; QEMU's \_S5 SLP_TYP is 5 (so value 0x3400). Without an AML
interpreter, hardcoding 5 works on QEMU. Old fallback ports 0x604 (value 0x2000) / 0xB004 / 0x4004 are QEMU/Bochs/VBox specific.

#### 1.2 Optional devices, command line and interrupt behaviour

| Device | Flags | Interrupt support |
|---|---|---|
| ICH9 AHCI (q35 default, any machine: `-device ich9-ahci,id=ahci`) | `-drive if=none,id=d0,file=..` `-device ide-hd,drive=d0,bus=ahci.0` | MSI (1 vector, since QEMU 2.x, cap present on q35 AHCI) + INTx. Legacy INTx is level, routed via ICH9 PIRQ (A-H) to IOAPIC. |
| NVMe | `-device nvme,serial=X,drive=d0,max_ioqpairs=N,msix_qsize=N` (default 65 MSI-X vectors per `msix_qsize`, default 65) | MSI-X (preferred) and INTx pin-based (QEMU supports pin-based via INTMS/INTMC). Default has MSI-X table in BAR0 region. Admin CQ vector 0. `-device nvme-subsys` for multipath. |
| virtio-blk-pci / virtio-net-pci / virtio-gpu-pci / virtio-keyboard-pci / virtio-tablet-pci / virtio-rng-pci / virtio-balloon-pci | `-device virtio-blk-pci,drive=d0,num-queues=N,vectors=N` ; `-device virtio-net-pci,netdev=n0,mq=on,vectors=N` ; `disable-legacy=on` forces modern only (1af4:1041+type) | MSI-X default (`vectors` default = queues+1 for blk; 3 for net single-queue; set `vectors=0` to disable MSI-X, then INTx level). `ioeventfd=on` default under KVM; has no guest-visible effect for TCG besides notify path. |
| xHCI | `-device qemu-xhci,id=xhci,p2=N,p3=N` (1b36:000d) then `-device usb-kbd,bus=xhci.0`, `usb-tablet`, `usb-storage` | MSI-X (default `msix=on`, 16 vectors) and MSI and INTx; `intrs=N` interrupters (default 16), `msi=off/msix=off` to test fallbacks. |
| EHCI | `-device usb-ehci,id=ehci` (8086:24cd or ich9-usb-ehci1 on q35) | INTx level only (MSI not implemented) |
| UHCI | `-device piix3-usb-uhci` / ich9-usb-uhci1..6 (q35 companions) | INTx level only; port I/O BAR4 |
| e1000 (82540EM) | `-nic model=e1000` / `-device e1000,netdev=n0` | INTx level only (no MSI) |
| e1000e (82574L) | `-device e1000e,netdev=n0` | MSI-X (5 vectors) and MSI and INTx. Default on q35 `-nic` is e1000e? No, default `-nic user` model is e1000 on pc and q35 (verify). |
| rtl8139 | `-device rtl8139` | INTx level only |
| virtio-vga / virtio-gpu | `-device virtio-gpu-pci` | MSI-X |
| Intel HDA | `-device intel-hda,id=hda -device hda-duplex` (ich6) or `ich9-intel-hda` on q35 | MSI (1 vector, `msi=auto`), INTx fallback. |
| AC97 | `-device AC97` | INTx level |
| SB16 | `-device sb16` | ISA IRQ5 (DMA1), edge |
| TPM | `-tpmdev emulator,id=tpm0,chardev=c -device tpm-tis` (MMIO 0xFED40000) or `tpm-crb` | TIS: IRQ via IOAPIC (GSI 5-ish, optional); CRB: no IRQ |
| pvpanic | `-device pvpanic` (ISA, 0x505) or `pvpanic-pci` | none (guest writes event bits) |
| vmgenid | `-device vmgenid,guid=auto` | ACPI notify only (GED / _GPE), needs AML |
| ACPI GED / PM | built in | SCI on GSI 9, level, active-high via FADT SCI_INT (ISO for IRQ9 often has level+high) |
| intel-iommu | `-device intel-iommu,intremap=on,caching-mode=on` (q35, `-M q35,kernel-irqchip=split` for intremap) | DMAR/IVRS tables; x2APIC with >255 CPUs needs intremap |
| ivshmem, edu | `-device edu` MSI | demo only |
| IOAPIC GSI | `-M q35,accel=kvm,kernel-irqchip=on/split` | |

Interrupt mechanics on QEMU:
- ISA IRQs 0-15 are wired to IOAPIC pins 0-15 except PIT: IRQ0 -> pin 2 (MADT ISO bus 0 src 0 -> GSI 2). IRQ9 (SCI) is level/active-high per the ISO (QEMU sets ISO for 9 as level, high; verify in MADT).
- PCI INTx: devices on bus 0 use PIRQ swizzle: pin = (slot + intx) % 4 -> PIRQ A..D. i440fx PIIX3 routes PIRQA-D via config 0x60-0x63 to GSI 10/10/11/11 (SeaBIOS/OVMF program them). q35 uses PIRQA-H (config 0x60-0x63 & 0x68-0x6B) to GSI 16-23. All PCI INTx are level, active-low at the IOAPIC.
- The "Interrupt Line" register (0x3C) is written by firmware (OVMF/SeaBIOS) with the PIC IRQ number (i440fx), or 0xFF/unrouted on q35 with APIC mode; do not trust it for q35. See _PRT.
- `-M q35,kernel-irqchip=on` (KVM) uses in-kernel IOAPIC. TCG always emulates it.
- `-smp` APIC IDs: x2APIC mode visible via `-cpu max` (CPUID 1.ECX[21]); topology IDs from CPUID 0xB.
- Debugging: `-d int,cpu_reset -D log.txt`, `info pic`, `info irq`, `info lapic`, `info pci`, `info qtree` in monitor; `-trace 'pci_nvme_*'` for NVMe.

### 2. What Linux does

#### 2.1 IOAPIC, MADT, ISO, trigger, polarity
Sources: https://wiki.osdev.org/IOAPIC , https://wiki.osdev.org/MADT , https://github.com/torvalds/linux/blob/master/arch/x86/kernel/apic/io_apic.c , https://github.com/torvalds/linux/blob/master/arch/x86/kernel/acpi/boot.c , ACPI spec 6.x section 5.2.12.
- Parse MADT: type 1 (IOAPIC id, address, GSI base), type 2 (Interrupt Source Override: bus 0, source IRQ, GSI, flags), type 4/0x0A (NMI/LAPIC NMI), type 5 (LAPIC address override), type 9 (x2APIC).
- ISO flags: bits 0-1 polarity (00 bus default, 01 high, 11 low), bits 2-3 trigger (00 default, 01 edge, 11 level). For ISA bus default = edge, active high. For PCI default = level, active low.
- Redirection entry (64-bit, regs 0x10 + 2*pin): vector[7:0], delivery mode[10:8], dest mode[11], polarity[13] (1 = low), trigger[15] (1 = level), mask[16], dest[63:56] (physical APIC ID, or x2APIC-compatible in remap mode).
- Linux masks all entries at boot, then programs on request_irq. Level interrupts: EOI at LAPIC (EOI register 0xB0) is enough on modern IOAPICs with IOAPIC version >= 0x20 (EOI register at IOAPIC+0x40, used when LAPIC suppress-EOI-broadcast is enabled; Linux does not enable broadcast suppression without remapping). Edge: LAPIC EOI only.
- Identity: GSI = ISA IRQ unless ISO says otherwise (IRQ0 -> GSI2 on QEMU; IRQ9 -> level/high is often listed). Always mask 8259 (write 0xFF to 0x21 and 0xA1; possibly reprogram base to 0x20-0x2F if using Virtual Wire first) and set IMCR (0x22/0x23) when firmware says PIC mode (APIC mode is entered by the IOAPIC route; IMCR exists only on real MP hardware, not on QEMU).
- Spurious vector: SVR bit 8 enable + spurious vector 0xFF; do not EOI on spurious.

#### 2.2 PCI INTx routing, _PRT
Sources: https://wiki.osdev.org/PCI#Interrupt_Handling , https://wiki.osdev.org/ACPI , https://docs.kernel.org/PCI/pci.html , drivers/acpi/pci_irq.c.
- Linux evaluates \_SB.PCI0._PRT (package of [address 0xSSSSFFFF, pin 0-3, source, source index/GSI]) per root bridge. Entries with source = 0 give a fixed GSI; otherwise a link device (LNKA..) with _CRS/_PRS/_SRS to set the PIRQ line. Swizzle across PCI-PCI bridges: pin' = (pin + slot) % 4 up to the root.
- Without an AML interpreter (DerpOS): on QEMU use heuristics. q35 default static _PRT (verify in hw/i386/acpi-build.c): slot s, pin p (0=INTA) -> GSI 16 + ((s + p) % 4) for slots 0..31 in a pattern where `gsi = 16 + (slot*? ...)`. The reliable alternative: prefer MSI/MSI-X on every device (QEMU supports on NVMe, virtio, xHCI, HDA, AHCI, e1000e). MSI avoids _PRT entirely. For INTx-only devices (e1000, rtl8139, EHCI, UHCI) on i440fx, read the PIIX3 PIRQ routing regs (0x60..0x63 at 00:01.0) and swizzle: PIRQ = (slot + pin) & 3, GSI = routed value (IRQ number, which = IOAPIC pin). On q35 ICH9 LPC (00:1f.0) PIRQA-D at 0x60..0x63, E-H at 0x68..0x6B; slot->PIRQ mapping in QEMU's q35 is `((slot + pin) % 4)` for slots 0..24ish and ICH9 internal devices use fixed PIRQ per device (e.g. AHCI uses PIRQ? and the "Interrupt Pin" register). Cheapest robust approach: use the Interrupt Line the firmware wrote (OVMF writes the GSI of the _PRT-resolved link on UEFI; verify empirically in QEMU with `info pci`, which prints "IRQ n, pin A").
- Always dumping `info pci` in the QEMU monitor shows the routed IRQ, use to validate heuristic.
- Fallback to polling in the timer tick (current DerpOS) is acceptable for IRQ-less devices.

#### 2.3 MSI and MSI-X
Sources: https://wiki.osdev.org/PCI#Message_Signaled_Interrupts , https://docs.kernel.org/PCI/msi-howto.html , https://github.com/torvalds/linux/blob/master/drivers/pci/msi/msi.c , PCI Local Bus Spec 3.0 section 6.8; Intel SDM vol 3 section 10.11.
- Find capabilities: status register bit 4 -> cap pointer at 0x34; chain of (id, next). MSI = 0x05, MSI-X = 0x11, PCIe = 0x10.
- Message address: 0xFEE00000 | (dest APIC ID << 12) | RH/DM bits (0 for physical, fixed). Data: vector | (delivery mode fixed 0 << 8) | (trigger edge 0). MSI is always edge, no EOI to IOAPIC, only LAPIC EOI.
- MSI order (Linux): disable INTx via Command bit 10 (Interrupt Disable) -> program address(low/high) and data -> set multiple-message-enable (0 = 1 vector; QEMU devices mostly 1) -> set MSI Enable. 64-bit capable if control bit 7; data register at +0x0C (64-bit) or +0x08 (32-bit). Per-vector masking only if control bit 8.
- MSI-X: control word at cap+2: bit 15 enable, bit 14 function mask, table size = bits[10:0] + 1. Table BIR/offset at cap+4, PBA at cap+8 (low 3 bits BIR). Each table entry 16 bytes: addr lo, addr hi, data, vector control (bit0 mask). Order (Linux): set Function Mask (bit 14) + Enable (bit 15) -> write all entries with masked vectors -> unmask individual entries -> clear Function Mask. Map BAR region uncached (UC, via PAT/PCD+PWT) as an MMIO mapping. Entries must be written with 32-bit accesses. Never write entry address/data while the vector is unmasked.
- Also set Command bit 10 (INTx disable) when MSI-X on. Bus master (bit 2) must be set for the device to send MSIs (MSIs are DMA writes). Forgetting bus-master is a classic cause for no interrupts.
- Allocate unique vectors per core (0x20..0xEF), avoid 0x80 if using it for int 0x80 syscall; vectors 0xF0-0xFF for IPIs/spurious.
- Affinity: dest APIC ID written into message address, rewrite while masked.

#### 2.4 Per-device programming

xHCI (https://www.intel.com/content/dam/www/public/us/en/documents/technical-specifications/extensible-host-controler-interface-usb-xhci.pdf; drivers/usb/host/xhci.c, xhci-ring.c, xhci-pci.c; https://wiki.osdev.org/XHCI)
- After reset (USBCMD.HCRST, wait USBSTS.CNR=0), program DCBAAP, CRCR, Config (MaxSlotsEn), ERST for interrupter 0: ERSTSZ, ERDP, ERSTBA (in this order, ERSTBA last).
- Interrupter 0 runtime regs at RTSoff + 0x20: IMAN (bit 0 IP, write 1 to clear; bit 1 IE), IMOD (interval in 250 ns units, default 4000 = 1 ms; Linux uses 40 -> 160 µs), ERSTSZ, ERSTBA, ERDP (bit 3 EHB, write 1 to clear Event Handler Busy; always write ERDP with the new dequeue ptr after processing events).
- Enable: USBCMD.INTE (bit 2), IMAN.IE. ISR: read USBSTS, write 1 to clear EINT (bit 3); clear IMAN.IP (write 1); process event ring; write ERDP | EHB.
- With MSI-X on QEMU, device may report multiple interrupters; use 1 (interrupter 0) with vector 0 initially. QEMU `msix=on` default; `qemu-xhci,intrs=N`.
- Handle Port Status Change Events (type 34) for hotplug, enable slot / address device commands via command ring with doorbell 0.

AHCI (https://www.intel.com/content/www/us/en/io/serial-ata/serial-ata-ahci-spec-rev1-3-1.html; drivers/ata/ahci.c, libahci.c; https://wiki.osdev.org/AHCI)
- GHC.AE (bit 31) must be set first. GHC.IE (bit 1) = global interrupt enable. Per-port PxIE enables (typical Linux mask: DHRS, PSS, DSS, SDBS, UFS, TFES, HBFS, HBDS, IFS, OFS, PRCS, PCS, CPDS, DPS). PxIS: write 1 to clear; IS (HBA-level, 0x08) bit n: write 1 to clear after clearing PxIS.
- ISR order: read HBA IS, for each set bit read PxIS, write PxIS (ack), then write HBA IS, handle completions via PxCI/PxSACT diffs (compare slot bitmap).
- If MSI on: single vector (QEMU AHCI only supports 1); use `pci_enable_msi`. Spec says MSI is "single message" mode with multiple-message-capable up to 16.
- Level INTx: clear the status in the device before EOI or the line stays asserted (storm).

NVMe (https://nvmexpress.org/specifications/ NVMe base spec 2.0; drivers/nvme/host/pci.c; https://wiki.osdev.org/NVMe)
- Controller: set CC.EN=0, wait CSTS.RDY=0; program AQA, ASQ, ACQ; CC (IOSQES=6, IOCQES=4, MPS, CSS, EN=1); wait RDY.
- Create IO CQ via admin opcode 0x05 with CDW11: PC (bit0 physically contiguous), IEN (bit 1 interrupts enabled), IV (bits 31:16 interrupt vector = MSI-X table index). Create IO SQ (0x01) after, referencing CQID.
- Admin CQ always uses vector 0. Set Features (0x09) FID 0x07 requests number of queues.
- MSI-X: one vector per IO queue ideally; Linux uses per-CPU queue pairs. For polling, set CQ IEN=0.
- Pin-based/MSI (non-MSI-X): use INTMS (0x0C, write 1 bits to mask) / INTMC (0x10, write 1 to unmask). Linux's NVMe masks via INTMS in ISR with pin/MSI only, not with MSI-X.
- ISR: walk CQ while phase tag matches; write CQ head doorbell (0x1000 + (2*qid+1) * (4 << CAP.DSTRD)). Phase bit flips on wrap.
- Check CAP.TO, CAP.MQES, CAP.DSTRD, CAP.CSS; on QEMU `msix_qsize` bounds the vectors (default 65), so IV < msix_qsize.

virtio (https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html section 4.1; drivers/virtio/virtio_pci_modern.c, virtio_pci_common.c; https://wiki.osdev.org/Virtio)
- Modern PCI device IDs 0x1041 + (device type) (net 0x1041, blk 0x1042, gpu 0x1050, input 0x1052); transitional legacy 0x1000-0x103F rev 0 (legacy BAR0 I/O). QEMU default is transitional (legacy+modern) unless `disable-legacy=on`.
- Vendor capability (id 0x09) structs with cfg_type: 1 common cfg, 2 notify cfg (with notify_off_multiplier), 3 ISR cfg, 4 device cfg, 5 PCI cfg access. Each says BAR, offset, length.
- Common cfg: device_feature_select/device_feature, driver_feature_select/driver_feature, `msix_config` (u16, config change vector, 0xFFFF = none), num_queues, device_status, config_generation, queue_select, queue_size, `queue_msix_vector` (u16), queue_enable, queue_notify_off, queue_desc/avail/used (u64).
- Init (spec 3.1): reset (status 0) -> ACKNOWLEDGE -> DRIVER -> read features, accept VIRTIO_F_VERSION_1 (bit 32) -> write FEATURES_OK, re-read to verify -> set up queues (select, size, addrs, `queue_msix_vector`=n, read back; value 0xFFFF on read-back = failure -> fall back), queue_enable=1 -> DRIVER_OK.
- With MSI-X: write `msix_config`, per-queue `queue_msix_vector`; read back each (device may refuse). MSI-X vectors can be shared (one vector for all queues). Without MSI-X: INTx level; read the ISR cfg byte (read clears): bit 0 queue interrupt, bit 1 config change.
- Notify: write queue index (u16) to notify_base + queue_notify_off * notify_off_multiplier.
- Used ring processing: compare used->idx to last_seen; with event idx (VIRTIO_F_EVENT_IDX) optional. For polled operation set VRING_AVAIL_F_NO_INTERRUPT flag in avail ring to suppress interrupts; to enable clear it.

e1000 (Intel 8254x SDM, https://www.intel.com/content/www/us/en/content-details/317453/pci-pci-x-family-of-gigabit-ethernet-controllers-software-developer-s-manual.html ; drivers/net/ethernet/intel/e1000/e1000_main.c)
- ICR (0xC0) read-clears causes; IMS (0xD0) set mask; IMC (0xD8) clear mask; ICS (0xC8) software trigger; ITR (0xC4) moderation. Typical IMS: RXT0 (bit 7), RXDMT0 (4), RXSEQ(3), LSC (2), TXDW (0), RXO (6). ISR: read ICR (ack), handle link change, RX ring head vs tail, TX reclaim by DD bit. Set RDTR/RADV delays; RDT = last valid descriptor index.
- e1000e (82574): MSI-X causes, auto-mask, `IVAR` mapping, EIAC/EIAM; with MSI use IMS same as e1000 but must read ICR.

Intel HDA (https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf ; sound/pci/hda/hda_intel.c; https://wiki.osdev.org/Intel_High_Definition_Audio)
- INTCTL (0x20): bit 31 GIE, bit 30 CIE (controller interrupts: CORB mem err, RIRB, wake), bits 0..29 per-stream SIE. INTSTS (0x24): bit 31 GIS, bit 30 CIS, bits [29:0] stream status. Stream descriptor SD_STS at +0x03: BCIS (bit 2 buffer completion; requires IOCE in SD_CTL bit 2), FIFOE, DESE. Clear by writing 1.
- RIRB: RIRBCTL bit 0 RINTCTL (response interrupt), RIRBSTS bit 0 RINTFL (write 1 to clear); RIRBWP then read entries. Response count interrupt via RINTCNT (0x5A).
- Linux uses MSI when available (`snd_hda_intel` `enable_msi`), QEMU hda supports it. Uses position buffer (DPLBASE/DPUBASE with enable bit) or LPIB reading.

i8042, 16550 (https://wiki.osdev.org/%228042%22_PS/2_Controller , https://wiki.osdev.org/Serial_Ports; drivers/input/serio/i8042.c, drivers/tty/serial/8250/)
- i8042: data 0x60, status/command 0x64. Command 0x20/0x60 read/write config byte: bit 0 kbd IRQ1 enable, bit 1 mouse IRQ12 enable, bit 6 translation. Keyboard IRQ1 (GSI1, edge, active high on ISA), mouse IRQ12. Reading 0x60 clears the interrupt; must read in ISR even if ignoring (drain while status bit 0 set; bit 5 tells mouse byte). Enable mouse with 0xA8 then 0xD4 0xF4.
- 16550 COM1 IRQ4 (COM2 IRQ3): IER (base+1) bit 0 RX avail, bit 1 THRE, bit 2 line status, bit 3 modem; MCR bit 3 (OUT2) must be set to gate the IRQ line; IIR (base+2) tells cause (read for THRE clears). FIFO enable via FCR 0xC7. Edge, high.
- QEMU `-serial stdio` / `-serial file:..` / `-chardev` backends; OVMF serial output uses same port.

#### 2.5 EOI handling
Sources: Intel SDM vol 3 ch. 10; https://wiki.osdev.org/APIC.
- xAPIC: write 0 to LAPIC+0xB0 at end of each ISR (or early for edge; Linux acks at the start for edge, end for level to prevent re-entry). x2APIC: wrmsr 0x80B = 0. Required for all APIC-delivered interrupts including MSI and LAPIC timer, NOT for spurious (0xFF) and NMI. If using PIC (legacy mode), EOI 0x20 (and 0xA0 for slaves).
- TPR/ISR priority: vector>>4 is priority class; keep handlers' vector classes sensible.
- Unmask in IOAPIC only after the handler is installed; level-triggered line stuck high = interrupt storm (symptom: system freezes). Detect and mask the offending IOAPIC pin (Linux "nobody cared" logic, `irqpoll`).

#### 2.6 Timers: LAPIC, HPET, PIT, TSC
Sources: https://wiki.osdev.org/APIC_timer , https://wiki.osdev.org/HPET , https://docs.kernel.org/timers/ , arch/x86/kernel/apic/apic.c, arch/x86/kernel/hpet.c, tsc.c.
- LAPIC timer: calibrate against PIT/HPET/ACPI PM timer (or CPUID 0x15/0x16 and TSC). Prefer TSC-deadline mode (CPUID 1.ECX[24], MSR 0x6E0 IA32_TSC_DEADLINE, LVT timer mode 10b) for one-shot tickless; ARAT (CPUID 6.EAX[2]) says timer does not stop in deep C-states.
- HPET: table from ACPI "HPET"; MMIO base; GCAP/ID (0x00; counter period fs in upper 32 bits), GEN_CONF (0x10: bit 0 ENABLE, bit 1 LEG_RT), main counter 0xF0, timer N cfg 0x100+0x20*N (bit 2 INT_ENB, bit 1 level trigger, route field bits 13:9 to IOAPIC). 64-bit reads on 32-bit access only OK for 64-bit mode.
- PIT (0x40-0x43, 1.193182 MHz) for early calibration only. ACPI PM timer (24/32-bit at PM_TMR_BLK, 3.579545 MHz) is a stable reference without HPET.
- Invariant TSC: CPUID 0x80000007.EDX[8]; used as clocksource; sync across CPUs with MSR 0x10 writes in AP bring-up.

#### 2.7 ACPI power management and reboot
Sources: https://wiki.osdev.org/ACPI#Shutdown , https://wiki.osdev.org/Reboot , ACPI spec chapter 4 and 7, https://github.com/torvalds/linux/blob/master/drivers/acpi/sleep.c , arch/x86/kernel/reboot.c.
- Needs FADT: PM1a_CNT_BLK, PM1b_CNT_BLK, SLP_TYP from DSDT \_S5 object (AML package; without interpreter, scan DSDT bytes for "_S5_" followed by 0x12 PkgOp and parse the first two byte-constants), SMI_CMD/ACPI_ENABLE (write ACPI_ENABLE to SMI_CMD if PM1a_CNT.SCI_EN (bit 0) is 0 and wait). Then outw(PM1a_CNT, (SLP_TYPa << 10) | (1 << 13)), also PM1b.
- Reset: FADT RESET_REG (GAS) + RESET_VALUE (flag bit 10 RESET_REG_SUP) -> commonly I/O 0xCF9 value 0x06 (then 0x0E); alternates: pulse 0xFE to i8042 command port 0x64, triple fault, UEFI `ResetSystem` runtime service (Linux prefers `reboot=efi` on UEFI machines, then ACPI, then kbd). On QEMU UEFI, `ResetSystem(EfiResetShutdown)` is also reliable if runtime services are preserved.
- UEFI runtime services `ResetSystem` is the lowest-effort portable path for DerpOS since it boots via UEFI; keep the runtime services pointer and virtual address map handling.
- SCI (GSI9), ACPI events: power button via PM1_STS bit 8 (PWRBTN_STS), enable in PM1_EN. Handling requires clearing STS bits by writing 1.
- Sleep S3/S4: out of scope, needs AML + device quiescence.

#### 2.8 CPU features
Sources: https://wiki.osdev.org/CPUID , https://wiki.osdev.org/SSE , https://wiki.osdev.org/MTRR , https://wiki.osdev.org/PAT , https://wiki.osdev.org/X2APIC , Intel SDM vol 1 ch 13, vol 3 ch 11, 10.12; arch/x86/kernel/fpu/xstate.c, cpu/mtrr/, mm/pat/memtype.c.
- XSAVE: CPUID 1.ECX[26]; set CR4.OSXSAVE (bit 18); XCR0 via `xsetbv` (x87 bit0, SSE bit1, AVX bit2; AVX-512 bits 5-7); size per CPUID 0xD ECX=0 (EBX = current enabled size). Use `xsaveopt/xsavec` in context switch, 64-byte aligned area. Needed before using AVX; verify OS-enabled via XGETBV.
- PAT (MSR 0x277): default is WB, WT, UC-, UC, WB, WT, UC-, UC. Linux reprograms entry 1 to WC and 4..7 as needed ([WB, WC, UC-, UC, WB, WC, UC-, UC] on modern kernels). Page bits PAT/PCD/PWT select entry. Use UC for MMIO, WC for framebuffer (large speedup for GUI blits), WB for RAM.
- MTRR: on UEFI hardware firmware sets MTRRs (variable ranges cover framebuffer maybe WC), the effective type = combine(MTRR, PAT) by the SDM table (PAT can override UC->WC only if MTRR is WC/UC-...). To be safe set PAT entries explicitly and map MMIO with UC; do NOT rewrite MTRRs. Compare MTRR across APs.
- x2APIC: CPUID 1.ECX[21]; enable via IA32_APIC_BASE (MSR 0x1B) bits 10 (EXTD) and 11 (EN); MSRs 0x800+(offset>>4); ICR is single 64-bit wrmsr 0x830 with dest in [63:32]; needed for APIC ID > 255, then MADT type 9 entries. Firmware may have already enabled x2APIC (check MSR 0x1B). IPIs need no busy-wait on delivery status bit. QEMU: needs `-cpu max` or `-cpu host` with KVM; with TCG `-cpu qemu64` lacks x2APIC? (verify).
- Others: SMEP/SMAP (CR4 bits 20/21), NX (EFER.NXE), PCID/INVPCID, FSGSBASE (CR4.FSGSBASE bit 16), `rdtscp` for CPU ID, `syscall/sysret` MSRs STAR/LSTAR/SFMASK, Spectre mitigations (IBRS/STIBP) - optional.
- TLB shootdown IPIs on SMP; per-CPU GS base for per-CPU data.

### 3. DerpOS gap checklist (prioritized)

DerpOS has: UEFI boot, page tables, LAPIC timer, SMP, drivers (AHCI, NVMe, xHCI, virtio-net, HDA) all polled, many filesystems, GUI, Linux/Windows layers. Missing vs mature Linux:

Priority 1 (interrupt foundation, QEMU and real HW)
1. ACPI table parsing: MADT (LAPIC/IOAPIC/ISO/NMI/x2APIC), FADT, MCFG (ECAM PCIe config), HPET, DMAR. Probably partially done for SMP; extend to IOAPIC + ISO.
2. IDT with proper vector allocator, spurious/error vectors, per-CPU IPI vectors; LAPIC EOI everywhere; mask the 8259 PIC.
3. IOAPIC driver: read pins, program RTEs with correct polarity/trigger; GSI mapping with ISO. Enables keyboard IRQ1, mouse IRQ12, COM1 IRQ4.
4. MSI/MSI-X support in PCI layer: cap parsing, vector allocation, mask/unmask, per-CPU target; set bus master and disable INTx. Start with NVMe (per-queue vector), virtio-net, xHCI, HDA, AHCI (MSI).
5. Convert polled drivers to interrupt completion with a polled fallback (timeout + poll) to remain robust on odd hardware: wait-queue / completion primitive in task.rs.
6. Reboot/poweroff: FADT parse, \_S5 byte scan, PM1a_CNT write, RESET_REG, UEFI ResetSystem fallback.

Priority 2 (hardware robustness)
7. PCI INTx fallback routing (PIIX3/ICH9 PIRQ regs, interrupt line); the real fix is an AML interpreter (Linux uses ACPICA). Consider embedding a small AML parser (e.g. Rust `acpi` / `aml` crates from rust-osdev) to evaluate _PRT, _CRS, _S5, _STA, _OSC. Needed on real PCs for GPIO/I2C touchpads, embedded controller (battery, lid), thermal.
8. PCIe: ECAM config access (MCFG), extended capabilities (AER, ARI, SR-IOV), bridge enumeration with proper bus number assignment, BAR sizing/assignment when firmware did not assign, hot-plug (low).
9. PAT/WC for framebuffer and virtio-gpu; make sure MMIO is UC and DMA buffers WB (coherent on x86).
10. xsave/xrstor context switching, with AVX state; FPU lazy/eager policy; verify per-AP CR4/XCR0 setup.
11. TSC-deadline timer, ARAT check, tickless idle with `hlt`/`mwait`; calibrate with HPET/PM timer on real hardware (PIT may be absent on newer chipsets).
12. IOMMU awareness: at least do not break when DMAR present; use bounce buffers/identity map; Intel VT-d / AMD-Vi driver is large (low priority, needed for safe USB/Thunderbolt DMA).

Priority 3 (device coverage for real hardware)
13. NVMe: real drives require multiple queues, proper `CC.MPS`, shutdown notification (CC.SHN) before power-off, Flush on sync, APST disabled/quirks, `Identify` namespace list, 4K LBA.
14. AHCI: port multiplier skip, COMRESET/staggered spin-up, hotplug via PCS/PRCS, NCQ (`PxSACT`) with FIS-based switching, 64-bit addressing check (CAP.S64A), controllers in IDE/RAID mode on some laptops (Intel RST/VMD remapped NVMe: needs VMD or switching BIOS option).
15. xHCI: handoff from BIOS (USB Legacy Support extended cap, USBLEGSUP BIOS owned -> OS owned), hubs and TT, isochronous (audio/video), USB HID boot protocol + report descriptors, mass storage UAS, hotplug events through interrupts, suspend (low).
16. Networking: e1000e/igb/igc, r8169 (Realtek, very common on desktops), Wi-Fi (huge: firmware blobs, rarely feasible), MSI-X per-queue, checksum offload, interrupt moderation.
17. Audio: HDA codec widget graph parsing (pin default config, jack detection), multiple codecs; USB audio class.
18. GPU: UEFI GOP framebuffer only. Native drivers (i915, amdgpu, nouveau) not realistic; virtio-gpu 2D and bochs/QXL for VMs; keep GOP with WC mapping and fast blits (AVX/ERMS `rep movsb`).
19. Input: i8042 interrupt-driven path, USB HID, I2C-HID touchpads (needs ACPI + GPIO), PS/2 on laptops via ACPI-reported legacy; ACPI EC for battery/lid.
20. Power: ACPI SCI handling, power button event, CPU idle (C-states via `mwait`), P-states / HWP (MSR 0x774, 0x770), thermal throttling safety, S3 suspend (low), battery status via EC/_BST.
21. SMBIOS parse (identify machine for quirks), UEFI memory map reclaim after ExitBootServices, UEFI runtime variables (boot entries), RTC read via CMOS or EFI GetTime with century handling.
22. Secure Boot: signed shim path (user's PC has Secure Boot on): boot via shim + MOK enrolled key, or sign with own key. Also `memory attributes table` / NX requirements of newer firmware (W^X for runtime services regions; EFI_MEMORY_ATTRIBUTES_TABLE).
23. Kernel robustness: NMI handler, machine check (MCE) logging, panic output to serial + framebuffer, watchdog, per-CPU stacks with IST for double-fault/NMI/MCE.

Suggested order of work: (1)->(2)->(3) with IRQ1/12/4 and a test via QEMU `-M q35` and `-M pc`; then (4)+(5) for NVMe first (largest QEMU/real-HW win, per-queue MSI-X), then xHCI and virtio-net; (6) and (9)-(11) are cheap wins; (7) when real hardware testing starts.

### 4. QEMU validation recipes
- `-M q35 -cpu max -smp 4 -device nvme,drive=d0,serial=1,msix_qsize=16 -device qemu-xhci -device virtio-net-pci,netdev=n0,vectors=4 -device ich9-intel-hda -device hda-duplex`
- Force fallback paths: `-device virtio-net-pci,vectors=0` (INTx), `-device qemu-xhci,msix=off,msi=off`, `-device nvme,msix_qsize=1` (shared vector).
- Compare `-M pc` for PIRQ routing (GSI 10/11) versus `-M q35` (GSI 16-23).
- Monitor commands: `info pci`, `info qtree`, `info irq`, `info lapic`, `info mtree`; `-d int` logs delivered vectors; `-trace 'virtio_*'`.
- Real-hardware advice: log ACPI MADT/FADT/MCFG dumps to serial first, compare with `acpidump` (Linux) or Windows `RWEverything`; test with Linux `lspci -vv` for each device's MSI capabilities to confirm what hardware offers.

### Source index
- QEMU docs: https://www.qemu.org/docs/master/system/i386/pc.html ; device docs https://www.qemu.org/docs/master/system/devices/
- QEMU source: https://gitlab.com/qemu-project/qemu (hw/nvme/ctrl.c, hw/usb/hcd-xhci.c, hw/ide/ich.c, hw/virtio/virtio-pci.c, hw/audio/intel-hda.c, hw/net/e1000.c, hw/i386/acpi-build.c)
- Linux docs/source: https://docs.kernel.org/PCI/msi-howto.html , https://github.com/torvalds/linux
- OSDev: APIC, IOAPIC, PCI, ACPI, AHCI, NVMe, XHCI, Virtio, HPET, Serial_Ports, 8042 pages under https://wiki.osdev.org/
- Specs: virtio 1.2 (OASIS), NVMe base spec, xHCI 1.2, AHCI 1.3.1, Intel HDA 1.0a, ACPI 6.x, Intel SDM.

## Performance research: fastest known implementations

Written 2026-12-07 from a literature search (papers, library design docs, public benchmark projects). It is a reading list
and a ranking, not a verified benchmark: **[V]** = seen in a search result or page, **[A]** = the authors' or project's own
measurement, **[U]** = unverified (background knowledge, check before deciding). We do not copy code: techniques are studied
and written again, and the license of every source is noted where known (licenses marked [U] must be looked up first).

Baseline of the kernel today (`bench algos`, AMD EPYC 9V74 / Zen 4 under KVM on a GitHub runner, 2026-12-07): CRC32C
2.0 GB/s, SHA-256 245 MB/s, SHA-512 386 MB/s, ChaCha20-Poly1305 210 MB/s, X25519 10.9k ops/s, LZ4 decompress 228 MB/s,
LZ4 compress 379 MB/s. All portable Rust, no SIMD, no hardware instructions.

### Common constraint: SIMD in the kernel

Interrupt handlers do not save XMM/YMM/ZMM. SIMD code needs a guard `with_simd(|| ...)` (interrupts off, or one XSAVE/XRSTOR
per call) and runtime CPUID dispatch; hardware paths need `unsafe`/`core::arch` in a small separate module outside `crypto/`
(which is `forbid(unsafe_code)`). Linux numbers (Sapphire Rapids, [LKML](https://lkml.iu.edu/hypermail/linux/kernel/2404.0/07095.html)) [V]:
syscall 70 ns without FPU, 160 ns with xmm, 340 ns with ymm, 360 ns with zmm. So SIMD pays off from a few hundred bytes on;
below that the code stays scalar (also for small file system blocks). Several primitives in one call share one guard.
Instructions that use only general registers (`crc32`, `mulx`, `adx`, `bmi2`) need no guard.

**Done: the guard** (`hw/simd.rs`: `with_simd`, `available()`). The kernel target is `-mmx,-sse,+soft-float`: compiled kernel code never uses
XMM/YMM, `task::switch` saves vector state only for user threads, interrupt stubs save none. So the registers hold the state of the
user thread on that CPU; a region must not be preempted and must give the state back. `with_simd` runs with interrupts off, saves the
full XSAVE area (FXSAVE without XSAVE) in a buffer on the caller's stack (per call: SMP safe, nothing shared) and restores it; callers
process at most 4 KiB per region. Rust rejects `#[target_feature(enable = "sse...")]` on this target (lint `x86_softfloat_sse`; with the
lint allowed LLVM fails to legalize vectors), so the vector code is assembly text in `#[unsafe(naked)]` functions. Cost: `bench algos
simd` (QEMU TCG about 320 ns per guard; on real CPUs expect roughly 100-200 cycles for xsave plus xrstor).

### (a) Inflate

- **libdeflate** (E. Biggers, MIT [U]): bigger bit buffer refilled less often, fewer branches, multi-level direct decode tables
  (literal/length about 11 bits, offset about 8, precode about 7), runtime BMI2 variant [V]
  ([source](https://sources.debian.org/src/libdeflate/1.23-2/lib/decompress_template.h)). Whole-buffer decoding is easy to bounds-check and small tables keep the
  per-block setup cheap (matters for 4-128 KiB blocks). Work: medium, stays in safe Rust.
- **zlib-rs** (Trifecta Tech, 2025, zlib license [U]): Rust inflate with encapsulated unsafe chunk copies and CPUID-selected SIMD;
  [A] over 10 % faster than zlib-ng at 1 KB chunks, over 6 % at 65 KB ([blog](https://trifectatech.org/blog/zlib-rs-is-faster-than-c/)) [V]. Work: medium.
- **Intel ISA-L igzip** (BSD-3 [U]): multi-bit Huffman, assembler, AVX-512; no solid single-core number found. A yardstick only.
- **F. Giesen, "Reading bits in far too many ways"** (2018) [V]: bit-reader refill strategies, the base of every fast
  inflate/Huffman/FSE decoder. Work: small.

A 64-bit bit buffer, branch-free refill and small tables should give about 2-3x over a scalar baseline [U].

### (b) zstd, FSE/Huffman, LZ4, LZO

- **zstd** (Meta, BSD-3/GPL-2.0 [U]): v1.5.1 rewrote the x86-64 Huffman decoder in assembler (BMI2, 4 streams interleaved,
  5 symbols per stream and iteration); about 40 % faster Huffman, 5-15 % overall [A] ([release](https://github.com/facebook/zstd/releases/tag/v1.5.1)); Phoronix measured 23-49 % [V];
  v1.5.4 added another 20 % without assembler [A]. The technique (4 independent streams, `bzhi`/`shrx`) works portably. Work: medium.
- **lz4_flex** (Rust, MIT [U]): README [A]: safe build 4540 MiB/s, unsafe 5973 MiB/s, C LZ4 1.9.3 5313 MiB/s (66 KB JSON, Ryzen 7 5900HX) [V].
  Our decoder runs at 228 MB/s: **probably the biggest single lever (factor 5-20)**. Method: copies in 8/16-byte chunks, overlapping
  match copy as a special case (offset >= 8 copies words), a safe tail when fewer than 16-32 bytes of room are left. Work: small.
- FSE interleaving of two states and LZO: no source read [U]; LZO takes the same word-copy technique as LZ4.

### (c) SHA-256 / SHA-512

- **Intel SHA extensions** ([white paper](https://www.intel.com/content/dam/develop/external/us/en/documents/intel-sha-extensions-white-paper-402097.pdf)) [V]:
  `sha256rnds2` etc.; AMD since Zen 1 [U]. Linux test log: about 1 cycle/byte (SHA-NI) vs about 4 (AVX2) at 8 KiB [V, rounded]. Ours is about 12
  cycles/byte, so a factor 6-12 is plausible. Constant time, needs the SIMD guard. Work: small to medium.
- **Multi-buffer AVX2/AVX-512** (Intel multi-buffer crypto; MinIO sha256-simd [A]: about 3498 MB/s per core with AVX-512 on a Xeon 8124M, about
  7.8x over AVX2 [V]); Linux 2025 patch: 8-way AVX2 multi-buffer on par with SHA-NI [V]. Only for many independent blocks. Work: large, later.
- **SHA-512**: SHA-NI does not cover it; Intel's new SHA-512 instructions exist on newer cores only [V]; for Zen 4 scalar with better
  scheduling or AVX2 (Cryptogams style). No numbers found [U].
- Scalar tricks (unrolled rounds, `rorx` from BMI2, schedule unrolling) [U] 20-40 %. Work: small.

### (d) CRC32 / CRC32C

- **Gopal et al., Intel 2009, PCLMULQDQ folding** ([paper](https://kib.kiev.ua/x86docs/Intel/WhitePapers/323102-XXX.pdf)) [V]: 128/512-bit folds plus Barrett reduction, the base of nearly all fast CRCs.
- **Linux (E. Biggers, 2024/25, GPL-2.0)** ([patch](https://patchew.org/linux/20250719224938.126512-3-ebiggers@kernel.org/mbox)) [V]: CRC32C uses VPCLMULQDQ from 512 bytes on (Zen 4+, Sapphire
  Rapids+) instead of the 3-way `crc32` path; `crc32_le` 21 -> 83 GB/s at 16 KiB [V, author, other hardware]; interleaving `crc32q` with VPCLMULQDQ would be optimal on Zen 3-5 [V].
- **3-way `crc32` instruction (SSE4.2)**: three independent streams hide the 3-cycle latency, recombined by constant multiplication;
  Zen 4: 8 bytes per cycle [U], so roughly 15-25 GB/s vs our 2 GB/s. No vector register, **no guard**. Best gain per effort for CRC32C. Work: small.
- **Chorba** (S. Russell, [arXiv 2412.16398](https://arxiv.org/abs/2412.16398), 2024): table-free CRC32 without carry-less multiplication, claims up to +100 % over the state of the art [A, not peer
  reviewed]; hardware paths still win by 5-20 % in some cases. Good portable fallback. Work: medium.
- CRC32 (gzip/zstd) has no instruction: needs PCLMULQDQ (the `crc-fast` crate follows the Intel paper [V]). Work: medium, with guard.

### (e) ChaCha20 / Poly1305 / AES-GCM

- **Goll & Gueron, "Vectorization of ChaCha Stream Cipher"** ([ePrint 2013/759](https://eprint.iacr.org/2013/759)) [V]: AVX2 1.43 cycles/byte on Haswell at 4 KB [A]: 8 blocks in parallel,
  row rotation with `vpshufb`. Ours (ChaCha+Poly) is about 14 cycles/byte [U]. Constant time (ARX). Needs the guard. Work: medium.
- **Linux 7.5 ChaCha AVX-512** ([Phoronix](https://phoronix.com/news/ChaCha-AVX-512-Linux-7.5)): "up to 99 % on Zen 5" [V, author, not Zen 4]; the Rust `chacha20` crate has an `avx512` backend [V].
- **Poly1305**: Cryptogams-based x86-64 code in Linux, AVX-512 path disabled on Skylake because of clock throttling [V]; Botan's AVX-512 IFMA version with 8 blocks per
  iteration, BSD-2 [V]; IFMA is not on Zen 4 [U]. Portable way: scalar with 64-bit limbs and `mulx` (about 1.5-2x [U]). Work: small to medium.
- **AES-GCM**: Drucker/Gueron/Krasnov, "Making AES great again" ([ePrint 2018/392](https://eprint.iacr.org/2018/392)) [V]: 0.64 cycles/byte with VAES/VPCLMULQDQ [A]; Linux AES-GCM with VAES+AVX512 (Biggers 2024, GPL-2.0) [V];
  technique: AES-NI/VAES for CTR plus GHASH with aggregated reduction. Constant time with AES-NI/PCLMUL; **never offer a table-based AES without the hardware** (not constant time).
  Needed if a server insists on `TLS_AES_128_GCM_SHA256`. Work: medium to large.

### (f) X25519 / Ed25519 / P-256 / P-384 / RSA

- **Oliveira et al., "How to (Pre-)Compute a Ladder"** ([ePrint 2017/264](https://eprint.iacr.org/2017/264)) [V]: about 1.20x (Haswell), 1.25x (Skylake) [A]; library `rfc7748_precomputed`
  with MULX/ADCX/ADOX. Only helps with the fixed base point (key generation). Work: medium.
- **Fiat Cryptography** (Erbsen et al., IEEE S&P 2019, [paper](https://www.wireguard.com/papers/erbsen-philipoom-gross-sloan-chlipala-fiat-2019.pdf)) [V]: generated, proven field code (used in BoringSSL for P-256); the BoringSSL numbers before/after are
  practically equal (9040 vs 9175 ops/s) [V]: gain is correctness, not speed. A reference for our 5x51 structure. Work: small.
- **s2n-bignum** (AWS, Apache-2.0/ISC/MIT-0 [U], [GitHub](https://github.com/jargh/s2n-bignum)) [V]: hand-written constant-time assembler verified in HOL Light; the fast curve routines need BMI+ADX;
  AWS-LC slide [A]: Curve25519 +153 % on average on Graviton 2 [V]; Bernstein-Yang `divstep` for inversion [V]. No x86/ADX numbers found.
- **Gueron & Krasnov, "Fast prime field elliptic-curve cryptography with 256-bit primes"** ([ePrint 2013/816](https://eprint.iacr.org/2013/816)) [V]: constant-time P-256 with Montgomery-friendly prime. Work: medium.
- **Koc, Acar, Kaliski, "Analyzing and Comparing Montgomery Multiplication Algorithms"** (IEEE Micro 1996) [V]: CIOS is the most efficient. Moving our generic 32-bit-limb bignum
  (ECDSA, RSA) to 64-bit limbs with `u128` products halves the limbs and quarters the partial products: probably the biggest lever for ECDSA/RSA (factor 2-4 [U]). Work: medium, safe Rust.
- Sliding-window modexp: RSA verify with e = 65537 is dominated by the set-up (R^2, n0'), not the power [U]. NIST special reductions vs Montgomery: Montgomery-friendly primes are faster per Gueron/Krasnov [V].

### (g) memcpy / memset / memcmp and other kernel pieces

- **glibc `memmove-vec-unaligned-erms`** ([source](https://sources.debian.org/src/glibc/2.41-9/sysdeps/x86_64/multiarch/memmove-vec-unaligned-erms.S)) [V]: `rep movsb` only above a threshold (2112 bytes on FSRM Ice Lake), non-temporal stores
  from about L3/2; with few competing threads `rep movsb` is about twice as fast up to the size of L3 [V]. **`rep movsb` was slow on Zen 3** (Launchpad bug 2030515) [V]: measure on Zen 4 itself.
  Overlapping unaligned 16/32-byte loads avoid loop remainders. Work: small.
- **Substring search/memchr**: Mula, SIMD-friendly substring searching (0x80.pl, BSD-2) [V]; the C++ original reads past the end of the haystack, which `sliceslice` treats as a memory-safety issue [V]. Low priority. Work: small to medium.
- **Static B-trees / S+ trees** (S. Slotin, Algorithmica, [page](https://en.algorithmica.org/hpc/data-structures/s-tree/); [arXiv 1907.01631](https://arxiv.org/pdf/1907.01631)) [V]: up to 8x (S) / 15x (S+) faster than `lower_bound`, integer keys only [A]; fits extent tables and block indexes. Work: medium.
- Hash maps for directory caches, radix sort, page cache: no source checked (SwissTable/Robin Hood are [U]).

### Top 10 by gain per effort

1. **LZ4 decode with word/16-byte copies and a safe tail** (b): lz4_flex reaches 4.5-6 GiB/s [A] vs our 228 MB/s. Small, no SIMD, no hardware. **Done** (also LZO, same technique): `crypto/output.rs` keeps zero slack after the output so literals and matches are copied in 16/8-byte words without a room check per copy, short periods in 16-byte pieces; on the host (same code, release, overflow checks on) 2.2x for LZ4 and 3.4x for LZO, in QEMU/TCG 1.2x and 2.6x (TCG charges per instruction, so copy-bound code gains less there). The byte-wise decoders stay as `lz4::reference` and `lzo::reference`; self test and `bench algos decode` compare both.
2. **CRC32C with the 3-way `crc32` instruction** (d): small, no guard, factor 5-10 plausible [U].
3. **SHA-256 with SHA-NI** (c): about 1 cycle/byte [V]; factor 6-12. Small to medium; guard, so a minimum size. **Done**: `hw/sha256.rs`, used by `Sha256::update` from 8 blocks on (TLS, `sha256` command, hashing); `bench algos sha256`. QEMU TCG with `-cpu max` has the SHA extensions but emulates them (1.4x there; not the real factor).
4. **Bignum from 32-bit to 64-bit limbs with CIOS** (f): ECDSA and RSA together, factor 2-4 [U]. Medium, safe Rust.
5. **Inflate after the libdeflate pattern** (a): 64-bit bit buffer, two-level small tables, few branches. Medium; no hardware. **Done**: 64-bit buffer refilled by one 8-byte load, combined literal/length and distance tables (10 and 8 bits, longer codes bit by bit), two literals per refill, word copies; 2.9x on the host, 2.3x in QEMU (`bench algos decode`). The old decoder stays as `inflate::reference`; `inflate::encode` (a small deflate encoder with stored, fixed and dynamic blocks) feeds the comparison and the benchmark. Still missing from the libdeflate pattern: the second table level for long codes, BMI2 `bzhi`/`shrx` (needs the hardware path), multi-literal entries.
6. **zstd Huffman decoder with 4 interleaved streams** (b): 20-40 % [A]. Medium, portable.
7. **ChaCha20 with AVX2 (8 blocks)** (e) plus Poly1305 on 64-bit limbs. Medium, guard.
8. **CRC32 (gzip) by PCLMULQDQ folding** (d), then VPCLMULQDQ for CRC32C from 512 bytes on. Medium. **Done for CRC32 (IEEE)**: `hw/crc32.rs` (fold by 4, by 1, Barrett) from 512 bytes on, `crypto::crc32::crc32_update` dispatches (gzip, `crc32` command); TCG 1.65x on 4 KiB chunks. VPCLMULQDQ for CRC32C is still open.
9. **memcpy/memset: overlapping copies plus a `rep movsb` threshold, measured on Zen 4** (g). Small.
10. **AES-GCM with AES-NI and PCLMULQDQ** (e): TLS compatibility more than speed. Medium to large.

Noted for later: Chorba as table-free CRC fallback, multi-buffer SHA, static B-trees for extent lookups, X25519 precomputation for key generation.

### Gaps

Not found or not readable: Intel "Fast SHA-256 implementations", the Intel manual section on `rep movsb`, the CRC32C number table of the Biggers patch, concrete ADX cycle counts for s2n-bignum. Not researched:
radix sort, hash maps, page cache, Duda's ANS/FSE paper, LZO sources.

