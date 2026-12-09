# ArtieWorkbench

Graphical interface for configuring and controlling an Artie.

Artie Workbench is the application most people use to set up, deploy to, and drive
an Artie robot. It uses Artie Tool underneath.

Artie Workbench isn't on PyPI yet, so install Artie Tool from source first (keep its clone:
Artie Tool is installed from it in editable mode), then Workbench:

```bash
git clone https://github.com/ArtieBots/ArtieTool.git
cd ArtieTool
pip install -r requirements.txt     # Artie Tool, plus the ArDK libraries it needs
pip install git+https://github.com/ArtieBots/ArtieWorkbench.git
artie-workbench
```

Licensed MIT - see [LICENSE](https://github.com/ArtieBots/ArtieWorkbench/blob/main/LICENSE), like the rest of the Artie
ecosystem (except the Yocto builds, which are a cesspool of licensing). It uses Qt through
PySide6, which is LGPL-3.0 and is installed as an ordinary dependency, not bundled.

## About Artie

The Artie Project is an open source developmental robotics platform, research effort, and reference robot.
The documentation, the getting started guide, and the architecture overview live in the main
repository: https://github.com/ArtieBots/Artie
