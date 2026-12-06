# Bank Customer Churn Prediction

## Project Overview

This project uses machine learning and deep learning to predict whether a customer is likely to leave a bank. The main objective is to compare different classification models and evaluate how hyperparameter tuning can improve model performance.

This project was developed for the Machine Learning and Deep Learning in Business course at Mt. San Antonio College.

**Author:** Alejandro Brancacho Hernandez

## Business Problem

Customer retention is important in the banking industry. Losing customers can reduce revenue and increase the cost of attracting new customers. Machine learning can help banks identify customers who are likely to leave and develop better customer retention strategies.

## Dataset

The Churn Modelling dataset was provided by the instructor through Canvas.

- Total records: 10,000
- Original columns: 14
- Missing values: 0
- Duplicate records: 0
- Target variable: Exited
- Problem type: Binary classification

The dataset includes customer information such as credit score, age, geography, account balance, membership activity, and estimated salary.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras

## Methodology

The project includes the following steps:

1. Exploratory Data Analysis (EDA).
2. Data cleaning and preprocessing.
3. Categorical encoding and feature scaling.
4. Training, validation, and testing data separation.
5. Random Forest classification.
6. Artificial Neural Network (ANN).
7. Hyperparameter tuning using GridSearchCV.
8. Model evaluation and comparison.

## Deep Learning Architecture

The Artificial Neural Network was developed using TensorFlow and Keras with the following configuration:

- Input: 13 features after encoding.
- First hidden layer: 32 neurons with ReLU.
- Second hidden layer: 16 neurons with ReLU.
- Output layer: 1 neuron with sigmoid activation.
- Optimizer: Adam.
- Loss function: Binary cross-entropy.
- Epochs: 30.
- Batch size: 32.

## Model Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 86.20% | 78.60% | 44.23% | 56.60% | 84.84% |
| ANN | 86.45% | 76.36% | 48.40% | 59.25% | 85.73% |
| Tuned Random Forest | 81.30% | 52.91% | 73.71% | 61.60% | 86.28% |

## Conclusion

The ANN achieved the highest accuracy, while the tuned Random Forest achieved the highest recall, F1-score, and ROC AUC.

Hyperparameter tuning improved the model's ability to identify customers who were likely to leave the bank, although its overall accuracy decreased. These results demonstrate why accuracy alone is not always the best metric for evaluating classification models with imbalanced datasets.

The models developed in this project could help banks identify at-risk customers and improve customer retention strategies. However, additional testing would be necessary before using these models in a real business environment.

## Running the Project

1. Download or clone this repository.
2. Install the required Python libraries.
3. Place the Churn_Modelling.csv dataset in the project directory.
4. Open the Jupyter Notebook.
5. Restart the kernel and run all cells.

## References

- Mt. San Antonio College – Churn Modelling dataset.
- Scikit-learn: https://scikit-learn.org/
- TensorFlow: https://www.tensorflow.org/
- Keras: https://keras.io/
- Pandas: https://pandas.pydata.org/

## Acknowledgments

Course materials and examples provided by the instructor.
