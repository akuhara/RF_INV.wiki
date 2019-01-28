# Forward Computation

## Synthetic Seismograms
Radial and vertical components of synthetic seismograms are calculated using the Propagator Matrix method of Thomson and Haskell. In the case of offshore setting, we adopt a boundary condition that requires zero traction on the seafloor. Also, we use equations of acoustic wave propagation rather than imitating the acoustic waves by setting Vs ~ 0 on the equations of elastic waves. 

## Deconvolution
Radial component records are deconvolved by the corresponding vertical components. Water-level deconvolution is used for the deconvolution. 

## Filtering
A Gaussian low-pass filter is applied to the deconvolved seismograms: 

<img src="https://www.codecogs.com/eqnedit.php?latex=G(\omega)=exp(-\frac{\omega^2}{4a^2})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?G(\omega)=exp(-\frac{\omega^2}{4a^2})" title="G(\omega)=exp(-\frac{\omega^2}{4a^2}),"/></img>

where _a_ is a tuning parameter.

## Normalization
The synthetic receiver functions are normalized such that the amplitude of the direct P arrival on the vertical component of becomes unity. The normalization constant, c, is as follows:

<img src="https://www.codecogs.com/eqnedit.php?latex=c=\frac{aN\Delta&space;t}{\sqrt{\pi}}," target="_blank"><img src="https://latex.codecogs.com/gif.latex?c=\frac{aN\Delta&space;t}{\sqrt{\pi}}," title="c=\frac{aN\Delta t}{\sqrt{\pi}}," /></img>

where _a_ is the parameter for Gaussian low-pass filter, _N_ is the number of element in the time series, and \Delta _t_ is the sampling interval. 
  