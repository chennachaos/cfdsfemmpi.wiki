### Welcome to the **cfdsfemmpi** wiki!

This a CFD code. This code is for computing the numerical solutions of laminar, viscous, incompressible flows on unstructured meshes using the Stabilised Finite Element Method. The well-established *Streamline Upwind Petrov–Galerkin* (SUPG)/*Pressure-Stabilizing Petrov–Galerkin* (PSPG). This code uses the PETSc library for solving the resulting matrix system. Unlike the conventional SUPG/PSPG, which is non-linear, a semi-implicit (iteration-free) version is employed in this code. The formulation is presented in https://arxiv.org/abs/2001.04925 along with the numerical examples. Numerical results that are of comparable accuracy to the fully-implicit version (using the Newton-Raphson) scheme can be obtained although the scheme is iteration-free.


This is work-in-progress. We will update this page with numerical examples.