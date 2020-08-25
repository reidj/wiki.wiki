I'm looking at purchasing a Surface Pro X. So far there appears to be limited efforts to run a aarch64 linux distribution on the bare metal, but the Microsoft support pages indicate that it should be possible to run a native aarch64 linux distro in a WSL2 hypervisor.

Current activity:
* https://github.com/linux-surface/linux-surface/wiki/Supported-Devices-and-Features#feature-matrix shows the current status of linux-surface device support.
* Initial efforts to get it working can be found at https://github.com/Sonicadvance1/linux
* However the https://github.com/Sonicadvance1/linux/tree/wip/sq1_surface_prox branch for Device Tree work shows no activity since 2019-12-23 (Verified 2020-08-25).
* As does the issues page https://github.com/Sonicadvance1/linux/issues (Verified 2020-08-25).
* However the issues page does have a useful status https://github.com/Sonicadvance1/linux/issues/27 (Verified 2020-08-25).

Microsoft technical support indicates the following:
* https://support.microsoft.com/en-au/help/4520391/surface-pro-x-features has an overview of the hardware specs
* https://support.microsoft.com/en-us/help/4023531/surface-how-to-use-surface-uefi documents Pro X UEFI support

WSL 2 is available for Windows 10 Home version 2004. See:
* https://docs.microsoft.com/en-us/windows/wsl/
* https://docs.microsoft.com/en-gb/windows/wsl/wsl2-kernel has instructions on updating the WSL 2 kernel including a link to the ARM64 kernel
* [GOTCHA] "PEP can only see the load outside the VM so the CPUs never clock up" leading to poor performance. See https://github.com/microsoft/WSL/issues/4696