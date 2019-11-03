# Input files

## Parameter file (params.in)
A parameter file, in which tuning parameters and path to the other input files are specified, must exist in the current directory with the name 'params.in'. Otherwise, users need to give a path to the parameter file (with any file name) as the first argument in the command line:

`mpirun -np 20 rf_inv path/to/the/parameter/file`,

 for example.


 In the parameter file, all parameters must appear in the exact order as shown in the example below. Note that lines beginning with '#' are ignored.  

<!--
### Format
|Line #| Notation | Description |
|:-:|:-:|:-:|
|1 | **_Dir_**      | Directory name where outputs are placed        |
|2 | **_N_burn_**   | Number of MCMC steps in burn-in period         |
|3 | **_N_iter_**   | Number of total MCMC steps                     |
|4 | **_N_skip_**   | MCMC sampling interval (sample/step)           |
|5 | **_N_chains_** | Number of MCMC chains per process              |
|6 | **_N_cool_**   | Number of non-tempered MCMC chains per process | 
|7 | **_T_high_**   | Maximum temperature used in parallel tempering |
|8 | **_I_seed_**   | Seed number to generate random numbers         |
|9 | **_N_trc_**    | Number of input waveforms                      |
|9+(1, ..., _**N_trc**_) | **_Rayp_**     | Ray parameters (s/km)|
|9+_**N_trc**_+(1, ..., _**N_trc**_) | **_A_gauss_** | Parameters for Gaussian low-pass filter|
|9+2*_**N_trc**_+(1, ..., _**N_trc**_) | **_I_pha_** | Incident phase type (P: 1, S: -1)|
|10+3*_**N_trc**_ | **_N_fft_** | Number of elements in time series used for forward computing|
|10+3*_**N_trc**_+(1, ..., _**N_trc**_) | **_Obs_file_** | SAC format file names for input waveforms|
|11+4*_**N_trc**_| _**T_start**_, _**T_end**_ | Start and end times of time window to be analyzed|
|12+4*_**N_trc**_| _**deconv_mode**_ | Deconvoluition mode (0: w/o deconvolution, 1: w/ deconvolution) |
|13+4*_**N_trc**_| _**Sta_dep**_ | Station depth below the sea surface (km)|
|14+4*_**N_trc**_| _**Vel_file**_ | File names for reference velocities|
|15+4*_**N_trc**_| _**Vp_mode**_ | Treatment of P wave velocity (0: Fixed at reference model, 1: Solved as unknown)|
|16+4*_**N_trc**_| _**k_min**_, _**k_max**_ |Minimum and maximum numbers of layter interfaces |
|17+4*_**N_trc**_| _**z_min**_, _**z_max**_ |Minimum and maximum of interface depths |
|18+4*_**N_trc**_| _**h_min**_ |Minimum thickness of layer (km)|
|19+4*_**N_trc**_| _**prior_mode**_| Form of prior distribution for velocity perturbations (1: Laplacian, 2: Gaussian) |  
|20+4*_**N_trc**_| _**sig_dVs_prior**_ | Standard deviation of prior probability of S wave velocity perturbation (km/s)|
|21+4*_**N_trc**_| _**sig_dVp_prior**_ | Standard deviation of prior probability of P wave velocity perturbation (km/s) (Not used when _**Vp_mode**_=0)|
|21+4*_**N_trc**_+(1, ..., _**N_trc**_)| _**sig_min**_, _**sig_max**_ |Minimum and maximum of noise standard deviation|
|22+5*_**N_trc**_| _**del_z**_ | Standard deviation for changing interface depth (km)|
|23+5*_**N_trc**_| _**del_dVs**_ | Standard deviation for changing S wave velocity perturbation (km/s) |
|24+5*_**N_trc**_| _**del_dVp**_ | Standard deviation for changing P wave velocity perturbation (km/s) |
|25+5*_**N_trc**_| _**del_sig**_ | Standard deviation for changing standard devation of noise |
|26+5*_**N_trc**_| _**N_bin_z**_ | Number of bins in terms of depths |
|27+5*_**N_trc**_| _**N_bin_dVs**_ | Number of bins in terms of S wave velocity perturbation |
|28+5*_**N_trc**_| _**N_bin_dVp**_ | Number of bins in terms of P wave velocity perturbation |
|29+5*_**N_trc**_|_**N_bin_vpvs**_ | Number of bins in terms of Vp/Vs ratio |
|30+5*_**N_trc**_| _**N_bin_sig**_ | Number of bins in terms of noise standard deviation |
|31+5*_**N_trc**_| _**amp_min**_, _**amp_max**_ | Minimum maximum amplitudes to be saved |
|32+5*_**N_trc**_| _**Vp_min**_, _**Vp_max**_ | Minimum maximum P wave velocity to be saved (km/s)|
|33+5*_**N_trc**_| _**Vs_min**_, _**Vs_max**_ | Minimum maximum S wave velocity to be saved (km/s)|
|34+5*_**N_trc**_|_**VpVs_min**_, _**VpVs_min**_ | Minimum maximum Vp/Vs ratio to be saved |

