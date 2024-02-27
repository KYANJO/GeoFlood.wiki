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