ElectroCOrticoGraphy (ECoG) technology measures electrical activity in the human brain via electrodes placed directly on the cortical surface during neurosurgery. 
ECoG data has a complex, higher-order nature.
It records activity at a fast temporal resolution, that results in highly structured data.
After signal processing, this type of data is typically organized as a 4-way tensor with modalities for:
1. trials
1. electrodes
1. frequencies resulting from the measurement of electrical activity
1. time 

Similarly to regularized PCA, Regularized Higher-Order Principal Component Analysis (rho-PCA) [1] helps identify influencing components for each modality: trials, electrodes, frequencies and time. 
We can find _K_ vectors for each mode that correspond to the strongest patterns, within their respective mode. 
This allows us to analyze modes individually, or a combination of them. 
rho-PCA computes tensor decompositions using a variant of Candecomp-Parfac (CP) decomposition, which incorporates sparsity to select relevant electrodes and frequency bands, as well as smoothness over time and frequency.
In turn, this yields directly interpretable factors.
We assume that our tensor is a summation of outer products of the factor vectors:
![rhoPCA](https://github.com/DataSlingers/rho-PCA/blob/main/docs/figs/eq1.png)

Following steps from [1], rho-PCA ultimately solves the following tensor decomposition optimization problem, to find interpretable factors:    
![rhoPCA](https://github.com/DataSlingers/rho-PCA/blob/main/docs/figs/eq2.png)

![rhoPCA tab](https://github.com/DataSlingers/rho-PCA/blob/main/docs/figs/tab1.png)

Additionally, we have an extension of rho-PCA, Regularized Higher Order Partial Least Squares (rho-PLS), that performs dimension reduction in a supervised setting when trial labels are available.
![rhoPCA](https://github.com/DataSlingers/rho-PCA/blob/main/docs/figs/eq3.png)

## Installation
Clone this repository on your local machine.
It depends on several functions from the MATLAB package [Tensor Toolbox](https://www.tensortoolbox.org) [2], so be sure to clone that as well.
rhoPCA was developed using MATLAB 2019a, and was tested on both MacOS v10.15.7 and Linux CentOS 7.5.

## Data
The processed HDF5 data files from the paper are available to download from this [Google Drive](https://drive.google.com/drive/folders/1waeMciTqeuvwj1OAsLxBzgvUwBKp56Vi?usp=sharing).
The data was processed using the  FieldTrip  Toolbox  in  MATLAB  8.5.0  [3,4]  and [RAVE](https://openwetware.org/wiki/RAVE) [5]. Additionally, the data has been centered and scaled by trial. 
Please refer to [1] for additional details about preprocessing.

## Examples
We provide two scripts for tuning and running the dimension reduction techniques from [1]:
1. [rhoPCA and nested BIC tuning to select hyperparameters.](https://github.com/DataSlingers/rho-PCA/wiki/rhoPCA-Example)
1. [rhoPLS and nested cross-validation to select hyperparameters.](https://github.com/DataSlingers/rho-PCA/wiki/rhoPLS-Example)

## Visualizations
There are many options to plot the interpretable factors from either rho-PCA or rho-PLS, as illustrated by [1].
[RAVE](https://openwetware.org/wiki/RAVE) [5] can be used to create visualizations of the interpretable factors.

## Citation
If you use this package, please cite:    
`
Geyer, K., Campbell, F., Chang, A., Magnotti, J., Beauchamp, M., & Allen, G. I. (2020). Interpretable Visualization and Higher-Order Dimension Reduction for ECoG Data. arXiv preprint arXiv:2011.09447.
`

The BibTex entry is:    
`
@article{geyer2020interpretable,    
  title={Interpretable Visualization and Higher-Order Dimension Reduction for ECoG Data},    
  author={Geyer, Kelly and Campbell, Frederick and Chang, Andersen and Magnotti, John and Beauchamp, Michael and Allen, Genevera I},    
  journal={arXiv preprint arXiv:2011.09447},    
  year={2020}   
}
`

## References
1. Geyer, K., Campbell, F., Chang, A., Magnotti, J., Beauchamp, M., & Allen, G. I. (2020). Interpretable Visualization and Higher-Order Dimension Reduction for ECoG Data. _arXiv preprint arXiv:2011.09447_.    
2. Brett W. Bader, Tamara G. Kolda and others. MATLAB Tensor Toolbox, Version 2.6. Available online at https://www.tensortoolbox.org, 2020.    
3. Oostenveld, R., Fries, P., Maris, E., & Schoffelen, J. M. (2011). FieldTrip: open source software for advanced analysis of MEG, EEG, and invasive electrophysiological data. _Computational intelligence and neuroscience_, 2011.    
4. MATLAB. (2019). _version 9.6.0 (R2019a)._ Natick, Massachusetts: The MathWorks Inc.    
5. Magnotti, J. F., Wang, Z., & Beauchamp, M. S. (2020). RAVE: comprehensive open-source software for reproducible analysis and visualization of intracranial EEG data. _NeuroImage_, 223, 117341.