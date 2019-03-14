# Prior Probability
We set prior probability of each model parameter as follows.
 
| Model parameter | Distribution type | Tuning parameter |
|:-:|:-:|:-:|
| # of layer interfaces | Truncated uniform | _**k_min**_, _**k_max**_ |
| Interface depth | Truncated uniform | _**z_min**_, _**z_max**_ |
| S wave velocity perturbation | Gaussian | _**sig_dVs_prior**_ |
| P wave velocity perturbation | Gaussian | _**sigma_dVp_prior**_ |
| Data noise standard deviation | Truncated Uniform | _**sig_min**_, _**sig_max**_ |

