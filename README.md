# coding-assignment2

Course assignment notebooks and datasets.

## Contents
- `2A/assignment2A.ipynb`
- `2B/assignment2B.ipynb` (includes datasets under `2B/credit 2017/`)
- `2C/assignment2C.ipynb`
- `README.pdf`

## How to run
Open the notebooks (`.ipynb`) in JupyterLab/Notebook or VS Code.


All model results and plots are within the individual files

Additional thoughts

##Design
- Part A (Linear Regression)
- I implemented least squares regression from scratch using np.linalg.lstsq.
- I manually built the design matrix with an intercept column.
- I started with two features (alcohol and density), then incrementally added features to see how RMSE changed.
- I selected the best 3rd and 4th features based on lowest training RMSE.
- I compared performance against the full model and visualized predicted vs actual values.
Part B (k-Nearest Neighbors)
    I implemented k-NN manually, including a custom distance function that handles both numeric and categorical features.
    For numeric features, I used squared differences.
    For categorical features, I used 0 if equal and 1 if different.
    For Credit Approval, I handled missing values (mode for categorical, label-conditioned mean for numeric).
    I z-normalized numeric features before running k-NN.
    I evaluated multiple values of k and compared accuracies.

Part C (Naive Bayes Spam Classification)
    I implemented Gaussian Naive Bayes from scratch.
    I computed priors, class-specific means and variances.
    I used log probabilities to avoid numerical underflow.
    I evaluated accuracy, precision, recall, F1 score, and confusion matrix.
    I identified the top 5 discriminative features and visualized their distributions.

## Descripition of Models + Paramater selectionss

Linear Regression
    Model: Ordinary Least Squares
    Objective: Minimize squared error
    Parameter selection: Features added based on lowest RMSE
    Evaluation metric: RMSE

k-NN
    Model: Distance-based classifier
    Distance metric: Mixed L2 + categorical mismatch
    Hyperparameter: k tested across multiple values
    Observed best performance at moderate k (not k=1)
    Evaluation metric: Accurac
Gaussian Naive Bayes
    Model: Class-conditional Gaussian likelihoods
    Assumption: Feature independence
    Used log posterior computation
    Evaluation metrics: Accuracy, Precision, Recall, F1

More reflection on each of the parts and the actual writeups are within the labs themselves, but some thoughts. bayes helped me propperly conceptualize probabilistic modeling and i think that the knn helped me visualize how sensitive distance models are to missing vals