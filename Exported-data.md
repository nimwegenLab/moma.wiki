# Exported data

This page gives an overview of the files that MoMA writes for each growth-lane (GL) and points to the pages that describe them in detail.

- [Output folders](#output-folders)
- [Export data folder (export_data__*)](#export-data-folder-export_data__)
  - [CellStats__*.csv](#cellstats__csv)
  - [CellMasks__*.tif](#cellmasks__tif)
  - [CellTracksOverview__*.html](#celltracksoverview__html)
  - [CellTracks__*.csv](#celltracks__csv)
  - [GroundTruthFrames__*.csv](#groundtruthframes__csv)
- [Track data folder (track_data__*)](#track-data-folder-track_data__)
- [Backup folders (*__BKP_*)](#backup-folders-__bkp_)

## Output folders

For each processed GL, MoMA creates two output folders. They are located in the folder passed with the option `-o`/`-outfolder`, or, when using the option `-a`/`-analysis <analysis name>` (as done by [batch processing](MoMA-tutorial-batch-processing)), in a folder `<analysis name>` next to the input TIFF file:

| Folder | Content | Intended for |
| --- | --- | --- |
| `export_data__<analysis name>` | measurements, cell masks and an overview of the tracking | downstream analysis |
| `track_data__<analysis name>` | internal state of the tracking (probability maps, curation state, optimization files, logs) | reloading and continuing the curation of a GL; debugging |

The files in `export_data__*` are only written when the tracking result is exported, i.e. when clicking the `Export` button in the GUI, or when running the `-export` step of batch processing.

This is an example of the folder of an analysis called `260910_analysis` for the GL `260903-059_1_MMStack__Pos5_GL3` (350 frames, tracked, curated and exported with batch processing):

```
260910_analysis
├── export_data__260910_analysis
│   ├── CellMasks__260903-059_1_MMStack__Pos5_GL3.tif
│   ├── CellStats__260903-059_1_MMStack__Pos5_GL3.csv
│   ├── CellTracks__260903-059_1_MMStack__Pos5_GL3.csv
│   ├── CellTracksOverview__260903-059_1_MMStack__Pos5_GL3
│   │   ├── assmnts_000.png ... assmnts_348.png
│   │   └── glf_000.png ... glf_349.png
│   └── CellTracksOverview__260903-059_1_MMStack__Pos5_GL3.html
├── track_data__260910_analysis
│   ├── analysis_metadata.json
│   ├── assignment_costs.csv
│   ├── assignment_states.csv
│   ├── assignment_states_initial.csv
│   ├── component_forests.json
│   ├── curation.moma
│   ├── file_format.json
│   ├── gurobi_environment.log
│   ├── gurobi_model.lp
│   ├── gurobi_model.mps
│   ├── gurobi_model.mst
│   ├── gurobi_model.sol
│   ├── hypothesis_states.csv
│   ├── hypothesis_states_initial.csv
│   ├── mm.properties
│   ├── moma.log
│   ├── moma_slurm_error__22211382.log
│   ├── moma_slurm_output__22211382.log
│   ├── moma_slurm_script_export.sh
│   ├── moma_slurm_script_track.sh
│   ├── probability_maps.tif
│   └── xvfb_error.log
└── track_data__260910_analysis__BKP_20260911-160044
    └── ...
```

## Export data folder (export_data__*)

File names contain the name of the input TIFF file, written here as `*`.

### `CellStats__*.csv`

- This is the main result file. It contains one row per cell and frame, with identification and lineage information (cell ID, parent ID, how the cell track ends, ...) as well as measurements of size, shape and fluorescence of the cell.
- See **[CellStats file](Exported-data-CellStats)** for a description of all columns.

### `CellMasks__*.tif`

- This TIFF stack contains the labelled cell masks of the tracking solution. The pixel value of each cell corresponds to its `cell_ID` in the CellStats file; background pixels are `0`.
- The stack contains two slices per time-step:
  1. the first slice contains the `cell_ID` of each cell in the _current_ frame;
  2. the second slice contains, for the same pixels, the `cell_ID` of the cell in the _previous_ frame. For dividing cells this is the `cell_ID` of the mother cell. This allows mapping each cell to its source in the previous frame directly from the images.

### `CellTracksOverview__*.html`

- HTML page showing the tracking result of the whole GL, as it appears in the MoMA GUI: the GL at each frame next to the assignments selected between consecutive frames. Open it in a web browser to quickly check the tracking of a GL without starting MoMA.
- The images are stored in the folder `CellTracksOverview__*` next to the HTML file, which must be kept alongside it:
  - `glf_NNN.png`: the GL with the segmented cells at frame `NNN`;
  - `assmnts_NNN.png`: the assignments between frames `NNN` and `NNN+1`.

### `CellTracks__*.csv`

- Legacy summary of the tracking solution, with one line per frame giving the number of cells and the vertical limits of each cell. This information is also contained in the CellStats file, which should be preferred.

### `GroundTruthFrames__*.csv`

- List of frames that were selected for ground-truth export during curation. This file is only written when [`GUI_SHOW_GROUND_TRUTH_EXPORT_FUNCTIONALITY=1`](MoMA-Properties#gui_show_ground_truth_export_functionality); see there for a description of its content.

## Track data folder (track_data__*)

This folder stores the state of the tracking so that a GL can be reloaded and its curation continued. Its content is not meant for downstream analysis, and files should not be modified by hand.

| File | Content |
| --- | --- |
| `mm.properties` | copy of the settings used to track the GL (see [Obtaining the mm.properties file that was used to track a GL](MoMA-Properties#obtaining-the-mmproperties-file-that-was-used-to-track-a-gl)) |
| `probability_maps.tif` | probability map for each frame, as output by the U-Net segmentation model. Pixel values range from 0 (background) to 1 (cell). The cell masks are obtained by thresholding this map (see [`THRESHOLD_FOR_COMPONENT_GENERATION`](MoMA-Properties#threshold_for_component_generation)) |
| `moma.log` | log of the MoMA runs on this GL; check it first when troubleshooting |
| `component_forests.json` | all candidate segments (components) of each frame, from which the optimizer selects the cells |
| `assignment_costs.csv` | costs of all candidate assignments (mappings, divisions, exits, lysis) between frames |
| `assignment_states.csv`, `hypothesis_states.csv` | state of each assignment and segment in the current solution (selected or not, forced or ignored by the user during curation) |
| `assignment_states_initial.csv`, `hypothesis_states_initial.csv` | same as above for the initial (uncurated) tracking solution; compare with the files above to see what was changed during curation |
| `curation.moma` | saved curation state |
| `gurobi_model.lp`, `gurobi_model.mps` | the optimization problem (integer linear program) in two text formats |
| `gurobi_model.sol`, `gurobi_model.mst` | the optimal solution and the start solution used to warm-start Gurobi when reloading the GL |
| `gurobi_environment.log` | log of the Gurobi license and environment setup |
| `file_format.json` | version of the format of the tracking data |
| `analysis_metadata.json` | written by [batch processing](MoMA-tutorial-batch-processing): records whether the GL was already tracked and curated for this analysis |
| `moma_slurm_script_*.sh`, `moma_slurm_output__<job ID>.log`, `moma_slurm_error__<job ID>.log` | written by batch processing on a SLURM cluster: the job script of each step (track, export) and the output of each job |
| `xvfb_error.log` | written when MoMA runs in a virtual display (headless runs in the container) |
<!-- TODO(verify): descriptions of curation.moma, .mst and xvfb_error.log are inferred from file names / code; check. -->

## Backup folders (*__BKP_*)

When a step of [batch processing](MoMA-tutorial-batch-processing) is re-run on a GL (e.g. tracking with `-force`, curation or export), the existing data is first backed up to a folder with the suffix `__BKP_<date>-<time>` of the run:

- before **tracking**, `track_data__*` and `export_data__*` are moved to the backup;
- before **curation** and **export**, `track_data__*` is copied and `export_data__*` is moved to the backup.

Backup folders can be deleted once you are sure that the new result is correct.
