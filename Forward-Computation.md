# Forward Computation

## Synthetic Seismograms
Radial and vertical components of synthetic seismograms are calculated using the Propagator Matrix method of Thomson and Haskell. In the case of offshore setting, we adopt a boundary condition that requires zero traction on the seafloor. Also, we use equations of acoustic wave propagation rather than imitating the acoustic waves by setting Vs ~ 0 on the equations of elastic waves. 

## Deconvolution
We have two options for deconvolution:

### Water-level deconvolution (_**deconv_mode**_ = 1)
Radial component records are deconvolved by the corresponding vertical components using water-level deconvolution. The resulting receiver functions are compared with observed waveforms to measure misfits.

### No deconvolution (_**deconv_mode**_ = 0)
No deconvolution is carried out for this mode. Synthetic radial component seismograms are directly compared with observed waveforms. You may choose this option if you have Green's function estimations instead of receiver functions (e.g., [Kumar et al. 2010](https://doi.org/10.1111/j.1365-246X.2009.04469.x); [Akuhara et al. 2019](https://doi.org/10.1029/2018JB016499)).  

## Filtering
A Gaussian low-pass filter is applied to the deconvolved seismograms: 

![codecogseqn](https://user-images.githubusercontent.com/31914302/53931636-677f7d00-40d9-11e9-8325-de8240db9c02.gif)

where _a_ is a tuning parameter.

## Normalization
The synthetic receiver functions are normalized such that the amplitude of the direct P arrival on the vertical component of becomes unity. For receiver function (_i.e.,_ _**deconv_mode**_ = 1), the normalization constant, c, is given by

![codecogseqn 1](https://user-images.githubusercontent.com/31914302/53931749-d4931280-40d9-11e9-823f-2e84def856f7.gif)
,

where _a_ is the parameter for Gaussian low-pass filter, _N_ is the number of elements in the time series, and [codecogseqn 2](https://user-images.githubusercontent.com/31914302/53931800-1a4fdb00-40da-11e9-837e-d0d47b674d53.gif) is the sampling interval. 

For Green's functions (_i.e._, _**deconv_mode**_ = 0), the amplitude of direct P arrival is measured from the forward-computed synthetic vertical component record. We use this measured amplitude as a normalization factor.  


## S receiver function
When computing S waves, resultant seismograms are reversed regarding time and multiplied by -1, following the convention for S receiver functions. 

## Related parameters
For the following notations, please refer to [Input files](https://github.com/akuhara/RF_INV/wiki/Input-Files).
* _**T_start**_, _**T_end**_ 
* _**N_fft**_ 
* _**A_gauss**_
* _**deconv_mode**_
* 