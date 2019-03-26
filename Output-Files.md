# Output files

## num_interface.ppd
The marginal posterior probability distribution of the number of layer interfaces. 

### Format 
|1st column| 2nd column|
|:--:|:--:|
|# of layer interfaces|Probability|

## interface_depth.ppd
The marginal posterior probability distribution of interface depths.  

### Format
|1st column| 2nd column|
|:--:|:--:|
|Depth (km)|Probability|

## vs_z.ppd
The marginal posterior probability distribution of S-wave velocity profile.

### Format 
|1st column| 2nd column| 3rd column|
|:--:|:--:|:--:|
|Vs (km/s)|Depth (km)|Probability|

## vp_z.ppd
The marginal posterior probability distribution of P-wave velocity profile.

### Format 
|1st column| 2nd column| 3rd column|
|:--:|:--:|:--:|
|Vp (km/s)|Depth (km)|Probability|

## vs_z.mean
Mean S-wave velocity model.

### Format 
|1st column| 2nd column|
|:--:|:--:|
|Vs (km/s)|Depth (km)|

## vp_z.mean
Mean P-wave velocity model.

### Format 
|1st column| 2nd column|
|:--:|:--:|
|Vp (km/s)|Depth (km)|

## sigma.ppd
The marginal posterior probability distribution of noise standard deviation.

### Format
|1st column| 2nd column|3rd column|
|:--:|:--:|:--:|
|Standard deviation|Probability|Trace ID|

## syn_trace.ppd
The marginal posterior probability distribution of synthetic waveforms

### Format
|1st column| 2nd column| 3rd column|4th column|
|:--:|:--:|:--:|:--:|
|Time (s) | Amplitude | Probability| Trace ID|

## Likelihood
A transition of likelihood during inversion.

### Format
|1st column| 2nd column|
|:--:|:--:|
|# of iteration | Averaged log-likelihood of all non-tempered chains|