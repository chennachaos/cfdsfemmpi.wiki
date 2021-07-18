## Welcome to the **cfdsfemmpi** wiki!

This a CFD code for laminar, viscous, incompressible flows on structured/unstructured meshes using the *Streamline Upwind Petrov–Galerkin* (SUPG)/*Pressure-Stabilizing Petrov–Galerkin* (PSPG) formulation. Unlike the conventional SUPG/PSPG, which is non-linear, a semi-implicit (iteration-free) version is employed in this code. The formulation is presented in [this paper](https://www.sciencedirect.com/science/article/pii/S0889974619309612). Numerical results that are of comparable accuracy to the fully implicit version scheme can be obtained since the formulation preserves the temporal accuracy up to order two. This code uses the PETSc library for solving the resulting matrix system. 

This is a work-in-progress. We will update this page with numerical examples.


## Numerical examples
### Flow in a lid-driven cavity in 3D

[[https://github.com/chennachaos/cfdsfemmpi/blob/parallel/wiki/LDC3D-Hex-1p5M-mesh1.png]]
[[https://github.com/chennachaos/cfdsfemmpi/blob/parallel/wiki/LDC3D-Hex-1p5M-640cores-procId.png]]
[[https://github.com/chennachaos/cfdsfemmpi/blob/parallel/wiki/LDC3D-Hex-1p5M-Re1000-velmagn.png]]
[[https://github.com/chennachaos/cfdsfemmpi/blob/parallel/wiki/LDC3D-Hex-1p5M-Re1000-pres.png]]
[[https://github.com/chennachaos/cfdsfemmpi/blob/parallel/wiki/LDC3D-meshM4-speedup-2.jpg]]
