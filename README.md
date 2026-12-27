# Random Forest Classification

## Aim
To implement the Random Forest algorithm using Python and Scikit-learn to perform classification on a given dataset and evaluate the model's performance.

## Objective
- To understand the working principle of the Random Forest algorithm.
- To implement a Random Forest classifier using Scikit-learn.
- To train the model using training data and make predictions on testing data.
- To evaluate the model using performance metrics.

## Introduction
Random Forest is a supervised machine learning algorithm used for both classification and regression tasks. It is an ensemble learning technique that combines multiple Decision Trees to produce more accurate and reliable predictions.

Instead of relying on a single decision tree, Random Forest creates several decision trees using different random samples of the training dataset and randomly selected features. The final prediction is determined through majority voting in classification or averaging in regression.

## Working Principle
1. **Data Collection:** Load the dataset.
2. **Data Preprocessing:** Handle missing values and prepare the features.
3. **Train-Test Split:** Divide the dataset into training and testing sets.
4. **Model Creation:** Initialize the Random Forest Classifier.
5. **Model Training:** Train multiple decision trees using the training dataset.
6. **Prediction:** Predict the output using the trained model.
7. **Evaluation:** Evaluate the model using accuracy and other classification metrics.

## Algorithm
1. Import the required Python libraries.
2. Load the dataset.
3. Separate independent and dependent variables.
4. Split the dataset into training and testing sets.
5. Create a Random Forest Classifier.
6. Train the classifier using the training data.
7. Predict the target values for testing data.
8. Calculate the accuracy score and generate the confusion matrix and classification report.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Important Parameters
- `n_estimators`: Number of decision trees in the forest.
- `max_depth`: Maximum depth of each decision tree.
- `random_state`: Controls randomness for reproducible results.
- `criterion`: Function used to measure the quality of a split.
- `max_features`: Number of features considered for splitting.

## Evaluation Metrics
- **Accuracy:** Measures the proportion of correct predictions.
- **Confusion Matrix:** Shows correct and incorrect predictions.
- **Precision:** Measures how many positive predictions are actually positive.
- **Recall:** Measures how many actual positive cases are correctly identified.
- **F1-Score:** Harmonic mean of precision and recall.

## Advantages
- Provides good prediction accuracy.
- Reduces overfitting compared to a single decision tree in many cases.
- Handles large datasets and multiple features.
- Works for both classification and regression.
- Can estimate feature importance.

## Applications
- Medical diagnosis
- Fraud detection
- Customer classification
- Email spam detection
- Credit risk assessment
- Stock market analysis

## Conclusion
The Random Forest algorithm was implemented using Python and Scikit-learn. The experiment demonstrates how an ensemble of decision trees can be used to perform classification and improve prediction reliability through majority voting.

## Requirements
Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## Repository Structure

```text
Random-Forest/
│
├── RandomForest.ipynb
└── README.md
```
