The code GeoFlood is a new distributed parallel adaptive computational model for overland flows based on shallow water equations on mapped logically Cartesian adaptive meshes.
The model is written in C, C++, CUDA, Fortran and uses the ForestClaw library. The Code has both a CPU and GPU parallelised version, which a user can switch between using a flag in the setrun.py file.

# GeoFlood extensions
GeoFlood is linked to [ForestClaw](http://www.forestclaw.org/ForestClaw) which is a parallel library for solving PDEs on dynamic adaptive quadtree or octree meshes. Based on the highly scalable [p4est](http://www.p4est.org/) quadtree/octree meshing library, ForestClaw can take advantage of distributed parallelism on desktops, clusters, as well as supercomputers.

# Building and installing GeoFlood 
For the instructions below, we assume that you have already installed the Forestclaw library using `cmake`, if not then see the following steps on [installing-preliminaries](https://github.com/ForestClaw/forestclaw/wiki/Install-preliminaries) and [forestclaw-installation-for-geoflood](https://github.com/KYANJO/GeoFlood/wiki/ForestClaw-build-and-configuration-for-GeoFlood) to get preliminaries and ForestClaw installed, respectively.

- *If you are operating on a high-performance computing (HPC) machine, make sure that all necessary packages mentioned in [installing-preliminaries](https://github.com/ForestClaw/forestclaw/wiki/Install-preliminaries) are properly installed or loaded before you begin.*
- *For those configuring the hybrid CPU/GPU version, please make sure of the following:*
  - *Beyond the initial dependencies, ensure that the CUDA drivers and toolkit are installed. Check their installation by running: `$ nvidia-smi` and `$ nvcc --version`. If they are not installed, follow the instructions at [cuda-preliminaries](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_local) for proper setup.*
  - *HPC users should ensure that the CUDA toolkit is actively loaded in your computing session.*
  - *Using a CUDA version no earlier than 11.0 is recommended.*

Assuming you have all dependencies installed, followed directly the ForestClaw building and installation instructions, and have an environment variable `FCLAW` that points to a super-directory containing your ForestClaw source code and build directories. Then the following steps will have GeoFlood built and running.

1. Clone the GeoFlood source code 
```
$ cd $FCLAW 
$ git clone https://github.com/KYANJO/GeoFlood.git
```
2. Configure the build:

   i). Transfer the provided script into a new file named `$FCLAW/config-geoflood.sh`. Make sure to verify that `FCLAW_PATH` correctly points to your `forestclaw_build` directory:
   ```
   #!/usr/bin/env bash

   FCLAW_PATH="../forestclaw-build/local"

   cmake configure \
    -DP4EST_ROOT=${FCLAW_PATH} \
    -DSC_ROOT=${FCLAW_PATH} \
    -DFORESTCLAW_ROOT=${FCLAW_PATH} \
    -DCMAKE_C_COMPILER=mpicc \
    -DCMAKE_CXX_COMPILER=mpicxx \
    -DCMAKE_C_FLAGS="-O2 -g -Wall -std=c99 -lz" \
    -DCMAKE_CXX_FLAGS="-O2 -g -Wall -std=c++17" \
    -DCMAKE_Fortran_COMPILER=gfortran \
    -DCMAKE_Fortran_FLAGS="-O2 -g -Wall -Wno-unused-dummy-argument -cpp" \
    -DCMAKE_PREFIX_PATH=${FCLAW_PATH} \
    -DCMAKE_INSTALL_PREFIX=${FCLAW_PATH} \
    -Dcpuflood=ON \
    ../GeoFlood

    # If building p4est and ForestClaw separately, incorporate these additional commands:
    # --with-p4est=$PATH_TO_P4EST/p4est-build/local
    # --with-sc=$PATH_TO_P4EST/p4est-build/local
   ```
<span style="border-left: 3px solid blue; padding-left: 10px;">
<strong>Note:</strong> This configuration is designed for CPU-only operation of GeoFlood. To enable the hybrid CPU/GPU version, add the following options to your configuration file just before the line <code>../GeoFlood</code>:
<pre>
-DCMAKE_CUDA_FLAGS="-Xptxas -O2" \
-DCMAKE_CUDA_SEPARABLE_COMPILATION=ON \
-Dcpu_cuda=ON \
</pre>
</span>


   ii). Make this file executable:
   ```
   $ chmod u+x config-geoflood.sh
   ```
   iii). Create the build directory and configure GeoFlood:
   ```
   $ mkdir geoflood-build 
   $ cd geoflood-build
   $ ../configure-geoflood.sh
   ```

