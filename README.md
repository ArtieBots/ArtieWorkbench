# ArtieWorkbench

Graphical interface for configuring and controlling an Artie.

Artie Workbench is the application most people use to set up, deploy to, and drive
an Artie. It uses Artie Tool underneath.

```bash
pip install artieworkbench
artie-workbench
```

Licensed LGPL-3.0-or-later - see [License](./License). The rest of the Artie ecosystem
is MIT.

## About Artie

Artie is an open source developmental robotics platform. The documentation,
the getting started guide and the architecture overview live in the main
repository: https://github.com/ArtieBots/Artie

This repository was split out of that one; its history is preserved.

---

This folder contains the code for the Workbench application, which is what users will typically
interact with to control Artie, set up experiments, collect results, monitor statuses, etc.
It shares its code with ArtieTool, but provides a graphical user interface as opposed to ArtieTool's
much less friendly command line interface.

TODO: Write the design document for Workbench, similar to the one for ArtieTool.
