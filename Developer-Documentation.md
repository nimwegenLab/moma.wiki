> WARNING: THIS IS A DRAFT VERSION. IT IS NOT YET READY FOR USE.
> - TODO: Merge with Developing-MoMA.md

## Updating Gurobi version

This describes how to update the Gurobi version used by MoMA.

Gurobi LLC does not provide a maven-compatible version of Gurobi from a
central repository. Therefore the Gurobi dependency must be copied to a
local repository in order to include it during the build. The following
steps need to be followed to change this version:

1. Download the desired version (here we assume version 10.0.0 for
    Linux):
    [https://packages.gurobi.com/10.0/gurobi10.0.2_linux64.tar.gz](https://packages.gurobi.com/10.0/gurobi10.0.2_linux64.tar.gz)

2. Copy `gurobi10.0.2_linux64.tar.gz` to `/opt/` and run:

    ``` bash
    tar xvfz gurobi9.5.2_linux64.tar.gz
    ```

    For further instructions see:
    <https://www.gurobi.com/documentation/9.5/quickstart_linux/software_installation_guid.html>

3. Copy `gurobi10.0.2_linux64/gurobi1002/linux64/lib/gurobi.jar` to
    `lib/gurobi.jar` in the MoMA Git repository. Overwrite the previous
    `gurobi.jar`.

4. In `pom.xml` update the following entry to use 10.0.2:

    ``` xml
          <dependency>
                <groupId>gurobi</groupId>
                <artifactId>gurobi-jar</artifactId>
                <version>10.0.2</version>
                <scope>compile</scope>
            </dependency>
    ```

5. In deploy.sh change: `GRB_VERSION="10.0.2"`

6. In Dockerfile change:  

    `ARG GRB_VERSION=10.0.2ARG GRB_SHORT_VERSION=10.0`
