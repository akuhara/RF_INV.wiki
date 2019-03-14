# Parallel Tempering

Parallel tempering is a technique offering more efficient MCMC sampling. Multiple MCMC samplings are performed in parallel, with each MCMC chain tempered by different temperatures. The temperatures control performance of exploration in multidimensional space in the same manner as a popular simulated annealing method (_i.e._, The higher temperature is, the higher exploration ability). A vital element of this method is swapping temperatures between MCMC chains, which allows a non-tempered MCMC chain to make a big jump in multi-dimensional space. An excellent review of the parallel tempering technique is given by [Sambridge (2014)](https://doi.org/10.1093/gji/ggt342) in the context of geophysics. 

### Note
* the Total number of MCMC chains run by this program is _**N_proc**_ * _**N_chains**_. Among them, _**N_proc**_ * _**N_cool**_ chains have a unit (lowest) temperature. 


## Related parameters
For the following notation, please refer to [Input files](https://github.com/akuhara/RF_INV/wiki/Input-Files).
* _**N_chains**_
* _**N_cool**_
* _**T_high**_

For the following notation, please refer to [Execute program](https://github.com/akuhara/RF_INV/wiki/Execute-Program).
* _**N_proc**_
