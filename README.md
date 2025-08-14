# Breast Cancer Prediction using SVC

This notebook demonstrates how to build a Support Vector Classifier (SVC) model to predict breast cancer using the breast cancer dataset.

## Steps Performed:

1.  **Import Dependencies**: Import necessary libraries such as numpy, pandas, sklearn.

2.  **Load Dataset**: Load the breast cancer dataset from sklearn.

3.  **Explore Data**: Check the shape of the dataset, and check for null values.

4.  **Data Preprocessing**:
    *   Define independent and dependent features.
    *   Apply Standard Scaling to the independent features using `ColumnTransformer`.

5.  **Split Data**: Split the data into training and testing sets using `train_test_split`.

6.  **Model Training**:
    *   Train a linear kernel SVC model on the preprocessed data.
    *   Train an RBF kernel SVC model on the preprocessed data.

7.  **Dimensionality Reduction (for Visualization)**:
    *   Reduce the dimensionality of the preprocessed data to 2D using PCA.
    *   Train linear and RBF kernel SVC models on the 2D PCA-transformed data.

8.  **Visualization**:
    *   Create a scatter plot of the 2D PCA-transformed test data.
    *   Plot the decision boundaries of the linear and RBF kernel SVC models on the 2D data.

9.  **Hyperparameter Tuning**:
    *   Perform hyperparameter tuning for both linear and RBF kernel SVC models using `GridSearchCV`.

10. **Cross-validation**:
    *   Evaluate the performance of the linear kernel SVC model using cross-validation.
    *   Evaluate the performance of the RBF kernel SVC model using cross-validation.
