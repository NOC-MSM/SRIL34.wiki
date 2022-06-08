# **Compile NEMO, XIOS and tools**

To build the NEMO, XIOS and TOOLS executables the following scripts should be followed in order (Edit ``` make_paths.sh ``` as necessary). 
The scripts are in ``` SRIL34_physics/SCRIPTS/ ```  (accessible here: [SRIL34_physics](https://github.com/NOC-MSM/SRIL34/tree/main/SRIL34_physics)).

```cd SRIL34_physics/SCRIPTS/
. ./make_paths.sh
. ./make_directories.sh
. ./make_xios.sh
. ./make_nemo.sh ```