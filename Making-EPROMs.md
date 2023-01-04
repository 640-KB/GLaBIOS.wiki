### GLaBIOS BIOS ROM

The [BIOS image](https://github.com/640-KB/GLaBIOS/releases) is 8 KiB (same as the original PC, XT v1 and most clones).  If your motherboard has an 8K ROM socket and you're using a larger E/EPROM it may be necessary to write the image repeated multiple times to work with the unused address lines. 

If your motherboard uses a 16K or 32K ROM, the image will need to either be written multiple times or to the last 8K block in the E/EPROM.

### ROM BASIC

If your motherboard uses a 32K ROM with BASIC ROM at `0xF600` you can extract the top 24K of [U18](http://www.minuszerodegrees.net/5160/bios/5160_bios_revisions.htm) and write that into the new 32K ROM's `0x0000`-`0x5FFF` space, with the GLaBIOS code starting at relative offset `0x6000`.