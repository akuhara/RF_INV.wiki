# Likelihood

For the likelihood, we mostly follow the approach of [Bodin et al. (2012)](https://doi.org/10.1029/2011JB008560). Summary of the definition is as follows:


* Likelihood is defined by multivariate Gaussian distribution
![likelihood](https://user-images.githubusercontent.com/31914302/53930614-4583fb80-40d5-11e9-9896-d59f20891cc5.gif),
 
where the superscript _j_ is an index for traces. 
   
* We use noise covariance matrix with _r^2_ decay

    ![likelihood2](https://user-images.githubusercontent.com/31914302/53930857-46695d00-40d6-11e9-9861-4488773625b9.gif)


    * _σ_j_ is treated as a model parameter
    * _r_j_ is automatically determined by the choice of the low-pass filter.
    * The inverse of _C_ is calculated using singular value decomposition.
    * Computing the determinant of _C_ is not necessary because it is canceled out in the case of MCMC.  

## Related parameters
For the following notations, please refer to [Input files](https://github.com/akuhara/RF_INV/wiki/Input-Files).
* **N_TRC**
* **SIG_MIN**, **SIG_MAX**