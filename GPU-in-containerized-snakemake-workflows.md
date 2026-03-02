# Finding the GPU/Cuda devices when running a containerized snakemake workflow

Modules of a snakemake workflow normally can not locate CUDA devices when running within an (apptainer) container, even if the GPUs are allocated under "resources".
Apptainer needs the additional argument `--apptainer-args "--nv"` given on the command line, to find the nvidia GPUs.