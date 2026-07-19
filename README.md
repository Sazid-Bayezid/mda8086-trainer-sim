# MDA-8086 Trainer Kit Simulator

A single-file, browser-based simulator of the **MDA-8086 microprocessor trainer kit** with the **Intel 8255 PPI**. Write 8086 assembly, run it, and watch it drive simulated peripherals exactly as the real board would — LEDs, a seven-segment display, an 8×8 dot matrix, and a 16×2 character LCD.

Built for the CSE-306 microprocessor lab.

## Run it

No install, no build step, no server. Just open **`index.html`** in any modern browser (Chrome, Edge, Firefox), or visit the live page if GitHub Pages is enabled.

## Features

- **Assembler + 8086 core** — an editor with line numbers, Assemble & Run, Step, Stop, Reset, and a speed slider.
- **Instruction set** — `MOV`, `LEA`, `IN`/`OUT`, `INC`/`DEC`, `ADD`/`SUB`/`CMP`, `AND`/`OR`/`XOR`/`NOT`, `SHL`/`SHR`/`ROL`/`ROR`, `JMP`, `LOOP`, conditional jumps, `CALL`/`RET`, `NOP`, `HLT`. Full directive support: `CODE SEGMENT` / `ASSUME` / `ORG` / `EQU` / `DB` / `PROC`/`ENDP` / `END`.
- **8-bit halves alias the 16-bit registers** (writing `CL` changes the low byte of `CX`), plus a zero/carry flags register.
- **Numbers in binary (`10000000B`), hex (`1EH`, `0FFH`), or decimal.**
- **Accurate 8255 wiring** — the control word is decoded, and writes are routed by port address to the correct chip.
- **Persistence-of-vision rendering** — the dot matrix is scanned one row at a time and the eye-integration is simulated, so a correctly-timed row-scan looks steady while a too-long delay visibly flickers. Includes **slow-motion** and **persistence-off** toggles for learning.
- **Live register/port inspector** and an error console with source line numbers.

## Built-in examples

A dropdown loads 17 ready-to-run, fully-commented programs:

| # | Program | # | Program |
|---|---|---|---|
| 1 | One LED on (green) | 10 | Dot matrix: column slides L→R |
| 2 | Blink one LED | 11 | Dot matrix: bar scrolls up |
| 3 | Four LEDs in order (chase) | 12 | Dot matrix: shape scrolls sideways |
| 4 | Upper two, then lower two | 13 | LCD: display text |
| 5 | Seven-segment: digit 7 | 14 | LCD: blinking text |
| 6 | Seven-segment: count 0–9 | 15 | LCD: seamless scrolling text |
| 7 | Dot matrix: three-colour rows | 16 | Seven-seg: count 0–9 and back |
| 8 | Dot matrix: shape by scanning | 17 | LCD: text on both lines |
| 9 | Dot matrix: two-colour picture | | |

## Port map

| Peripheral | PA | PB | PC | CR |
|---|---|---|---|---|
| LEDs + 7-segment | 19H | 1BH | 1DH | 1FH |
| Dot matrix | 18H | 1AH | 1CH | 1EH |
| LCD | IR = 00H | DR = 04H | status = 02H | |

Polarity: LEDs (Port B) — `1` lights. Seven-segment (Port A) — `0` lights. Matrix rows (PA green, PB red) — `0` enables. Matrix columns (PC) — `1` enables. Control word `10000000B` = mode 0, all ports output.
