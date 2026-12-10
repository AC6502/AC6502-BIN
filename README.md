AC6502-BIN
==========

A template for writing raw machine code in assembly language for the AC6502 family of homebrew 65C02 computers. Put
your code in `Binary.asm` and run `make`: you get a binary that loads at `$0800` and starts at its first byte, with no
BASIC in the way.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/crossdev/templates)** · **[Use this template](#use-this-template)**

## What it makes

A `.bin` file: pure machine code from its very first byte, loaded into RAM at `$0800`, and that first byte is the
entry point. Unlike a `.prg` from [AC6502-PRG](https://github.com/AC6502/AC6502-PRG), it has no BASIC line at the
front for `RUN` to find. You start it with `SYS 2048` from BASIC, `800R` from Wozmon, or `G 0800` or `J 0800` from the
Monitor on BIOS 1.x.

That makes it the template for a program that takes the machine over, a routine you call with `SYS`, or anything you
want to paste in over serial through Wozmon, which can't load a `.prg`. You have 30 KB (`$0800–$7FFF`) for code and
data.

The template builds two ways from the same source: `make` for any ACE on BIOS 1.x with a TMS9918A, and `make VDP=1`
for an ACE converted to an [AC6502-PICOVDP](https://github.com/AC6502/AC6502-PICOVDP) on BIOS 2.x. See
[Building for the AC6502-PICOVDP](#building-for-the-ac6502-picovdp). BIOS 2.x has no Monitor: the Monitor routes are
1.x only.

## Use this template

1. **Copy it:** click **Use this template** at the top of this page to start your own repository from it, or run `git clone https://github.com/AC6502/AC6502-BIN.git MyBinary`, or download it as a ZIP from the
   **Code** button.
2. **Install the tools:** [cc65](https://cc65.github.io/) (`brew install cc65` on macOS) assembles it. A plain `make`
   also writes a Wozmon file and a CompactFlash image, which need `npm install -g bin2woz cffs-image-tool`; `make
   build` needs cc65 alone. `make run` needs the `6502` command, installed from the
   [AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) app's Settings → Command Line → Install.
3. **Write your program** after the `Start:` label in `Binary.asm`. Keep `Start:` first: the first byte assembled
   lands at `$0800` and is the entry point, so no data may come before it. Choose an ending that matches how you
   start it; [Entering and leaving](docs/reference.md#entering-and-leaving) has the choices. The template ends in
   `RTS`, back to BASIC.
4. **Build it and run it:**

   ```bash
   make            # Binary.bin, with Binary.woz, Binary.lst and Binary.img
   make run        # loads it into the emulator; on BIOS 2.x type SYS 2048 to start it
   make VDP=1      # the same for an AC6502-PICOVDP and BIOS 2.x: Binary-VDP.*
   ```

5. **Run it on the machine:** put `Binary.bin` on the CompactFlash card as `BINARY.BIN` (`Binary.img` is a card
   image that holds it), and type:

   ```
   BLOAD 2048,"BINARY.BIN"
   SYS 2048
   ```

   With no card, `BLOAD 2048` on BIOS 2.x receives it over serial by XMODEM; then `SYS 2048`.

[docs/reference.md](docs/reference.md) has the rest: every make target and what it writes, every way to load and
start a binary, how to end one, the memory layout, and the Kernal routines a binary uses most.

| File | Purpose |
|------|---------|
| `Binary.asm` | Main source — entry point at `$0800`, example code |
| `6502.inc` | System include file for BIOS 1.x and the TMS9918A — Kernal jump table, hardware registers, constants |
| `6502-VDP.inc` | System include file for BIOS 2.x and the AC6502-PICOVDP (identical to AC6502-ASM's) |
| `6502.cfg` | Linker configuration — memory layout for RAM binaries |
| `Makefile` | Build system |

## Building for the AC6502-PICOVDP

`make VDP=1` builds `Binary-VDP.bin` with `6502-VDP.inc` instead of `6502.inc`. `Binary.asm` picks the include with the `VDP` symbol, which the Makefile passes to ca65:

```asm
.ifdef VDP
.include "6502-VDP.inc"
.else
.include "6502.inc"
.endif
```

Start from `6502-VDP.inc` when the binary needs anything BIOS 2.x adds: the PICOVDP's modes, layers, palette and sprites (`VC_*` register names), or the Kernal's VDP entries. A binary built that way needs an ACE converted to an AC6502-PICOVDP, running BIOS 2.0 or later, and **does not run on a TMS9918A**. Its build checks `KernalVersion` at `Start` and, on BIOS 1.x, prints `NEEDS BIOS 2 AND AN AC6502-PICOVDP` and returns.

A binary built with `6502.inc` that only calls the jump table needs no VDP build: it runs on 2.x as it is, launched with `SYS` or Wozmon.

The font is in the card on 2.x: a binary that overwrote the pattern table or changed modes gets the text console back with `InitVideo`, which returns after the next vertical blank.

## When it works

A small program, a demo or a test belongs in [AC6502-ASM](https://github.com/AC6502/AC6502-ASM), in a directory of
its own; the KIM programs there are raw binaries of this shape. A game or an application gets a repository of its
own; add it to [the software list](https://docs.ac6502.org/software/) in the docs.

## Related

- [AC6502-BIOS](https://github.com/AC6502/AC6502-BIOS) — the firmware behind the Kernal jump table: `6502.inc` is its 1.x API, `6502-VDP.inc` its 2.x API
- [AC6502-PRG](https://github.com/AC6502/AC6502-PRG) — the same idea for programs launched from BASIC with `RUN`
- [AC6502-CRT](https://github.com/AC6502/AC6502-CRT) — the same idea for cartridge ROMs and banked Flash Carts
- [AC6502-C](https://github.com/AC6502/AC6502-C) — programs in C, built with cc65
- [cffs](https://github.com/AC6502/AC6502-CFFS) / [bin2woz](https://github.com/acwright/bin2woz) — the tools behind `make cf` and `make woz`

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT License — see [LICENSE](LICENSE).
