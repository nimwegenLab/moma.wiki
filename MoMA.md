This page explains the user interface of MoMA. If you want to learn how to install MoMA, you are referred to the [Installation guide](Installation-guide). If you want to learn how MoMAs input data needs to be organised, and how MoMA can be run, you are referred to our [Quick user guide](Quick-user-guide).

## Starting MoMA

If you run MoMA using the procedure introduced in the [Quick user guide](Quick-user-guide), you select a data set to analyse from a dialog. You may also just open a single tif file in Fiji containing the time sequence of a single growth channel and run the menu _Plugins > MoMA > Components > Apply MoMA to current image_ entry. Alternatively, you can open an image sequence in Fiji showing a single growth channel by just dragging and droping the folder containing the images on Fijis status bar. Then, use the _Image > Hyperstacks > Stack to Hyperstack_ menu to enter the correct number of channels and frames. Afterwards, just run MoMA using the _Plugins > MoMA > Components > Apply MoMA to current image_ menu entry.

Furthermore, you can run MoMA from the command line as explained here:
[Running MoMA from the command line](Running-MoMA-from-the-command-line)

## The MoMA user interface

After MoMA launched, you will see MoMAs main window:
![MoMA main window](images/MoMA_gui2.png)

Main user interface elements are:

* Three image viewers that show three consecutive time points.
* A time slider which can be used to navigate through the time series. (_Hint:_ use the cursor keys to navigate back and forth in time!)
* A range slider (green) to select an optimization range. This feature becomes handy if a very long time series has been loaded. When the _Optimize_ button is clicked, only the time points chosen by this slider will be tracked (find some additional details below in subsection 'leveraged editing').
* The _Optimize_ button starts the segmentation and tracking pipeline. Results will automatically be visualized.
* The _Restart_ button resets MoMA's tracking.
* The _Export HTML_ and _Export Data_ buttons allow to save analysis results.
* At the very top, there is an additional tab: The _Detailed Data View_ allows a closer look at the image intensities along the wiggly green line shown in the image of time point _t_. It also shows which segment hypotheses exist for this time point.

### Leveraged Editing

Once the tracking is performed (_Optimize_ button has been clicked), MoMA will show segmented cells within the image viewers (see sample image above). Cell assignments between time points are shown in blue. Cell divisions are shown in orange, cell exits in red.
Use the time slider to verify if the automatically determined solution is correct.

In case you find a tracking error, you can interact with the visualised tracking solution in the following ways:

* Hovering over any of the image viewers highlights possible cell segments. Clicking on one of those forces the tracking to include the selected segment. Use SHIFT+click to exclude a segment from the tracking solution.
* Similarly, one can interact with assignments. The assignment views can switch from `OPT` (showing the found optimal tracking solution), to be showing a large set of alternative mappings, divisions, and exit assignments. These assignments can be filtered for better visibility and then, as explained above for segments, be forced or excluded by a simple mouse click.
* The text field labeled with 'I see `?` cells!' can be used to enforce tracking solutions that contain precisely _k_ cells at the time point _t_.
* After you manually corrected a time point, you may want to protect it from being changed again by the optimiser. Therefore, just activate the the _Correct are_ checkbox below the time point. Analogously, you can protect assignments between time points. After activating such checkboxes, click the _set_ button to save the protection. The _<-all_ button allows protecting all time points [0,t] from modification.

## Keyboard Shortcuts

| Shortcut | Function                        | Shortcut          | Function                        |
|----------|---------------------------------|-------------------|---------------------------------|
| r        | Reset optimization (tracking)   | s                 | Show Segm. & Assignment Panel   |
| o        | (continue to) Optimize          | d                 | Show Detailed Data Panel        |
| v        | Switch channel to show at _t_   | b                 | Toggle show segment annotations |
| ?,[0-9]  | I see ... cells!                | e                 | Export data...                  |
| a        | Press '<--all' button           | g                 | Go to end of optimization range |

## Keyboard + Mouse

| Shortcut | Function                        | Shortcut          | Function                        |
|----------|---------------------------------|-------------------|---------------------------------|
| _click_  | Force segment / assignment      | SHIFT+_click_     | Hide all assignments below mouse (Available in AssignmentView) |
| CTRL+_click_ | Avoid segment / assignment  | _right-click_     | Show all hidden assignments  (Available in AssignmentView) |
| _click_+drag | Filter by min/max cost (Available in AssignmentView) | _double-click_ | Enter min/max cost via textboxes (Available in AssignmentView) |
| SHIFT+CTRL+_click_ | Prune tracking starting at segment |     |                                 |
