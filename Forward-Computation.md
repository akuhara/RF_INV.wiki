# Forward Computation

## Synthetic Seismograms
Radial and vertical components of synthetic seismograms are calculated using the Propagator Matrix method of Thomson and Haskell. In the case of offshore setting, we adopt a boundary condition that requires zero traction on the seafloor. Also, we use equations of acoustic wave propagation rather than imitating the acoustic waves by setting Vs ~ 0 on the equations of elastic waves. 

## Deconvolution
We have two options for deconvolution:

### Water-level deconvolution (deconv_mode = 1)
Radial component records are deconvolved by the corresponding vertical components using water-level deconvolution. The resulting receiver functions are compared with observed waveforms to measure misfits.

### No deconvolution (deconv_mode = 0)
No deconvolution is carried out for this mode. Synthetic radial component seismograms are directly compared with observed waveforms. You may choose this option if you have Green's function estimations instead of receiver functions (e.g., [Kumar et al. 2010](https://doi.org/10.1111/j.1365-246X.2009.04469.x); [Akuhara et al. 2019](https://doi.org/10.1029/2018JB016499)).  

## Filtering
A Gaussian low-pass filter is applied to the deconvolved seismograms: 

<img src="https://latex.codecogs.com/gif.latex?G(\omega)=exp(-\frac{\omega^2}{4a^2})" title="G(\omega)=exp(-\frac{\omega^2}{4a^2}),"/>

where _a_ is a tuning parameter.

## Normalization
The synthetic receiver functions are normalized such that the amplitude of the direct P arrival on the vertical component of becomes unity. For receiver function (_i.e.,_ deconv_mode = 1), the normalization constant, c, can be expressed as follows:
<img src="https://latex.codecogs.com/gif.latex?c=\frac{aN\Delta&space;t}{\sqrt{\pi}}," title="c=\frac{aN\Delta t}{\sqrt{\pi}}," />  ,
where _a_ is the parameter for Gaussian low-pass filter, _N_ is the number of element in the time series, and <img src="https://latex.codecogs.com/gif.latex?\Delta&space;t" />   is the sampling interval. 

For Green's functions (_i.e._, deconv_mode = 0), the amplitude of direct P arrival is measured from the forward-computed synthetic vertical component record. We use this measured amplitude as a normalization factor.  


  