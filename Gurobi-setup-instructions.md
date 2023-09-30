## Table of contents

- [Introduction](#introduction)
- [List of used Gurobi versions](#list-of-used-gurobi-versions)
- [Gurobi setup instructions](#gurobi-setup-instructions)
- [Example configurations](#example-configurations)
  - [Gurobi 8.1](#gurobi-81)
  - [Gurobi 10.0.2](#gurobi-1002)

## Introduction

MoMA uses the Gurobi optimizer. Containerized versions of MoMA include Gurobi. For these you only need to obtain a Gurobi license as described [here](https://www.github.com/nimwegenlab/moma-module). You only need to install Gurobi on your machine, if you want to run MoMA without containerization or to develop MoMA.

## List of used Gurobi versions

Different versions of MoMA use different versions of Gurobi. Specifically, non-containerized MoMA versions use Gurobi 8.1, whereas containerized versions use Gurobi 10. The switch to Gurobi 10 was required to enable MoMA to run inside containers, which is not supported by Gurobi 8.

The following table summarizes the mapping between MoMA versions and Gurobi versions:

| MoMA version | Gurobi version | Containerized version available? |
| :---: |:---:|:---:|
| <=0.9.6 | 8.1 | no |
| 0.9.8 | 10.2 | yes |
| 0.9.9, 0.9.10 | 10.3 | yes |
| 0.10.1 | 8.1 | no |
| >=0.10.2 | 10.2 | yes |

## Gurobi setup instructions

Setup instruction for Gurobi on Linux are available here:

- [Gurobi 10 installation guide](https://www.gurobi.com/documentation/10.0/quickstart_linux/software_installation_guid.html)
- [Gurobi 8.1 installation guide](https://www.gurobi.com/documentation/8.1/quickstart_linux/software_installation_guid.html)

Their content is summarized in the [example configurations](#example-configurations) below.

## Example configurations

Gurobi needs the environment variables `GUROBI_LIB_PATH`, `GUROBI_HOME`, `PATH`, `LD_LIBRARY_PATH`, and `GRB_LICENSE_FILE` to be set correctly in your `.bashrc` or a MoMA launch-script.

This section shows example configuration entries for Gurobi in your `.bashrc`. The examples assume the default Gurobi install path (i.e. `/opt/gurobi<VERSION>/`). You will need to replace `<PATH TO THE GUROBI LICENSE FILE (gurobi.lic)>` with the path to your Gurobi license file. Additional information can be found in the installation guides linked above.

### Gurobi 8.1

```sh
export GUROBI_LIB_PATH="/opt/gurobi811/linux64/lib"
export GUROBI_HOME="/opt/gurobi811/linux64"
export PATH="${PATH}:${GUROBI_HOME}/bin"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"
export GRB_LICENSE_FILE="<PATH TO THE GUROBI LICENSE FILE (gurobi.lic)>"
```

### Gurobi 10.0.2

```sh
export GUROBI_LIB_PATH="/opt/gurobi1002/linux64/lib"
export GUROBI_HOME="/opt/gurobi1002/linux64"
export PATH="${PATH}:${GUROBI_HOME}/bin"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"
export GRB_LICENSE_FILE="<PATH TO THE GUROBI LICENSE FILE (gurobi.lic)>"
```