# Model Parameters
This program carries out MCMC sampling to evaluate the posterior probability distribution of model paramters. The model parameters include:
 
* Number of layer interfaces (<img src="https://latex.codecogs.com/gif.latex?k" title="k" />)
* Depth of each layer interface (<img src="https://latex.codecogs.com/gif.latex?z_i,&space;i=1&space;\cdots&space;k" title="z_i, i=1 \cdots k" />)
* S-wave velocity anomaly of each layer interface (relative to a reference velocity model; <img src="https://latex.codecogs.com/gif.latex?dV_S_i,&space;i=1&space;\cdots&space;k&plus;1" title="dV_S_i, i=1 \cdots k+1" />)
* P-wave velocity anomaly of each layer interface (relative to a reference velocity model; optional; <img src="https://latex.codecogs.com/gif.latex?dV_P_i,&space;i=1&space;\cdots&space;k&plus;1" title="dV_P_i, i=1 \cdots k+1" />)
* Standard deviation of data noise (<img src="https://latex.codecogs.com/gif.latex?\sigma_j,&space;j=1\cdots&space;m" title="\sigma_j, j=1\cdots m" />). See [Likelihood](https://github.com/akuhara/RF_INV/wiki/Likelihood) for more details.

### Note 
* Properties of the ocean layer are fixed during the inversion (Vp: 1.5 km/s, Vs: NaN, rho: 1.5 g/cm^3, thickness: given).
* Density of each layer is calculated from P-wave velocity using the empirical relationship by [Brocher (2005)](
https://doi.org/10.1785/0120050077): 
    * <img src="https://latex.codecogs.com/gif.latex?\rho=1.6612*V_p&space;-0.4721*V_p^2&space;&plus;&space;0.0671*V_p^3&space;-&space;0.0043*V_p^4&space;&plus;&space;0.000106*V_p^5" title="\rho=1.6612*V_p -0.4721*V_p^2 + 0.0671*V_p^3 - 0.0043*V_p^4 + 0.000106*V_p^5">

## Related parameters
For the following notations, please refer to [Input files](https://github.com/akuhara/RF_INV/wiki/Input-Files).
* _**k_min**_, _**k_max**_ 
* _**z_min**_, _**z_max**_ 
* _**dVs_min**_, _**dVs_max**_ 
* _**dVp_min**_, _**dVp_max**_ 
* _**sig_min**_, _**sig_max**_
* _**Sta_dep**_ 
* _**Vp_mode**_
 
