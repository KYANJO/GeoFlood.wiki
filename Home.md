The code GeoFlood is a new distributed parallel adaptive computational model for overland flows based on shallow water equations on mapped logically Cartesian adaptive meshes.
The model is written in C, C++, CUDA, Fortran and uses the ForestClaw library. The Code has both a CPU and GPU parallelised version, which a user can switch between using a flag in the setrun.py file.

# GeoFlood extensions
GeoFlood is linked to [ForestClaw](http://www.forestclaw.org/ForestClaw) which is a parallel library for solving PDEs on dynamic adaptive quadtree or octree meshes. Based on the highly scalable [p4est](http://www.p4est.org/) quadtree/octree meshing library, ForestClaw can take advantage of distributed parallelism on desktops, clusters, as well as supercomputers.