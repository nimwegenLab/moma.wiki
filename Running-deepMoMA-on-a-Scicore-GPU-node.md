## Steps to run deepMoMA on a Scicore GPU-node

### 0. Modify your `.bashrc` by adding:

``` bash
module use /scicore/home/nimwegen/GROUP/Moma/MM_Analysis/stable/Modules
```

:warning:
Adding a line to load the Moma module on bash startup is a bad idea
since it might create conflict / slow down your session for all other
uses (VNC, Rstudio, etc).

:warning:
This is incompatible with the "legacy" preprocessing module.

### 1. Start the GPU-session:

``` bash
ml MoMA
moma_gpu_session_start
```

Wait for that command to finish and then run:

``` bash
moma_gpu_session_connect
```

### 2. You are now running on a GPU node and can start an analysis by doing
e.g.:

``` bash
moma -i /scicore/home/nimwegen/micuby52/TemporaryFiles/20200616_get_gpu_to_work/test_data/20190515_hi1_med1_med2_rpmB_glu_gly_7_MMStack_Pos25_preproc_GL01/20190515_hi1_med1_med2_rpmB_glu_gly_7_MMStack_Pos25_preproc_GL01.tif
```

### 3. Terminating your analysis session:  
**Important:** After finishing your analysis you will have to call exit
twice.

``` bash
exit # <- exits SSH access to the GPU node
exit # <- exits the interactive SLURM session, which is was started by moma_gpu_session_start; if you do not do this, the session on the GPU node will continue existing and block resources there
```
