## Table of contents

- [Introduction](#introduction)

## Introduction

This page explains errors that you may encounter during your usage of MoMA.

## Gurobi errors

### Gurobi version error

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
