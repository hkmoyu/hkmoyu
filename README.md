# hkmoyu

Independent security researcher and open-source contributor focused on virtualization infrastructure and Windows kernel drivers.

## Focus Areas

- **Virtualization & Hypervisors:** Linux KVM/QEMU internals, device emulation, and guest/host boundary auditing
- **Windows Kernel Drivers:** Paravirtualized drivers (`virtio-win`), PnP/power/interrupt lifecycle, memory & handle validation, WinDbg crash dump analysis
- **Defensive Security:** Source-level vulnerability research, minimal local reproduction harnesses, patch verification, and coordinated vulnerability disclosure

## Selected Upstream Contributions

- [`virtio-win/kvm-guest-drivers-windows#1674`](https://github.com/virtio-win/kvm-guest-drivers-windows/pull/1674) — *RHEL-291669: `[vioscsi]` Handle `StorStopDevice` in `VioScsiProcessPnP()`* (Merged)
- [`virtio-win/kvm-guest-drivers-windows#1673`](https://github.com/virtio-win/kvm-guest-drivers-windows/issues/1673) — *`[vioscsi]` `StorStopDevice` rejection leaving stale MSI-X `KINTERRUPT` objects: BSOD/hang root-cause & dump analysis*

## Disclosure & Testing Policy

All vulnerability research, reproduction, and patch validation work is performed exclusively on local, isolated KVM/QEMU test VMs and follows coordinated disclosure channels with upstream maintainers.
