GeoFlood is a standalone distributed application that uses the ForestClaw library and Riemann solvers designed by George (2008) in GeoClaw to solve SWE on a mapped, logically Cartesian grid. 

# GeoFlood extensions
GeoFlood is linked to [ForestClaw](http://www.forestclaw.org/ForestClaw) which is a parallel library for solving PDEs on dynamic adaptive quadtree or octree meshes. Based on the highly scalable [p4est](http://www.p4est.org/) quadtree/octree meshing library, ForestClaw can take advantage of distributed parallelism on desktops, clusters, as well as supercomputers.