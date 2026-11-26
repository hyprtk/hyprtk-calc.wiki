# Usage

```sh
hyprtk-calc                 # the window
hyprtk-calc "2 + 2 * 3"     # 8
hyprtk-calc -p 20 "1/3"     # 0.33333333333333333333
hyprtk-calc -a rad "sin(pi/2)"
hyprtk-calc -b 16 "255"     # 0xFF
hyprtk-calc --all-bases 255 # the four-base readout
echo "sqrt(2)" | hyprtk-calc -
hyprtk-calc --json "1/4"    # {"ok": true, "expression": "1/4", "result": "0.25", …}
hyprtk-calc --history
```

A bare argument is an expression, so the same binary is both the GUI and the
shell calculator; `-` reads expressions from stdin, one per line. A bare
`hyprtk-calc` always opens the window — a desktop launcher has no tty, so
guessing from stdin would make it exit instantly. Exit status is 1 on a
calculation error.

#### Expression syntax

| Syntax | Meaning |
|---|---|
| `^` or `**` | power, right associative (`2^3^2` = 512) |
| `!` | factorial (`5!` = 120, `3!!` = 720) |
| `%` | percent of one: `50%` = 0.5, `200 * 15%` = 30 |
| `x xor y`, `x & y`, `x \| y`, `~x` | bitwise, integers only |
| `x << n`, `x >> n` | shifts |
| `0x1f`, `0b1010`, `0o17`, `1_000` | literals |
| `2pi`, `3(4+5)`, `2 sin(30)` | implicit multiplication |
| `sin 30`, `sqrt 9`, `√9` | one-argument call without parentheses |
| `pi`, `e`, `tau`, `phi`, `ans` | constants and the last answer |
| `deg(x)`, `rad(x)` | explicit angle conversion |

`%` is a unit, not a magic operator: `100 + 10%` is `100.1`, not `110`. That is
the Qalculate!/SpeedCrunch reading, and it keeps `+` meaning one thing.

Transcendental functions (`sin`, `ln`, `exp`, …) run in double precision and are
then rounded to your display precision; everything else is exact decimal for as
many digits as you ask for.

#### Keyboard

| Key | Action |
|---|---|
| `Enter` | commit to history, fix the result |
| `Esc` | clear |
| `↑` / `↓` | previous / next history entry |
| `Ctrl+C` | copy the result (when nothing is selected) |
| `Ctrl+L` | clear |
| `Ctrl+H` | history drawer |
| `Ctrl+,` | settings |

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-calc)