3. Build and install GeoFlood:
```
$ make -j4 V=0 # Compiles using four processors without verbose output
$ make install
```
The executables will be placed in the `$FCLAW/geoflood-build/examples/TO_THE_EXAMPLE` directory.

# Code Execution and Runs
After building GeoFlood, ensure you can access the executables within the example directories. To facilitate this, set a global environment variable for all versions of the software:
```
$ export GFLOOD_BIN=$FCLAW/geoflood-build/example
```
Alternatively, you can create a symbolic link from the `$FCLAW/geoflood-build/example/TO_CPU_CUDA/TO_SPECIFIC_EXAMPLE` directory to `$FCLAW/GeoFlood/example/TO_CPU_CUDA/TO_SPECIFIC_EXAMPLE` directory. Execute this while located in the `$FCLAW/GeoFlood/example/TO_CPU_CUDA/TO_SPECIFIC_EXAMPLE` directory:
```
$ ln -sf $FCLAW/geoflood-build/example/TO_CPU_CUDA/TO_SPECIFIC_EXAMPLE
```

For our demonstration, we'll be using the `malpasset` example located in the [examples/cpuflood](https://github.com/KYANJO/GEOFLOOD/tree/master/examples/cpuflood) directory. Start by navigating to the correct folder:
```
$ cd $FCLAW/GeoFlood/examples/cpuflood/malpasset
```
Follow these steps to prepare the dataset for the `malpasset` example within the `$FCLAW/GeoFlood/examples/cpuflood/malpasset` directory:
- Download the `submission_datasets.zip` file by clicking [here](https://zenodo.org/records/10897305/files/submission_datasets.zip?download=1).
- Unzip the `submission_datasets.zip` file. __Note:__ The `submission_datasets.zip` includes various datasets, such as those for the [benchmark_test_cases](https://github.com/KYANJO/GeoFlood/tree/master/examples/cpu_cuda/benchmark_tests).
- Find the dataset for the `malpasset` problem inside `submission_datasets/Malpasset/scatch`.
- Copy the entire `scatch` directory into the `malpasset` directory.

After setting up the dataset, run the Python script `setrun.py` to create the necessary input files and the `geoflood.ini` configuration file for the GeoFlood processes:

```
$ python setrun.py
```

To run the GeoFlood `malpasset` example in a serial manner, use the command below:
```
$ $GFLOOD_BIN/cpuflood/malpasset/malpasset -F geoflood.ini --user:cuda=0
```

__Alternatively:__ if you have created a symbolic link for the malpasset executable, use this command instead:
```
$ ./malpasset -F geoflood.ini --user:cuda=0
```

For parallel execution of the `malpasset` example with `4 cores`, use the following command:
```
$ mpirun -n 4 $GFLOOD_BIN/cpuflood/malpasset/malpasset -F geoflood.ini --user:cuda=0
```

__Alternatively:__ if the executable is symbolically linked, this command can be used:
```
$ mpirun -n 4 ./malpasset -F geoflood.ini --user:cuda=0
```

These commands initiate the `malpasset` example utilizing the settings specified in the `geoflood.ini` file.

__Note:__ GPU-accelerated cases can be found in the `$FCLAW/GeoFlood/examples/cpu_cuda` directory and can be operated in a similar manner.

# Visualization

You can visualize the results using Python scripts located in the scripts directory. To generate visualization files that can be viewed on a web browser or on Google Earth (if the computational domain uses latitude-longitude coordinates), execute the following command:
```
$ python make_plots_kml.py
```
This script will generate numerous figures and save them in the `_plots` directory, where you can view the results of the simulation directly.

## Google Earth Display for Non-Lat-Long Coordinate Systems

For simulations in non-lat-long coordinate systems, a specialized post-processing script called `plot_gcp.py` has been developed. This script uses ground control points geo-referenced from QGIS for visualization. To run this script, use the command:
```
$ python plot_gcp.py
```
Additionally, Matlab can be used for visualization, offering more flexibility to adjust and select colormaps tailored to your specific simulation requirements.