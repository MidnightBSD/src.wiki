# Intel Graphics

Intel integrated graphics use the "i915kms" kernel module from the drm kmod port for your OS release, the matching firmware from graphics/gpu-firmware-kmod, and the Xorg modesetting driver.

12th gen (Alder Lake) and newer need MidnightBSD 4.2 current with graphics/drm-515-kmod, built from src and mports newer than November 15, 2026.

To load the driver at boot, add it to kld_list in /etc/rc.conf:

    kld_list="i915kms"

Users need to be in the "video" group.

| Manufacturer | Marketing Name | Chip | Status | Min. MidnightBSD | Comments |
|--------------|----------------|------|--------|------------------|----------|
| Intel | Iris Xe Graphics (12th gen Core, mobile) | Alder Lake-P GT2 | Works | 4.2 current | graphics/drm-515-kmod, "i915kms" kernel module, Xorg modesetting driver. Tested on a 12th gen Framework Laptop: accelerated OpenGL, backlight control with backlight(8). Suspend and resume not tested. |
| Intel | 13th / 14th gen Core integrated graphics | Raptor Lake | Untested | 4.2 current | |

Older generations are listed on the [Incompatible hardware](Incompatible-Hardware) page for the releases where they do not work.
