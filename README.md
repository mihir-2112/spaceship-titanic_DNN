# Spaceship Titanic: Passenger Transport Prediction

This project tackles the Spaceship Titanic challenge by using passenger and travel details to predict whether each passenger was transported to another dimension.

## Project Files

- `SpaceshipTitanic.ipynb` — explores the data, prepares features, trains models, and generates predictions.
- `data/train.csv` — passenger records with known `Transported` outcomes.
- `data/test.csv` — passenger records used to make predictions.

## What’s Included

- Data exploration and preprocessing
- A logistic regression baseline
- A deep neural network built with TensorFlow and Keras
- Model evaluation using accuracy, ROC-AUC, a confusion matrix, and a classification report
- Creation of `submission.csv` with predictions for the test data

## Getting Started

1. Install Python and the required libraries: `pandas`, `numpy`, `scikit-learn`, and `tensorflow`.
2. Open `SpaceshipTitanic.ipynb` in Jupyter Notebook or JupyterLab.
3. Make sure the `data` folder is in the location expected by the notebook.
4. Run the notebook cells in order.

The notebook saves the test predictions as `submission.csv`, ready to review or submit to the Spaceship Titanic challenge.
