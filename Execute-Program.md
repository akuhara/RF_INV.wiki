# Execute Program

The program can be executed as follows after setting a path to the `bin` directory of this software package:

`mpirun -np N_proc rf_inv (input parameter file)`.

* _**N_proc**_ is a number of processes used in a parallel computation. 
* Each process carries out _**N_chains**_ MCMC sampling. 
* The first argument is a name for parameter file (see [Input files](https://github.com/akuhara/RF_INV/wiki/Input-Files)).
* If the parameter file name is not given, the program seek a file named `params.in` in the current directory. 