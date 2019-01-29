# Likelihood

For the likelihood, we mostly follow the approach of [Bodin et al. (2012)](https://doi.org/10.1029/2011JB008560), which is defined as follows:


(Likelihood as multivariate Gaussian distribution)

<img src="https://latex.codecogs.com/gif.latex?P(\mathbf{d}|\mathbf{m})=&space;\prod_{j=1}^{M}\frac{1}{\sqrt{(2\pi)^N|\mathbf{C}^{j}|}}&space;\exp\left[\frac{1}{2}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})^T\mathbf{C}^{j}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})\right]" title="P(\mathbf{d}|\mathbf{m})= \prod_{j=1}^{M}\frac{1}{\sqrt{(2\pi)^N|\mathbf{C}^{j}|}} \exp\left[\frac{1}{2}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})^T\mathbf{C}^{j}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})\right]" />  

(Noise covariance matrix with r^2 decay)

<img src="https://latex.codecogs.com/gif.latex?C^j_{ik}=\sigma_j&space;r_j^{|i-k|^2}" title="C^j_{ik}=\sigma_j r_j^{|i-k|^2}" />