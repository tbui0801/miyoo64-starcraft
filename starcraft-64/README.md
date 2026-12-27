# StarCraft 64 for the Miyoo Mini (Plus)

A native port of StarCraft 64 (USA) to the Miyoo Mini family, built on the miyoo64 handheld runtime. The game code is
statically recompiled from the player's own ROM with N64Recomp; **no game code or data is in this repository**. You
need your own legal dump of StarCraft 64 (USA), SHA-1 `a36d91b5aac7bb95df0d7de5f9814f5270e25c2b`.

Status: early. Boots, menus and missions render, the D-pad drives the cursor, about 30 fps in play on a Mini Plus.

## What is here

- `tools/sc64_gen.py`, `tools/sc64_hle.txt`: drive N64Recomp with StarCraft64-recomp's recipe and generate the
  section, stub and HLE tables the runtime links against (output goes to a private build folder, never here).
- `hh/`: the handheld runtime (libultra as coroutine threads, devices, FlashRAM, audio, SDL 1.2 present, the Miyoo
  kit) adapted for StarCraft 64.
- `hh/gfx/sc64_s2dex.c`: a C port of StarCraft64-recomp's S2DEX2 renderer, with fast paths and a two-core row split
  for the Mini's Cortex-A7s.
- `miyoo/`: packaging (`game.json`, launchers) and original cover art.

## Building (outline)

1. Clone [n0madic/StarCraft64-recomp](https://github.com/n0madic/StarCraft64-recomp) and build its pinned N64Recomp.
2. `python3 starcraft-64/tools/sc64_gen.py <StarCraft64-recomp>/recipe/ntsc-u <your rom> <build>/gen <abs path to N64Recomp>`
3. `make -f starcraft-64/hh/Makefile.handheld GEN=<build>/gen PLAT=miyoo BUILD_DIR=<build>/hh-miyoo`
   (Miyoo Mini toolchain at `/opt/miyoomini-toolchain`; `PLAT=pc` builds a headless x86 test binary).
4. `python3 starcraft-64/miyoo/tools/miyoo_pack.py starcraft-64/miyoo/game.json --build <dir with starcraft64> -o out.zip`
   and unzip onto the SD card root; put your ROM at `App/StarCraft64/rom.z64`.

## Controls

D-pad: cursor (the stick, speeding up while held) · SELECT + D-pad: N64 D-pad · A select · B cancel ·
X C-up · Y C-down · R2 C-right · L1 L · R1 R · L2 Z · START start · MENU the port's menu.

## Credits and licences

- [miyoo64](https://github.com/mr-finster/miyoo64) (MIT): the handheld runtime this is built on.
- [StarCraft64-recomp](https://github.com/n0madic/StarCraft64-recomp) (MIT): the recompilation recipe and the S2DEX2
  renderer `hh/gfx/sc64_s2dex.c` is ported from (attribution kept in the file).
- [N64Recomp](https://github.com/N64Recomp/N64Recomp) (MIT).

StarCraft is a trademark of Blizzard Entertainment; this project is not affiliated with or endorsed by Blizzard or
Nintendo. The cover art in `miyoo/art` is original.
