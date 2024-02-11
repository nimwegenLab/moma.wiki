> WARNING: THIS IS A DRAFT VERSION. IT IS NOT YET READY FOR USE.
> - TODO: Merge with Developing-MoMA.md

## Configuring Gurobi as dependency for development

This describes how to update the Gurobi version used by MoMA.

Gurobi LLC does not provide a Maven packages on the Maven central repository before Gurobi versions `<10.0.3`. Therefore the Gurobi dependency must be copied to a local repository in order to include it during the build. The following steps need to be followed to change this version:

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

## Setting up the development environment

### Installing IntelliJ IDEA

MoMA was developed using [IntelliJ IDEA](https://www.jetbrains.com/help/idea/getting-started.html), which is a Java IDE. The professional edition is free for academic use. The community edition is free for all uses.

You can find instructions on how to install IntelliJ IDEA [here](https://www.jetbrains.com/help/idea/installation-guide.html). Development was exclusively under Linux, so this the recommended OS for development. However, IntelliJ IDEA is also available for Windows and MacOS.

You should also be able use [Eclipse IDE](https://www.eclipse.org/downloads/) for development, but it is untested.

### Importing MoMA source-code

1. Clone the MoMA repository:

   ``` bash
   git clone https://github.com/nimwegenLab/moma.git
   ```

   This creates the directory `moma` in the current directory.

1. Open IntelliJ IDEA and select `Import Project`. Navigate to the `moma` directory and follow the instructions for import.
1. You can now build MoMA from within IntelliJ IDEA by selecting in the menu: `Build -> Build Project` (shortcut: `ctrl+F9`).

### Developing and running MoMA on Git topic branch

The repository includes this script in its root directory: `start_topic_branch.sh`. This script allows you to quickly setup a new topic branch for development, along with sample-data (you need to configure this) and a test-class.

You need to edit these paths in the script to suite your environment:

```sh
devel_data_folder="<DEVELOPMENT DATA DIRECTORY>"
template_class_path="<MOMA GIT REPOSITORY ROOT>/src/test/java/com/jug/TEMPLATE_CLASS_FOR_INTERACTIVE_TESTING.java"
image_file_name="20211026_VNG1040_AB6min_2h_1_MMStack_Pos7_GL12.tif"
config_file_name="mm.properties"
...
topic_data_template_folder="$devel_data_folder/<SUBFOLDER WITH YOUR TEMPLATE DATA>"
```

where:

- `<DEVELOPMENT DATA DIRECTORY>`: The directory where you want to store the test data. You will need to create this directory.
- `<MOMA GIT REPOSITORY ROOT>`: The path to the root-directory of the `moma` Git repository.
- `<SUBFOLDER WITH YOUR TEMPLATE DATA>`: Subdirectory that contains your template data that is used to create the data-directory for the test.

You can now, run e.g. the command `./start_topic_branch.sh feature 20230930-my-new-feature` and confirming the prompts will create the following output:

```bash
$ ./start_topic_branch.sh feature 20230930-my-new-feature
The full topic branch name is:
        feature/20230930-my-new-feature
Continue? (y/n)y

Branching from current branch:
        release/v0.9
Continue? (y/n)y

Session type:
        feature
Session name:
        20230930-my-new-feature
Starting feature session on branch:
        feature/20230930-my-new-feature
The data folder for this session is:
        /home/micha/Documents/01_work/15_moma_notes/02_moma_development/feature/20230930-my-new-feature
The class for this session is:
        /home/micha/Documents/01_work/git/MoMA/src/test/java/com/jug/feature/Feature__20230930_my_new_feature.java
Switched to branch 'feature/20230930-my-new-feature'
[feature/20230930-my-new-feature 20356410] "Started new feature-session. Commiting test-class for this session: Feature__20230930_my_new_feature.java"
 1 file changed, 62 insertions(+)
 create mode 100644 src/test/java/com/jug/feature/Feature__20230930_my_new_feature.java
```

This is an example-excerpt from the test-class that was generated by the previous command, which contains methods for calling MoMA in different modes with the provided test-data:

```java
// [elided code]

    public static void main(String[] args) {
        Feature__20230930_my_new_feature tests = new Feature__20230930_my_new_feature();

        tests.run_interactive();
    }

// [elided code]

    public void run_interactive() {
        Path inputPath = Paths.get(datasetsBasePath, datasetSubfolder, "20211026_VNG1040_AB6min_2h_1_MMStack_Pos7_GL12.tif");
        Path properties_file_path = Paths.get(datasetsBasePath, datasetSubfolder, "mm.properties");
        analysisName = "test_interactive";
        startMoma(false, inputPath.toString(), null, tmin, tmax, false, new String[]{"-f", "-p", properties_file_path.toString(), "-analysis", analysisName});
    }

// [elided code]
```

Supported arguments for topic-branches are:

- `feature`: branch to develop a new feature
- `bugfix`: branch to fix a bug
- `exploration`: branch to explore e.g. a new feature/functionality
- `cleanup`: branch to cleanup code; e.g.: refactor or remove unused code

## Releasing a new version of MoMA

> WARNING: Work in progress. This section is not yet complete.
> This section needs to describe how one can create a release using Docker and DockerHub.

## Using TensorFlow GPU

Setup instructions:

- To setup TensorFlow GPU support follow the instructions here: <https://www.tensorflow.org/install/gpu>
- Add `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH` in the configuration of the run/debug configuration in IntelliJ IDEA for your test.

Note on testing code with TensorFlow GPU:

- Running TensorFlow on GPU outputs slightly different numerical results for predictions from CPU. This is not a problem for the MoMA analysis, but it is a problem for some tests, which assert the output against reference data that was produced using TensorFlow on CPU and do not consider numeric imprecision. Therefore, it is recommended to not use TensorFlow on GPU during development or when running tests.

<!---
TODO: Add section on how to configure TensorFlow GPU

- Original "Run/Debug configuration" for the test (defined in  ):
	- LD_LIBRARY_PATH: /home/micha/bin/fiji-linux64/Fiji.app/lib/linux64:/opt/gurobi811/linux64/lib:/usr/local/cuda/lib64
	- PATH: /usr/local/cuda/bin:/opt/gurobi811/linux64/bin:/home/micha/.local/bin:/home/micha/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
- To run without GPU use the following settings (as opposed to the ones above): 
	- LD_LIBRARY_PATH=/opt/gurobi811/linux64/lib:/usr/local/cuda/lib64
	- PATH=/opt/gurobi811/linux64/bin:/home/micha/.local/bin:/home/micha/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
--->
