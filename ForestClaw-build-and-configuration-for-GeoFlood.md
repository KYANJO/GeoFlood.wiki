# Building and Installing ForestClaw for GeoFlood
Ensure you have installed all necessary dependencies for the code. If you haven't, please follow the steps outlined in [installing-preliminaries](https://github.com/ForestClaw/forestclaw/wiki/Install-preliminaries) to install them.

Example : Create the FCLAW environment variable in bash that points to a super-directory where you will clone the ForestClaw and other repositories :
```
$ cd
$ mkdir geoflood-project
$ cd geoflood-project
$ export FCLAW=$(pwd)
```

1. Clone ForestClaw source code
```
$ cd $FCLAW 
$ git clone https://github.com/KYANJO/forestclaw.git
```
2. Configure the build:

   i). Paste the following script into a new file named `$FCLAW/config-forestclaw.sh`:
   ```
   #!/usr/bin/env bash

   FCLAW_SRC=../forestclaw

   cmake configure \
    -DCMAKE_Fortran_COMPILER=gfortran \
    -DCMAKE_Fortran_FLAGS="-O2 -g -Wall -Wno-unused-dummy-argument -cpp" \
    -DCMAKE_C_COMPILER=gcc \
    -DCMAKE_C_FLAGS="-O2 -g -Wall -std=c99 -lz" \
    -DCMAKE_CXX_COMPILER=g++ \
    -DCMAKE_CXX_FLAGS="-O2 -g -Wall -std=c++17" \
    -Dmpi=on \
    -Dclawpack=on \
    ${FCLAW_SRC}

   ```

   ii). Make this script executable:
   ```
   $ chmod u+x config-forestclaw.sh
   ```
   iii). Create the build directory and configure ForestClaw:
   ```
   $ mkdir forestclaw-build 
   $ cd forestclaw-build
   $ ../configure-forestclaw.sh
   ```

3. Build and install ForestClaw:
```
$ make -j4 V=0 # Compiles using four processors, no verbose output
$ make install
```
Once ForestClaw is built, use the `forestclaw-build` directory during the `geoflood-build` process. Proceed with the GeoFlood installation by following the steps on [GeoFlood-installation](https://github.com/KYANJO/GeoFlood/wiki).