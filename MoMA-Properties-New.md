## Introduction

This page explains how to configure MoMA.

The mm.properties config file

MoMA settings are stored within a single configuration file. By default MoMA uses the configuration file located at:

```sh
$HOME/.moma/mm.properties
```

This file will be used, when the user does not specify a configuration file, e.g. when running:

```sh
moma -i /path/to/input/image.tiff
```

Users can specify a specific configuration file using the option `-p CONFIG_FILE`:

```sh
moma -p /path/to/other/mm.properties -i /path/to/input/image.tiff
```

## Obtaining the mm.properties file used for an analysis

In general, it is advisable to create a configuration file specifically for your analysis and to use it with the option `-o`. This ensures that you are using the correct setting for your analysis and also allows you to keep a copy of mm.properties for later reference and to continue the analysis, if needed.

Furthermore, MoMA creates a copy of the `mm.properties` file in the export folder during export. This copy is used, when reloading the curation state of a GL, and can also be used to continue the analysis of the experiment or similar data.

## Explanation of individual settings

This section explains the setting in `mm.properties` in detail. The settings can be categorized into settings that affect:

* the graphical user interface (GUI)
* the generation of components/segmentation
* the optimization of the tracking problem
* the export of results

### Graphical user interface settings

#### `GUI_NUMBER_OF_SHOWN_TIMESTEPS`

* This setting controls the number of time-steps that are shown next to each other in the MoMA GUI.
* The optimal value will depend on the resolution of your screen. As rule of thumb:
  * with `1920x1080` screen resolution: `23`
  * with `2560x1440` screen resolution: `27`
* This screenshot compares the GUI with 13 vs. 27 time-steps:
  |Screenshot of GUI with 13 time-steps at resolution 1920x1080|Screenshot of GUI with 27 time-steps at resolution 1920x1080|
  |---|---|
  |![Screenshot of GUI with 13 time-steps at resolution 1920x1080](images/moma_gui/GUI_NUMBER_OF_SHOWN_TIMESTEPS__13.png "Screenshot of GUI with 13 time-steps at resolution 1920x1080")|![Screenshot of GUI with 27 time-steps at resolution 1920x1080](images/moma_gui/GUI_NUMBER_OF_SHOWN_TIMESTEPS__27.png "Screenshot of GUI with 27 time-steps at resolution 1920x1080")|

#### `GUI_OPTIMIZE_ON_ILP_CHANGE`

* This setting affects the optimization behavior, when modifications are made to the tracking (e.g. assignments or components are forced or ignored, etc.).
* Options:
  * `GUI_OPTIMIZE_ON_ILP_CHANGE=1`: The optimization will run for every change done by the user.
  * `GUI_OPTIMIZE_ON_ILP_CHANGE=0`: The optimization will only run, when the user clicks the `Optimize` button or hits the shortcut key `o`.
* This setting can be modified in the GUI and changes are stored in `mm.properties`:
  | Setting `GUI_OPTIMIZE_ON_ILP_CHANGE=0` from within the GUI | Setting `GUI_OPTIMIZE_ON_ILP_CHANGE=1` from within the GUI |
  |---|---|
  |!["images/moma_gui/GUI_OPTIMIZE_ON_ILP_CHANGE__FALSE.png"](images/moma_gui/GUI_OPTIMIZE_ON_ILP_CHANGE__FALSE.png) | ![images/moma_gui/GUI_OPTIMIZE_ON_ILP_CHANGE__TRUE](images/moma_gui/GUI_OPTIMIZE_ON_ILP_CHANGE__TRUE.png)|

#### `GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY`

* This setting controls, if the export functionality for exporting ground-truth masks is shown in the GUI. When this setting is enabled, the GUI will look like this:
* Options:
  | `GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY=0` hides checkboxes to select frames for ground-truth export | Setting `GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY=1` shows checkboxes to select frames for ground-truth export (see the 3 checkboxes with green outline) |
  |---|---|
  |!["images/moma_gui/GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY__FALSE.png"](images/moma_gui/GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY__FALSE.png) | !["images/moma_gui/GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY__FALSE.png"](images/moma_gui/GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY__TRUE.png)|

### OLD EXPLANATION

Explanation:

* graphical user interface:
  * GUI_NUMBER_OF_SHOWN_TIMESTEPS []
  * GUI_OPTIMIZE_ON_ILP_CHANGE: Controls if optimization will be performed on each user-modification during curation.
* GUROBI_TIME_LIMIT: Time limit for the tracking optimization.
* EXPORT_ASSIGNMENT_COSTS: Controls if assignment costs should be exported. This is a developer option and should not be modified.
* THRESHOLD_FOR_COMPONENT_SPLITTING: Sets an upper threshold for component generation. Pixel probabilities above this threshold will be set to 1. Reducing this below 1 can avoid the generation of spurious child components and thus reduce the depth of the component tree, which is particularly useful for dataset with filamenting cells. However, setting this value too low can create issues, when correct child components are not generated. A good initial value is >0.99 when using this option.
* SPINE_MEASUREMENT_POSITION_AVERAGING_MINIMUM_WINDOWSIZE: Minimum windows size for the window averaging the medial line positions in the calculation of the spine-length measurement.
* SPINE_MEASUREMENT_POSITION_AVERAGING_MAXIMUM_WINDOWSIZE: Maximum windows size for the window averaging the medial line positions in the calculation of the spine-length measurement.
* SPINE_MEASUREMENT_MEDIALLINE_OFFSET_FROM_CONTOUR_ENDS: Minimal distance between the end of the medial line and the cell contour at either end of the cell.
* THRESHOLD_FOR_COMPONENT_GENERATION [0.5; DO NOT CHANGE]: The threshold that is used to generate components.  This value should not be changed from the default of .5, because it affects the measured cell-area/-size.
* MAXIMUM_DOWNWARD_MOVEMENT: (added in version v0.9.3) This parameter sets by how many pixel a cell is allowed to move downwards. Assignments with a position difference larger than this (between source and target) will not be considered. The unit pixels. If the parameter is not set in the config-file, it will default to 50.