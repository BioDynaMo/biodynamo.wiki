#Testing results of physical engines


N | Name | URI | Performance | Crashes | Errors | Memory leaks | Multi threading | Diffusion of substances |soft body dynamics|Extended report link 
---|----- |-----|------------ |-------- |--------|--------------|----------------|---------------------|--------|-------
0|Newton Dynamics| [Link](http://newtondynamics.com/)| MPI, GPU optional | the libraries incompatibility | the libraries incompatibility | not tested | supported |No | |[RTF Report](https://drive.google.com/open?id=0B1Rpna8jjMI0MG5Rb1VBT0Fxbk0)
1| MOOSE | [Link](http://mooseframework.org/)| Cluster support, MPI Support | 0% | 0,1% due to problem for task params | No | Yes, MPI | No| |[PDF Report](https://www.dropbox.com/s/kf3mecd7cl3k677/BioDynaMo-MOOSE-Report.pdf?dl=0)
2| SOFA framework | [Link](https://www.sofa-framework.org) | CUDA | Yes | Yes | ~3% | Supported | The diffusion forcefield has been added in SofaSimpleFEM module | Deformable models: mass spring, FEM (triangles, tetrahedra, hexahedra) with many different constitutive law |[PDF Report](https://drive.google.com/file/d/0B75t51gFhmWOUzg0NjZKUE5wNUU/view?usp=sharing), [Full logs](https://drive.google.com/file/d/0B75t51gFhmWON3Z0NHBMTlAyYms/view?usp=sharing)
3| Pets | [Link](http://www.mcs.anl.gov/petsc/) | MPI, CUDA | 0% | 0% | No | Supported | No | |[RTF repot](https://drive.google.com/open?id=0B75t51gFhmWOYlBqY19maHhjNW8)
4| Elmer | [Link](https://www.csc.fi/web/elmer) | Based on Fortran 90 (~50%), MPI support | 0% | Yes, not enough space | No | Supported | Species transport: generic convection-diffusion equation | Elasticity: general elasticity equations, dimensionally reduced models for plates and shells| [PDF Report](https://drive.google.com/open?id=0B75t51gFhmWOOGlZWDVEOXBETms)
5| ReactPhysics3D | [Link](http://http://www.reactphysics3d.com/) | MPI Support | 0% | 0% | No | Supported | No| | [PDF report](https://drive.google.com/file/d/0B76ix9ZRlq0YMFgxWFFJYmwzUG8/view?usp=sharing)
6| Lightweight and Simple 3D Open Source Physics Engine in C++ | [Link](https://github.com/RandyGaul/qu3e) | MPI Support | 0% | Yes, memory problems | No | Supported | No| |[PDF report](https://drive.google.com/file/d/0B76ix9ZRlq0YbFN3QTJiU0pfMVU/view?usp=sharing)
7| LAMMPS | [Link](http://lammps.sandia.gov) | MPI, CUDA | 0% | 0% | < 0.1% | Supported |Diffusion based on molecular dynamics | |[RTF report](https://drive.google.com/open?id=0B75t51gFhmWORFNqYVEtRU9FTG8) 
8| Advanced Simulation Library | [Link](http://asl.org.il) | | N/A | Segmentation fault (core dumped) | N/A | | No| homogenious isotropic elasticity;
homogenious isotropic poroelasticity | [RTF report](https://drive.google.com/open?id=1OCCn6FXcidhFcOipPYn043ZmbY8Cn5uW_BFiaJXBFrI) 
9|BulletPhysic |[Link](http://bulletphysics.org)| Parallelism using OpenCL |Segmentation fault (core dumped)|0%|0%|Supported| No | | [PDF report] (https://drive.google.com/open?id=0B6AVOSo1SaePd0k4NHZEdFFIYTA)