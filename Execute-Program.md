# Execute Program

The program can be executed as follows after setting a path to the `bin` directory of this software package:

`mpirun -np _**N_proc**_ rf_inv`.

* _**N_proc**_ is a number of processes used in a parallel computation. 
* Each process carries out _**N_chains**_ MCMC sampling. 
* The program requires that a parameter file, `params.in`, exists in the current directory. 