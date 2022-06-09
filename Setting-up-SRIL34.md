# **Compile NEMO, XIOS and tools**

To build the NEMO, XIOS and TOOLS executables the following scripts should be followed in order (Edit ``` make_paths.sh ``` as necessary). 
The scripts are in ``` SRIL34_physics/SCRIPTS/ ```  (accessible here: [SRIL34_physics](https://github.com/NOC-MSM/SRIL34/tree/main/SRIL34_physics)). Note that these routines have been used on Archer2. 

``` 
cd SRIL34_physics/SCRIPTS/
. ./make_paths.sh
. ./make_directories.sh
. ./make_xios.sh
. ./make_nemo.sh 
```

# **Install miniconda**

Install miniconda for python preprocessing
```
cd /work/n01/n01/<user>
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
chmod u+x Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh
```
Install in ``` /work/n01/n01/$USER/miniconda3 ``` when prompted.

Allow it to modify ``` PYTHONPATH ``` in ``` .bashrc ``` Close and open shell