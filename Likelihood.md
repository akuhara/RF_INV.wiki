# Likelihood

For the likelihood, we mostly follow the approach of [Bodin et al. (2012)](https://doi.org/10.1029/2011JB008560). Summary of the definition is as follows:


* Likelihood as multivariate Gaussian distributionhttps://github.com/akuhara/RF_INV/wiki/_new
![likelihood](https://user-images.githubusercontent.com/31914302/53930614-4583fb80-40d5-11e9-9896-d59f20891cc5.gif),
 where j is an index for traces. 
   
* Noise covariance matrix with r^2 decay

    ![likelihood2](https://user-images.githubusercontent.com/31914302/53930857-46695d00-40d6-11e9-9861-4488773625b9.gif)


    * _σ_j_ is treated as a model parameter
    * _r_j_ is automatically determined from Gaussian low-pass filter using <img src="https://latex.codecogs.com/gif.latex?r_j=\exp(-a_j^2\Delta&space;t^2)" title="r_j=\exp(-a_j^2\Delta t^2)" />
    * The inverse of C is calculated using singular value decomposition.
    * Computing the determinant of C is not necessary becuase it is canceled out.  