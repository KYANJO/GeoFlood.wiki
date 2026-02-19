# Building and Installing ForestClaw for GeoFlood
Before proceeding, ensure all necessary dependencies are installed. If not, follow the outlined steps in [installing-preliminaries](https://github.com/ForestClaw/forestclaw/wiki/Install-preliminaries).

Set up the `FCLAW` environment variable in bash, pointing to a super-directory where you will clone ForestClaw and other repositories:
```sh
$ cd
$ mkdir geoflood-project
$ cd geoflood-project
$ export FCLAW=~/geoflood-project
```
Now, proceed with the following steps to install ForestClaw for GeoFlood.

1. Clone the ForestClaw source code:
```sh
$ cd $FCLAW 
$ git clone https://github.com/KYANJO/forestclaw.git
$ cd forestclaw
$ git checkout cpu_cuda
```
2. Clone and initialize p4est and sc submodules:
```sh
$ git submodule init
$ git submodule update
```

3. Run bootstrap to create configuration files:
```sh
$ ./bootstrap
$ cd ../
```

4. Configure the build:

   i). Create a new file named `$FCLAW/config-forestclaw.sh` and insert the following script:
```bash
#!/usr/bin/env bash

# Resolve script directory
SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"

# Default ForestClaw path relative to this script
FCLAW_SR="${SCRIPT_DIR}/forestclaw"

cmake configure \
 -DCMAKE_Fortran_COMPILER=gfortran \
 -DCMAKE_Fortran_FLAGS="-O2 -g -Wall -Wno-unused-dummy-argument -cpp" \
 -DCMAKE_C_COMPILER=mpicc \
 -DCMAKE_C_FLAGS="-O2 -g -Wall -std=c99 -lz" \
 -DCMAKE_CXX_COMPILER=mpicxx \
 -DCMAKE_CXX_FLAGS="-O2 -g -Wall -std=c++17" \
 -Dmpi=on \
 -Dclawpack=on \
 ${FCLAW_SRC}
```

   ii). Make the script executable:
   ```sh
   $ chmod u+x config-forestclaw.sh
   ```
   iii). Create the build directory and start configuring ForestClaw:
   ```sh
   $ mkdir forestclaw-build 
   $ cd forestclaw-build
   $ ../config-forestclaw.sh
   ```

5. Build and install ForestClaw:
```sh
$ make
$ make install
```
After ForestClaw is successfully built, utilize the `forestclaw-build` directory for the subsequent `geoflood-build` process. Continue with the installation of GeoFlood by following the instructions on [GeoFlood-installation](https://github.com/KYANJO/GeoFlood/wiki#building-and-installing-geoflood).