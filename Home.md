The code GeoFlood is a new distributed parallel adaptive computational model for overland flows based on shallow water equations on mapped logically Cartesian adaptive meshes.
The model is written in C, C++, CUDA, Fortran and uses the ForestClaw library. The Code has both a CPU and GPU parallelised version, which a user can switch between using a flag in the setrun.py file.

# GeoFlood extensions
GeoFlood is linked to [ForestClaw](http://www.forestclaw.org/ForestClaw) which is a parallel library for solving PDEs on dynamic adaptive quadtree or octree meshes. Based on the highly scalable [p4est](http://www.p4est.org/) quadtree/octree meshing library, ForestClaw can take advantage of distributed parallelism on desktops, clusters, as well as supercomputers.

# Building and installing GeoFlood 
For the instructions below, we assume that you have already installed the Forestclaw library, if not then see the following steps on [installing-preliminaries](https://github.com/ForestClaw/forestclaw/wiki/Install-preliminaries) and [forestclaw-installation](https://github.com/ForestClaw/forestclaw/wiki/Building-and-installing-ForestClaw) to get preliminaries and ForestClaw built installed, respectively.

Assuming you followed directory the ForestClaw building and installation instructions, and have an environment variable FCLAW that points to a super-directory containing your ForestClaw source code and build directories. Then the following steps will have GeoFlood built and running.

1. Clone the GeoFlood source code 
```
$ cd $FCLAW 
$ git clone github.com/KYANJO/GEOFLOOD.git
```
2. Create build directory
```
$ cd .. 
$ mkdir geoflood-build 
$ cd geoflood-build
```
3. Configure the build:

   i). Transfer the script below into a file named `$FCLAW/config-geoflood.sh`. Remember to substitute `PATH_TO_FORESTCLAW_BUILD` with the actual path to your `forestclaw_build` directory:
   ```
   #!/usr/bin/env bash

   FCLAW_PATH=$PATH_TO_FORESTCLAW_BUILD/local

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
    -DCMAKE_CUDA_FLAGS="-Xptxas -O2" \
    -DCMAKE_CUDA_SEPARABLE_COMPILATION=ON \
    -Dcpuflood=ON \
    -Dcpu_cuda=OFF \
    ../GeoFlood

    # If you build p4est and ForestClaw separately, utilize the additional commands:
    # --with-p4est=$PATH_TO_P4EST/p4est-build/local
    # --with-sc=$PATH_TO_P4EST/p4est-build/local
   ```
   __Note:__
   - Activate `-Dcpu_cuda=ON` only if your system supports GPU, otherwise default it to OFF.
   - Adjust `-DCMAKE_CUDA_FLAGS` to "-g -G" only when debugging CUDA, as it may reduce performance.

   ii). Make this file executable.
   ```
   $ chmod u+x config-geoflood.sh
   ```
   iii). Configure GeoFlood
   ```
   $ cd geoflood-build
   $ ../configure-geoflood.sh
   ```
3. Build GeoFlood
```
make -j4 V=0 # uses four processors, no verbose output 
```
4. Install GeoFlood
```
make install
```
The executables will be installed in the `$FCLAW/geoflood-build/examples/TO_THE_EXAMPLE` directory.

# Code execution and runs
Once you have built GeoFlood, you need to be sure you can locate the executables from with the examples directories. To find the executables, you can set the following environmental variable for a specific example.

```
$ export GFLOOD_BIN=$FCLAW/geoflood-build/example/TO_CPUFLOOD/TO_SPECIFIC_EXAMPLE
```
Or you can just simply symbolically link the executable from the `$FCLAW/geoflood-build/example/TO_CPUFLOOD/TO_SPECIFIC_EXAMPLE` directory to `$FCLAW/GeoFlood/example/TO_CPUFLOOD/TO_SPECIFIC_EXAMPLE` directory. While in the  `$FCLAW/GeoFlood/example/TO_CPUFLOOD/TO_SPECIFIC_EXAMPLE` directory run 
```
$ ln -sf $FCLAW/geoflood-build/example/TO_CPUFLOOD/TO_SPECIFIC_EXAMPLE
```

For the following, we will use the example malpasset, which can be found in the [examples/cpuflood](https://github.com/KYANJO/GEOFLOOD/tree/master/examples/cpuflood) directory. Before running this example, we must first run the python script  `setrun.py` that creates input files and a configuration file `geoflood.ini` for GeoFlood routines. To do this, run

```
$ cd $FCLAW/GeoFlood/examples/cpuflood/malpasset
$ python setrun.py
```
Then to run the GeoFlood `malpasset` example in serial, navigate to the `example/cpuflood/malpasset` directory and run the example
```
$ $GFLOOD_BIN/malpasset or $ ./malpasset if you symbolical linked
```
To run the `malpasset` example in parallel, do the following
```
$ mpirun -n 4 $GFLOOD_BIN/malpasset -F geoflood.ini or $mpirun -n 4 ./malpasset -F geoflood.ini if you symbolical linked
```
These commands will run the `malpasset` example, using configured options in the `geoflood.ini` file. 

__Note:__ The `GPU` accelerated problems are found in the `$FCLAW/GeoFlood/examples/cpu_cuda` and can be ran using the same approach.

# Visualization
The solution can be visualized using the python packages saved in the scripts directory. To create the visualization files that can be viewed in a web browser and on google earth (if the computational domain was lat-long), use the command 
```
$ python make_plots_kml.py     
```
For the display of non lat-long coordinate system of simulation domains, a post processing script `plot_gcp.py` based on ground control points geo referenced from QGIS has been designed, use the command below to postprocess
```
$ python plot_gcp.py
```
There is also provision of using Matlab for visualization; this gives you more power to set and choose colormaps based on your simulation problem.