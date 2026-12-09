# Architecture

ChaosCraft is a Windows-only Python 3.11+ application with a **PySide6** UI.

## Layers

```
ui  →  services  →  domain / io
```

Reverse imports are forbidden.

- **`domain/`** — pure logic, no I/O: item parsing, affix matching, stop conditions
  (`craft_logic.py`, `item_parser.py`, `models.py`).
- **`io/`** — platform input/output: mouse/keyboard (`input_controller.py`), clipboard
  (`clipboard_reader.py`), window focus (`window_focus.py`), delays (`interval.py`).
- **`services/`** — long-running orchestration (`crafting_service.py`, `sound_service.py`).
- **`ui/`** — PySide6 widgets and theming (`main_window.py`, `theme.py`, `cell_calibrator.py`).
- **`data/`** — the affix database load/update (`loader.py`, `updater.py`).

## Conventions

- No `print()` — only `logging.getLogger(__name__)`.
- Strict typing; `mypy --strict` for `domain/`.
- `ruff check .` and `pytest` must pass.
- No `time.sleep()` in `domain/` (only `io/` and `services/`).
- Input: `pydirectinput` for game clicks/keys, `keyboard` only for the stop hotkey.

See [[Crafting Loop]] for how the layers come together at runtime.
