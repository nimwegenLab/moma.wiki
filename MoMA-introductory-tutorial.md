1.  [Group Nimwegen](index.html)
2.  [DeepMoma](DeepMoma_262638017.html)

Group Nimwegen : MoMA introductory tutorial

Created by

Michael Mell, last modified on Jul 06, 2023

## 

-   [](#MoMAintroductorytutorial-)
-   [Prerequisites](#MoMAintroductorytutorial-Prerequisites)
-   [Introduction](#MoMAintroductorytutorial-Introduction)
    -   [Location of tutorial files on
        Scicore](#MoMAintroductorytutorial-LocationoftutorialfilesonScicore)
-   [Accessing the node worker-nimwegen with a VNC
    client](#MoMAintroductorytutorial-Accessingthenodeworker-nimwegenwithaVNCclient)
-   [Preprocessing](#MoMAintroductorytutorial-Preprocessing)
    -   [Generating the template
        image](#MoMAintroductorytutorial-Generatingthetemplateimage)
    -   [Generating the template
        configuration](#MoMAintroductorytutorial-Generatingthetemplateconfiguration)
-   [Configuring the preprocessing bash
    script](#MoMAintroductorytutorial-Configuringthepreprocessingbashscript)
    -   [Running the
        preprocessing](#MoMAintroductorytutorial-Runningthepreprocessing)
-   [](#MoMAintroductorytutorial-.1)
    -   [Overview of the preprocessed
        data](#MoMAintroductorytutorial-Overviewofthepreprocesseddata)
-   [Processing in MoMA](#MoMAintroductorytutorial-ProcessinginMoMA)
    -   [Setting up MoMA on
        SciCORE](#MoMAintroductorytutorial-SettingupMoMAonSciCORE)
    -   [Starting a session on a GPU
        node](#MoMAintroductorytutorial-StartingasessiononaGPUnode)
        -   [Connecting](#MoMAintroductorytutorial-Connecting)
        -   [Disconnecting](#MoMAintroductorytutorial-Disconnecting)
    -   [Tracking and curating a growth lane with
        MoMA](#MoMAintroductorytutorial-TrackingandcuratingagrowthlanewithMoMA)
        -   [Opening a GL and running first
            optimization](#MoMAintroductorytutorial-OpeningaGLandrunningfirstoptimization)
        -   [Basic GUI
            interaction](#MoMAintroductorytutorial-BasicGUIinteraction)
        -   [Selecting/forcing assignments to correct assignment
            errors](#MoMAintroductorytutorial-Selecting/forcingassignmentstocorrectassignmenterrors)
        -   [Selecting/forcing
            components](#MoMAintroductorytutorial-Selecting/forcingcomponents)
        -   [Ignoring
            components](#MoMAintroductorytutorial-Ignoringcomponents)
        -   [Selecting and modifying multiple assignments and components
            (version 0.9 and
            above)](#MoMAintroductorytutorial-Selectingandmodifyingmultipleassignmentsandcomponents(version0.9andabove))
        -   [Using deferred optimization to reduce curation
            time](#MoMAintroductorytutorial-Usingdeferredoptimizationtoreducecurationtime)
        -   [Filtering assignments using the fluorescence intensity
            (version 0.9 and
            above)](#MoMAintroductorytutorial-Filteringassignmentsusingthefluorescenceintensity(version0.9andabove))

## Prerequisites

This tutorial assumes:

1.  You have configured MoMA and corresponding mm.properties file in
    your home directory.

## Introduction

This document gives a walk through of how to process an experiment with
MoMA on the Scicore cluster. It explains:

1.  How to setup and connect to VNC session on sciCore.
2.  How to preprocess data for anlysis with MoMA.
3.  How to process that data with MoMA.

The experiment/dataset that we will use is located here:

``` syntaxhighlighter-pre
/scicore/home/nimwegen/GROUP/MM_Data/Lis/20211026/20211026_VNG1040_AB6min_2h_1
```

with the corresponding flat-field images:

``` syntaxhighlighter-pre
/scicore/home/nimwegen/GROUP/MM_Data/Lis/20211026/20211026_gfpflatfield_1
```

#### Location of tutorial files on Scicore

The resulting files from the following sections are located here:

``` syntaxhighlighter-pre
/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1
```

 The template image and configuration of the preprocessing are located
here:

``` syntaxhighlighter-pre
/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/TEMPLATE
```

You can use these files for reference and as a starting point for your
own preprocessing.

## Accessing the node *worker-nimwegen* with a VNC client

To follow the steps below, you need a remote graphic access to the
*worker-nimwegen* node. We do this using
[VNC](https://en.wikipedia.org/wiki/Virtual_Network_Computing).

To start a TurboVNC server instance, first connect via SSH to the worker
node:

``` syntaxhighlighter-pre
ssh YOUR_USER@worker-nimwegen.scicore.unibas.ch
```

Now start a TurboVNC server session for your user:

``` syntaxhighlighter-pre
/opt/TurboVNC/bin/vncserver
```

Output should look like:

![](attachments/314948158/314960439.png)

Note down the display number (in this case '3'). You use it to connect
to this VNC instance.

**Additional information:**

-   You can see a list of running sessions like so:

    ``` syntaxhighlighter-pre
    /opt/TurboVNC/bin/vncserver -list
    ```

-   To kill a session run:

    ``` syntaxhighlighter-pre
    /opt/TurboVNC/bin/vncserver -kill :<DISPLAY>
    ```

Now forward the port of the VNC session. Run this on your local machine:

``` syntaxhighlighter-pre
ssh -L 59<DISPLAY>:127.0.0.1:59<DISPLAY> YOUR_USER@worker-nimwegen.scicore.unibas.ch
```

Here \<DISPLAY\> needs to be replaced for '03' for the session that we
started above. So in this case:

![](attachments/314948158/318275148.png)

You need to install a VNC client like TurboVNC on your PC to connect to
the VNC session. With TurboVNC you would connect to the session above
like so:

![](attachments/314948158/314960457.png)

After entering your password you have access to the VNC session. To
launch a minimalistic windows manager, run a command `icewm` in the
terminal:

  

![](attachments/314948158/314960464.png)

## Preprocessing

The preprocessing performs the following steps on the full frame images
in the OME-TIFF stack that was captured with MicroManager:

-   It registers the frames from each position to compensate image
    drift/shifting between frames.
-   It normalizes image intensity of the phase contrast (PhC) images to
    improve predictions of the U-Net model.
-   It detects the location the GLs in the image.
-   It splits the full frame TIFF stack into smaller TIFF stacks
    containing one growth lane each (GL). These stacks are referred to
    as GL ROIs in the following sections (ROI: region of interest).

To preprocess your data you have to perform the following steps:

1.  Setup the  path to the preprocessing module in your .bashrc.
2.  Create a template image to detect GLs.
3.  Create a template configuration file for your template image.
    Template image and configuration are used to locate the GL ROIs in
    the full frame image.
4.  Configure the preprocessing bash script for your dataset.
5.  Run the bash script to preprocess your data.

We will go through these steps in the following sections.

### Generating the template image

The template image and configuration are used to locate the GL ROIs
inside the full frame image. We start by creating a template image ...

1.  Open a terminal and start MicroManager:

    ``` syntaxhighlighter-pre
    $ mm_1.4
    ```

    **Important:** To use use the command mm_1.4 you will need to load
    the ImTools module: 

    ``` syntaxhighlighter-pre
    $ ml ImTools
    ```

2.  Open the OME-TIFF stack in MicroManager as virtual stack (click on
    the screenshots to enlarge):

    | Step 1: Select to open image as virtual stack. | Step 2: Select image folder and open dataset. | Step 3: View with opened image stack. Use the slider of in the phase contrast histogram (top) to adjust image saturation for better channel visibility. |
    |------------------------------------------------|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
    | ![](attachments/314948158/314950704.png)       | ![](attachments/314948158/314950710.png)      | ![](attachments/314948158/314950785.png)                                                                                                                |

3.  Use the sliders **p** and **t** under the image to select a position
    and time steps, which contains 3 adjacent, suitable GLs. We will use
    a crop of this region to create the template image. A suitable frame
    is one, which has good focus and similar appearance to the other
    positions and frames in the dataset. Ideally, the GLs in the
    template image crop *should* be empty, but template matching also
    works well with filled GLs (or a mix of filled/non-filled GLs).
    After you identified a suitable position and frame, duplicate it to
    a new image (**Ctrl+Shift+D**) and save it (**Ctrl+S**).

    | Step 1: Zoom into image for better using either '+' key or the magnifying glass of the ImageJ. | Step 2: Open the duplicate dialog (*Ctrl+Shift+D*) and enter channel 1 (the PhC channel) and the frame of interest (in this case 54) | Step 3: Save the duplicated image to the template folder. |
    |------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
    | ![](attachments/314948158/314950854.png)                                                       | ![](attachments/314948158/314950869.png) ![](attachments/314948158/314950875.png)                                                    | ![](attachments/314948158/314950902.png)                  |

4.  Rotate the duplicated frame (referred to from here on as **template
    source**) in ***counter clockwise direction (i.e. negative
    angle)*** and create a crop from the image, which will be used as
    **template image**.

    **Important:**

    Note down the rotation angle of the template source, which is needed
    when editing up the preprocessing bash-script (see below).

    | Step 1: Open the image rotation dialog.  | Step 2: Enable *Preview* and select *Bicubic interpolation*. Rotate the image in *negative* direction so that the main channel of the mother machine is in vertical direction. You can adjust the number of *Grid Lines* to aid you in aligning the main channel. The rotation angle must be precise to within 0.1 degrees (in the example it is -90.0). Press 'OK', when done. | Step 3: Activate the rectangular selection tool in the ImageJ window and drag a rectangle selection on the rotated image, to select the region for the template image. | Step 4: Hit *Ctrl+Shift+X* to crop the image to the selected region and save it. *Do not overwrite the template source image*. It is still needed for measuring the distance between GLs (see below). |
    |------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | ![](attachments/314948158/314951085.png) | ![](attachments/314948158/314951089.png)                                                                                                                                                                                                                                                                                                                                        | ![](attachments/314948158/314953081.png)                                                                                                                               | ![](attachments/314948158/314953086.png) ![](attachments/314948158/314953090.png) ![](attachments/314948158/314953099.png)                                                                            |

### Generating the template configuration

This section explains how create a template configuration file. The
template configuration is a JSON file, which specifies where GLs are
located in the template image. You can find more information about its
parameters [here](Preprocessing_301745659.html). The reference file is
located here:

``` syntaxhighlighter-pre
/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/TEMPLATE/template_config.json
```

To generate a template configuration file follow these steps:

1.  Create a new config file in your template folder (a good graphical
    text editor on sciCORE is Pluma; which is default) and copy the
    following to it:

    ``` syntaxhighlighter-pre
    {
      "description": "",
      "gl_regions": [
        {
          "first_gl_position_from_top": ,
          "gl_spacing_vertical": ,
          "horizontal_range": [
            ,
            
          ],
            "gl_exit_orientation": ""
        },
        {
          "first_gl_position_from_top": ,
          "gl_spacing_vertical": ,
          "horizontal_range": [
            ,
            
          ],
            "gl_exit_orientation": ""
        }
      ],
      "name": "",
      "pixel_size_micron": 1.0,
      "template_image_path": ""
    }
    ```

    It should look like this:

    | Step: Paste the empty configuration from above to start work on the template configuration. |
    |---------------------------------------------------------------------------------------------|
    | ![](attachments/314948158/314953612.png)                                                    |

2.  Add the path to the template image from above in the field
    **template_image_path**:

    | Step: Add the path to the template image. |
    |-------------------------------------------|
    | ![](attachments/314948158/314953614.png)  |

3.  Measure the distance between GLs in the **template source image**
    and enter it into the template configuration:

    | Step 1: Open the template source image and activate the line selection tool in the ImageJ window. | Step 2: Draw a line selection from the first to the last GL in the image. | Step 3: Refine start and endpoints of the line so that they are centered on their respective GL. This requires switching in the ImageJ window between the Zoom tool  (zoom in: left mouse-click; zoom out: right mouse-click) and the line selection tool for adjustments (hover over an end-point and drag it with the left mouse-button). | Step 4: Measure the line length *in pixels* by hitting *Ctrl+Shift+M* (in this case it is 1920.3). | Step 5: Calculate average space between the GLs by dividing the previous value by the number of spaces between GLs spanned by the line. Enter the value into the field *gl_spacing_vertical* for both *gl_regions*. In this case: 1920.3/18=106.683 (keep 3 decimals for sufficient precision) |
    |---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | ![](attachments/314948158/314953700.png)                                                          | ![](attachments/314948158/314953715.png)                                  | start point: ![](attachments/314948158/314953723.png) ![](attachments/314948158/314953724.png) end point: ![](attachments/314948158/314953738.png) ![](attachments/314948158/314953740.png)                                                                                                                                                 | ![](attachments/314948158/314953754.png)                                                           | ![](attachments/314948158/314953764.png)                                                                                                                                                                                                                                                       |

4.  Measure the values of *first_gl_position_from_top* and
    *horizontal_range* for the left *gl_region* and add them to the
    template configuration. This is done by locating the cursor at the
    respective position, while holding the *Alt*-key. By holding the
    *Alt*-key ImageJ will report the cursor position in *pixels* in the
    ImageJ window.  
    **Important:** Leave a margin of at *least* 20 pixel at the closed
    end of the GL (i.e. beyond the last possible position of the mother
    cell). This is needed for the U-Net model to perform well when
    segmenting mother cells.

    | Step 1: Measure y-position for *first_gl_position_from_top* by locating the cursor at the center of the top-left GL. Here the value is: 49 | Step 2: Measure first/start x-position for *horizontal_range* by locating the cursor at the left end GL, leaving a \~20 pixel margin. Here the value is: 32 | Step 3: Measure last/end x-position for *horizontal_range* by locating the cursor at the right end GL outside the hallow. Here the value is: 618 | Step 4: Enter the values into the config file. |
    |--------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
    | ![](attachments/314948158/314953843.png)                                                                                                   | ![](attachments/314948158/314953871.png)                                                                                                                    | ![](attachments/314948158/314953879.png)                                                                                                         | ![](attachments/314948158/314953885.png)       |

5.  Repeat the previous steps for the second/right *gl_region*:

    | Step 1: Measure x-position for *first_gl_position_from_top* by locating the cursor at the center of the top-left GL. Here the value is: 49 | Step 2: Measure first/start x-position for *horizontal_range* by locating the cursor at the left end GL outside the hallow. Here the value is: 882 | Step 3: Measure last/end x-position for *horizontal_range* by locating the cursor at the right end GL, leaving a \~20pixel margin. Here the value is: 1435 | Step 4: Enter the values into the config file. |
    |--------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
    | ![](attachments/314948158/314953899.png)                                                                                                   | ![](attachments/314948158/314953900.png)                                                                                                           | ![](attachments/314948158/314953901.png)                                                                                                                   | ![](attachments/314948158/314955756.png)       |

6.  Set the orientation of the GL exits for both *gl_regions* in
    *gl_exit_orientation*. In the left region the GLs open towards the
    right so we set *gl_exit_orientation* to *right*. For the right
    region they open towards the left, so we set *gl_exit_orientation*
    to *left*.

    | Step 1: Enter values for *gl_exit_orientation*. |
    |-------------------------------------------------|
    | ![](attachments/314948158/314955780.png)        |

## Configuring the preprocessing bash script

To create the bash script, we start from this template:

``` syntaxhighlighter-pre
#!/bin/bash

PREPROC_DIR_TPL=""
RAW_PATH=""
FLATFIELD_PATH=""

POS_NAMES=()

GL_DETECTION_TEMPLATE_PATH=""
ROTATION=

IMAGE_REGISTRATION_METHOD=1
FRAMES_TO_IGNORE=()

NORMALIZATION_CONFIG_PATH="true"
NORMALIZATION_REGION_OFFSET=120

#### DO NOT EDIT BELOW THIS LINE ####
ROI_BOUNDARY_OFFSET_AT_MOTHER_CELL=0

# generate an array of same length as position array, with every element containing the ROTATION scalar value
ROTATIONS=$ROTATION
for f in `seq ${#POS_NAMES[*]}`
do
        f=`echo $f - 1 | bc`
        ROTATIONS[$f]=$ROTATION
done

module purge 
module load MMPreproc

source mm_dispatch_preprocessing.sh
mm_dispatch_preprocessing
```

We adapt the template in order to process positions Pos1 and Pos7 of the
experiment and save the preprocessed data to the folder:

``` syntaxhighlighter-pre
/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/preprocessed_data
```

This is the adapted bash-script (located at
/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/process_positions.sh):

``` syntaxhighlighter-pre
#!/bin/bash

PREPROC_DIR_TPL="/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/preprocessed_data/mmpreproc_%s/"
RAW_PATH="/scicore/home/nimwegen/GROUP/MM_Data/Lis/20211026/20211026_VNG1040_AB6min_2h_1/20211026_VNG1040_AB6min_2h_1_MMStack.ome.tif"
FLATFIELD_PATH="/scicore/home/nimwegen/GROUP/MM_Data/Lis/20211026/20211026_gfpflatfield_1/20211026_gfpflatfield_1_MMStack.ome.tif"   

GL_DETECTION_TEMPLATE_PATH="/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/TEMPLATE/template_config.json"

POS_NAMES=(Pos0 Pos7)

TMAX=5

ROTATION=90.0

IMAGE_REGISTRATION_METHOD=1
FRAMES_TO_IGNORE=()

NORMALIZATION_CONFIG_PATH="true"
NORMALIZATION_REGION_OFFSET=120

#### DO NOT EDIT BELOW THIS LINE ####
ROI_BOUNDARY_OFFSET_AT_MOTHER_CELL=0

# generate an array of same length as position array, with every element containing the ROTATION scalar value
ROTATIONS=$ROTATION
for f in `seq ${#POS_NAMES[*]}`
do
        f=`echo $f - 1 | bc`
        ROTATIONS[$f]=$ROTATION
done

module purge 
module load MMPreproc

source mm_dispatch_preprocessing.sh
mm_dispatch_preprocessing
```

The parameters that were changed/added above are (an explanation of all
parameters can be found [here](Preprocessing_301745659.html)):

-   PREPROC_DIR_TPL: Path to the output folder where the preprocessed
    data will be stored.  
    **Important:** You have to append "/mmpreproc\_%s/" to the desired
    output folder. This is for legacy reasons.

-   RAW_PATH: Path to the first TIFF-file of the OME-TIFF stack.

-   FLATFIELD_PATH: Path to the first TIFF-file in the OME-TIFF stack
    containing the corresponding flat-field images.

-   GL_DETECTION_TEMPLATE_PATH: This is the path to the template
    configuration file, that we created earlier.

-   POS_NAMES: This array defines that names of the positions in the
    OME-TIFF stack that will be processed. The name of a position can be
    obtained from MicroManager:  
    ![](attachments/314948158/314956434.png)

-   TMAX: Setting this value to 5 preprocesses only the first 5 frames
    of the experiment. This is useful for testing the preprocessing
    script before running the actual preprocessing or if there were
    experimental issues at later time points that you want to ignore.
    Once you are confident that the configuration works as expected,
    comment this value out (e.g. by adding a \#, so: \#TMAX=5) or set it
    to the desired value.

-   ROTATION: This is the rotation angle of the image that was determine
    in the section **Generating the template image**.  
    **Important:** You have to enter the negative value of the angle
    reported by ImageJ, because ImageJ uses a different convention for
    the rotation angle than the preprocessing code. Hence we enter 90.0
    instead of the -90.0 that we determined before.

For an explanation of the remaining parameters please see
[here](Preprocessing_301745659.html).

### Running the preprocessing

To run the bash-script you have to add the preprocessing module to your
`.bashrc`:

``` syntaxhighlighter-pre
module use /scicore/home/nimwegen/GROUP/Moma/MM_Analysis/preprocessing_20211105_b6d454f0
```

**Note:** You have to uncomment the corresponding MoMA module while
using the preprocessing and readd it afterwards as explained
[here](Preprocessing_301745659.html).

Open a terminal window and navigate to the location of the bash script.
If you created a new file from scratch you will have to first make it
executable using the command `chmod`. Then launch it:

![](attachments/314948158/314956553.png)

You can monitor the progress of the preprocessing of each position by
running:

``` syntaxhighlighter-pre
watch -n1 'squeue -u $USER'
```

Which gives output like this:

![](attachments/314948158/314956564.png)

### Overview of the preprocessed data

Here will give an overview of the data that the preprocessing outputs.
It located here:

``` syntaxhighlighter-pre
/scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/preprocessed_data
```

This is a screenshot of that folder:

| Overview of the preprocessing output     |
|------------------------------------------|
| ![](attachments/314948158/314959321.png) |

The index images **\*\_GL_index_initial.tif** and
**\*\_GL_index_final.tif** indicate the GL ROIs that were detected and
stored. They show their bounding boxes overlaid on the first and last
frames of the processed frame range:

| Screenshot of initial GL ROI index image showing first frame with overlays. | Screenshot of final GL ROI index image showing last frame with overlays. |
|-----------------------------------------------------------------------------|--------------------------------------------------------------------------|
| ![](attachments/314948158/314960219.png)                                    | ![](attachments/314948158/314960220.png)                                 |

**Important:** GL ROIs are only stored if they lie inside the full frame
image for all time steps. GL ROIs that (partially) move outside of the
full frame due to image drift/shift are discarded (this can happen in
particular for GLs located at the image border).

The GL ROIs of each position are stored in the folders **Pos\*** in
separate GL subfolders:

| Content of the Pos0 folder.              |
|------------------------------------------|
| ![](attachments/314948158/314959327.png) |

Each GL folder contains three files:

| Example folder content for GL3 of Pos0: The minimum and maximum values used for normalization are stored in: *20211026_VNG1040_AB6min_2h_1\_MMStack_Pos0_GL3.csv* A kymograph of the GL vertical center line is stored in: *20211026_VNG1040_AB6min_2h_1\_MMStack_Pos0_GL3_kymo.tif* The GL ROI is contained in: *20211026_VNG1040_AB6min_2h_1\_MMStack_Pos0_GL3.tif * | Screenshots of the first frame in the GL ROI stack. Each FL channel in the input image is output twice: The first duplicate is the flatfield-corrected signal; the second is the unaltered signal. | Screenshots of PhC (left) and FL (right) kymograph images. Again the FL channel is duplicated for the flat-field correct and non-corrected signal. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/314960222.png)                                                                                                                                                                                                                                                                                                                               | ![](attachments/314948158/314960236.png) ![](attachments/314948158/314960239.png) ![](attachments/314948158/314960247.png)                                                                         | ![](attachments/314948158/314960228.png) ![](attachments/314948158/314960229.png) ![](attachments/314948158/314960254.png)                         |

During preprocessing the input images are normalized. Information on the
normalization can be found in the respective normalization log-folder of
each position:

| Screenshot of the normalization log folder of Pos0. | Screenshot of *region_indicator_images\_\_pos_0.tif*. These images indicate the regions, which were used for the normalization of each GL region (red: start of horizontal region; green: end of horizontal region). These images can also helpful for checking if the image registration (i.e. compensating image drift) worked correctly. If so, the positions of the GLs should not change between frames. | Screenshots of *intensity_profile\_\_pos_0\_\_region_0.tif* and *intensity_profile\_\_pos_0\_\_region_1.tif*. These image show the intensity profile that was obtained from the normalization regions in *region_indicator_images\_\_pos_0.tif*. They help in debugging problems with the intensity normalization. |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/314960269.png)            | ![](attachments/314948158/314960304.png)                                                                                                                                                                                                                                                                                                                                                                      | ![](attachments/314948158/314960307.png) ![](attachments/314948158/314960321.png)                                                                                                                                                                                                                                  |

The files in the log folder are intended for debugging. For example, the
bash-script *slurm_Pos0.sh* is the script was run to process *Pos0* on
the sciCORE cluster as a SLURM job. The *slurm_Pos0.log* contains the
log-output from that bash-script.

| Content of the log folder.               | Content of *slurm_Pos0.log*. It contains information on the preprocessing settings and the shift that was measured during image registration. |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/314960331.png) | ![](attachments/314948158/314960345.png) ![](attachments/314948158/314960350.png)                                                             |

## Processing in MoMA

This section explains how to track cells in GL ROI TIFF-stack. This can
be broke down into three steps:

1.  load the TIFF stack and run tracking
2.  curate tracking results
3.  export tracking results to disk

You should run MoMA on a GPU node of the SciCORE cluster in order to get
optimal performance.

All command below should be run within the VNC session (or terminals
within that session) that setup at the start of this tutorial.

**Notes:** You can run MoMA without GPU. However, loading the dataset
will take much longer. Everything else will perform equally fast.

### Setting up MoMA on SciCORE

To use MoMA on Scicore you need to add the corresponding Modules to
.bashrc in your home-folder. E.g. by running:

``` syntaxhighlighter-pre
nano ~/.bashrc
```

To run use MoMA in its most stable version add this line to your
.bashrc.

``` syntaxhighlighter-pre
module use /scicore/home/nimwegen/GROUP/Moma/MM_Analysis/stable_current
```

**Important:**

1.  Most MoMA users run the testing version, which is intended for users
    testing. The reason, is that new features and fixes are pushed to
    this version. For this version add (if in doubt, ask Michael):

    ``` syntaxhighlighter-pre
     module use /scicore/home/nimwegen/GROUP/Moma/MM_Analysis/testing_current
    ```

2.  You must comment the .bashrc entry for the preprocessing, when
    adding this line to your .bashrc. So *comment* out this line:

    ``` syntaxhighlighter-pre
    module use /scicore/home/nimwegen/GROUP/Moma/MM_Analysis/preprocessing_20211105_b6d454f0
    ```

After modifying your .bashrc, either start a new bash-terminal or run

``` syntaxhighlighter-pre
$ source ~/.bashrc
```

to add the changes to your current bash-terminal.

### Starting a session on a GPU node

#### Connecting

To connect to a GPU-node for MoMA by running these two commands in the
same terminal:

``` syntaxhighlighter-pre
>> moma_gpu_session_start
>> moma_gpu_session_connect
```

It should look like this:

![](attachments/314948158/314960623.png)

#### Disconnecting

When you finish your analysis, disconnect simple type \`exit\` twice,
i.e.:

``` syntaxhighlighter-pre
>> exit
>> exit
```

The first command disconnects from the session on the GPU-node. The
second one closes it.

### Tracking and curating a growth lane with MoMA

#### Opening a GL and running first optimization

We will now track GL12 in Pos7 as an example to explain MoMA
functionality. To start moma with this GL run this command in the GPU
node terminal:

``` syntaxhighlighter-pre
moma -tmax 480 -i /scicore/home/nimwegen/GROUP/Moma/Moma_Tutorial/dataset_1/preprocessed_data/Pos7/Pos7_GL12/20211026_VNG1040_AB6min_2h_1_MMStack_Pos7_GL12.tif
```

This will start MoMA to analyze the first 480 frames:

| Starting MoMA for Pos7_GL12 on the first 480 frames. | Running the U-Net model on the PhC image. | Generating segmentation hypotheses/components. |
|------------------------------------------------------|-------------------------------------------|------------------------------------------------|
| ![](attachments/314948158/314961419.png)             | ![](attachments/314948158/314961429.png)  | ![](attachments/314948158/314961430.png)       |

Now run the optimization:

| To start the optimization click "Optimize" button or hit 'o' key. | Optimization running ...                 | Optimization finished. After optimization the GUI will display green overlays indicating the masks of detected cells. In this case there was no optimal solution found within the optimization time (this can happen for more complex GLs, where cells e.g. lyse, etc.). In this case it sometime helps to press 'Optimize' again to continue the optimization. If still no optimal result is found, then we can still continue with curation. Usually optimization performance improves during curation when ILP constraints are introduced by user. So confirm clicking by 'Done'. |
|-------------------------------------------------------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/314961446.png)                          | ![](attachments/314948158/314961433.png) | ![](attachments/314948158/314961432.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

#### Basic GUI interaction

Use the slider at the bottom to scroll through time. You can also use
the Left/Right arrow keys.

| Dragging slider to navigate time steps.  |
|------------------------------------------|
| ![](attachments/314948158/314961486.png) |

To cycle through the different assignment types click on the tab at the
top of an assignment view for a given time step.

| Mapping assignments selected.            | Division assignments selected.           | Exit assignments selected.               | Lysis assignments selected.              |
|------------------------------------------|------------------------------------------|------------------------------------------|------------------------------------------|
| ![](attachments/314948158/314961526.png) | ![](attachments/314948158/314961534.png) | ![](attachments/314948158/314961535.png) | ![](attachments/314948158/314961536.png) |

You can switch assignment views using the keyboard by hitting the keys:

| key | assignment type     |
|-----|---------------------|
| 0   | optimal assignments |
| 1   | mapping             |
| 2   | division            |
| 3   | exit                |
| 4   | lysis               |

When the mouse is hovered over an assignment view only that assignment
view will change. When the mouse is outside of the assignment views, all
assignments will be switched:

| All assignment view switched to mapping assignments. | All assignment view switched to division assignments. | All assignment view switched to exit assignments. | All assignment view switched to lysis assignments. |
|------------------------------------------------------|-------------------------------------------------------|---------------------------------------------------|----------------------------------------------------|
| ![](attachments/314948158/314961565.png)             | ![](attachments/314948158/314961569.png)              | ![](attachments/314948158/314961572.png)          | ![](attachments/314948158/314961570.png)           |

#### Selecting/forcing assignments to correct assignment errors

Assignment error are fixed by selecting/forcing the correct assignment
to be part of the solution. To do this:

1.  Select correct assignment type at the time step.
2.  Hover the mouse at the location of the desired assignment (e.g. next
    the source component).
3.  Use the mouse wheel to scroll through the available assignments at
    the location of the mouse cursor.
4.  Left-click to select the currently highlighted assignment.

MoMA automatically highlights the optimal assignment (i.e. the one
selected by the optimizer) at the position of the mouse. If there is not
optimal assignment at the location of the mouse cursor, it will
automatically highlight the assignment with minimal cost. Most of the
time, this is the desired assignment, which it speeds up curation.

|                                          |                                          |
|------------------------------------------|------------------------------------------|
| ![](attachments/314948158/314961589.png) | ![](attachments/314948158/314961591.png) |

#### Selecting/forcing components

Segmentation can be corrected by selecting/forcing components to be part
of the tracking solution. To do this:

1.  However the mouse over the desired component. The currently optimal
    component will be highlighted.
2.  Use the mouse wheel to scroll through the available components at
    the location of the mouse cursor.
3.  Left-click on the desired component when it is highlighted to
    select/force it as part of the tracking solution. After optimization
    the selected/forced component is highlighted in yellow.

You can unselect/un-enforce a component by clicking on it.

| Optimal component is highlighted in blue, when hovering the mouse over it. | A different component is highlighted with the mouse wheel and selected by left-clicking. | After reoptimizing the forced component is shown in yellow. Accordingly, the corresponding division assignment in the new tracking solution has shift by one time left to the left. | The selection of the component is reverted by left-clicking on the forced (yellow) component and reoptimizing. |
|----------------------------------------------------------------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/314961663.png)                                   | ![](attachments/314948158/314961671.png)                                                 | ![](attachments/314948158/314961672.png)                                                                                                                                            | ![](attachments/314948158/314961696.png)                                                                       |

#### Ignoring components

Components are force-ignored from the solution by right-clicking on
them. Ignored components are highlighted in red.

| An incorrect division assignment occurs at the mother cell at t=449. | Left-clicking on the small target component at the top ignores it and starts optimization. | The ignored component is highlight in red. The (still incorrect) division assignment has shifted to the right by one time step. |
|----------------------------------------------------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/314961711.png)                             | ![](attachments/314948158/314961713.png)                                                   | ![](attachments/314948158/314961712.png)                                                                                        |

#### Selecting and modifying multiple assignments and components (version 0.9 and above)

MoMA 0.9 adds functionality to select ranges of hypotheses that have
assignments between them and modify that selection. This speeds up
curation, in particular when there exists a fragment in the GL, which is
repeatedly assigned to itself between time-steps and must be ignored.

Perform the following actions to range-select hypotheses:

-   Ctrl + LeftClick: Set first hypothesis of the selection range.
-   Ctrl + RightClick: Set last hypothesis of the selection range.

The start- and end-components and connecting components are selected as
indicated by their blue highlighting as shown in these screenshots:

| Ctrl+LeftClick: Select the start-component of the selection-range. Note the location of the mouse-cursor and the component highlighted in blue. | Ctrl+RightClick: Select the end-component of the selection-range. Note the location of the mouse-cursor and the component highlighted in blue. | Example of the highlighted range after finishing the selection Note the components highlighted in blue. |
|-------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/384441085.png)                                                                                                        | ![](attachments/314948158/384441086.png)                                                                                                       | ![](attachments/314948158/384441088.png)                                                                |

You can deselect the highlighted hypotheses by hitting Escape (ESC):

-   ESC: Deselect currently selected hypotheses.

You can perform the following actions on a range-selection:

-   Ctrl + F: Force currently active assignments between selected
    hypotheses. This helps avoid changes to a correctly tracked lineage,
    when performing further modification on the same time-steps later
    on.
-   Ctrl + M: Force mapping-assignments between selected hypotheses.
    This will force the currently active mapping-assignments and replace
    active division assignments with forced mapping-assignments.
-   Ctrl + Shift + D: Force-ignore all division assignments that start
    from selected hypotheses.
-   Ctrl + I: Force-ignore selected hypotheses.
-   Ctrl + R: Remove all constraints on the selected hypotheses and the
    assignments between them.

Example - Use range-selection to force-ignore components:

| Ctrl+I: Ignore the components in the selection range. Note: The red highlighting is only visible, when you deselect the range by hitting ESC. | The ignored components are ignored after optimization. |
|-----------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| ![](attachments/314948158/384441109.png)                                                                                                      | ![](attachments/314948158/384441133.png)               |

Example - Undo force-ignore using Ctrl+R:

| Ctrl+R: With the ignored components still selected hit Ctrl+R to remove constraints. | Hitting escape to deselect the components in the range shows that the are not force-ignored anymore (they are not highlighted in red anymore). | The components are again part of the solution after optimization. |
|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| ![](attachments/314948158/384441145.png)                                             | ![](attachments/314948158/384441146.png)                                                                                                       | ![](attachments/314948158/384441148.png)                          |

Example - Use range-selection to force mapping-assignments:

| Select range across the incorrect division assignment | Ctrl+M: Force mapping-assignments between selected hypotheses. Note the mapping-assignment that is force-selected in addition to the incorrect division assignment. | Result after optimization: The components in the lower branch are not part of the solution anymore, because the forced mapping- assignments prevent their selection. |
|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/384441121.png)              | ![](attachments/314948158/384441122.png)                                                                                                                            | ![](attachments/314948158/384441123.png)                                                                                                                             |

Example - Use range-selection to remove incorrect division-assignment:

| Select range across the incorrect division assignment | Ctrl+Shift+D: Force-ignore outgoing division assignments of selected components. Note: The active division-assignment is highlighted in red to indicate that it is now ignored. | Result after optimization: The previously active division-assignment is not selected anymore (but the tracking result is still incorrect). |
|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/384441158.png)              | ![](attachments/314948158/384441160.png)                                                                                                                                        | ![](attachments/314948158/384441162.png)                                                                                                   |

#### Using deferred optimization to reduce curation time

Often it is necessary to perform multiple curation interactions at once.
In it default setting optimization will run each time the user
(un-)forces and assignment or component. When optimization takes time,
this can significantly slow down the curation process.

In this situation it is helpful to activate the deferred optimization by
unselecting the checkbox **Run optimization on change**. In this mode,
the user can perform multiple modifications at once before running the
optimization. After all desired modifications the user must run the
optimization by clicking the **Optimize** button (or hitting the **O**
key).

|                                          |
|------------------------------------------|
| ![](attachments/314948158/314961617.png) |

#### Filtering assignments using the fluorescence intensity (version 0.9 and above)

Version 0.9 and above can automatically deactivate (force-ignore)
assignments based on the fluorescence (FL) intensity of the source and
target components of an assignment.

This feature is useful, when cells lose their FL signal (e.g.) due to
treatment with antibiotics that target the cell wall. This often leaves
fragments and cadavers of dead cells in the GL, which do not have a FL
signal, but still have sufficient PhC contrast to yield components and
assignments in the tracking model (because they are detected by the
U-Net model).

In these cases, MoMA can be configured to automatically
filter/force-ignore assignments by considering the relative change in FL
intensity of source and target components.

The \`mm.properties\` file contains settings to enable this feature and
to set thresholds for minimum/maximum allowed change in relative
intensity:

**mm.properties settings for fluorescence filtering**

``` syntaxhighlighter-pre
# disable/enable the FL intensity-based filtering
FEATURE_FLAG_FLUORESCENCE_ASSIGNMENT_FILTERING=1
# channel index of the image on which to perform the filtering (index is 0-based); this must correspond to the index of the FL channels (usually this channel 1)
FEATURE_FLUORESCENCE_ASSIGNMENT_FILTERING_CHANNEL_NUMBER=1
# lower threshold for relative decrease in FL intensity
FEATURE_FLUORESCENCE_ASSIGNMENT_FILTERING_INTENSITY_RATIO_THRESHOLD_LOWER=0.5
# upper threshold for relative increase in FL intensity
FEATURE_FLUORESCENCE_ASSIGNMENT_FILTERING_INTENSITY_RATIO_THRESHOLD_UPPER=2.0
```

The screenshots in this table compare tracking results when using FL
based assignment filtering (right) vs. without (left). The tracking
results is significantly improved and reduces the effort of manual
curation.

| Tracking result without filtering assignments. Top: PhC channel shows the cadavers and fragments of dead cells with assignments. Bottom: FL channel shows that many of the assignments are between cells that have lost FL signal. | Tracking result when filtering assignments (using the settings shown above). Top: PhC channel shows the cadavers and fragments of dead cells (as on the left) with assignments. Bottom: FL channel as on the left. Assignment filtering removes most assignments between dead cells and fragments. This improves the tracking result and therefore requires lower curation effort. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](attachments/314948158/385680075.png)                                                                                                                                                                                           | ![](attachments/314948158/385680096.png)                                                                                                                                                                                                                                                                                                                                           |
| ![](attachments/314948158/385680076.png)                                                                                                                                                                                           | ![](attachments/314948158/385680098.png)                                                                                                                                                                                                                                                                                                                                           |

Switching the assignment views to mapping and division, we observe the
automatically deactivated assignments outlined in red:

| Mapping assignment view: Force-ignored (filtered) assignments are outlined in red. | Division assignment view: Force-ignored (filtered) assignments are outlined in red. |
|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| ![](attachments/314948158/385680118.png)                                           | ![](attachments/314948158/385680120.png)                                            |

**Exporting results**

You can export your results by pressing the Export button. This exports
a CSV file containing the cell-lineage information and measurements of
cell-properties (e.g. length, area, total fluorescence, etc.). Note that
exporting can take some time to finish:

| Cell statistics can be exported by clicking the Export button. | The output folder can be changed if needed. It defaults to the directory of the input image, if it was not provided using -o option from the command line (see tip below). | Exporting take a bit of time to finish, because it performs a number of calculation for each cell instance in each frame. | New files in folder after export.        |
|----------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| ![](attachments/314948158/318254757.png)                       | ![](attachments/314948158/318254765.png)                                                                                                                                   | ![](attachments/314948158/318254763.png)                                                                                  | ![](attachments/314948158/318254792.png) |

**TIP:** By default the MoMA will select the input directory that was
provided with argument **-i** in the file selection dialog opens. You
can also directly provide this path with the command-line argument
**-o**, e.g.:

``` syntaxhighlighter-pre
moma -i /path/to/input/image.tiff -i /path/to/output/directory
```

## Attachments:

![](images/icons/bullet_blue.gif)
[moma_usage.mp4](attachments/314948158/314948640.mp4) (video/mp4)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-0-46.png](attachments/314948158/314950704.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-1-20.png](attachments/314948158/314950710.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-12-47.png](attachments/314948158/314950785.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-26-46.png](attachments/314948158/314950853.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-27-19.png](attachments/314948158/314950854.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-30-4.png](attachments/314948158/314950869.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-30-48.png](attachments/314948158/314950873.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-31-1.png](attachments/314948158/314950875.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_15-36-22.png](attachments/314948158/314950902.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_16-4-3.png](attachments/314948158/314951085.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-26_16-4-48.png](attachments/314948158/314951089.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_10-6-34.png](attachments/314948158/314953081.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_10-9-8.png](attachments/314948158/314953086.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_10-10-32.png](attachments/314948158/314953090.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_10-10-56.png](attachments/314948158/314953093.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_10-13-43.png](attachments/314948158/314953099.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_10-28-32.png](attachments/314948158/314953140.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_10-29-29.png](attachments/314948158/314953184.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_11-57-9.png](attachments/314948158/314953576.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-2-32.png](attachments/314948158/314953588.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-8-11.png](attachments/314948158/314953612.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-8-36.png](attachments/314948158/314953614.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-18-3.png](attachments/314948158/314953700.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-19-35.png](attachments/314948158/314953715.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-20-32.png](attachments/314948158/314953723.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-20-55.png](attachments/314948158/314953724.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-21-26.png](attachments/314948158/314953738.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-21-44.png](attachments/314948158/314953740.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-27-14.png](attachments/314948158/314953754.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-35-55.png](attachments/314948158/314953764.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_12-53-40.png](attachments/314948158/314953843.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_13-0-0.png](attachments/314948158/314953871.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_13-5-15.png](attachments/314948158/314953879.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_13-8-35.png](attachments/314948158/314953885.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_13-12-50.png](attachments/314948158/314953899.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_13-13-24.png](attachments/314948158/314953900.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_13-13-58.png](attachments/314948158/314953901.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-27_13-18-46.png](attachments/314948158/314953906.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-28_10-9-49.png](attachments/314948158/314955756.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-28_10-16-17.png](attachments/314948158/314955780.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-28_14-16-49.png](attachments/314948158/314956434.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-28_14-55-22.png](attachments/314948158/314956553.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-28_14-57-1.png](attachments/314948158/314956562.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-28_14-58-15.png](attachments/314948158/314956564.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-30_14-35-55.png](attachments/314948158/314959321.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-30_14-42-7.png](attachments/314948158/314959324.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-30_14-46-39.png](attachments/314948158/314959327.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-4-30_14-48-23.png](attachments/314948158/314959328.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-49-56.png](attachments/314948158/314960214.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-50-23.png](attachments/314948158/314960217.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-50-46.png](attachments/314948158/314960219.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-51-6.png](attachments/314948158/314960220.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-53-7.png](attachments/314948158/314960222.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-56-9.png](attachments/314948158/314960228.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-56-29.png](attachments/314948158/314960229.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-58-32.png](attachments/314948158/314960236.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_10-58-55.png](attachments/314948158/314960239.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-0-19.png](attachments/314948158/314960247.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-1-22.png](attachments/314948158/314960254.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-7-28.png](attachments/314948158/314960269.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-24-29.png](attachments/314948158/314960304.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-27-6.png](attachments/314948158/314960307.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-31-56.png](attachments/314948158/314960321.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-36-22.png](attachments/314948158/314960331.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-42-38.png](attachments/314948158/314960345.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_11-43-3.png](attachments/314948158/314960350.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_12-14-52.png](attachments/314948158/314960439.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_12-24-49.png](attachments/314948158/314960457.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_12-27-15.png](attachments/314948158/314960460.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_12-28-50.png](attachments/314948158/314960464.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_13-41-50.png](attachments/314948158/314960623.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-1-45.png](attachments/314948158/314961419.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-5-51.png](attachments/314948158/314961429.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-6-0.png](attachments/314948158/314961430.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-6-8.png](attachments/314948158/314961431.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-6-20.png](attachments/314948158/314961432.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-6-39.png](attachments/314948158/314961433.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-11-45.png](attachments/314948158/314961446.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-22-10.png](attachments/314948158/314961486.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-29-31.png](attachments/314948158/314961526.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-31-31.png](attachments/314948158/314961531.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-31-46.png](attachments/314948158/314961532.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-32-13.png](attachments/314948158/314961534.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-32-22.png](attachments/314948158/314961535.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-32-36.png](attachments/314948158/314961536.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-40-54.png](attachments/314948158/314961565.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-41-26.png](attachments/314948158/314961569.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-41-55.png](attachments/314948158/314961570.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-42-14.png](attachments/314948158/314961572.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-47-5.png](attachments/314948158/314961589.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-47-50.png](attachments/314948158/314961591.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-58-53.png](attachments/314948158/314961615.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_16-59-24.png](attachments/314948158/314961617.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-11-57.png](attachments/314948158/314961663.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-12-25.png](attachments/314948158/314961671.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-13-1.png](attachments/314948158/314961672.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-23-0.png](attachments/314948158/314961696.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-28-14.png](attachments/314948158/314961709.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-30-7.png](attachments/314948158/314961711.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-31-48.png](attachments/314948158/314961712.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-2_17-33-26.png](attachments/314948158/314961713.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-10_13-17-14.png](attachments/314948158/318254757.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-10_13-18-10.png](attachments/314948158/318254763.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-10_13-18-22.png](attachments/314948158/318254765.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-10_13-20-53.png](attachments/314948158/318254774.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-10_13-27-30.png](attachments/314948158/318254792.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image2022-5-20_10-32-23.png](attachments/314948158/318275148.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[global.png](attachments/314948158/323182901.png) (image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-5-21.png](attachments/314948158/384441080.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-5-54.png](attachments/314948158/384441083.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-6-54.png](attachments/314948158/384441085.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-7-14.png](attachments/314948158/384441086.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-7-48.png](attachments/314948158/384441088.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-24-41.png](attachments/314948158/384441106.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-25-13.png](attachments/314948158/384441107.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-26-34.png](attachments/314948158/384441109.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-27-34.png](attachments/314948158/384441112.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-39-21.png](attachments/314948158/384441121.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-39-33.png](attachments/314948158/384441122.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-40-2.png](attachments/314948158/384441123.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-49-38.png](attachments/314948158/384441133.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-53-39.png](attachments/314948158/384441145.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-54-0.png](attachments/314948158/384441146.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-54-51.png](attachments/314948158/384441148.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_17-59-33.png](attachments/314948158/384441158.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_18-0-20.png](attachments/314948158/384441160.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-5_18-1-21.png](attachments/314948158/384441162.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-6_13-37-48.png](attachments/314948158/385680075.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-6_13-38-5.png](attachments/314948158/385680076.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-6_13-45-20.png](attachments/314948158/385680096.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-6_13-45-34.png](attachments/314948158/385680098.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-6_13-53-50.png](attachments/314948158/385680118.png)
(image/png)  
![](images/icons/bullet_blue.gif)
[image-2023-7-6_13-54-3.png](attachments/314948158/385680120.png)
(image/png)  

Document generated by Confluence on Jul 10, 2023 16:48

[Atlassian](https://www.atlassian.com/)
