# Dendy Shelf · Super Game VCD 300

A browser-based NES / Dendy emulator, built to play the games from the **Super Game VCD 300** disc again.

**Live site:** https://doncruze.github.io/DVD_GAMES/

## What was that disc?

In the 2000s, street stalls sold "Super Game VCD 300" discs. You put one in a regular DVD player, picked up the remote or a joystick, and got a menu of 300 NES (Dendy) games on the TV. No computer, no console.

How it works inside (reverse-engineered from an ISO image of the disc):

- The games are not video. They are programs for the DVD player's own CPU (MIPS). The disc label is `NES_DISC V1`.
- The `NEWROM` folder holds `G001.BIN` … `G300.BIN`. Each file has three parts: a small NES emulator for the player, then the game itself (PRG + CHR), then an on-screen font.
- Out of the 300 menu entries there are only **150 unique games**; each one appears twice.
- Almost all games use simple boards: NROM, CNROM, UNROM. Battle City, Contra, Bomberman, Galaga, Pac-Man, Donkey Kong, Ice Climber, TwinBee, Gradius, Rockman, Arkanoid, Spelunker, Tiger-Heli and more.
- In about two thirds of the games, the disc maker replaced idle wait loops with non-standard opcode "hooks" so the player's weak CPU could keep up. On normal emulators those games hang, so during extraction these spots were restored to regular 6502 instructions.
- The picture menu was stored on the disc as video (VCD). Those sectors don't survive in a 2048-byte ISO image, so the original menu is lost.

## How to use

1. Open the site.
2. Drag a zip archive of `.nes` files (or individual `.nes` files) onto the TV screen.
3. Pick a game from the shelf on the right.

The archive is stored in your browser (IndexedDB) and never uploaded anywhere. Next time the shelf loads by itself.

**Controls:** arrow keys — D-pad, `X` — A, `Z` — B, `Enter` — Start, `Shift` — Select, `P` — pause, `F2` / `F4` — save / load state. Gamepads are detected automatically; on phones an on-screen pad appears.

**Also:** search, favorites (right-click a game), save states anywhere, a mirroring toggle for games whose background tears while scrolling, fullscreen.

## Note

This repository contains **no games**, only the emulator. ROMs belong to their copyright holders; use dumps from your own disc or cartridges.

## Tech

A single `index.html`, no build step. Emulation by [jsnes](https://github.com/bfirsh/jsnes) 1.2.1. ZIP files are unpacked with the browser's built-in `DecompressionStream`, no libraries.
