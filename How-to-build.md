GLaBIOS can be built using MASM 5, MASM 6.1, TASM 3.x, [JWasm](https://github.com/Baron-von-Riedesel/JWasm) 2.20+ or [UASM](https://github.com/Terraspace/UASM).

See [Build Options](https://github.com/640-KB/GLaBIOS/wiki/Build-Options) for descriptions of all available configuration options.

### Build Process:

#### [JWasm 2.20](https://github.com/Baron-von-Riedesel/JWasm) or above:

1. `jwasm -Fl -Zm -bin GLABIOS.ASM`
2. `python gla2rom/gla2rom.py GLABIOS.BIN GLABIOS.ROM`

#### [UASM 2.61](https://github.com/Terraspace/UASM) or above:

1. `uasm -Fl -Zm -bin GLABIOS.ASM`
2. `python gla2rom/gla2rom.py GLABIOS.BIN GLABIOS.ROM`

#### MASM 6:

1.  `ML.EXE /I. /Zm /c GLABIOS.ASM` (note: add `/Fl` to create the `.lst` listing file)
2. `LINK GLABIOS;`  Will create GLABIOS.EXE. Requires 16-bit Segmented Executable Linker for Win32 (32-bit Incremental Linker will not work).
3. `python gla2rom/gla2rom.py GLABIOS.EXE GLABIOS.ROM`

#### MASM 5.x (DOS):

1. `MASM GLABIOS;` (note: add `/L` to create the `.LST` listing file).  
2. `LINK GLABIOS;`  Will create GLABIOS.EXE.
3. `GLA2ROM GLABIOS.EXE GLABIOS.ROM` (included in `src/gla2rom` folder)

#### TASM 3.x (DOS):

1. `TASM /m2 GLABIOS.ASM` (note: add `/l` or `/la` to create the `.lst` listing file).  
2. `LINK GLABIOS;`  Using MS-DOS `LINK.EXE` is recommended.
3. `GLA2ROM GLABIOS.EXE GLABIOS.ROM` (included in `src/gla2rom` folder)

##### Or, instead of step 3 above, edit output file manually:

4. Convert EXE by removing the EXE header (the first 512 bytes of the EXE file) and extracting the last 8 KiB
5. Calculate [8-bit checksum byte](https://en.wikipedia.org/wiki/Checksum#Sum_complement) and insert into relative file offset `1FFF` in GLABIOS.ROM. The low byte of sum of all bytes should equal `0`.

> [!TIP]
You may also specify [CPU](https://github.com/640-KB/GLaBIOS/wiki/Build-Options#cpu-type) and [ARCH](https://github.com/640-KB/GLaBIOS/wiki/Build-Options#target-architecture-preset) types on the command line:
* MASM 5: `MASM /L /DCPU_TYPE="8" /DARCH_TYPE="T" GLABIOS;`
* MASM 6: `ML.EXE /I. /Fl /Zm  /DCPU_TYPE='8' /DARCH_TYPE='T' /c GLABIOS.ASM` 
* JWasm: `jwasm -Fl -Zm -DCPU_TYPE="CPU_8088" -DARCH_TYPE="ARCH_5150" -bin GLABIOS.ASM`

#### Flashing Tools and BASIC

* **EPROM Sizing:** Standard GLaBIOS builds are **8 KB**. If your motherboard uses a 16 KB or 32 KB EPROM, either concatenate the 8 KB image multiple times to fill the chip or place it in the **topmost 8 KB block** (`0x6000–0x7FFF` on a 32 KB chip).
* **Adding IBM ROM BASIC:** On 32 KB setups, place the top 24 KB of IBM's `U18` BASIC ROM at `0x0000–0x5FFF` and GLaBIOS at `0x6000–0x7FFF` [More info](https://minuszerodegrees.net/5160/motherboard/IBM%205160%20motherboard%20-%20U18%20and%20U19%20-%20GLaDISK.png).