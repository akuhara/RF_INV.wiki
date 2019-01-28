# Model Parameters

* Number of layer interfaces
* Depth of each layer interface
* S-wave velocity anomaly of each layer interface (relative to a reference velocity model)
* P-wave velocity anomaly of each layer interface (relative to a reference velocity model; optional)
* Standard deviation of data noise

___NOTE___
* Properties of the ocean layer is fixed during the inversion (Vp: 1.5 km/s, Vs: NaN, rho: 1.5 g/cm^3, thickness: given).
* Density of each layer is calculated from P-wave velocity using the empirical relationship by [Brocher (2005)](
https://doi.org/10.1785/0120050077): <img src="https://www.codecogs.com/eqnedit.php?latex=\rho=1.6612*V_p&space;-0.4721*V_p^2&space;&plus;&space;0.0671*V_p^3&space;-&space;0.0043*V_p^4&space;&plus;&space;0.000106*V_p^5" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\rho=1.6612*V_p&space;-0.4721*V_p^2&space;&plus;&space;0.0671*V_p^3&space;-&space;0.0043*V_p^4&space;&plus;&space;0.000106*V_p^5" title="\rho=1.6612*V_p -0.4721*V_p^2 + 0.0671*V_p^3 - 0.0043*V_p^4 + 0.000106*V_p^5" />
 
