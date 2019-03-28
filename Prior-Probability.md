# Prior Probability
We set prior probability of each model parameter as follows.

| Model parameter | Distribution type | Tuning parameter |
|:-:|:-:|:-:|
| # of layer interfaces | Truncated uniform | _**k_min**_, _**k_max**_ |
| Interface depth | Truncated uniform | _**z_min**_, _**z_max**_ |
| S wave velocity perturbation (_**prior_mode**_=1)| Laplacian | _**sig_dVs_prior**_ |
| P wave velocity perturbation (_**prior_mode**_=1)| Laplacian | _**sigma_dVp_prior**_ |
| S wave velocity perturbation (_**prior_mode**_=2)| Gaussian | _**sig_dVs_prior**_ |
| P wave velocity perturbation (_**prior_mode**_=2)| Gaussian | _**sigma_dVp_prior**_ |
| Data noise standard deviation | Truncated Uniform | _**sig_min**_, _**sig_max**_ |

### Note
There are two chocies for velocity perturbation: (1) Laplacian and (2) Gaussian. 
The fomer prior tries to produce zero amount perturbation for as many layers as possible, analogous to L1 norm regularization.


## Related parameters
For the following notations, please refer to [Input files](https://github.com/akuhara/RF_INV/wiki/Input-Files).
* _**k_min**_, _**k_max**_ 
* _**z_min**_, _**z_max**_
* _**prior_mode**_
* _**sig_dVs_prior**_
* _**sigma_dVp_prior**_
* _**sig_min**_, _**sig_max**_