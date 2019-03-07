# Prior Probability

| Model parameter | Distribution type | Tuning parameter |
|:-:|:-:|:-:|
| # of layer interfaces | Truncated uniform | <img src="https://latex.codecogs.com/gif.latex?k_{min}" title="k_{min}" />, <img src="https://latex.codecogs.com/gif.latex?k_{max}" title="k_{max}" /> |
| Interface depth | Truncated uniform | |
| S wave velocity perturbation | Gaussian | |
| P wave velocity perturbation | Gaussian | |

Truncated uniform distributions are adopted for all model parameters:

<img src="https://latex.codecogs.com/gif.latex?P(k,\sigma_1,&space;\cdots,&space;\sigma_m,z_1,\cdots,&space;z_k,dV_P_1,&space;\cdots,&space;dV_P_{k&plus;1},dV_S_1,&space;\cdots,&space;dV_S_{k&plus;1}&space;)&space;\\&space;=&space;P(k)\prod_{j=1}^{m}P(\sigma_i)\prod_{i=1}^{k}P(z_i|k)\prod_{i=1}^{k&plus;1}P(dV_P_i|k)\prod_{i=1}^{k&plus;1}P(dV_S_i|k)\\&space;=&space;k!\left(&space;\frac{1}{k_{max}-k_{min}}\right&space;)\left(\frac{1}{\sigma_{max}&space;-&space;\sigma_{min}}\right)^{m}&space;\left(\frac{1}{z_{max}&space;-&space;z_{min}}\right)^{k}\left(\frac{1}{dV_P_{max}&space;-&space;dV_P_{min}}\right)^{k&plus;1}\left(\frac{1}{dV_S_{max}&space;-&space;dV_S_{min}}\right)^{k&plus;1}" title="Prior probability" /> .