NOTE: THIS IS A WORK-IN-PROGRESS

Below are the configurable options to build GLaBIOS for different systems

### Target Architecture Preset

Set `ARCH_TYPE` to the defined preset type below inline in code or at assemble type using MASM option `/DARCH_TYPE='X'` (for `ARCH_5160`).

| `ARCH_TYPE` | Architecture | Description |
| :--- | :----- | :----- |
| `ARCH_5150` | PC 5150 |
| `ARCH_5160` | PC 5160 | recommended for non-Turbo |
| `ARCH_TURBO` | Standard Turbo |
| `ARCH_TD3300` | TD3300A | ST-xx/UNIQUE/Auva |
| `ARCH_FE2010` | Faraday FE2010A ||
| `ARCH_UM82` | UMC UM82C088 / ALi M1101 ||
| `ARCH_EHB` | EMM Computers/Homebrew 8088 ||
| `ARCH_EMU` | 86Box/Emulators | not for real hardware |
| `ARCH_BOOK88` | Book 8088 ||
### Architecture Sub-Types

These are based on one of the above types but slightly vary in configuration

| `ARCH_SUB_TYPE` | Sub-Architecture | Sub-type of |
| :--- | :----- | :----- |
| `ARCH_5160v2` | PC 5160v2/v3 | `ARCH_5160` |
| `ARCH_M88` | micro_8088/NuXT | `ARCH_FE2010` |
| `ARCH_MIST` | PCXT_MiSTer | `ARCH_EMU` |
| `ARCH_MARTY` | MartyPC Emulator | `ARCH_TURBO` |
| `ARCH_VIRTUALXT` | VirtualXT Emulator | `ARCH_TURBO` |
| `ARCH_VEN888` | Vendex 888-XT | `ARCH_TURBO` |
| `ARCH_NEST` | Juko Nest N3 | `ARCH_TD3300` |

### CPU Type

Set `CPU_TYPE` to enable compatible instructions to use during build time.  Selecting V20 enables the use of instructions that are specific to only the NEC V-series CPU.  If unsure, it is recommended to use `CPU_8088`.

| `CPU_TYPE` | Architecture | Description |
| :--- | :----- | :----- |
| `CPU_8088` | Intel x86 | All Intel CPUs (8088, 8086, 80x86, NEC) |
| `CPU_V20` | NEC V-series | NEC V20, V30, V40 only |

### Turbo Type

Some motherboards boot in Normal mode by default and the BIOS may or may not switch to Turbo speed on boot. Others invert this behavior where it appears reversed to the BIOS. Use these options to customize for your motherboard.

| `TURBO_TYPE` | Description |
| :--- | :----- |
| `TURBO_NONE` | standard 4.77 MHz |
| `TURBO_STD` | standard PPI 61h (1=turbo, 0=normal) |
| `TURBO_REV` | reversed PPI 61h (1=normal, 0=turbo) |

### POST Screen

| Option | Default | Description |
| :------ | :--: | :------- |
| `POST_THEME` | `1` | color theme for POST screen (see below) |
| `POST_CLS` | `0` | clear screen after POST |
| `POST_GLADOS` | `0` | say "Starting GLaDOS..." on boot |
| `POST_CONFIG` | `1` | show CPU, FPU and ports on POST |
| `POST_FD_COUNT` | `1` | show floppy drive count on POST |
| `POST_HD_COUNT` | `1` | show hard drive count and params on POST |
| `POST_HD_PARMS` | `1` | show hard drive parameters on POST |
| `POST_OPT_ROM` | `1` | show option ROM address and loading info |
| `POST_VIDEO_TYPE` | `1` | show the video adapter type on POST |
| `POST_WARM_COLD` | `1` | show boot WARM or COLD |
| `POST_BANNER` | `1` | show banner and version |
| `WARM_ENABLE` | `1` | 1=enable WARM boot or 0=always COLD boot |
| `RANDOM_TAGLINE` | `1` | randomize pithy tagline |
| `UNITS_IEC` | `0` | 0=period-correct "KB" or 1=modern IEC "KiB" |
| `POST_VID_HGC` | `0` | show/detect MDA vs HGC (Herc) on POST |
