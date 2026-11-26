<p align="center"><img src="banner.png" alt="hyprtk-calc — part of the hyprtk suite" width="100%" /></p>

# hyprtk-calc

**Part of the hyprtk suite** · version **0.1.2** · [repository ↗](https://github.com/hyprtk/hyprtk-calc) · [changelog ↗](https://github.com/hyprtk/hyprtk-calc/blob/main/CHANGELOG.md)


A small, exact, theme-aware calculator for the hyprtk desktop — Qt Quick/QML on
the front, Python `decimal` underneath. It opens from a keybinding in a fraction
of a second, evaluates while you type, and `0.1 + 0.2` is `0.3`.


![basic mode](basic.png)
![scientific mode](scientific.png)
![programmer mode](programmer.png)

## Why another calculator

The suite already has GNOME Calculator or Qalculate! one package install away.
Neither looks like the desktop, neither ships a Symbols Nerd Font keypad, and
neither can be extended with the suite's own QML. hyprtk-calc is ~2,000 lines,
depends on nothing beyond PySide6 (already a suite dependency) and the Python
standard library, follows the wallpaper, and is honest about its numbers:

- **Exact decimal arithmetic.** `0.1 + 0.2 = 0.3`, `1/3` to as many digits as
  you ask for, no `0.30000000000000004`. The survey and the measurements are in
  [RESEARCH.md](RESEARCH.md).
- **A real parser, not `eval`.** Hand-written tokenizer and precedence parser,
  so literals stay `Decimal`, implicit multiplication works (`2pi`, `3(4+5)`),
  and pasted text cannot execute anything.
- **One expression, two ways to enter it.** Type it, tap it, or mix: the keypad
  inserts at the cursor, so `sin(` + `30` + `)` is the same expression either
  way.

## Features

**Numbers**
- `decimal.Decimal` throughout; 12 significant digits by default, 3–60 in settings
- `+ − × ÷ ^ ! %`, parentheses, unary sign, right-associative `^`
- Implicit multiplication: `2pi`, `3(4+5)`, `(2)(3)`, `2 sin(30)`
- Bitwise: `& | xor ~ << >>`, `0x`/`0b`/`0o` literals, `1_000_000`
- 40 functions: trig and hyperbolic (angle-aware), `ln`/`log`/`log2`, roots,
  `round`/`floor`/`ceil`, `gcd`/`lcm`, `ncr`/`npr`, `min`/`max`/`sign`, `hypot`
- Constants `pi`, `e`, `tau`, `phi`, `ans`, and named variables

**Window**
- Live result while typing (`Enter` commits, `Esc` clears)
- Basic / Scientific / Programmer keypads
- Programmer readout of the result in HEX, DEC, OCT and BIN — click one to copy
- History drawer: persisted, deduplicated, click to recall, `↑`/`↓` to walk
- Settings sheet: precision, angle unit, digit grouping, keypad, live result,
  always-on-top
- Right-click free, keyboard-first, `Ctrl+C` copies the result

**Suite**
- Palette resolved from the same pywal/bar source as the bar, editor, file
  manager and terminal; a wallpaper change repaints the app
- Symbols Nerd Font chrome, v09 suite icon, `hyprtk-calc.desktop`
- A shell mode in the same binary, so `hyprtk-calc "2+2"` is a calculator too

## Install

```sh
./install.sh                # user install: ~/.local/share/hyprtk-calc
./install.sh --system       # /usr/local, all users (the live ISO does this)
./install.sh --uninstall
```

PySide6 comes from the distro. Debian/Ubuntu package it without the QML
bindings, so the installer falls back to a private venv under the payload
directory — the same pattern the editor and the suite's GUI tools use.

## In this wiki

- **[Architecture](Architecture)**
- **[Usage](Usage)**

---

Install instructions are in the [repository README ↗](https://github.com/hyprtk/hyprtk-calc#install); the wiki keeps the longer-form notes.
