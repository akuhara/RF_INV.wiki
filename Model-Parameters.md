# Model Parameters
With given dataset  <img src="https://latex.codecogs.com/gif.latex?\boldmath{d}=\bigl(\begin{smallmatrix}&space;\boldmath{u_1}^T&space;&&space;\cdots&space;&&space;\boldmath{u_m}^T&space;\end{smallmatrix}\bigr)^T" title="\boldmath{d}=\bigl(\begin{smallmatrix} \boldmath{u_1}^T & \cdots & \boldmath{u_m}^T \end{smallmatrix}\bigr)^T" /> , where  <img src="https://latex.codecogs.com/gif.latex?\mbox{\boldmath{$u_j$}}" title="\mbox{\boldmath{$u_j$}}" />  is a time series of the jth receiver function, the program carries out MCMC sampling to evaluate the posterior probability distribution  <img src="https://latex.codecogs.com/gif.latex?P(k,z_1,\cdots,z_k,dV_S_1,\cdots,&space;dV_S_{k&plus;1},dV_P_1,\cdots,&space;dV_P_{k&plus;1},&space;\sigma_1,&space;\cdots,&space;\sigma_m|\mbox{\boldmath{$d$}})" title="P(k,z_1,\cdots,z_k,dV_S_1,\cdots, dV_S_{k+1},dV_P_1,\cdots, dV_P_{k+1}, \sigma_1, \cdots, \sigma_m|\mbox{\boldmath{$d$}})" />  regarding the following parameters: 
* Number of layer interfaces (<img src="https://latex.codecogs.com/gif.latex?k" title="k" />)
* Depth of each layer interface (<img src="https://latex.codecogs.com/gif.latex?z_i,&space;i=1&space;\cdots&space;k" title="z_i, i=1 \cdots k" />)
* S-wave velocity anomaly of each layer interface (relative to a reference velocity model; <img src="https://latex.codecogs.com/gif.latex?dV_S_i,&space;i=1&space;\cdots&space;k&plus;1" title="dV_S_i, i=1 \cdots k+1" />)
* P-wave velocity anomaly of each layer interface (relative to a reference velocity model; optional; <img src="https://latex.codecogs.com/gif.latex?dV_P_i,&space;i=1&space;\cdots&space;k&plus;1" title="dV_P_i, i=1 \cdots k+1" />)
* Standard deviation of data noise (<img src="https://latex.codecogs.com/gif.latex?\sigma_j,&space;j=1\cdots&space;m" title="\sigma_j, j=1\cdots m" />)

___NOTE___
* Properties of the ocean layer are fixed during the inversion (Vp: 1.5 km/s, Vs: NaN, rho: 1.5 g/cm^3, thickness: given).
* Density of each layer is calculated from P-wave velocity using the empirical relationship by [Brocher (2005)](
https://doi.org/10.1785/0120050077): 
    * <img src="https://latex.codecogs.com/gif.latex?\rho=1.6612*V_p&space;-0.4721*V_p^2&space;&plus;&space;0.0671*V_p^3&space;-&space;0.0043*V_p^4&space;&plus;&space;0.000106*V_p^5" title="\rho=1.6612*V_p -0.4721*V_p^2 + 0.0671*V_p^3 - 0.0043*V_p^4 + 0.000106*V_p^5">
 
