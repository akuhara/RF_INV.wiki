# Forward Computation

## Synthetic Seismograms
Radial and vertical components of synthetic seismograms are calculated using the Propagator Matrix method of Thomson and Haskell. In the case of offshore setting, we adopt a boundary condition that requires zero traction on the seafloor. Also, we use equations of acoustic wave propagation rather than imitating the acoustic waves by setting Vs ~ 0 on the equations of elastic waves. 

## Deconvolution
We use a popular water-level method for deconvolution.

## Filtering
We apply a popular Gaussian low-pass filter to the deconvolved seismograms: 

<img src="https://www.codecogs.com/eqnedit.php?latex=G(\omega)=exp(-\frac{\omega^2}{4a^2})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?G(\omega)=exp(-\frac{\omega^2}{4a^2})" title="G(\omega)=exp(-\frac{\omega^2}{4a^2}) " />

where _a_ is a tuning parameter.

## Normalization
  