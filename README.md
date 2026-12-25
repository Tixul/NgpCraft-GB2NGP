# NgpCraft GB2NGP

A static recompiler that translates **Game Boy (DMG) machine code** into **Toshiba TLCS-900/H code** for the
**Neo Geo Pocket Color**, and links it into a program image that runs on the console.

It is not an emulator. There is no Game Boy CPU being interpreted at run time: each SM83 (LR35902) instruction of the
program is translated ahead of time into native TLCS-900/H instructions, and a hardware abstraction layer (HAL) running
on the NGPC stands in for the Game Boy hardware the program talks to.

> **Status: alpha (0.0.x).** Many programs already run well, some at full Game Boy speed; others are slow, very
> slow, show glitches or crash. Read *About the alpha* and *Limitations* to know what to expect.

## What already works

- A test set of about 90 existing Game Boy programs, from 32 KB to 1 MB, with or without memory bank controllers
  (MBC1/2/3/5), goes through the same tool **with no per-program code** and starts.
- Speed across that set (91 programs, automated random play, measured in the emulator from about 7 to 45 seconds after
  start-up): the average is about **94 % of Game Boy speed**; 73 programs reach 90 % or more, 47 of them 97 % or more.
  18 stay below 90 %, the slowest at about 57 %.
- Results are uneven:
  - a good number run well, at or close to **full Game Boy speed**;
  - others run, but **slowly**: some only in certain scenes, some all the time;
  - some run **very slowly**, to the point of not being usable yet;
  - some still **crash** or freeze at some point, or show display errors.

  Large programs (1 MB, MBC5) can work, with slower parts.
- Translated programs run on a **real Neo Geo Pocket Color**, at the same speed as in an emulator.
- Raster effects (status bars, split scrolling, window tricks), Super Game Boy colour palettes and save RAM are
  handled.

## New in the current version (25 December 2026)

- **Faster in play.** The converter now runs each translated program for a while, finds the routines that cost the most
  time, and places them in the console's internal RAM, which is much quicker to run code from than the cartridge. This is
  done during the conversion, from your own file, so programs the tool has never seen benefit too. Halts, delay loops,
  memory copies and memory fills are also cheaper.
- **How much faster.** Compared with an earlier development build, the average over the test set goes from
  92 to 94 % of Game Boy speed. The gain is uneven: the best cases go from 71 to 91 % and from 84 to 98 %, many programs
  do not change, and two measured 5 to 6 points lower.
- **Status bars at the top and bottom.** Programs that draw a status bar above and below the playfield from a second
  background map now show both bars. One program in the test set had blank levels until this version.
- **Counting delays.** Delay loops that count upwards are now recognised; the program in the test set that uses one in
  play goes from about half speed to full speed.
- **Programs repaired.** Several programs that froze, crashed or showed a blank or damaged screen now run: preemptive
  multitasking, calls that cross a bank boundary, status bars that start in the middle of a tile row, and others.
- **Cleaner split screens.** Mid-frame scroll and palette changes (status bars, fixed borders) used to start one or two
  lines too early in every program that uses them. They now start on the right line, checked against a Game Boy emulator.
- **Conversion takes longer**: usually between 40 seconds and 5 minutes, because the program is played during the
  conversion. Large programs and unknown programs are the slowest to convert.

## About the alpha

Every release so far, including the current one, is an **alpha**. In practice that means:

- **It is a work in progress, not a finished tool.** The translator and the HAL change a lot from one release to the
  next. Each release fixes things and speeds things up, and can also break something that worked before.
- **Results are not stable across versions.** The same `.gb` file can give a different `.ngc` with the next release:
  faster, more correct, or occasionally worse. Keep the executable of a version that works for you.
- **What "tested" means.** Before a release, the translator is run against its test set. Each translated program is
  run automatically in an NGPC emulator and its state is compared with the same program running in a Game Boy
  emulator, plus a visual check of selected screens. A release goes out only when that whole set still passes. This
  catches crashes and logic errors; it does **not** prove that every screen, effect or sound is right, and it says
  nothing about programs outside that set.
- **Real hardware.** Most testing happens in the emulator. Translated programs have run on a real Neo Geo Pocket
  Color, but not every release is checked on the console.
- **Known gaps in the current release.** It has not yet been checked on the monochrome Neo Geo Pocket, nor with RAM
  that starts with random contents (a real console does not clear its RAM at power-on; emulators usually do). Programs
  nobody has tried yet may crash or show glitches. In one racing game of the test set, the
  road and the status bar still flicker.
- **No compatibility promise.** Command-line options, palette names and output names may change before a 1.0.
- **Sources** are not published in this repository at this stage; it only hosts the executable releases.

If something that worked in an earlier release stops working, that is worth reporting: say which release worked and
which one does not.

## What it does

Starting from a Game Boy program image (`.gb`), the tool:

