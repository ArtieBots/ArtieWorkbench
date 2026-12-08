# Artie Workbench Requirements

[Back to Artie Workbench Contributions](../contributing/artie-workbench-contributions.md) | [All requirements](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/README.md)

Terms such as *Artie instance* are defined in the [glossary](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/README.md#glossary).

## Artie Workbench

Artie Workbench is a graphical user interface (GUI) application for administering Arties. It is meant to be the main tool that an end user will work with during an experiment.

| ID | Name | Description | Milestone |
| :---: | :---: | ----- | :---: |
| W1 | Multiple Artie support | A single installed Artie Workbench must allow a user to administer multiple Arties (though not necessarily at the same time). | Aardvark |
| W2 | Installation by means of pip | Artie Workbench must be installable by Python’s pip. | Aardvark |
| W3 | GUI | Artie Workbench must be a graphical user interface. | Aardvark |
| W4 | Settings | Artie Workbench must provide a settings menu for configurable items. | Aardvark |
| W5 | Installing/Uninstalling | Artie Workbench must provide an interactive wizard for installing/uninstalling Arties. | Aardvark |
| W6 | Deploying Helm Charts | Artie Workbench must provide an interactive wizard for deploying Helm Charts. | Aardvark |
| W7 | Deploying Yocto Image Updates | Artie Workbench must provide an interactive wizard for deploying Yocto image updates. | Aardvark |
| W8 | Status | Artie Workbench must provide a graphical interface for inspecting the status of: nodes, Kubernetes pods, MCUs, actuators, and sensors. | Aardvark |
| W9 | Teleop | Artie Workbench must provide a graphical interface for controlling Artie by means of telop mode. | Aardvark |
| W10 | Logs | Artie Workbench must provide a means to livestream any/all logs that are being ingested by the logging service. Additionally, Artie Workbench must provide a means to query logs based on timestamp, log level, and contents. | Aardvark |
| W11 | Metrics | Artie Workbench must provide a means to query and display metrics that have been collected by the metrics service. | Aardvark |
| W12 | Sensors | Artie Workbench must provide a graphical representation of sensor data, including audio and video. It must be possible to queue up stored sensor data for viewing as well as to live stream it. | Aardvark |
| W13 | Experiment | Artie Workbench must provide a graphical user interface to deploy, control, and export an experiment (see [Artie Tool TE1 through TE3](https://github.com/ArtieBots/ArtieTool/blob/main/docs/requirements/artie-tool-requirements.md), and experiments as defined in [ArtieExperiments](https://github.com/ArtieBots/ArtieExperiments/blob/main/docs/specifications/Experiments.md)). | Aardvark |

[Back to Artie Workbench Contributions](../contributing/artie-workbench-contributions.md) | [All requirements](https://github.com/ArtieBots/Artie/blob/main/docs/requirements/README.md)
