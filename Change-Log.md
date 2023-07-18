# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a
Changelog](https://keepachangelog.com/en/1.0.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.9.3](https://github.com/michaelmell/moma/compare/v0.9.2...v0.9.3) - 2023-06-01

### Changed

-   Add parameter `MAXIMUM_DOWNWARD_MOVEMENT` which sets the maximum
    allowed downward movement for cells. Default value \[pixel\]: 50

## [0.9.2](https://github.com/michaelmell/moma/compare/v0.9.1...v0.9.2) - 2023-05-26

### Changed

-   Add basic logging of user interactions.

## [0.9.1](https://github.com/michaelmell/moma/compare/v0.9.0-alpha6...v0.9.1) - 2023-05-02

### Changed

-   Fix crashing issue exporting cell area using the probability map.

## [0.9.0-alpha6](https://github.com/michaelmell/moma/compare/v0.8.0...v0.9.0-alpha6) - 2023-01-21

### Added

-   Add filtering of assignments based on the intensity of the target
    components using the image background intensity. This feature is
    controlled by the setting values
    `FEATURE_FLAG_FLUORESCENCE_ASSIGNMENT_FILTERING`,
    `FEATURE_FLUORESCENCE_ASSIGNMENT_FILTERING_CHANNEL_NUMBER` and
    `FEATURE_FLUORESCENCE_ASSIGNMENT_FILTERING_SIGMA_FACTOR`.
-   Add functionality to select a range of hypotheses that have
    assignments between them and modify that selection. Current
    functionality is:
    -   Selecting hypotheses:
        -   Ctrl + LeftClick: Set first hypothesis of the selection
            range.
        -   Ctrl + RightClick: Set last hypothesis of the selection
            range.
        -   ESC: Deselect currently selected hypotheses.
    -   Modifying hypotheses:
        -   Ctrl + F: Force currently active assignments between
            selected hypotheses. This helps avoid changes to a correctly
            tracked lineage, when performing further modification on the
            same time-steps later on.
        -   Ctrl + M: Force mapping-assignments between selected
            hypotheses. This will force the currently active
            mapping-assignments and replace active division assignments
            with forced mapping-assignments.
        -   Ctrl + Shift + D: Force-ignore all division assignments that
            start from selected hypotheses.
        -   Ctrl + I: Force-ignore selected hypotheses.
        -   Ctrl + R: Remove all constraints on the selected hypotheses
            and the assignments between them.
-   The user-selection for the checkbox "Run optimization on change" is
    now persisted to `GUI_OPTIMIZE_ON_ILP_CHANGE` in `mm.properties`.

### Changed

-   Label-Editor is now opened using Ctrl+Shift+RightClick (previously
    it was Ctrl+LeftClick).

## [0.8.0](https://github.com/michaelmell/moma/compare/v0.7.0...v0.8.0) - 2022-11-04

### Added

-   Rework formulation and calculation of crossing-constraint.

## [0.7.0](https://github.com/michaelmell/moma/compare/v0.6.0...v0.7.0) - 2022-10-28

### Added

-   Add crossing-constraints to the optimization problem, which make it
-   impossible for assignments to cross each other. This feature can be
    turned off in `mm.properties` by setting
    `FEATURE_FLAG_CROSSING_CONSTRAINTS=0`. It is on by default.
-   Add feature flag `FEATURE_FLAG_MIGRATION_COSTS` in `mm.properties`
    flag to enable/disable the migration cost. Disable it by default,
    because we do not need them anymore thanks to crossing-constraints.

## [0.6.0](https://github.com/michaelmell/moma/compare/v0.5.1...v0.6.0) - 2022-10-25

### Added

-   Add saving/loading of probability maps.
-   Add saving/loading of curation states using storage of Gurobi model.
-   Add saving/loading of component trees.
-   Add ability to save/load previously optimized/curated GLs.

### Changed

-   Add setting `GUROBI_TIME_LIMIT_DURING_CURATION`, which is used
    during interactive curation. This can be set to a smaller value than
    `GUROBI_TIME_LIMIT` to enable more responsiveness during curation.
-   Behavior of the optimization range was changed: Changing the slider
    for the end of the optimization range does not reset any curations
    made after the end of the optimization range. Previously, any
    changes that were made after the end of the optimization range would
    be lost.

### Removed

-   Remove setting `GUROBI_MAX_OPTIMALITY_GAP`, which was used to ensure
    that the ILP solution converged at least to the set value. But this
    confused users, when optimization took much longer than the timeout
    set by the user in some GLs.

## [0.5.1](https://github.com/michaelmell/moma/compare/v0.5.0...v0.5.1) - 2022-06-07

### Fixed

-   Fix issue with cell masks not being stored to
    `ExportedCellMasks__*.tif`, when the cell track contains only one
    cell.
-   Fix issue with end of tracking identifier not being output to the
    CSV file during export.

## 0.1.2

### Added

-   add usage of oriented bounding box with minimal area for measuring
    cell-length. The corresponding parameters in the CSV output are:
    -   oriented_bbox_center_x\_px: x coordinate of center of the
        oriented bounding-box
    -   oriented_bbox_center_y\_px: y coordinate of center of the
        oriented bounding-box
    -   oriented_bbox_width_px: width of oriented bounding-box
    -   oriented_bbox_length_px: length of oriented bounding-box
    -   oriented_bbox_orientation_angle_rad: angle of oriented
        bounding-box; this is the polar angle measured relative to the
        x-axis and in direction of the positive y-axis. Note that in our
        measurement/images the positive y-direction points downward, so
        an angle of PI/2 points vertically downwards.

## 0.1.1

### Added

-   add parameter THRESHOLD_FOR_COMPONENT_SPLITTING:
    -   this parameter is used in controlling the generation of
        components. Segments in the probability map that do not fall
        below this value will be not be split. This avoids
        over-segmentatation, which can lead to very large optimization
        problems (with many assignments) in particular for measurements
        with many filamenting cells. This in turn can make optimization
        very slow.
    -   Setting this value too low will remove child-segments/components
        that are needed for correct tracking.
    -   Setting this value too high will result many unnecessary
        components. This can increase optimization time.
-   add parameter ASSIGNMENT_COST_CUTOFF:
    -   this parameter is used in controlling the assignment-generation.
        Assignments with associated cost above this cutoff will not be
        considered/added to the linear optimization problem.
    -   Setting this value too low results in missing, but required
        assignments.
    -   Setting this value too high results will result in many
        unnecessary/non-physical assignments and unnecessarily large
        optimization problems, which can increase optimization time.

  

  
