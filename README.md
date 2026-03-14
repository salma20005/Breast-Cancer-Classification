# Breast Cancer Prediction

This project predicts whether a tumor is **Benign** or **Malignant** using **Logistic Regression**.

## Dataset
The dataset used is the **Breast Cancer Wisconsin Dataset** which contains 30 features computed from images of cell nuclei.

## Steps
1. Data Cleaning
   - Remove unnecessary columns (`id`, `Unnamed: 32`)
   - Check for null values
2. Data Exploration
   - Count plot of `diagnosis` distribution
   - Basic statistics (`describe()`)
3. Train/Test Split
   - 80% training, 20% testing
4. Model Training
   - Logistic Regression
5. Evaluation
   - Accuracy on train and test data
   - Confusion Matrix
6. Feature Importance
   - Top features visualized using a horizontal bar chart
7. Classification System
   - Predict if a new input is Benign or Malignant

## Accuracy
- Train Accuracy: 0.96
- Test Accuracy: 0.95

## Libraries Used
- Pandas
- NumPy
- Scikit-Learn
- Seaborn
- Matplotlib

## How to Use
1. Clone the repository
2. Open `breast_cancer_model.ipynb` in Jupyter Notebook
3. Run all cells to train the model and test predictions