1. **Disassembles** it (with [mgbdis](https://github.com/mattcurrie/mgbdis)) and separates code from data.
2. **Translates** every SM83 instruction to TLCS-900/H assembly. Labels become native labels, jumps become native
   jumps, flags are reproduced where the program reads them. Calls and returns keep the Game Boy stack layout
   (2-byte return addresses), so code that inspects or rewrites its own stack keeps working. Indirect jumps and
   returns go through a dispatcher, with predicted fast paths.
3. **Maps the Game Boy hardware onto the NGPC** through the HAL:
   - **memory**: work RAM, high RAM and external RAM; MBC1 / MBC2 / MBC3 / MBC5 bank switching;
   - **video**: the Game Boy background, window and sprites are rebuilt on the NGPC K2GE planes and sprites, including
     mid-frame scroll and window changes (raster splits) and the LY / LYC / STAT timing the program waits on;
   - **interrupts**: VBlank, STAT, Timer, delivered at the points the translated code can take them;
   - **input**: D-pad, A, B; START and SELECT are both on OPTION (short press / long press, configurable);
   - **sound**: the program's own sound driver is translated and runs as-is; its writes to the Game Boy APU registers
     are passed to the NGPC Z80, which approximates the APU on the NGPC sound chip.
4. **Assembles and links** the result with the NgpCraft TLCS-900/H assembler and linker (bundled; no Toshiba software
   is used or required), and writes a `.ngc` program image. The original Game Boy image is kept in it, read-only,
   for data the program reads at addresses known only at run time.
5. **Plays the result** in a built-in NGPC emulator core, without display, to find its most expensive routines, then builds
   it again with those routines placed in internal RAM.

Colour: the output uses a 4-shade palette of your choice. For programs whose header matches an entry of the Game Boy
Color compatibility table, the palette the Game Boy Color boot ROM would pick can be applied automatically. With the
Super Game Boy option on, the palette packets sent by the program are decoded and used.

## Who it is for

- People writing **Game Boy homebrew** (RGBDS, GBDK, hand-written assembly) who want to see their program on the Neo
  Geo Pocket Color without rewriting it.
- People interested in **static binary translation** between two 8/16-bit CPUs with different stacks, memory maps
  and video hardware.

If you are writing a new NGPC program from scratch, write it for the NGPC directly: translated code will always be
larger and slower than native code.

## Legal use

This tool translates code. It does not include, download or unlock any program.

- Use it on programs **you have the right to use and modify**: your own Game Boy programs, homebrew whose licence
  allows it, public-domain or open-source software.
- A translated program still contains the original program's code, graphics and music, and remains covered by the
  same copyright. **Do not distribute translated programs you do not hold the rights to.**
- The executable contains **no code, graphics or sound from any commercial program**, and no console BIOS from Nintendo
  or SNK.
- NgpCraft GB2NGP is an independent project. It is not affiliated with, endorsed by, or connected to Nintendo or SNK.
  Game Boy, Game Boy Color and Super Game Boy are trademarks of Nintendo. Neo Geo Pocket Color is a trademark of SNK.

## Download and use

Windows only. Download `gb2ngp.exe` from the [Releases](../../releases) page. It is a single file; no installation
and no Python needed.

**Window**: double-click it, choose the `.gb` file, the output folder and a palette, click Convert.

**Command line**:

```text
gb2ngp.exe --convertir program.gb output_folder [--palette AUTO] [--sgb] [--langue en]
```

- `--palette AUTO` picks the colours a Game Boy Color would give the program; without it the output is grey. The other
  palette names are the French ones, for example `"Vert Game Boy"`.
- `--sgb` turns on the program's Super Game Boy colours. It is off by default because it can slow the program down.

The output is `output_folder/<name>.ngc` (with a suffix when a colour palette is used). Run it in an NGPC
emulator, or on the console.

The interface is available in English, French, Japanese, Spanish, German, Portuguese and Simplified Chinese.

## Limitations

Stated plainly, as of the current release:

- **Speed.** The NGPC CPU is faster than the Game Boy CPU on paper, but translated code is bigger, the NGPC reads its
  program memory over an 8-bit bus, and every hardware access goes through the HAL. Many programs run at full Game
  Boy speed; others do not, or only in some scenes. Below about 90 % of Game Boy speed the result is not pleasant to
  use, and some programs are still well below that. Speed is the main focus of current work.
- **Programs outside the test set are not verified.** They are disassembled linearly and translated with fallback
  rules. They may work, run with glitches, or crash. Code that is generated or modified at run time, unusual stack
  tricks, and data mixed into code are the usual causes.
- **Game Boy Color-only programs are not supported** (VRAM banks, colour palettes, double speed mode). Dual-mode
  programs run in their monochrome Game Boy mode.
- **Video** is close but not exact on screens that change the scroll, window or palette many times per frame. Some
  effects that rely on exact Game Boy timing show one frame late, flicker, or are missing.
- **Sound** is an approximation of the Game Boy APU on different hardware: tempo, notes and effects are there, the
  timbre is not identical, and the wave and noise channels are the least faithful.
- **Save RAM** (external RAM) is kept in the NGPC flash memory. It works for the programs tested; programs that use
  external RAM heavily as working memory are slow.
- **Monochrome Neo Geo Pocket**: output is meant for the Neo Geo Pocket Color. Running on the original monochrome
  model is being worked on and is less tested.
- **Output size.** The output image is larger than the input (translated code plus the original image), typically
  1 to 4 MB.

Bug reports are welcome: say what kind of program it is, what you did, and what you saw. Please do not attach or
link copyrighted files.

## Third-party components

Bundled inside the executable, with their licence texts:

| Component | Use | Licence |
|---|---|---|
| [mgbdis](https://github.com/mattcurrie/mgbdis) (Matt Currie) | Game Boy disassembly | MIT |
| [SameBoy](https://sameboy.github.io/) (Lior Halphon), `sameboy.dll` | reading Super Game Boy palette tables at translation time; Game Boy Color compatibility palette table | Expat (MIT) |
| NgpCraft NGPC emulator core `ngpc_core.dll`, with a BIOS replacement written from scratch | playing the translated program during the conversion; contains no SNK code | MIT |
| mingw-w64 `libwinpthread-1.dll` | dependency of `sameboy.dll` | MIT and BSD-3-Clause |
| Python, Tk (via PyInstaller) | runtime of the executable | PSF, Tcl/Tk licences |
