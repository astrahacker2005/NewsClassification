Logistic Regression for Multilingual News Classification

Project Overview

This project involves the implementation of a multinomial logistic regression model to classify news articles from the MasakhaNEWS dataset. The primary goal is to build, train, and evaluate separate classifiers for two languages: English and isiXhosa.

The project covers a complete machine learning pipeline:
    - Data Preprocessing: Cleaning and vectorizing raw text data.
    - Model Implementation: Building a logistic regression model from scratch using PyTorch.
    - Hyperparameter Tuning: Systematically finding the optimal learning rate, batch size, and feature extraction method.
    - Advanced Techniques: Investigating methods like regularization and upsampling to handle overfitting and class imbalance in the      isiXhosa dataset.
    - Evaluation: Rigorously evaluating the final models using a variety of metrics and visualizations.
    - Interpretation: Analyzing the learned model weights to understand its classification logic.

This README provides instructions on how to set up the environment, run the code, and understand the structure of the project files.
Files in this Submission:
    - CSC2042S_Assignment3.ipynb: The main Jupyter Notebook containing all the Python code for the project. This includes data loading, - - preprocessing, model implementation, training, evaluation, and analysis for both English and isiXhosa.
    - CSC2042S_Assignment3_Report.pdf: A comprehensive PDF report detailing the project's methodology, experiments, results, and conclusions.
    - README.md: This file, providing an overview and setup instructions.

Requirements
The code was developed using Python 3.10. To run the Jupyter Notebook, you will need the following libraries installed:
    - PyTorch: For building and training the neural network model.
    - scikit-learn: For feature extraction, evaluation metrics, and resampling.
    - Pandas: For data loading and manipulation.
    - NumPy: For numerical operations.
    - Matplotlib & Seaborn: For generating plots and visualizations.
    - imbalanced-learn: For handling class imbalance with RandomOverSampler.

Setup and Installation

Clone the Repository (if applicable) or Unzip the Archive:
Ensure you have all the submitted files in a single directory.
Set up a Virtual Environment (Recommended):
It is good practice to create a virtual environment to manage dependencies and avoid conflicts with other projects.
code:
    - python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`

Install Required Libraries:
You can install all the necessary libraries using pip.
code:
    - pip install torch pandas scikit-learn numpy matplotlib seaborn imbalanced-learn jupyter
How to Run the Code
Download the Dataset:
The project requires the MasakhaNEWS dataset. It must be downloaded and placed in a directory accessible to the notebook. The expected structure is:
<project_root>/
├── dataset/
│   ├── eng/
│   │   ├── train.tsv
│   │   ├── dev.tsv
│   │   └── test.tsv
│   └── xho/
│       ├── train.tsv
│       ├── dev.tsv
│       └── test.tsv
├── CSC2042S_Assignment3.ipynb
└── ... (other files)
If your dataset is in a different location, you will need to update the file paths in the initial cells of the Jupyter Notebook.
Launch Jupyter Notebook:
Navigate to the project's root directory in your terminal and start the Jupyter Notebook server.
code:
    - jupyter notebook
Run the Notebook:
Open the CSC2042S_Assignment3.ipynb file in your browser. You can run all the cells sequentially by selecting "Cell" -> "Run All" from the menu. The notebook is structured to be executed from top to bottom and will perform all experiments and generate all outputs, including tables and plots.

Project Structure in the Notebook
The Jupyter Notebook is organized sequentially to mirror the tasks in the assignment specification:
    - Task 1: Data Processing: Loading, cleaning, and vectorizing the text data.
    - Task 2: Model Implementation: Definition of the MultinomialLogisticRegression PyTorch class.
    - Task 3: Training: Initial training loops for both languages.
    - Task 4: Hyperparameter Tuning: A grid search to find the optimal learning rate and batch size, including visualizations.
    - Task 5: Feature Extraction: Systematic comparison of Bag-of-Words, Binary Presence, and TF-IDF to find the best model configuration.
    - Task 6: isiXhosa Training Decisions: Experiments with L2 regularization and upsampling.
    - Task 7: Evaluation: Generation of classification reports and confusion matrices.
    - Task 8: Weight Analysis: Interpretation of the learned keywords for the English model.