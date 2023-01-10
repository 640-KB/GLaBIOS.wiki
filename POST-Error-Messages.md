## Post Beep Codes

In the event of a detected hardware failure or configuration issue that prevents boot, GLaBIOS will beep a series of notes alternating between short and long beeps.

| Short | Long| Error | Action |
| --- |:---| :--------- | :--------- |
| 2 | 1	| CPU register test failure | Suspect CPU or motherboard
| 3 | 1	| CPU instruction test failed | ""
| 4 | 1	| Build is V20 but not detected | V20 not installed. Replace with the 8088 version of GLaBIOS ROM
| 2 | 2	| System BIOS ROM checksum error | Suspect ROM/EPROM/EEPROM chip
| 3 | 2	| PIT counter 1 test failed | Suspect 8253 IC, not installed or incompatible chipset
| 4 | 2	| DMA register test failed | Suspect 8237A, not installed or incompatible chipset
| 5 | 2	| PIC test register failed | Suspect 8259A, not installed or incompatible chipset
| 5 | 3	| PIC test interrupt failed | ""
| 1 | 3	| Base RAM (0-16KB) read/write error | First 16 KiB of memory is bad (cannot continue boot)
| 1 | 4	| Base RAM (0-16KB) parity error | ""
| 3 | 3	| Error loading video adapter ROM | Motherboard selects custom/other video card but not installed (or ROM corrupt)

## Post Error Messages

These error may be displayed on screen, and do not prevent the computer from booting.

| Code | Message | Error | Action |
| --- | :--- | :--------- | :--------- |
| `4000` | `KB` | Keyboard Controller Error | Suspect motherboard
| `2000` | `Key` | Key stuck or reset failed | Suspect keyboard
| `1000` | `FDC` | Floppy Drive Controller Error | Suspect floppy drive controller, or not installed
| `0800` | `FDD` | Floppy Drive Controller Error | Suspect floppy drive controller, or not installed
| `0400` | `DMA` | DMA TC0 error | Suspect 8237A, not installed or incompatible chipset
| `0200` | `RAM` | Memory error | Suspect bad RAM. Failed chip can be identified using [address and bit indicator](http://minuszerodegrees.net/5160/ram/5160_ram_201_error_breakdown.jpg) on screen