This quick user guide gives short instructions on how to run the MoMA Fiji plugins in order to process your data.

# Input data organisation

We assume your microscope acquired a series of images showing the mother machine as a time series, e.g. looking like this:
<div align="center"><img src="https://github.com/fjug/MoMA/wiki/images/example_raw_frame_SMALL.png" width="500"></div>

If you use fluorescence imaging, read our notes on [Preprocessing Fluorescence Images](Preprocessing-Fluorescence-Images).<div align="center"><img src="images/example_fluo.png" width="500"></div>

Either the images are saved as image stack in .tif format. If not, MoMA expects a folder of 2D images, one image file per time frame. If you acquired two colour channels, there should be two image files per time point. The files should all be located in one folder. Filenames should contain the sequence _tx_cy.tif, where x corresponds to the time frame number and y corresponds to the channel number. Both, x and y must include leading zeros so that the numbers always have 4 digits. An example folder would look like this:
<div align="center"><img src="https://github.com/fjug/MoMA/wiki/images/moma_data_preparation.png" width="500"></div>

# Mother Machine Analysis

After starting Fiji, run MoMA from the Fiji menu entry _Plugins > MoMA > MoMA Application processing a file or folder_. A dialog will open asking for the file/folder location where the raw image sequences are saved:

<div align="center"><img src="https://github.com/fjug/MoMA/wiki/images/moma_pipeline_config2.png" width="400"></div>

After clicking _Ok_, MoMA will preprocess the images. The first step is image registration between time frames. The second step is extracting growth channels which will be listed and further processed afterwards. Both processes are fully automatic. If there are any issues with these steps, look here for detailed information:

* [Image Registration](Image-Registration) and
* [Growth Channel Separation](Growth-Channel-Separation)

After the growth channels are separated, MoMA will open a dialog where you can select the growth channel dataset to analyse:
<div align="center"><img src="https://github.com/fjug/MoMA/wiki/images/moma_dataset_selection.png" width="300"></div>

MoMA will then open the main user interface allowing curation of an automatically determined tracking solution:
<div align="center"><img src="https://github.com/fjug/MoMA/wiki/images/moma_main_gui3.png" width="500"></div>

Click the "Optimise" button in order to display a first potential tracking solution. Details on the main user interface can be found here:

* [MoMA: The moma user interface](MoMA#the-moma-user-interface)

Use the _Export data_ button to finally save your analysis results. A dialog will show up, where you can select what to export:
<div align="center"><img src="https://github.com/fjug/MoMA/wiki/images/moma_export_data.png" width="300"></div>

When exporting data, you can change the output folder manually. It is recommmend to keep the suggested output folder, because then MoMA can differentiate between growth channels which were processed already and which not. Thus, when you run the _MoMA pipeline_ plugin again, you will see a * marker behind all data sets which were analysed already.

# Output data organisation

MoMA generates new subfolders inside the input folder representing the individual processing steps. The analysis result data is stored in the folder _3 analysed_ :
<div align="center"><img src="https://github.com/fjug/MoMA/wiki/images/moma_data_postprocessing2.png" width="500"></div>

Further information on the structure of the analysis result files can be found here:

* [Post-processing](Post-processing)
