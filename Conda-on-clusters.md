
# Creating conda environments on clusters without internet access


Problem: 
- You want to create a conda environment on a cluster without internet access, but conda tries to access the internet to download packages.

Solution:
- Clusters without internet access should have local mirrors of the conda packages you want to install.
- Follow the steps in the Hilbert tutorial (https://wiki.hhu.de/spaces/HPC/pages/184942779/Conda) to create a .condarc file (or modify a present file), that tells your conda installation how to access those packages.
- This of course works for Hilbert. The path may differ for other clusters.

Follow-up problem:
- Sometimes it is not clear, where the .condarc file is (or should be) stored. So, even if you create a .condarc file (or modify a present file), it is possible, that your conda installation accesses a different .condarc file.
- This can e.g. happen after a re-installation of conda.

Follow-up solution:
- Find out which .condarc file your conda installation accesses and modify that one with an editor of your choice.
- The command for this is: `conda config --show-sources`
- If multiple locations are shown, the first path is prioritized. Hence it should be sufficient to modify the corresponding file.
