# Packaging

The app is distributed as a portable Windows exe via **PyInstaller**.

## Build

- `scripts/build.bat` runs `pyinstaller chaoscraft.spec --clean --noconfirm`, output in
  `dist/ChaosCraft/`.
- `chaoscraft.spec` does **not** bundle all of PySide6 — it filters unused Qt modules (Qml,
  Quick, Pdf, opengl32sw) to keep the build small.
- The affix JSONs are copied next to the exe so the app can update its database on disk.

## Frozen vs source paths

`config.py` distinguishes `sys.frozen` (exe) from source; in frozen mode, data lives next to
`ChaosCraft.exe`.

## Gotchas

- Close a running `ChaosCraft.exe` before rebuilding, or PyInstaller hits `PermissionError`
  on locked DLLs.
- Antivirus may flag the PyInstaller exe — add it to exclusions.

See [[Release Process]] for CI automation.
