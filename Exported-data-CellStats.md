# CellStats file: exported cell measurements

This page explains the columns of the `CellStats__*.csv` file that MoMA writes to the export folder. For an overview of all exported files see [Exported data](Exported-data).

- [About the CellStats file](#about-the-cellstats-file)
  - [File structure](#file-structure)
  - [Coordinate system and units](#coordinate-system-and-units)
  - [Which columns are present](#which-columns-are-present)
- [Explanation of individual columns](#explanation-of-individual-columns)
  - [Identification and lineage](#identification-and-lineage)
    - [lane_ID](#lane_id)
    - [cell_ID](#cell_id)
    - [frame](#frame)
    - [cell_rank](#cell_rank)
    - [genealogy](#genealogy)
    - [type_of_end](#type_of_end)
    - [parent_ID](#parent_id)
    - [cells_in_lane](#cells_in_lane)
  - [Position and shape of the cell mask](#position-and-shape-of-the-cell-mask)
    - [bbox_top_px, bbox_bottom_px](#bbox_top_px-bbox_bottom_px)
    - [touches_detection_roi_top](#touches_detection_roi_top)
    - [center_x_px, center_y_px](#center_x_px-center_y_px)
    - [width_px, length_px](#width_px-length_px)
    - [tilt_rad](#tilt_rad)
    - [area_px](#area_px)
  - [Phase contrast intensity](#phase-contrast-intensity)
    - [phc_total_intensity_au](#phc_total_intensity_au)
    - [phc_intensity_coefficient_of_variation](#phc_intensity_coefficient_of_variation)
  - [Contour moments](#contour-moments)
  - [Oriented bounding box (optional)](#oriented-bounding-box-optional)
  - [Cell area using the probability map (optional)](#cell-area-using-the-probability-map-optional)
    - [area_using_probability_map__px](#area_using_probability_map__px)
  - [Spine length (optional)](#spine-length-optional)
  - [Fluorescence intensity (one set of columns per fluorescence channel)](#fluorescence-intensity-one-set-of-columns-per-fluorescence-channel)
    - [bgmask_area_px](#bgmask_area_px)
    - [fluo_cellmask_ch_N](#fluo_cellmask_ch_n)
    - [fluo_bgmask_ch_N](#fluo_bgmask_ch_n)
    - [fluo_ampl_ch_N](#fluo_ampl_ch_n)
    - [fluo_bg_ch_N](#fluo_bg_ch_n)
  - [Cell labels](#cell-labels)
    - [label:\<name\>](#labelname)
- [Common analysis recipes](#common-analysis-recipes)

## About the CellStats file

### File structure

- MoMA writes one `CellStats__<input file name>.csv` per growth-lane (GL) into the folder `export_data__<analysis name>`, e.g. `CellStats__20211026_VNG1040_AB6min_2h_1_MMStack_Pos7_GL12.csv`.
- The file starts with a header of comment lines (starting with `#`) that record how the data was produced:

  ```csv
  # moma_version="0.9.10"
  # input_image="/path/to/20211026_VNG1040_AB6min_2h_1_MMStack_Pos7_GL12.tif"
  # segmentation_model="/path/to/model.zip"
  # 
  lane_ID,cell_ID,frame,cell_rank,genealogy,type_of_end,parent_ID,cells_in_lane,...
  ```

  Make sure to skip these lines when reading the file, e.g. with `comment="#"` in `pandas.read_csv` or `comment.char="#"` in R's `read.csv` (or `readr::read_csv(..., comment = "#")`).
- The table is comma-separated and uses `.` as decimal separator.
- Each row corresponds to one **cell instance**, i.e. one cell observed in one frame. All rows with the same `cell_ID` belong to the same cell (from its birth to its division, exit, lysis, etc.). We refer to these rows as the **cell track**.
- Rows are ordered by cell track (all rows of a cell are contiguous and sorted by `frame`). Cells are ordered so that cells present in the first frame come first, followed by their descendants in order of appearance.

### Coordinate system and units

- All positions and lengths are given in **pixels** of the GL image that MoMA processed (i.e. the image produced by the [preprocessing](MoMA-Preprocessing-Documentation)), as indicated by the column-name suffix `_px` (or `__px`). Areas are in pixel², which is also noted as `_px`. Convert to physical units using the pixel size of your microscope setup.
- The origin of the image is at its **top left corner**: `x` increases to the right and `y` increases **downwards**.
- In the GL images processed by MoMA, the closed end of the GL is at the **bottom** and the GL exit at the top. The mother cell is therefore the cell with the **highest** `y`-coordinates, and cells move towards lower `y` values as they are pushed out of the GL.
- Intensities are given in the arbitrary units (`au`) of the input image, i.e. raw camera counts if the preprocessing did not rescale the images.
- Angles are given in radians.
- Channel numbering follows the order of the channels in the GL TIFF produced by the preprocessing: channel `0` is the phase contrast (PhC) channel used for segmentation; channels `1`, `2`, ... are the fluorescence channels.
  - In the raw microscopy data, channel `0` must be the PhC channel, followed by `k` fluorescence channels. The preprocessing outputs `1 + 2k` channels in this order: the PhC channel, the `k` normalised (flat-field corrected) fluorescence channels, then the `k` raw fluorescence channels (see [Overview of the preprocessed data](MoMA-tutorial-preprocessing#overview-of-the-preprocessed-data)).
  - Hence, for the raw fluorescence channel `n` (`1 ≤ n ≤ k`), channel `N = n` in the CellStats file is its normalised version and channel `N = n + k` its raw version. Example with one fluorescence channel (`k = 1`): `fluo_*_ch_1` is the normalised signal and `fluo_*_ch_2` the raw signal.
  - Using the channel indices of the raw dataset therefore gives the normalised fluorescence channels, which is usually what you want.

### Which columns are present

The columns that are present depend on the input data and on the settings in [`mm.properties`](MoMA-Properties):

| Column group | Present when |
| --- | --- |
| [Identification and lineage](#identification-and-lineage), [Position and shape](#position-and-shape-of-the-cell-mask), [Phase contrast intensity](#phase-contrast-intensity), [Contour moments](#contour-moments) | always |
| [Oriented bounding box](#oriented-bounding-box-optional) | [`EXPORT_ORIENTED_BOUNDING_BOX_MEASUREMENT=1`](MoMA-Properties#export_oriented_bounding_box_measurement) (default) |
| [Cell area using the probability map](#cell-area-using-the-probability-map-optional) | [`EXPORT_PROBABILITY_AREA_MEASUREMENT=1`](MoMA-Properties#export_probability_area_measurement) (default) |
| [Spine length](#spine-length-optional) | [`EXPORT_SPINE_MEASUREMENT=1`](MoMA-Properties#export_spine_measurement) (default: `0`) |
| [Fluorescence intensity](#fluorescence-intensity-one-set-of-columns-per-fluorescence-channel) | one set of 4 columns per fluorescence channel in the input image |
| [Cell labels](#cell-labels) | one column per label defined in [`CELL_LABELS`](MoMA-Properties#cell_labels) |

Columns are described below grouped by topic, which differs from their order in the file. In the file, the order is: identification and lineage, position and shape (with `bgmask_area_px` right after `area_px`), phase contrast intensity, cell labels, fluorescence intensity, oriented bounding box, contour moments, spine length, cell area using the probability map.

## Explanation of individual columns

### Identification and lineage

#### `lane_ID`

- Description:
  - String identifying the GL within the experiment. It is constructed from the name of the input TIFF file as `<position>_<growth-lane>`.
  - The two parts are extracted using regular expressions that can be set in `mm.properties`:
    - `POSITION_ID_REGEX` (default: `([-0-9]*Pos\d+)_`)
    - `GROWTHLANE_ID_REGEX` (default: `_(GL[0-9]*)\.tif`)
- Example: for the input file `20211026_VNG1040_AB6min_2h_1_MMStack_Pos7_GL12.tif` the value is `Pos7_GL12`.
- Usage:
  - `lane_ID` is constant within a file. It is useful to identify GLs after concatenating the CellStats files of several GLs into a single table.
  - Combine `lane_ID` with `cell_ID` to obtain an identifier that is unique across GLs.

#### `cell_ID`

- Description:
  - Integer identifying a cell within the GL. All instances of a cell (i.e. all rows between its birth and the end of its track) share the same `cell_ID`.
  - IDs start at `1` and are assigned in the order in which cells are encountered: first the cells present in the first frame (by `cell_rank`), then daughter cells in the order in which they are born.
  - Daughter cells always get new IDs, i.e. the mother cell gets a new `cell_ID` after each division.
- Usage:
  - The value of `cell_ID` is also the pixel value of the cell in the [cell mask TIFF stack](Exported-data#cellmasks__tif). This allows matching rows in the CSV file to the segmentation masks.
  - `cell_ID` is only unique within a GL (see `lane_ID`).

#### `frame`

- Description:
  - Index of the time-step (frame) of the cell instance.
  - The index is 0-based and relative to the first frame that was tracked: `frame=0` corresponds to the first frame of the tracked time range (set by `-tmin` and stored as [`TIME_RANGE_START`](MoMA-Properties#time_range_start)).
- Usage:
  - If you tracked a sub-range of the movie (using `-tmin`), add the start of the range to `frame` to obtain the frame index of the input TIFF.
  - Convert to time using the frame interval of your acquisition.
  - The same index is used for the images of the [tracking overview](Exported-data#celltracksoverview__html) (`glf_000.png`, ...).

#### `cell_rank`

- Description:
  - Position of the cell within the GL at this frame, starting from the closed end of the GL: the **mother cell has `cell_rank=0`**, the cell next to it has `cell_rank=1`, and so on towards the GL exit.
  - It is computed as the number of other tracked cells located between the cell and the closed end of the GL, i.e. whose center lies below the cell in the GL image (at larger `y`).
- Usage:
  - Select mother cells with `cell_rank==0`.
  - `cell_rank` changes over time: the rank of a cell changes when cells closer to the closed end divide or lyse.
  - The highest rank at a given frame is `cells_in_lane - 1`.

#### `genealogy`

- Description:
  - String encoding the lineage of the cell, starting from one of the cells present in the first frame.
  - The string starts with the `cell_rank` of the ancestor cell in the first frame, followed by one letter per division:
    - `B`: the cell is the **bottom** daughter, i.e. the daughter closer to the closed end of the GL (lower in the image)
    - `T`: the cell is the **top** daughter, i.e. the daughter closer to the GL exit (higher in the image)
- Example:
  - `4BBTBT` describes a cell that descends from the cell with rank `4` in the first frame, through the following sequence of daughters: bottom → bottom → top → bottom → top.
  - The cells present in the first frame have a genealogy that consists only of their rank, e.g. `0`, `1`, ... .
- Usage:
  - The length of the string minus the length of the leading number is the number of divisions since the first frame.
  - Cells sharing a prefix of their genealogy share the corresponding ancestor.
  - The lineage of the mother cell is `0BBB...`, as long as the mother cell at the start of the movie was the cell with rank `0`.

#### `type_of_end`

- Description:
  - Indicates how the cell track ends.
  - **Only the last row of a cell track holds a value; all other rows are empty.**
- Options:
  - `div`: the cell divides (division assignment) and its two daughters appear in the next frame.
  - `exit`: the cell leaves the GL (exit assignment).
  - `lysis`: the cell lyses (lysis assignment, see [`LYSIS_ASSIGNMENT_COST`](MoMA-Properties#lysis_assignment_cost)).
  - `pruned`: the track was pruned by the user during curation; the cell is not followed further.
  - `eod`: end of data, i.e. the cell is still present in the last tracked frame.
- Usage:
  - Use `type_of_end=="div"` to select complete cell cycles (from birth by division to division). Note that cells present in the first frame were not born during the measurement, so their cell cycle is incomplete even if they end with `div`.
  - Cells ending with `eod` or `pruned` have an incomplete (censored) track.

#### `parent_ID`

- Description:
  - `cell_ID` of the mother cell from which this cell was born by division.
  - Cells present in the first frame have no known parent and have `parent_ID=-1`.

#### `cells_in_lane`

- Description:
  - Total number of cells in the tracking solution for the GL at this frame (including the cell itself).

### Position and shape of the cell mask

All quantities in this section are computed on the segmentation mask of the cell in the tracking solution (i.e. the connected component selected by the optimizer).

#### `bbox_top_px`, `bbox_bottom_px`

- Description:
  - Vertical position (`y`-coordinate) of the top-most and bottom-most pixel of the cell mask, i.e. the vertical extent of the axis-aligned bounding box of the cell.
  - Both values are integers and inclusive: the cell covers the rows `bbox_top_px` to `bbox_bottom_px`.
- Unit: pixel

#### `touches_detection_roi_top`

- Description:
  - `1` if the top of the cell mask lies at or above the upper boundary of the region in which U-Net detects cells, i.e. if `bbox_top_px <= CELL_DETECTION_ROI_OFFSET_TOP` (see [`CELL_DETECTION_ROI_OFFSET_TOP`](MoMA-Properties#cell_detection_roi_offset_top)); `0` otherwise.
- Usage:
  - Since the GL exit is at the top of the image, these are cells that are being pushed out of the GL. They may be truncated by the detection region, so their size and shape measurements may be unreliable.

#### `center_x_px`, `center_y_px`

- Description:
  - Coordinates of the centroid of the cell, calculated as the centroid of the polygon that outlines the cell mask.
- Unit: pixel

#### `width_px`, `length_px`

- Description:
  - Minor (`width_px`) and major (`length_px`) axis of the **best-fit ellipse** of the cell, i.e. the ellipse with the same area and second moments as the polygon outlining the cell mask (as in ImageJ's _Fit ellipse_ measurement).
- Unit: pixel
- Usage:
  - `length_px` is a commonly used measure of cell size. It is also the length used by MoMA when deciding which assignments are possible (see [`MAXIMUM_GROWTH_RATE`](MoMA-Properties#maximum_growth_rate)).
  - For rod-shaped cells, the ellipse fit **overestimates** both dimensions. For an ideal capsule (rod with round caps) of width `w` and length `L`, `length_px` is 5% (`L = 2w`) to 11% (`L = 10w`) larger than `L`, and `width_px` is 9–13% larger than `w`. Since the bias increases with the aspect ratio, it also slightly inflates elongation rates (by a few percent).
  - On the other hand, the ellipse fit uses all pixels of the mask, which makes it less noisy from frame to frame than measurements that depend only on the extreme pixels of the mask.
  - Alternative length estimates are the length of the [oriented bounding box](#oriented-bounding-box-optional) (`oriented_bbox_length_px`), which is unbiased for straight cells, and the [spine length](#spine-length-optional) (`spine_length__px`), which is the best estimate for curved cells.

#### `tilt_rad`

- Description:
  - Angle between the cell and the vertical axis of the GL, calculated from the angle of the minimum Feret diameter of the cell outline.
  - `0` for a cell aligned with the GL; positive values indicate tilt to the left, negative values tilt to the right. Values lie between `-π/2` and `π/2`.
- Unit: radian

#### `area_px`

- Description:
  - Area of the cell mask, i.e. the number of pixels in the mask.
- Unit: pixel²
- Usage:
  - This value depends directly on the threshold used to binarize the probability map (see [`THRESHOLD_FOR_COMPONENT_GENERATION`](MoMA-Properties#threshold_for_component_generation)).
  - The [area using the probability map](#cell-area-using-the-probability-map-optional) (`area_using_probability_map__px`) is less sensitive to this threshold.
  - Areas are not recommended to estimate growth rates: the apparent width of a cell changes from frame to frame with its appearance in PhC, and since cells are only ~10 pixels wide, these fluctuations propagate heavily to the area. Length measurements are less affected (see [`width_px`, `length_px`](#width_px-length_px)).

### Phase contrast intensity

These columns are calculated on channel `0` of the input image (the PhC channel).

#### `phc_total_intensity_au`

- Description:
  - Sum of the PhC pixel values over the **axis-aligned bounding box of the cell mask** (rows `bbox_top_px` to `bbox_bottom_px`, and the columns between the left-most and right-most pixel of the mask).
  - Note: despite what the name of the column suggests, the sum is not restricted to the pixels of the mask: pixels of the bounding box outside the mask (at the cell poles and, for tilted cells, along the sides) are included.
- Unit: arbitrary units of the input image

#### `phc_intensity_coefficient_of_variation`

- Description:
  - Coefficient of variation (standard deviation divided by mean) of the PhC pixel values over the axis-aligned bounding box of the cell mask (same region as `phc_total_intensity_au`).
- Usage:
  - Can help to identify cells with unusual appearance in PhC, e.g. lysing cells or cell debris.

### Contour moments

These columns are always present. They are computed from the polygon that outlines the cell mask (i.e. the contour of the cell), rather than from the pixels of the mask.

| Column | Description | Unit |
| --- | --- | --- |
| `contour_area__px` | area enclosed by the contour polygon | pixel² |
| `contour_centroid_x__px` | `x`-coordinate of the centroid of the contour polygon | pixel |
| `contour_centroid_y__px` | `y`-coordinate of the centroid of the contour polygon | pixel |
| `contour_variance_x__px2` | variance of `x` over the area enclosed by the contour, i.e. second central moment along `x` divided by `contour_area__px` | pixel² |
| `contour_variance_y__px2` | variance of `y` over the area enclosed by the contour | pixel² |
| `contour_covariance__px2` | covariance of `x` and `y` over the area enclosed by the contour | pixel² |

- Usage:
  - `contour_area__px` is slightly smaller than `area_px`, because the contour runs through the centers of the boundary pixels.
  - The moments are normalised by the area, so they are independent of the cell size, e.g. for a vertical rod of length `L`, `contour_variance_y__px2` is close to `L²/12`.
  - They describe the spread of the cell along `x` and `y` and can be used to compute custom shape descriptors. For example, the orientation of the cell (angle of its long axis with the `x` axis) is `½·atan2(2·cov, var_x − var_y)`, and the eigenvalues `λ₁ ≥ λ₂` of the covariance matrix give the axes of the equivalent ellipse as `4·√λ₁` and `4·√λ₂` (which correspond to `length_px` and `width_px`).

### Oriented bounding box (optional)

These columns are only present when [`EXPORT_ORIENTED_BOUNDING_BOX_MEASUREMENT=1`](MoMA-Properties#export_oriented_bounding_box_measurement) (default). The oriented bounding box is the rectangle with minimal area that encloses the outline of the cell (see the link above for the method).

| Column | Description | Unit |
| --- | --- | --- |
| `oriented_bbox_center_x_px` | `x`-coordinate of the center of the oriented bounding box | pixel |
| `oriented_bbox_center_y_px` | `y`-coordinate of the center of the oriented bounding box | pixel |
| `oriented_bbox_width_px` | length of the short side of the oriented bounding box | pixel |
| `oriented_bbox_length_px` | length of the long side of the oriented bounding box | pixel |
| `oriented_bbox_orientation_angle_rad` | angle between the long side of the oriented bounding box and the `x` axis, in `[0, π)`; a cell aligned with the GL has an angle of `π/2` | radian |

- Usage:
  - For rod-shaped cells, `oriented_bbox_length_px` is a good estimate of the pole-to-pole length of the cell. It is more robust to the shape of the cell poles than `length_px`.
  - Because `y` points downwards in the image, angles are measured clockwise as seen on screen: values slightly above `π/2` correspond to a cell whose top end is tilted to the left.

### Cell area using the probability map (optional)

#### `area_using_probability_map__px`

- Description:
  - Area of the cell calculated from the cell mask and the probability map produced by U-Net. It is calculated as the number of pixels in the eroded mask (core area) plus the sum of probability values in a border region around the mask. Border pixels shared with a neighboring cell are counted only one half.
  - The method is described in detail in [`EXPORT_PROBABILITY_AREA_MEASUREMENT`](MoMA-Properties#export_probability_area_measurement).
- Present when: `EXPORT_PROBABILITY_AREA_MEASUREMENT=1` (default)
- Unit: pixel²
- Usage:
  - This estimate is less sensitive to the binarization threshold than `area_px`, and less affected by the discreteness of the mask.
  - Like `area_px`, it is sensitive to frame-to-frame changes of the apparent cell width, which makes it noisy over time. Length measurements are preferable to estimate growth rates.

### Spine length (optional)

These columns are only present when [`EXPORT_SPINE_MEASUREMENT=1`](MoMA-Properties#export_spine_measurement) (default: `0`). The spine is a line running along the center of the cell from pole to pole. It is calculated from the medial line of the cell mask, which is smoothed and extended to the cell contour at both ends. Its calculation is controlled by the settings [`SPINE_MEASUREMENT_*`](MoMA-Properties#spine_measurement_position_averaging_minimum_windowsize).

| Column | Description | Unit |
| --- | --- | --- |
| `spine_length_calculation_successful__boolean` | `1` if the spine could be calculated, `0` otherwise | – |
| `spine_length__px` | length of the spine, i.e. the pole-to-pole length of the cell along its center line; `NaN` if the calculation failed | pixel |
| `spine_array_size__integer` | number of points of the spine; `0` if the calculation failed | – |
| `spine_start_to_end_point_angle__rad` | polar angle of the vector from the first to the last point of the spine; `NaN` if the calculation failed | radian |
| `medial_line_array_size__integer` | number of points of the medial line | – |
| `medial_line_length__px` | length of the medial line (i.e. before extending it to the cell contour) | pixel |
| `spine_x_coordinates__px` | `x`-coordinates of the spine points, separated by `;`; `NA` if the calculation failed | pixel |
| `spine_y_coordinates__px` | `y`-coordinates of the spine points, separated by `;`; `NA` if the calculation failed | pixel |
| `medial_line_x_coordinates__px` | `x`-coordinates of the medial-line points, separated by `;` | pixel |
| `medial_line_y_coordinates__px` | `y`-coordinates of the medial-line points, separated by `;` | pixel |

- Usage:
  - `spine_length__px` is the most accurate estimate of the length of curved or filamentous cells.
  - The calculation can fail for very small cells. Always filter on `spine_length_calculation_successful__boolean==1`.
  - The coordinate columns make the file considerably larger. They are useful to plot the spine on top of the images, e.g. to check the measurement.

### Fluorescence intensity (one set of columns per fluorescence channel)

For each fluorescence channel `N` of the input image (`N=1, 2, ...`), MoMA exports four columns. These columns are absent if the input image contains only the PhC channel. With images from the preprocessing, channels `1` to `k` are the normalised and channels `k+1` to `2k` the raw fluorescence signals (see [Coordinate system and units](#coordinate-system-and-units)).

MoMA provides two complementary estimates of the cell fluorescence:

1. **Region-based estimate** (`fluo_cellmask_ch_N`, `fluo_bgmask_ch_N`): sums of pixel values within the bounding box of the cell and within a background region.
2. **Fit-based estimate** (`fluo_ampl_ch_N`, `fluo_bg_ch_N`): fit of the horizontal fluorescence profile of the cell, as described in [Kaiser et al., 2018](http://www.nature.com/articles/s41467-017-02505-0) (section "Cell fluorescence estimation"). This estimate accounts for the light emitted by the cell that spreads into the PDMS around the GL.

#### `bgmask_area_px`

- Description:
  - Area of the background region used for `fluo_bgmask_ch_N`.
  - The background region consists of two rectangles at the **left and right edges of the GL image**, each 5 pixels wide, covering the same rows as the cell (from `bbox_top_px` to `bbox_bottom_px`).
  - Hence `bgmask_area_px = 2 × 5 × (bbox_bottom_px - bbox_top_px + 1)`.
- Unit: pixel²
- Note: this column is present even if the input image has no fluorescence channel.

#### `fluo_cellmask_ch_N`

- Description:
  - Sum of the pixel values of fluorescence channel `N` over the **axis-aligned bounding box of the cell mask** (same region as [`phc_total_intensity_au`](#phc_total_intensity_au)). Despite the name of the column, the sum is not restricted to the pixels of the mask.
- Unit: arbitrary units of the input image
- Usage:
  - This value is not background-corrected. Since the width of the bounding box is not exported, the number of pixels it contains is not known exactly; `area_px` gives a lower bound. An approximate background correction is therefore:\
    `fluo_cellmask_ch_N - area_px * fluo_bgmask_ch_N / bgmask_area_px`
  - Since the light emitted by the cell spreads beyond the cell, this value underestimates the total fluorescence of the cell. `fluo_ampl_ch_N` does not suffer from this problem.

#### `fluo_bgmask_ch_N`

- Description:
  - Sum of the pixel values of fluorescence channel `N` over the background region (see `bgmask_area_px`).
- Unit: arbitrary units of the input image
- Usage:
  - The average background intensity per pixel is `fluo_bgmask_ch_N / bgmask_area_px`.

#### `fluo_ampl_ch_N`

- Description:
  - Amplitude `A` of the fit of the fluorescence profile of the cell (see the equation in [Fit of Gaussian mixture model to fluorescence intensity profile](MoMA-Properties#fit-of-gaussian-mixture-model-to-fluorescence-intensity-profile)).
  - The profile is obtained as follows:
    1. A box is defined that is centered horizontally on the GL, with width `INTENSITY_FIT_RANGE_IN_PIXELS` (default: `100`; or the image width if the image is narrower) and that covers the rows of the cell (from `bbox_top_px` to `bbox_bottom_px`).
    2. Pixel values are summed for each column of this box. This yields the horizontal intensity profile `c_i`.
    3. The profile is fitted with a Cauchy (Lorentzian) peak on top of a constant background: `c_i = B + A / (1 + ((i - imid)/w)²)`, using expectation maximization.
  - The fit is controlled by the settings [`INTENSITY_FIT_INITIAL_WIDTH`](MoMA-Properties#intensity_fit_initial_width), [`INTENSITY_FIT_ITERATIONS`](MoMA-Properties#intensity_fit_iterations) and [`INTENSITY_FIT_PRECISION`](MoMA-Properties#intensity_fit_precision).
- Unit: arbitrary units of the input image (summed over the rows of the cell)
- Usage:
  - `A` is the **height** of the fitted peak (in the profile summed over the rows of the cell), and it is background-corrected since `B` is fitted separately.
  - Following [Kaiser et al., 2018](http://www.nature.com/articles/s41467-017-02505-0) (Methods, "Cell fluorescence estimation"), `A` is interpreted as proportional to the total number of fluorescent molecules in the cell. This is the recommended estimate of cell fluorescence.
  - Strictly, the fluorescence attributed to the cell by the fit is the area under the peak, `A·Σᵢ 1/(1 + ((i − imid)/w)²)`, which is close to `π·A·w`. Using `A` alone is justified because the fitted width `w` is nearly the same for all cells: Kaiser et al. report `w ≈ 5–6` pixels and `imid` close to the center of the window. Neither `imid` nor `w` is exported.
  - The width of the fit window is set by [`INTENSITY_FIT_RANGE_IN_PIXELS`](MoMA-Properties#intensity_fit_range_in_pixels).
  - The value is `NaN` if the fit does not converge within `INTENSITY_FIT_ITERATIONS` iterations.

#### `fluo_bg_ch_N`

- Description:
  - Background `B` of the fit described in `fluo_ampl_ch_N`, i.e. the background value of one column of the profile (summed over the rows of the cell).
- Unit: arbitrary units of the input image (summed over the rows of the cell)
- Usage:
  - The fitted background per pixel is `fluo_bg_ch_N / (bbox_bottom_px - bbox_top_px + 1)`.
  - The value is `NaN` if the fit did not converge.

### Cell labels

#### `label:<name>`

- Description:
  - One column per label defined in [`CELL_LABELS`](MoMA-Properties#cell_labels), e.g. `label:dying`.
  - The value is `1` if the label was assigned to this cell instance using the Label Editor during curation, and `0` otherwise.
- Usage:
  - Labels are assigned per cell instance (i.e. per frame), not per cell track. To flag a whole cell track, aggregate over all rows with the same `cell_ID`.

## Common analysis recipes

These examples use Python and pandas; the same operations are straightforward in R.

- Read a single file:

  ```python
  import pandas as pd
  df = pd.read_csv("CellStats__..._Pos7_GL12.csv", comment="#")
  ```

- Read and combine all GLs of an experiment:

  ```python
  from pathlib import Path
  df = pd.concat(pd.read_csv(f, comment="#") for f in Path("export_data__my_analysis").glob("CellStats__*.csv"))
  df["cell_uid"] = df["lane_ID"] + "_" + df["cell_ID"].astype(str)  # unique ID across GLs
  ```

- Get one row per cell with its fate:

  ```python
  cells = df.groupby(["lane_ID", "cell_ID"]).agg(
      parent_ID=("parent_ID", "first"),
      birth_frame=("frame", "min"),
      end_frame=("frame", "max"),
      type_of_end=("type_of_end", "last"),
  )
  ```

- Keep only complete cell cycles (born by division and ending with division):

  ```python
  complete = cells[(cells.parent_ID != -1) & (cells.type_of_end == "div")]
  ```
