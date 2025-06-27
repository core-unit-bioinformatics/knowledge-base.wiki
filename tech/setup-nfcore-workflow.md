author | date | tags
--- | --- | ---
KH | 2023-01-31 | nextflow, workflow, nf-core, installation, setup

# Setup nf-core workflows

Table of contents

- [Setup nf-core workflows](#setup-nf-core-workflows)
  - [What is Nextflow and Nextflow core? ](#what-is-nextflow-and-nextflow-core-)
  - [Running nf-core workflows ](#running-nf-core-workflows-)
    - [0. Install nextflow und nf-core packages in conda environment  ](#0-install-nextflow-und-nf-core-packages-in-conda-environment--)
    - [1. Download the workflow / offline usage ](#1-download-the-workflow--offline-usage-)
    - [2. Configuration of workflow ](#2-configuration-of-workflow-)
    - [2.1 Creating a parameter file ](#21-creating-a-parameter-file-)
      - [2.2 Predefined configuration profiles ](#22-predefined-configuration-profiles-)
      - [2.3 Resource Caps ](#23-resource-caps-)
      - [2.4 Optional: Modify resources for specific processes ](#24-optional-modify-resources-for-specific-processes-)
      - [2.5 Optional: Extra arguments for processes ](#25-optional-extra-arguments-for-processes-)
    - [3. Running the workflow ](#3-running-the-workflow-)
    - [4. Debugging the workflow ](#4-debugging-the-workflow-)
    - [Debug nextflow and architecture errors](#debug-nextflow-and-architecture-errors)
    - [How to find files in failing process/tools](#how-to-find-files-in-failing-processtools)

## What is Nextflow and Nextflow core? <a id="Whatis"></a>

[Nextflow](https://www.nextflow.io/) is a workflow scripting language commonly used in bioinformatic applications.
Around nextflow, a large community of researchers develops standards for pipelines and provides a big catalogue of curated workflows called [nextflow core (nf-core)](https://nf-co.re/).
The nf-core community also provides a toolbox package `nf-core` for creating and running workflows, available through [pip](https://pypi.org/project/nf-core/) and [bioconda](https://anaconda.org/bioconda/nf-core).

## Running nf-core workflows <a id="Runningnf"></a>

You were browsing through the [nf-core workflow catalogue](https://nf-co.re/pipelines) and found the desired workflow?
Great! The next steps guide you through the process of running it on CUBI infrastructure.

### 0. Install nextflow und nf-core packages in conda environment  <a id="installation"></a>

To avoid annoying dependency issues the `nextflow` and `nf-core` packages should be installed and run via a conda environment.
A working `yml` file for which this guide was tested looks like this:

```
name: nextflow-env
dependencies:
  - Python=3.10.*
  - mamba=1.5.6
  - nextflow=23.10.1
  - nf-core=2.11.1
```

### 1. Download the workflow / offline usage <a id="Downloadeverything"></a>

It is recommended to download the workflow, also for offline usage.
For offline usage of Nextflow, also add `export NXF_OFFLINE='true'` (all lower case of 'true' is important!) to your `.bashrc` or scripts to avoid nextflow looking online for updates.
More information at [https://nf-co.re/docs/usage/offline](https://nf-co.re/docs/usage/offline).

The download can be automated using the `nf-core download` command, which is part of the nf-core tools package and prompts you through the necessary options for downloading.
You can also specify them through the CL (Command Line).

NOTE: Nextflow can store and pull previously downloaded singularity images from a local cache folder, which is recommended by , e.g., using `export NXF_SINGULARITY_CACHEDIR=~/singularity_dir` (also see [here](https://www.nextflow.io/docs/latest/singularity.html#singularity-docker-hub))

Here is an example for the nf-core bamtofastq workflow:

```bash
If using nf-core version <3.0.0 :
nf-core download bamtofastq --revision 2.1.0 --compress none --container-system singularity

If using nf-core version >=3.0.0 :
nf-core pipeline download bamtofastq --revision 2.1.0 --compress none --container-system singularity
```

This will create the following three folders within `nf-core-bamtofastq-2.1.0/`:

1. `<workflow version>`: Workflow code from the github repository. The folder name always correspond to the version tag from the workflow github repository, in this example `2_1_0`.
2. `singularity`: Containers for workflow processes, e.g., singularity containers.
3. `configs/`: basic configs and preconfigured [institutional configs](https://github.com/nf-core/configs).

Moreover, some workflows need additional databases.
Most nf-core workflows use the human reference genome that is provided for nf-core workflows through the AWS iGenomes collection.
More information for usage with nf-core at [nf-core reference genomes](https://nf-co.re/docs/usage/reference_genomes).
You can get the download command for specific datasets from [AWS-iGenomes](https://ewels.github.io/AWS-iGenomes/).
For example, downloading the human reference genome GRCh38 assembled for usage with GATK (>20 GB):

```bash
aws s3 --no-sign-request --region eu-west-1 sync s3://ngi-igenomes/igenomes/Homo_sapiens/GATK/GRCh38/ db/references/Homo_sapiens/GATK/GRCh38/
```

Within your nextflow parameters, you need to specify the igenomes base directory and the reference genome using the parameters `igenomes_base` (pointing to the iGenomes directory, e.g. `db/references/`) and `genome` (Name of reference downloaded, e.g. `GATK.GRCh38`).
If `igenomes_base` is not defined, it will automatically catch it from the internet source defined in `conf/igenomes.config`.  
Further, some workflows require workflow-specific references that need to be separately downloaded, e.g., the VEP cache in sarek.

### 2. Configuration of workflow <a id="Configurationof"></a>

For generally configuring nextflow workflows for your infrastructure, see the [nextflow config tips](nextflow-config).

### 2.1 Creating a parameter file <a id="Creatinga"></a>

The params file is required for configuring your nf-core workflow.
For this, you can use the `nf-core launch` command.
For example, after you downloaded the bamtofastq workflow:

```
If using nf-core version <3.0.0 :
nf-core launch -x -a nf-core-bamtofastq-2.1.0/<workflow version>/

If using nf-core version >=3.0.0 :
nf-core pipeline launch -x -a nf-core-bamtofastq-2.1.0/<workflow version>/
```

The `-a` and `-x` flags ensure, all parameters will be displayed and configurable.  
You will be guided through a web or CL-based interface to configure all parameters.
In the end, it will create the `nf-params.json`, which can be provided via the -params-file flag.

For choosing the right parameters and writing the `samplesheet.csv`, you can read the documentation of the respective workflow, e.g., for bamtofastq at [https://nf-co.re/bamtofastq](https://nf-co.re/bamtofastq).

#### 2.2 Predefined configuration profiles <a id="Predefconfig"></a>

Several configuration profiles are [predefined for nf-core workflows](https://nf-co.re/usage/configuration#basic-configuration-profiles) that specialize on usage with container systems.
Important are profiles as `singularity`, `docker`, or `conda` for usage of containers in the workflow.
For example, if you downloaded the workflow using singularity images, you need to enable the singularity profile with `-profile singularity`.  
Also, some pipelines include the `test` profile for running automatic test samples (internet connection required) once you set up the workflow.
These test profiles usually require internet connection.

#### 2.3 Resource Caps <a id="Rescaps"></a>

Nf-core workflows allow the definition of resource _caps_ that prevent nextflow to submit jobs with higher resources as required.
These should exceptionally be configured in the `run.config` file as shown here, as these are specific for the infrastructure.
The recommended use is within the infrastructure-specific profiles, e.g., in the `hilbert` profile:

```
params {
    // maximum HPC job resources for jobs
    max_memory = 200.GB
    max_cpus = 32
    max_time = 72.h
}
```

More information at [max-resources](https://nf-co.re/docs/usage/configuration#max-resources).

#### 2.4 Optional: Modify resources for specific processes <a id="Modres"></a>

The resource requirements of nextflow processes are specified in process labels which are defined in the `base.config` file within the workflow.
If a process exits because of lacking resources, Nextflow automatically retries the process with doubled resources until it reaches the specified `max_memory`, `max_cpus` or `max_time` values. Hence, you can increase these parameters and restart the process.

To avoid long runtimes, e.g., due to several retries by nextflow or too low numbers of CPU cores for big datasets, you can also increase the resource requirements for specific processes in the _process_ scope within a separate `run.config` file.

Each process contains a label that specifies its resource requirements (see `nextflow.config` file) that can be overwritten, e.g., like this for the medium label:

```
process {
  withLabel:process_medium {
    cpus = 32
  }
}
```

More information at [tuning-workflow-resources](https://nf-co.re/docs/usage/configuration#tuning-workflow-resources)

#### 2.5 Optional: Extra arguments for processes <a id="Exttraarg"></a>

For most processes in nf-core workflow and modules you can also define extra arguments or flags for the running command using the process name and the `ext.args` argument. For example, we can define another flag for the VEP process in sarek:

```
process {
	withName: 'ENSEMBLVEP' {
    	ext.args         = '--everything'
    }
}
```

More information about nf-core configurations can be found at [https://nf-co.re/usage/configuration](https://nf-co.re/usage/configuration).

### 3. Running the workflow <a id="Runningthe"></a>

You downloaded all files, specified your parameters in `nf-params.json` and added the infrastructure configuration as separate profile in `run.config`?
Great! Now, you can run your workflow using the `nextflow run` command, e.g., for the bamtofastq workflow on HILBERT:

```
nextflow run nf-core-bamtofastq-2.1.0/<workflow version> \
-profile singularity,hilbert \
-c run.config \
-params-file nf-params.json
```

> NOTE: If the workflow exits unsuccessfully, e.g. due to a wrongly specified parameter, you can relaunch this command by adding the `-resume` flag.

For debugging, you can also have a look at the log file `.nextflow.log` or into the `pipeline_info/` folder within your results directory.

### 4. Debugging the workflow <a id="Debugging"></a>

If you experience errors or other problems with your workflow you should run the workflow in a debugging mode to find the problems or get additional information regarding the cause of the problem(s).

### Debug nextflow and architecture errors

Some errors of the pipeline are not related with the pipeline but with the architecture running the pipeline or nextflow. Nextlow enables to debug the pipeline by using the variable NXF_DEBUG, for example, if the user wants to debug an error not related with the data or a tool, it can set the variable before running `export NXF_DEBUG=3`.

```
Env variable `NXF_DEBUG` is used to control debug options in executed BASH scripts 
        - 0: no debug 
        - 1: dump current environment in the `.command.log` file 
        - 2: trace the execution of user script adding the `set -x` flag 
        - 3: trace the execution of wrapper scripts 
```

For specific errors, and details about how nextflow is executed on each architecture, please read the details in [Nextflow executors](https://www.nextflow.io/docs/latest/executor.html).

### How to find files in failing process/tools

When running the pipeline nextflow stores the intermediate files and running scripts into a root folder called `work/step_running_hash/` (e.g. /work/94/dfdfb63d5816c9c65889ae34511b32/). When the pipeline fails it gives the absolute path of the folder where the step that has failed is stored. The user can go inside the folder and detect the error that has been thrown by the tool or the pipeline.

Detailed information regarding the files in the task execution directory can be found [here](https://training.nextflow.io/basic_training/debugging/).

Additionally, Nextflow offers a `debug` mode that can be enabled by passing `debug` as an additional value to the `-profile` option (the order is important, later entries overwrite earlier ones!)
This option should NOT be used by default because the result of that setting is to always retain the work directory instead of cleaning it. 

However; nextflow doesn't collect machine information by default, which makes finding server related issues impossible. To include those information in your debugging run you have to add the options `-with-trace` and `-with-timeline` to your nextflow run command.

Using the example from above the nextflow run command in `debugging` mode would look like this

```
nextflow run nf-core-bamtofastq-2.1.0/<workflow version> \
-profile singularity,hilbert,debug \
-c run.config \
-params-file nf-params.json \
-with-trace \
-with-timeline
```
