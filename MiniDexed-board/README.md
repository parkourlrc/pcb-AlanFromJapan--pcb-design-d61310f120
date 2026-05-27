# MiniDexed - Single-side home made PCB

Upstream project: https://github.com/probonopd/MiniDexed

Page on my website : https://electrogeek.cc/portable%20synthesizer.html

**MiniDexed** is a wonderful project to make music with a Raspi (even Zero or 1) and a cheap USB music keyboard. I made one and so happy to.

A friend of mine wanted one, and I make my PCB at home with laser and etching, so I made this single sided board:
- Doable at home : single-sided, fat 0.8mm traces, large exclusions between traces
- Simple: tried to limit the number of "top copper" == wires to be added
- Could even be a started project for a beginner with an iron and a few components

## Bill of Materials
*see Hardware page on the project wiki https://github.com/probonopd/MiniDexed/wiki/Hardware*

- Raspi
- LCD1602 with parallel input (not I2C) or clone
- KY-040 rotary encoder on its PCB
- 2x non-polarized 10~100nF caps (optional but recommended in my experience)
- 2.2k resistor
- BEWARE: for the **header**, you should use **Male Straight SMD** connector, because there is no copper on the top side! (remember, single sided board)
