## Table of contents

- [Introduction](#introduction)

## Introduction

This page explains errors that you may encounter during your usage of MoMA.

## Gurobi errors

### Gurobi library version error

#### Description

When trying to execute MoMA 0.9.x (which depends on Gurobi version **8.1**) from a script that sets the Gurobi path with Gurobi version **10**, you will encounter:

![Gurobi version error](images/gurobi_version_error.png)

with the following stack trace:

```sh
java.lang.UnsatisfiedLinkError: no GurobiJni81 in java.library.path
	at java.lang.ClassLoader.loadLibrary(ClassLoader.java:1860)
	at java.lang.Runtime.loadLibrary0(Runtime.java:843)
	at java.lang.System.loadLibrary(System.java:1136)
	at gurobi.GurobiJni.<clinit>(GurobiJni.java:261)
	at gurobi.GRBEnv.<init>(GRBEnv.java:43)
	at com.jug.intialization.SetupValidator.checkGurobiInstallation(SetupValidator.java:13)
	at com.jug.MoMA.main(MoMA.java:74)
```

#### Solution

The problem is caused by incorrect settings for the environment variables `GUROBI_LIB_PATH` and `GUROBI_HOME`, which need to be set correctly.

For MoMA versions `<=v0.9.6` (for 0.9.x branch) and `<=v0.10.1` (for 0.10.x branch), which use Gurobi 8, the following settings are correct:

```sh
export GUROBI_LIB_PATH="/opt/gurobi811/linux64/lib"
export GUROBI_HOME="/opt/gurobi811/linux64"
export PATH="${PATH}:${GUROBI_HOME}/bin"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"
export GRB_LICENSE_FILE="/home/micha/Documents/LicenseFiles/gurobi.lic"
```

For newer versions of MoMA, which use Gurobi 10, the following settings are correct:

```sh
export GUROBI_LIB_PATH="/opt/gurobi1002/linux64/lib"
export GUROBI_HOME="/opt/gurobi1002/linux64"
export PATH="${PATH}:${GUROBI_HOME}/bin"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"
export GRB_LICENSE_FILE="/home/micha/Documents/LicenseFiles/gurobi.lic"
```

Here are two script examples that use the setting above to execute MoMA on a local machine during development:

- [Example shell script to launch MoMA using Gurobi 8](scripts/moma__gurobi_8.sh)
- [Example shell script to launch MoMA using Gurobi 10](scripts/moma__gurobi_10.sh)

### Gurobi license error

#### Description

Gurobi 10 supports a the [Web License Service (WLS)](https://www.gurobi.com/features/web-license-service/). This allows Gurobi to run inside containers, such as Docker containers provided the host/container has internet access. Therefore MoMA switched to Gurobi 10 to enable containerization (**>=v0.9.8** for the **v0.9.x** releases; **>=v0.10.2** for the **v0.10.x** releases).

Gurobi **8** does not support WLS. If you accidentally start a MoMA version that uses Gurobi 8 with a WLS license, you will get the following error:

```sh
gurobi.GRBException: No HostID specified in license file - license file '/home/micha/Documents/LicenseFiles/gurobi_web_license.lic'
	at gurobi.GRBEnv.<init>(GRBEnv.java:47)
	at com.jug.intialization.SetupValidator.checkGurobiInstallation(SetupValidator.java:13)
	at com.jug.MoMA.main(MoMA.java:74)
```

#### Solution

Use a non-WLS license with MoMA versions that use Gurobi 8 (i.e. non-containerized versions of MoMA). Use the WLS only with the containerized versions of MoMA.

### MMPreproc module cannot be found

#### Description

When trying to run the **containerized** preprocessing the following error is encountered:

```sh
Lmod has detected the following error: The following module(s) are unknown: "MMPreproc"

Please check the spelling or version number. Also try "module spider ..."
It is also possible your cache file is out-of-date; it may help to try:
$ module --ignore-cache load "MMPreproc"

Also make sure that all modulefiles written in TCL start with the string #%Module

./20230830__lis__process_positions.sh: line 38: mm_dispatch_preprocessing.sh: No such file or directory
./20230830__lis__process_positions.sh: line 39: mm_dispatch_preprocessing: command not found
```

#### Solution

This can be caused when the preprocessing script contains the following lines:

```sh
module purge 
module load MMPreproc
```

These lines are used in the preprocessing scripts, when using the non-containerized preprocessing versions. However, the module name of the containerized preprocessing was changed. Therefore this directive will purge the containerized preprocessing module, but not reload it.

The solution is to remove these lines from the preprocessing script, when using the containerized preprocessing module.
