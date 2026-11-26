# Architecture

```
hyprtk_calc/
  number.py      Decimal literals, formatting, grouping, base conversion
  evaluator.py   tokenizer, precedence parser, functions, Context
  history.py     append-only JSONL history
  settings.py    ~/.config/hyprtk-calc/config.json
  palette.py     pywal/bar theme -> UI tokens
  bridge.py      the QML facade
  cli.py         the shell calculator
  app.py         QGuiApplication + QML engine
  qml/           Main.qml, Keypad.qml, components/, theme/
```

Python owns numbers and storage, QML owns chrome. `Bridge` is the only object
crossing the boundary. Full design notes and measurements:
[RESEARCH.md](RESEARCH.md) · [PLAN.md](https://github.com/hyprtk/hyprtk-calc/blob/main/PLAN.md).

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-calc)
