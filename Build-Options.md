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
