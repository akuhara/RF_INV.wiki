# Likelihood

For the likelihood, we mostly follow the approach of [Bodin et al. (2012)](https://doi.org/10.1029/2011JB008560). Summary of the definition is as follows:


* Likelihood as multivariate Gaussian distribution

    <img src="https://latex.codecogs.com/gif.latex?P(\mathbf{d}|\mathbf{m})=&space;\prod_{j=1}^{M}\frac{1}{\sqrt{(2\pi)^N|\mathbf{C}^{j}|}}&space;\exp\left[\frac{1}{2}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})^T\{\mathbf{C}^{j}\}^{-1}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})\right]" title="P(\mathbf{d}|\mathbf{m})= \prod_{j=1}^{M}\frac{1}{\sqrt{(2\pi)^N|\mathbf{C}^{j}|}} \exp\left[\frac{1}{2}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})^T\mathbf{C}^{j}(\mathbf{d}_{calc}^{j}-\mathbf{d}_{obs}^{j})\right]" />  

* Noise covariance matrix with r^2 decay

    <img src="https://latex.codecogs.com/gif.latex?C^j_{ik}=\sigma_j&space;r_j^{|i-k|^2}" title="C^j_{ik}=\sigma_j r_j^{|i-k|^2}" />

    * _σ_j_ is treated as a model parameter
    * _r_j_ is automatically determined from Gaussian low-pass filter using <img src="https://latex.codecogs.com/gif.latex?r_j=\exp(-a_j^2\Delta&space;t^2)" title="r_j=\exp(-a_j^2\Delta t^2)" />
    * The inverse of C is calculated using singular value decomposition.
    * Computing the determinant of C is not necessary becuase it is canceled out.  