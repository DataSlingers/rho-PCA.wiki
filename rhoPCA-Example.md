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

% Candidate parameters for hyperparameter tuning
candidate_lamV = [0.1, .5];                   
candidate_lamW = [0.1, .5];                         
candidate_alphaW = [0.1, .5];                    
candidate_alphaT = [0.1, .5];      
                
% Set seed value for reproducabiltiy
seed.value = 123;
```

### Configure the script and load the data
We use a subset of the data for ease of demonstration. 
For a formal analysis, we recommend using a much larger proportion of the data set.
All of the subjects' data is saved to a single HDF5 file.
```matlab
% Set seed for reproducabiltiy
rng(seed.value);

% Load dependencies
addpath(ttb_path);              
addpath(rpca_path);   
savepath;   

% Load data
fprintf('Loading covariates: %s.\n', data_fn);
X = h5read(data_fn, '/X');
X = X(1:20,1:20,1:20,1:20);
```

### Find the optimal hyper parameters for rho-PCA
The following block of code implements nested BIC tuning described by Algorithm 3 in the paper.
```Matlab
tune = tune_rhopca(X, 'K', K, ...
    'candidate_lamV', candidate_lamV, ...
    'candidate_lamW', candidate_lamW, ...
    'candidate_alphaW', candidate_alphaW, ...
    'candidate_alphaT', candidate_alphaT);
```

### Perform rho-PCA tensor decomposition of the ECoG tensor
This function performs rho-PCA to find a set of interpretable factors that capture the variance in the data. 
It implements Algorithm 1 from the paper, and uses the optimal hyperparameters found in the previous code block.
```matlab
[U, ~, ~, ~] = rhopca(X, 'K', K, ...
    'lamV', tune.optimal_params.lamV, ...
    'lamW', tune.optimal_params.lamW, ...
    'alphaW', tune.optimal_params.alphaW, ...
    'alphaT', tune.optimal_params.alphaT);
```

### Find the Cumulative Amount of Variance Explained (CAVE)
Refer to Table 1, as well as figures, from the original paper for ideas of potential visualization with the rho-PCA factors. 
In this section, we plot the Cumulative Amount of Variance Explained (CAVE).
This value tells us how much of the variance within the data is explained by the first _K_ factors.
```Matlab
cave_vals = cave(U, X, 'k', K);

% Plot CAVE values
plot(1:K, cave_vals, '-*');
ylabel('CAVE');
xlabel('Component (k)');
title('Cumlative Amount of Variance Explained')
shg
```