-->


### Example

```
# Example of a parameter file for RF_INV (params.in)
#---------------------------------------------------------
# Output directory
#---------------------------------------------------------
# OUTDIR: output directory 
          Note: quotation mark is necessary
'./result'
#
#---------------------------------------------------------
# Iteration
#---------------------------------------------------------
# N_BURN: Iteration number during a burn-in period
5000000
# N_ITER: Iteration number after the burn-in period
5000000
# N_CORR: Interval of iterations to save sampled model
#         Note: This is necessary to avoid artificial correlation  
#               between sample
200
#
#---------------------------------------------------------
# Parallel tempering
#---------------------------------------------------------
# N_CHAINS: Number of chains per processor
5
# N_COOL: Number of non-tempered chains per processor
#         (1 <= N_COOL <= N_CHAINS)
1
# T_HIGH: The highest temperature (>= 1.0)
50.0
#
#---------------------------------------------------------
# Random number
#---------------------------------------------------------
# I_SEED: seed number for random number sequence
56763298
#
#---------------------------------------------------------
# Input Data
#---------------------------------------------------------
# N_TRC: Number of input waveforms
3
# RAYP(1:N_TRC): Ray parameter for each trace (s/km)  
#                Note: You can save computation time when RAYP 
#                      are common for all traces
0.06
0.06
0.06
# A_GAUSS(1:N_TRC): Gaussian low-pass filter parameter for each trace
#                   (i.e., a in G(omega) = exp(-(omega^2/(4a^2))) 
8.0
4.0
1.0
# I_PHA(1:NTRC): Incident phase type for each trace (P: 1, S: -1)
1
1
1
# N_FFT: Sample number used in FFT
1024
# OBS_FILES(1:N_TRC): Input waveform files (SAC format)
#                     Note: A header 'delta' is required to 
#                           be common for all input waveforms.
#                     Note2: quotation mark is necessary 
'KMB06_120_150_a8.0_MC3.sac' 
'KMB06_120_150_a4.0_MC3.sac' 
'KMB06_120_150_a1.0_MC3.sac' 
# T_START T_END: Start and end of time window to be analyzed
#                Note: Direct P is assumed to arrive at t=0  
-1.0 10.0
# DECONV_MODE: Forward computation mode (0: w/o deconvolution, 1: w/ deconvolution)
1
#---------------------------------------------------------
# Velocity model
#---------------------------------------------------------
# SEA_DEP: Water depth (km)
#          Note: Seismic station is assumed to be placed on 
#                the seafloor when SEA_DEP > 0  
2.499
# VEL_FILE: Input file for reference velocity model
#           Format: depth(km)  Vp(km/s)  Vs(km/s)
#           Note:  Need evenly spaced for depth
#           Note2: quotation mark is necessary
'reference.mod'
#
#---------------------------------------------------------
# Inversion mode
#---------------------------------------------------------
# VP_MODE: (0: Fixed at reference model, 1: Solved)
1
#
#---------------------------------------------------------
# Prior probability 
#---------------------------------------------------------
# K_MIN K_MAX: Min. and Max. # of interfaces [min., max.)
1 31
# Z_MIN Z_MAX: Min./Max. of interface depth (km; below the sea level)
#              Note: You may want to set Z_MIN = SEA_DEP
2.499 20.0
# H_MIN: Minimum thickness of layer to be allowed (km)
0.05
# PRIOR_TYPE: Type of the prior probability distribution for 
#             velocity perturbations (1: Laplacian, 2: Gaussian)
2 
# DEV_DVS: Standard deviation for dVs prior (km/s)
0.1
# DEV_DVP: Standard deviation for dVp Prior (km/s)
0.2 
# Min./Max. of noise sigma
0.005 0.08
#
#---------------------------------------------------------
# Proposal
#---------------------------------------------------------
# standard deviation for depth proposal
0.03
# standard deviation for dVs proposal
0.02
# standard deviation for dVp proposal
0.02
# standard deviation for noise sigma proposal 
0.005
#
#---------------------------------------------------------
# Figure
#---------------------------------------------------------
# Number of bins for depth
100
# Number of bins for Vs
50
# Number of bins for Vp
50
# Number of bins for Vp/Vs
100
# Number of bins for noise sigma
50
# Number of bins for amplitudes
100
# Min./Max. amplitudes to be displayed
-0.6 0.6
#----------------------------------------
#
#----------------------------------------
# Min./Max. Vp to be displayed
0.1 8.6
# Min./Max. Vs to be displayed
0.001 5.0
# Min. / Max. Vp/Vs to be displayed
0.0 10.0
```

## Velocity file

Free-format ASCII file for a reference velocity model. 

### Format

|1st Column| 2nd Column | 3rd Column|
|:-:|:-:|:-:| 
|Depth of layer top|P wave velocity (km/s)|S wave velocity|

#### Note
The depth increment must be constant. 

## Waveform file

SAC format file that contains input waveform data.

### Format

* SAC format
    * only the following header values are used.
        * delta
        * b
        * npts

