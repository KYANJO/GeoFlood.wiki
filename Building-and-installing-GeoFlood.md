### 
***
For the instructions below, we assume that you have already Forestclaw library, if not then see the following steps on [installing-preliminaries](https://github.com/ForestClaw/forestclaw/wiki/Install-preliminaries) and [forestclaw-installation](https://github.com/ForestClaw/forestclaw/wiki/Building-and-installing-ForestClaw) to get preliminaries and ForestClaw built and installed respectively.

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

3. Configure the build. 

   i). Cut and paste the code below and save it as `$FCLAW/config-geoflood.sh`
   ```
    #!/usr/bin/env bash
 
    P4EST=$PATH_TO_FORESTCLAW_BUILD
    FCLAW=$PATH_TO_FORESTCLAW_BUILD

   cmake configure \
    -DP4EST_ROOT=${P4EST}/local/ \
    -DSC_ROOT=${P4EST}/local/ \
    -DFORESTCLAW_ROOT=${FCLAW}/local\
    -DCMAKE_C_COMPILER=mpicc \
    -DCMAKE_CXX_COMPILER=mpicxx \
    -DCMAKE_C_FLAGS="-O2 -g -Wall -std=c99" \
    -DCMAKE_CXX_FLAGS="-O2 -g -Wall  -std=c++17" \
    -DCMAKE_Fortran_COMPILER=gfortran  \
    -DCMAKE_Fortran_FLAGS="-O2 -g -Wall -Wno-unused-dummy-argument -cpp" \
    -DCMAKE_INSTALL_PREFIX=${FCLAW}/local \
    -DCMAKE_CUDA_FLAGS="-DCUDA_COMPUTE=3 -arch=sm_60" \  #this flag assumes GPU of compute capability of 6.0, set it basing on your GPU 
    -Dcpuflood=ON \
    -Dcudaflood=ON \
    ../GeoFlood

    #  use these additional commands if you build p4est and ForestClaw separately.`
    #  --with-p4est=$PATH_TO_P4EST/p4est-build/local
    #  --with-sc=$PATH_TO_P4EST/p4est-build/local
   ```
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

