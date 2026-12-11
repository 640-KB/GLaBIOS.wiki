Below are the configurable options to build GLaBIOS for different systems that may be edited in [`GLABIOS.ASM`](https://github.com/640-KB/GLaBIOS/blob/main/src/GLABIOS.ASM).

Options marked <sup>0.8</sup> are new or renamed in version 0.8.

**Important build note:** Not all options may be enabled simultaneously due to limited 8K of ROM storage. GLaBIOS builds with MASM 5, MASM 6, JWasm, UASM or TASM. As of verison 0.8, all stop with an error that shows the number of bytes over and the location if code space is exceeded. See [How to Build](https://github.com/640-KB/GLaBIOS/wiki/How-to-build).

### CPU Type

Set `CPU_TYPE` to enable compatible instructions to use during build time.  Selecting V20 enables the use of instructions that are specific to only the NEC V-series CPU.  If unsure, it is recommended to use `CPU_8088`.

| `CPU_TYPE` | Code | Architecture | Description |
| :--- | :-: | :---------- | :----- |
| `CPU_8088` | `8` | Intel x86 | All Intel CPUs (8088, 8086, 80x86, NEC) |
| `CPU_V20` | `V`| NEC V-series | NEC V20, V30, V40 only |

### Target Architecture Preset

Set `ARCH_TYPE` to the defined preset type below inline in code or at assemble time using MASM option `/DARCH_TYPE='X'` (for `ARCH_5160`).

| `ARCH_TYPE` | Code | Architecture | Description | Ver |
| :--- | :-: | :---------- | :----- | :-: |
| `ARCH_5150` | `P` | PC 5150 | Supports 5150 SW1/SW2 and Cassette interface | 0.1.0 |
| `ARCH_5160` | `X` | PC 5160 | Standard XT, or non-Turbo clones | 0.1.0 |
| `ARCH_TURBO` | `T` | Standard Turbo | Typically discrete components, uses PPI for software turbo control | 0.1.0 |
| `ARCH_TD3300` | `S` | TD3300A | Juko ST-12, UNIQUE, Auva, VDL C1, D-11 | 0.2.1 |
| `ARCH_FE2010` | `F` | Faraday FE2010A | CompuAdd 810, Headstart Plus/VTI Vendex 33-XT/PC-10 and others | 0.2.0 |
| `ARCH_UM82` | `U` | UMC UM82C088, ALi M1101, TACT80101FT || 0.2.5 |
| `ARCH_EMU` | `E` | 86Box/Emulators | Removes I/O wait times and hardware checks for additional speed. Not for real hardware. | 0.2.0 |
| `ARCH_EHB` | `H` | [EMM Homebrew 8088](https://www.homebrew8088.com) || 0.2.0 |
| `ARCH_BOOK88` | `B` | Book 8088 || 0.4.0 |
| `ARCH_CPQ` <sup>0.8</sup> | `Q` | Compaq Portable || 0.8.0 |

### Architecture Sub-Types

These are based on one of the above types but slightly vary in configuration. Set at assemble time using `/DARCH_SUB_TYPE='Y'`.

| `ARCH_SUB_TYPE` | Code | Architecture | Sub-type of | Description | Ver |
| :--- | :-: | :----- | :----- | :----- | :-: |
| `ARCH_5160v2` | `Y` | PC 5160v2/v3 | `ARCH_5160` | 1986 BIOS feature set, machine ID byte `FBh` | 0.1.0 |
| `ARCH_M88` | `M` |  micro_8088/NuXT | `ARCH_FE2010` || 0.2.4 |
| `ARCH_NEST` | `N` |  Juko Nest N3 | `ARCH_TD3300` | 8086/V30 | 0.4.0 |
| `ARCH_VEN888` | `V` |  Vendex 888-XT | `ARCH_TURBO` | Custom Turbo speed register | 0.2.5 |
| `ARCH_MARTY` | `C` |  MartyPC Emulator | `ARCH_TURBO` || 0.2.5 |
| `ARCH_VIRTUALXT` | `J` |  VirtualXT Emulator | `ARCH_TURBO` || 0.4.0 |
| `ARCH_MIST` | `I` |  PCXT_MiSTer | `ARCH_EMU` | Experimental | 0.2.4 |
| `ARCH_WILDCARD` | `W` |  Wildcard 88 | `ARCH_FE2010` || 0.4.2 |
| `ARCH_AMSTRAD` <sup>0.8</sup> | `A` | Amstrad PC1640 | `ARCH_5150` || 0.8 |

### ROM Size

The standard ROM size is 8K. Some platforms can use a larger ROM to fit more features. Set `ROM_SIZE` (in K) inline or at assemble time using `/DROM_SIZE=10`. Not all `ARCH_TYPE`s can build as a 10K ROM, and some options may still need to be disabled.

### Turbo Type

Some motherboards boot in normal (slow) mode by default and the BIOS may or may not switch to Turbo speed on boot. Others invert this behavior where it appears reversed to the BIOS. Use these options to customize for your motherboard.

| `TURBO_TYPE` | Description |
| :--- | :----- |
| `TURBO_NONE` | Fixed clock speed PC, XT or clone |
| `TURBO_STD` | PPI `61h` bit 2 (`0`=turbo, `1`=normal) |
| `TURBO_REV` | PPI `61h` bit 2 (`1`=turbo, `0`=normal) |

| Option | Default | Description | Ver |
|------------------| :--: | :------- | :-: |
| `BOOT_SPEED` | Turbo if supported | Boot speed: `BOOT_TURBO`, `BOOT_NORMAL` or `BOOT_MEDIUM` (FE2010A only, with three-speed toggle). | 0.1.0 |
| `TURBO_TOGGLE_KEY` <sup>0.8</sup> | Keypad `+` (`4EH`) | [Scan code](https://stanislavs.org/helppc/scan_codes.html) for key used with Ctrl+Alt to toggle normal/turbo speed (Keypad `+` or `-`) | 0.8 |

### POST System Tests

Enable/Disable POST tests

| Option | Default | Description | Ver |
|------------------| :--: | :------- | :-: |
| `POST_TEST_INST` | `0` | POST CPU Instruction/Flag Test | 0.1.0 |
| `POST_TEST_DMA` | `1` | POST DMA Register Test | 0.1.0 |
| `POST_TEST_DMA_TC0` | `1` | POST DMA Terminal Count Test | 0.4.0 |
| `POST_TEST_PIT_1` | `1` | POST Timer Channel 1 Test | 0.1.0 |
| `POST_TEST_PIC_REG` | `1` | POST PIC Register Test | 0.1.0 |
| `POST_TEST_PIC_INT` | `1` | POST PIC Interrupt Test | 0.1.0 |
| `POST_TEST_CHK_ROM` | `1` | POST Checksum ROM | 0.1.0 |
| `POST_TEST_FD` | `1` | POST Floppy Drive Test: `1`=Seek or recal, `0`=No drive test | 0.2.0 |
| `POST_TEST_SEEK` | `1` | POST Floppy Test Type: `1`=Multi-step floppy drive seek test on COLD boot, `0`=Recalibrate (seek to track 0) only | 0.2.0 |
| `POST_TEST_KB` | `1` | POST Keyboard Test (`PKI`), verify keyboard reset | 0.2.0 |
| `POST_TEST_KEY` | `1` | POST Key Test (`PKEY`), check for stuck keys | 0.2.5 |
| `POST_TEST_RAM_SEG` <sup>0.8</sup> | `1` | Additional POST Test of RAM address lines A14-A19 for missing or stuck line. This can also detect ISA cards with incorrectly set/conflicting addresses. | 0.8 |
| `POST_TEST_VID_MEM` <sup>0.8</sup> | `0` | POST Test CGA/MDA video RAM | 0.8 |

### Features, Options and Personality Traits

| Option | Default | Description | Ver |
|------------------| :--: | :------- | :-: |
| `BASIC_ROM` | `1` | Scan for BASIC ROM at `0F600h` and boot to if no bootable disk devices or media. | 0.1.0 |
| `BEEP_DEFAULT` | `BEEP_A5` | Pitch of system beep (default A5) as PIT divisor (see "Beepin' Tones" section in source) | 0.1 |
| `CGA_SNOW_REMOVE` | `3` | CGA snow removal method:<br>`0`=snow, normal flashing, fastest<br>`1`=less snow, some flashing, medium fast<br>`2`=no snow, moderate flashing, fast<br>`3`=no snow, more flashing, quite fast | 0.1.0 |
| `DETECT_GAM` <sup>0.8</sup> | `1` | Detect joystick (game) port on POST | 0.8 |
| `FDC_ADV_SEEK` | `1` | Cache drive head position in memory to reduce FDC I/O for sequential reads on same track. Can significantly improve read performance. | 0.4.0 |
| `FDC_ENABLE` | `1` | `1`=Enable standard INT 13h floppy support<br>`0`=disable floppy support completely (use if no floppy controller is installed, or with GLaDISK) | 0.2.4 |
| `FD_BOOT_RETRY` <sup>0.8</sup> | `3` | Number of times to retry floppy boot | 0.8 |
| `FD_DBT_FAST` <sup>0.8</sup> | `0` | Use faster head settle and step rate in the diskette parameter table. Always on for machine ID byte `FBh`, since DOS only speeds up its own table for `FDh` and higher. | 0.8 |
| `IPL_SW_FDC` <sup>0.8</sup> | `0` | Use IPL switch (SW1-1) to indicate no floppy controller/drives are installed. This is the behavior as [5150](https://www.minuszerodegrees.net/5150/misc/5150_motherboard_switch_settings.htm) and some later high-density FDC BIOSes. (was `FDC_IPL_SW`) | 0.8 |
| `IPL_SW_WARM` <sup>0.8</sup> | `0` | When IPL switch SW1-1 is OFF, always WARM boot | 0.8 |
| `LIGHT_PEN` | `1` | `INT 10h,4` CGA/MDA light pen support.<br>May be disabled if additional code space is required. | 0.4.0 |
| `MAX_RAM_AUTO` | `0` | Set maximum detectable low memory based on video DIP switches: EGA/VGA = 640K, MDA = 704K, CGA = 736K | 0.2.5 |
| `MDA_ATTR` | `1` | Filter MDA character attributes to improve visibility of MDA adapters or monitors with non-standard attributes or low contrast<br> `2`=allow all, `1`=intensity only, `0`=filter all | 0.2.5 |
| `MUTE_TANDY` | `0` | On boot, mute power-on noise on Tandy 3 Voice or SN76489AN | 0.4.0 |
| `OEM_FONT` | `0` | `1`=use OEM style CGA mode 4-6 font, `0`=clone style | 0.4.0 |
| `OPT_ROM_END` | `0FE00H` | Option ROM scan end segment. Default scan all segments between `C800`-`FD80` for option ROMs. | 0.1.1 |
| `POST_CARD` | `0` | Enable POST codes on port `80H`, corresponding to [POST error beeps](https://github.com/640-KB/GLaBIOS/wiki/POST-Error-Messages) | 0.4.0 |
| `POST_ERR_WAIT` | `1` | `1`=Wait for Any Key press to continue if there is a POST error<br>`0`=Only display error and continue booting | 0.2.1 |
| `POST_HD_PARMS` | `1` | Enable POST hard drive drive count, size and geometry.<br>May be disabled if additional code space is required. | 0.2.0 |
| `POST_OPT_ROM` | `1` | Show detected option ROM address and size.<br>May be disabled if additional code space is required. | 0.2.5 |
| `RAM_PARITY` | `1` | Enable RAM parity checking. | 0.2.0 |
| `RANDOM_TAGLINE` | `1` | Show a randomized pithy tagline. | 0.2.1 |
| `UNITS_IEC` | `0` | Display units as `0`=period-correct "KB" or `1`=modern IEC "KiB" | 0.2.0 |

### Keyboard Options <sup>0.8</sup>

| Option | Default | Description | Ver |
|------------------| :--: | :------- | :-: |
| `KB_EXT` <sup>0.8</sup> | `1` | Extended (101/102-key) `INT 16h AH=05, 10-12h` [Extended Keyboard Support](https://github.com/640-KB/GLaBIOS/wiki/GLaBIOS-Extended-Keyboard-Support). Due to the code size limitations of an 8K ROM, some POST screen features may be disabled. Optionally building GLaBIOS as a >= 9K ROM will allow all to fit. | 0.8 |
| `KB_RESET` | `1` | Reset keyboard on POST: `1`=always (standard for BIOSes), `2`=cold boot only, `0`=never (slightly faster POST, but may not work with all keyboards) | 0.4.2 |
| `KB_RESET_WAIT_MS` <sup>0.8</sup> | `1000` | Maximum wait for keyboard reset in ms,  timed by PIT (accurate). If `0`, timed by CPU loop (estimate) | 0.8 |
| `KB_RESET_TWICE` <sup>0.8</sup> | `1` | Reset the keyboard a second time during POST. Needed by some keyboards such as the IBM XT Model M (1390120), with `KB_RESET_HI`. | 0.8 |
| `KB_RESET_HI` <sup>0.8</sup> | `1` | `1`=Keyboard clock high during POST until the reset (needed by IBM XT Model M)<br>`0`=Hold keyboard clock low from PPI init (old behavior) | 0.8 |
| `KB_PAUSE_BRK` <sup>0.8</sup> | `1` (V20), `0` (8088) | `1`=Ctrl+Break during Pause only ends Pause (no `INT 1Bh`)<br>`0`=(Disabled on some 8088 builds due to lack of ROM space +5 bytes) | 0.8 |
| `KB_ICNS_REP_CHK` <sup>0.8</sup> | `1` | Prevent key repeats on Lock and Insert keys if held | 0.8 |
| `KB_KEY_BUF_EMPTY` <sup>0.8</sup> | `0` | `INT 16h` `AH=1/11h` return the last key even if the buffer is empty (OEM behavior) | 0.8 |
| `KB_CTLALT_CS` <sup>0.8</sup> | `0` | BDA Ctrl and Alt flags behavior (standard keyboard only). `0`=Toggled (standard behavior), `1`=Cleared/set (+4 bytes) | 0.8 |
| `MEEP_PIT` <sup>0.8</sup> | `1` | Timing for turbo toggle and POST error meeps `1`=Use PIT timing (always 40ms), `0`=Loop (approximate) | 0.8 |
| `TURBO_KB_EOI` <sup>0.8</sup> | `1` | Send EOI before turbo toggle beeps, and block while beeping (typically only needed for AT2XT converters that don't correctly buffer keys). | 0.8 |
| `EKB_EXT_RESET` <sup>0.8</sup> | `1` | `1`=Allow `EAh` cold reset byte from extended/enhanced keyboards, `0`=Expect only `AAh` (will cause some extended keyboards to give `Key` error on POST) | 0.4 |
| `EKB_EXT_CHK` <sup>0.8</sup> | `0` | `1`=If `EAh` KB reset byte, set BDA extended keyboard flags, and preserve on warm boot. | 0.8 |
| `EKB_ASSUME_EXT` <sup>0.8</sup> | `0` | Assume a 101-key keyboard at POST if no `EAh` reset byte is received. Enable if always using an AT2XT converter or extended keyboard that does not return `EAh` on power on. | 0.8 |
| `EKB_INT_15` <sup>0.8</sup> | `1` | Enable `INT 15h, AH=4Fh`, Extended keyboard intercept. | 0.8 |
| `EKB_INT_15_CONF` <sup>0.8</sup> | `1` | Enable `INT 15h, AH=C0h`, System Configuration table (used by DOS and some extended keyboard software). | 0.8 |
| `EKB_INT_SR` <sup>0.8</sup> | `1` | Enable `INT 15h, AH=85h`, SysRq key handling. | 0.8 |
| `EKB_E1_PAUSE` <sup>0.8</sup> | `0` | Ctrl+Pause sequence handling of lost `E1` byte (disabled on some builds due to ROM space). | 0.8 |
| `EKB_INT_16_CHK_AH` <sup>0.8</sup> | `1` | Check for valid `INT 16h` function number (+5 bytes) | 0.8 |
| `EKB_XTRA_KEY` <sup>0.8</sup> | `1` | Handle the 102-key International/OEM "extra" key | 0.8 |
| `EKB_CA_HOLD` <sup>0.8</sup> | `1` | Keep Ctrl/Alt set in keyboard flags if either left or right key is held | 0.8 |
| `EKB_CA_BRK_BOTH` <sup>0.8</sup> | `0` | Ctrl/Alt release clears both left and right (only for buggy AT2XT firmware with 104-key keyboards) | 0.8 |

### Advanced options

These options may be used by emulator developers or for specific hardware use cases. It is recommended to leave these as-is.

| Option | Default | Description | Ver |
|------------------| :--: | :------- | :-: |
| `BOOT_TEMP` <sup>0.8</sup> | `0` | `0`=normal COLD/WARM boot (Ctrl+Alt+Del is WARM)<br>`1`=always WARM boot<br>`2`=always COLD boot<br>(replaces `WARM_ENABLE`) | 0.8 |
| `DETECT_EXP` <sup>0.8</sup> | `0` | Detect and init 5161 I/O Expansion Unit ([may not be necessary](https://minuszerodegrees.net/5161/misc/5161_not_supported.htm)) (was `EXP_UNIT`) | 0.8 |
| `DRAM_REFRESH` | `18` | DRAM refresh divisor use standard PC timing of 1.193 MHz/**18** = 66,287.87 Hz. `0`=disable refresh (use only with SRAM!) (see [`UNSAFE_REFRESH`](#hardware-hacks)) | 0.1.1 |
| `FD_AUTO_DETECT` | `0` | Auto-detect number of floppy drives on systems that do not have drive count switches, such as FE2010. | 0.2.0 |
| `FD_TRACK_RELO` <sup>0.8</sup> | `1` | Relocate the BDA floppy track cache so 4 drives do not conflict with extended keyboard flags (`40:96-97`). | 0.8 |
| `FDC_ERR_SEC_CT` | `0` | On `INT 13h` read, write or verify operation errors:<br>`0`=always return 0 sectors even if some sectors have been successfully read (expected behavior)<br>`1`=return partial/successful sector count (OEM bug behavior)| 0.4.0 |
| `FDC_HLT_WAIT` | `1` | Halt CPU (`HLT`) during floppy I/O operations. Must be disabled on TD3300A (which does not service DMA while halted). | 0.2.0 |
| `FDC_ZERO_BDA` | `0` | Clear FDC FIFO buffer between operations. This is not normally necessary and can cause issues with software/BIOSes that use this memory (Seagate MFM BIOS). | 0.4.0 |
| `FE_CONF_LOCK` | `1` | Lock FE2010 config register after init. | 0.4.0 |
| `FEATURE_BYTES` | `1` | Encodes flags for most configurable build options into ROM binary for future reference. | 0.4.1 |
| `INIT_AT_KBC` | `0` | Init AT type KB controller. This is only necessary for EMM Homebrew and other projects that use an 8042 keyboard controller instead of PPI. | 0.4.0 |
| `INIT_V40` | `0` | Init V40 config registers (only enable if V40 is installed) | 0.4.0 |
| `INT_10_OEM_QUIRKS` <sup>0.8</sup> | `0` | `1`=replicate OEM BIOS `INT 10h` "quirks": `0Eh` past the last column doesn't wrap, scroll fills attribute from the new cell, `02h` BH not range checked, graphics `06h/07h` with AL = window height moves 256 lines<br>`0`=clone/fixed behavior | 0.8 |
| `INT_10_SCR_COLCHK` <sup>0.8</sup> | `0` | `1`=Check column bounds on `INT 10h` scroll, `0`=pre-0.8 behavior (unnecessary, recommend leave at `0`) | 0.8 |
| `INT_10_SCR_REG` | `1` | Preserve CX and DX on `INT 10h` scroll. | 0.4.2 |
| `INT_19_BOOT_HD` | `0` | Try IPL to floppy then hard drive (`80h`). This is only necessary if Hard Drive BIOS does not provide it's own `INT 19h` bootstrap vector (example: Future Domain 950/TMC-850 SCSI adapter). May be combined with `MBR_CHECK`. | 0.1.1 |
| `KB_BUF_BDA` | `0` | `1`=Use start/end keyboard buffer pointers in BDA (`40:80-83`) (additional code bytes)<br>`0`=use standard fixed offsets (possible though unlikely compatibility issues). Extended keyboard builds always `1`. | 0.4.2 |
| `KB_FILTER_SC` | `0` | Filter invalid KB make/break codes. Recommended for non-standard keyboards that send incompatible key scan codes (ex: Book8088, Amstrad) | 0.4.0 |
| `KB_HLT_WAIT` | `1` | Halt (`HLT`) CPU during KB `INT 16h` wait for input (see `FDC_HLT_WAIT`) | 0.2.0 |
| `MBR_CHECK` | `0` | Verify magic number of DOS MBR on floppy disk at boot. Enabling can prevent booting disks with no standard MBR ID (`AA55H`) such as DOS 1.0. | 0.2.0 |
| `PIT_DELAY_STOPPED` <sup>0.8</sup> | `0` | If the PIT timer is stopped (by uncommon software such as `MUSHROOM.COM`), enable workaround that does not require the PIT for I/O delays (such as floppy drive operations) (was `MUSHROOM_HACK`). | 0.8 |
| `PIT_DELAY_RELOAD` <sup>0.8</sup> | `1` | I/O delays work correctly when software has changed the PIT channel 0 reload value. | 0.8 |
| `POST_HD_CHECK` | `1` | Probe POST HD drive geometry and size. See [issues with older hard drive controller ROMs](https://github.com/640-KB/GLaBIOS/wiki/Hardware-Known-Issues#western-digital-xt-hard-drive-controllers). | 0.2.0 |
| `RAM_DIGITS` | `3` | Number of zero-padded digits for RAM (3 or 4), if platform supports `1024 KB` of detectable memory (TD3300A, Nest N3). | 0.4.0 |
| `RAM_TEST_LONG` | `1` | Use normal long RAM test on cold boot. Will speed up cold boot if disabled. Recommended only for emulators. | 0.2.0 |
| `RAM_TEST_NONE` | `0` | Don't test or clear RAM at all on boot/reboot. Use for development/testing purposes only. | 0.4.1 |
| `ROM_SCAN_ALIGN` | `1` | `1`=Option ROM scan always aligns to 2K boundaries (correct behavior), `0`=scan every 2K boundary after previously detected ROM size. If ROM has a non-2K size this can cause subsequent ROMs to be undetectable (incorrect behavior of many clones). | 0.4.0 |
| `ROM_SCAN_IMR` <sup>0.8</sup> | `2` | Interrupt mask (IMR) after each option ROM init:<br>`0`=leave as is (OEM behavior, option ROMs may mask or unmask IRQs)<br>`1`=reset to previous prior to init (option ROMs may not unmask or mask IRQs)<br>`2`=merge with the saved IMR (option ROMs may unmask but not mask IRQs) | 0.8 |
| `SW1_FLP` | `4` | Default max number of floppy drives (if not set by SW1) | 0.2.0 |
| `FILL_BYTE` <sup>0.8</sup> | (none) | Fill unused ROM space with this byte instead of `00h` (example: `0FFH`) | 0.4.0 |

### Hardware Hacks

These run your system way out of spec. You have been warned.

| Option | Default | Description |
| :------------------  | :--: | :------- |
| `UNSAFE_FLOPPY` | `0` | Reduce BIOS BDA floppy drive head settling time for possibly faster seek access and burst transfer reads. Set `UNSAFE_FLP_DIV` to the percentage of the head settle time (default 30%). |
| `UNSAFE_REFRESH` | `0` | Use unsafe DRAM refresh timing. May increase speed by as much as 5%, but may cause RAM contents loss or instability (use with caution). |
| `UNSAFE_DIV` | `655` | DRAM refresh divisor for `UNSAFE_REFRESH`: `655`="FASTV20" (1,821.65 Hz), `64`="SPEEDER" (18,640 Hz) |

### POST Screen

| Option | Default | Description |
| :------------------ | :--: | :------- |
| `POST_BANNER` | `1` | show banner and version |
| `POST_BEEP` | `1` | beep after POST |
| `REBOOT_BEEP` <sup>0.8</sup> | `1` | beep after WARM reboot |
| `POST_CLS` | `0` | clear screen after POST |
| `POST_CONFIG` | `1` | show CPU, FPU and ports on POST |
| `POST_FD_COUNT` | `1` | show floppy drive count on POST |
| `POST_HD_COUNT` | `1` | show hard drive count and params on POST |
| `POST_QUIET` | `0` | quiet POST: show only the memory test |
| `POST_THEME` | `1` | color theme for POST screen (see below) |
| `POST_VID_HGC` | `0` | `1`=If a Hercules adapter is detected, display "`HGC`" (can slow down POST if standard MDA is installed and +27 bytes)<br>`0`=Display "`MDA`" for MDA or Herc |
| `POST_VIDEO_TYPE` | `1` | show the video adapter type on POST |
| `POST_WARM_COLD` | `1` | show boot WARM or COLD on POST |

### POST Screen Themes

The POST screen colors may be customized in the "Theme My POST Test" section in `GLABIOS.ASM`.

| `POST_THEME` | Name |
| :--: | :---------- |
| `1` | "Old skool BBS" (default) |
| `2` | "Boring" |
| `3` | "Kinda l33t?" |
| `4` | "Adrian" <sup>0.8</sup> |

#### `POST_THEME` 1 (Default):

| Option | Default | Description | Ver |
| :---------- | ---- | :------- | :-: |
| `POST_CLR_TXT` | `CYAN` (`3`) | Primary text color | 0.1.0 |
| `POST_CLR_VAL1` | `GREEN` (`10`) | Highlighted option | 0.1.0 |
| `POST_CLR_VAL2` | `YELLOW` (`14`) | Highlighted option alternate | 0.1.0 |
| `POST_CLR_COLD` | `BLUE` (`9`) | COLD color | 0.1.0 |
| `POST_CLR_WARM` | `DARKRED` (`4`) | WARM color | 0.1.0 |
| `POST_CLR_GB` | `GRAY` (`7`) | BIOS name in bootup screen | 0.1.0 |
