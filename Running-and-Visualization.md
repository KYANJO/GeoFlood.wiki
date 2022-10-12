Once you have built GeoFlood, you need to be sure you can locate the executables from with the examples directories. To find the executables, you can set the following environmental variable for a specific example.

```
$ export GFLOOD_BIN=$FCLAW/geoflood-build/example/TO_SPECIFIC_EXAMPLE
```
Or you can just simply symbolically link the executable from the `$FCLAW/geoflood-build/example/TO_SPECIFIC_EXAMPLE` directory to `$FCLAW/GeoFlood/example/TO_SPECIFIC_EXAMPLE` directory. While in the  `$FCLAW/GeoFlood/example/TO_SPECIFIC_EXAMPLE` directory run 
```
$ ln -sf $FCLAW/geoflood-build/example/TO_SPECIFIC_EXAMPLE
```

For the following, we will use the example bowl_radial, which can be found in the [examples](https://github.com/KYANJO/GEOFLOOD/tree/master/examples) directory. Before running this example, we must first run the python script that creates input files for GeoFlood routines. To do this, ru

```
$ cd $FCLAW/GeoFlood/examples/bowl_radial
$ python setrun.py
```
Then to run the GeoFlood `bowl_radial` in serial, navigate to the example directory and run the example
```
$ $GFLOOD_BIN/bowl_radial or $ ./bowl_radial if you symbolical linked
```
To run the bowl_radial example in parallel, do the following
```
$ mpirun -n 4 $GFLOOD_BIN/bowl_radial or $m pirun -n 4 ./bowl_radial if you symbolical linked
```
These commands will run the `bowl_radial` example, using the default options in the `fclaw_options.ini` file.

# Visualization
The solution can be visualized using the VisClaw package. To create the visualization files that can be viewed in a web browser, use the command
```
$ python setplots.py     
```