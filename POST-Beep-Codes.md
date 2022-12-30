In the event of a detected hardware failure or configuration issue that prevents boot, GLaBIOS will beep a series of notes alternating between short and long beeps.  

| Short | Long| Error |
| --- |:---| :--------- |
| 2 | 1	| CPU register test failure
| 3 | 1	| CPU instruction test failed
| 4 | 1	| Build is V20 but not detected
| 2 | 2	| System BIOS ROM checksum error
| 3 | 2	| PIT counter 1 test failed
| 4 | 2	| DMA register test failed
| 5 | 2	| PIC test register failed
| 5 | 3	| PIC test interrupt failed
| 1 | 3	| Base RAM (0-16KB) read/write error
| 3 | 3	| Error loading video adapter ROM
| 1 | 4	| Base RAM (0-16KB) parity error