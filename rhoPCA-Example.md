On this page, we walk through an example of tuning and performing rho-PCA.
The script can be found [here](https://github.com/DataSlingers/rho-PCA/blob/main/examples/rhopca_example.m).
Be sure to download the MATLAB package [Tensor Toolbox](https://www.tensortoolbox.org) and the relevant data from the [Google Drive](https://drive.google.com/drive/folders/1waeMciTqeuvwj1OAsLxBzgvUwBKp56Vi?usp=sharing).
In this example, we look at the patient YAH.


### Define the parameters
```MATLAB
% Set data file name
data_fn = "/path/to/GoogleDrive/FC_data/trial_center_scale/YAH/trial_center_scale_YAH.h5";
% Path to Tensor Toolbox
ttb_path = "/path/to/tensor_toolbox";
% Path to rho-pca code
rpca_path = "path/to/rho-PCA/rho_pca";
% Number of pseudo-indepentdent factors to generate.
K = 3;
% Number of cross-validation folds
nFolds = 5;
% Candidate parameters for hyperparameter tuning
candidate_lamV = [0.1, .5];                   
candidate_lamW = [0.1, .5];                         
candidate_alphaW = [0.1, .5];                    
candidate_alphaT = [0.1, .5];                      
% Set seed value for reproducabiltiy
seed.value = 123;
```