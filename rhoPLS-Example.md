On this page, we walk through an example of tuning and performing rho-PLS
The script can be found [here](https://github.com/DataSlingers/rho-PCA/blob/main/examples/rhopls_example.m).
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

### Configure the script and load the data
In this block we configure the script, load the data, and partition the data into cross validation sets.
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
X = X(1:50, 1:20, 1:20, 1:20);
% 2. Load trial labels
fprintf('Loading response: %s\n', data_fn);
trial_labels = h5read(data_fn, '/labels');
y = extract_trial_labels(trial_labels, 'visual');
y = y(1:50);

% Partition data into training and testing sets
partIdx = cvpartition(y, 'KFold', nFolds);
parts = cell(nFolds,1); 
for ii = 1:nFolds; parts{ii} = partIdx.test(ii); end
```

### Find the optimal hyper parameters for rho-PLS
The following block of code implements nested cross-validation described by Algorithm 4 in the paper.
```Matlab
tune = tune_rhopls(X, y, parts, 'K', K, ...
    'candidate_lamV', candidate_lamV, ...
    'candidate_lamW', candidate_lamW, ...
    'candidate_alphaW', candidate_alphaW, ...
    'candidate_alphaT', candidate_alphaT);
```

### Perform rho-PLS tensor decomposition of the ECoG tensor
This function performs rho-PLS to find a set of interpretable factors that capture the variance in the data. 
It implements Algorithm 2 from the paper, and uses the optimal hyper-parameters found in the previous code block.
```matlab
[U, fmod, out] = rhopls_fit(X, y, 'K', K, ...
    'lamV', tune.optimal_params.lamV, ...
    'lamW', tune.optimal_params.lamW, ...
    'alphaW', tune.optimal_params.alphaW, ...
    'alphaT', tune.optimal_params.alphaT);
```

### Calculate the accuracy of rho-PLS + LDA
In this code block we fit rho-PLS + LDA to the data, and calculate the accuracy. 
Since we have taken a very small subset of data, our accuracy will be low in this example.
```Matlab
[Yhat, RT] = rhopls_predict(X, U, fmod);
acc = calc_accuracy(y, Yhat);
fprintf("Our accuracy is %.2f\n", acc);
```
