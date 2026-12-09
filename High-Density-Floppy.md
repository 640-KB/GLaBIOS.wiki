**GLaBIOS** currently supports "standard XT" 360K drives. High density drive support can be added by any of these options:

1. [GLaDISK](https://github.com/640-KB/GLaDISK) - the "official" GLaBIOS Companion ROM to enable high-density support for many vintage and modern floppy disk controllers.
2. [Multi-Floppy BIOS Extension](https://github.com/skiselev/floppy_bios) - the excellent high-density BIOS option ROM by [Sergey Kiselev](https://github.com/skiselev), shipped with ISA FDC, Quad-Flop, Monster FDC and others.
3. [2M-XBIOS](https://www.minuszerodegrees.net/2M-XBIOS/2M-XBIOS%20-%201.44M%20as%20B.htm) - A DOS driver to provide high density support using a TSR.
4. [DR-DOS 7](https://forum.vcfed.org/index.php?threads/ms-dos-3-3-bootsector-patching-for-1-44-mb-drive-on-xt.23220/#post-298515) includes support for HD floppy drives, not requiring BIOS support.

> [!IMPORTANT]
> A high-density capable controller is required to use HD drives and media.

See https://github.com/640-KB/GLaDISK#hardware-supported-and-tested