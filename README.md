# Forest-Cover-Type-Prediction by Justin Nguyen
This github repository holds the jupyter notebooks for data preparation, training, hyperparameter tuning, and evaluation for Logistic Regression, Random Forest, and Stacking Classifier. The dataset is supplied by Kaggle's Forest Cover Type Dataset.

## Dataset  
Supplied by Kaggle's Forest Cover Type Dataset: https://www.kaggle.com/competitions/forest-cover-type-prediction/data.  
1. On Kaggle's website, scroll down and click on Download All and click "download as ZIP file".
2. Extract the ZIP file  

## Jupyter Lab Setup
Run the Jupyter notebooks either through Google Collab or through Anaconda, locally, etc.   

### Python Dependencies (DISREGARD if using something like Google Collab)

1. Make sure you're in a virtual environment (.venv).
2. Run python -m pip install -r requirements.txt in CMD

## Folders

Jupyter notebooks used to train models, create visualization graphs, and handle data is found inside of the Jupyter Notebooks file. train.csv is required from Kaggle's dataset and must be uploaded onto the notebooks to run the code. Inside this file contains:
1. DatasetChecks.ipynb : Notebook to check the database for missing values and list observations, categories, summaries, etc. for preprocessing and model tuning. When ran, it qill prompt you to upload train.csv.
2. MachineLearningModelsEvaluation.ipynb : Notebook that shows how each mode was tuned, how preprocessing was set, the results and evaluation graphs, and conclusions/discussions.  When ran, it will prompt you to upload train.csv.

Certain documentation can be found in the documentation folder.  

## Summary:

All hyperparametric tuning was done using either GridSearchCV or RandomizedSearchCV according to validation accuracy. Stacking Classifier achieved the highest test accuracy (85.85%) followed closely by Random Forest (85.42%). Logistic Regression had the lowest performance on this dataset compared to the other two models (69.54%).


