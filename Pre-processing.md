## Input data

We expect you have image data acquired with your Mother Machine. If a single time point looks anything like the sample image below, we are in business.

![example raw image](images/example_raw_frame_SMALL.png)

If you use fluorescence imaging, read our notes on [Preprocessing Fluorescence Images](Preprocessing-Fluorescence-Images).
![example fluorescence image](images/example_fluo.png)

## Procedure

For a given image sequence, each growth channel is analyzed independently. For that matter we need to

1. align (["register"](Image-Registration)) all frames of your image sequence
1. [extract each growth channel as an independent dataset](Growth-Channel-Separation) that can be processed by MoMA

The output of the pre-processing will be a sequence of image stacks, each containing all available time points and color channels for one of the growth channels.

## Command line preprocessing

If needed, the preprocessing steps may be run [from the command line](Preprocessing-From-The-Command-Line).
