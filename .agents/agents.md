# ArtieWorkbench - Agent Guidelines

## Overview

`ArtieWorkbench` provides a graphical user interface for configuring, deploying, and operating an Artie Framework robot.
It builds on top of `ArtieTool` and offers experiment‑management, status monitoring and tele‑operation panels.

## Main Modules

- `artieworkbench/gui/` - Qt widgets, windows and utilities.
- `artieworkbench/comms/` - abstraction over the Artie services (serial, RPC).
- `artieworkbench/model/` - settings and persistent configuration.
- `artieworkbench/util/` - logging, error handling and helper functions.

## Typical Workflow

1. Install from source (not on PyPI yet), as the README shows, followed by `artie-workbench` to launch the GUI.
2. Use the **Deploy** tab to run `artie-tool workspace sync` and `artie-tool deploy ...`.
3. Use the **Experiment** tab to start/stop experiments and view logs.
4. Use the **Hardware** tab for low‑level control (servos, LEDs, etc.).

## Development

- UI is built with Qt 6 through PySide6 (not PyQt, whose GPL licence would not fit Workbench's
  MIT licence; PySide6's LGPL does). Use `QtCore.Signal` / `QtCore.Slot`, and never touch widgets from a non-GUI thread:
  emit a signal instead. Follow the Qt style guidelines.
- Keep GUI logic separate from communication logic; UI classes should call `artieworkbench/comms/*`.
- Add unit tests for non‑GUI logic in `artieworkbench/util/` and `artieworkbench/model/`.

## Contribution Guidelines

- Update `docs/contributing/artie-workbench-contributions.md` for any new feature.
- Ensure new widgets are added to the appropriate window layout.
- Maintain compatibility with the same Python version as `ArtieTool`.
- Releases reach PyPI only through CI: push a tag `v<version>` matching `VERSION`. See
  https://github.com/ArtieBots/ArDK/blob/main/docs/contributing/publishing-to-pypi.md. Never upload by hand.
