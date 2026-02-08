This is a playground.

# 🌳 Decision Tree Classification Tutorial

A simple machine learning tutorial demonstrating how to build and evaluate a Decision Tree classifier using the Iris dataset.

## 📚 Overview

This project trains a Decision Tree Classifier on the classic Iris dataset to predict iris flower species based on their physical measurements (sepal length, sepal width, petal length, petal width).

## 🤔 What is a Decision Tree?

A decision tree is a machine learning algorithm that makes predictions by learning simple decision rules from data. It mimics how humans make decisions by asking a series of yes/no questions about the features (data characteristics) until it reaches a conclusion.

### ⚙️ How It Works

A decision tree works by recursively splitting the data:

1. **Root Node**: Starts with all data and asks: "Which feature best separates the data?"
2. **Branches**: Creates decision rules based on feature values (e.g., "if petal length > 2.5")
3. **Leaf Nodes**: Ends at nodes containing the final prediction (the class/label)

**Example with Iris flowers:**
```
Is petal width ≤ 0.8?
├─ YES → Iris Setosa
└─ NO → Is petal width ≤ 1.6?
    ├─ YES → Iris Versicolor
    └─ NO → Iris Virginica
```

### ✅ Advantages of Decision Trees

- **Easy to understand and interpret** - the rules are human-readable
- **Works with both classification and regression** problems
- **No data scaling needed** - unlike neural networks or SVM
- **Handles non-linear relationships** naturally
- **Can identify important features** automatically

### ⚠️ Disadvantages of Decision Trees

- **Prone to overfitting** - can memorize training data instead of learning patterns
- **Unstable** - small changes in data can create very different trees
- **Biased toward features with many levels** - may favor certain features
- **Not ideal for very complex patterns** - may need very deep trees

## 💻 What the Code Does

1. **Loads the Iris Dataset**: Uses scikit-learn's built-in iris dataset
2. **Prepares the Data**: 
   - Combines features and target into a pandas DataFrame
   - Separates features (X) from target labels (y)
3. **Splits the Data**: Divides the data into 70% training and 30% testing sets
4. **Trains the Model**: Fits a DecisionTreeClassifier on the training data
5. **Makes Predictions**: Predicts iris species on the test set
6. **Evaluates Performance**: Calculates and prints the accuracy score

## 📦 Requirements

- Python 3.x
- NumPy
- Pandas
- scikit-learn

## 🚀 Installation

Install the required packages using pip:

```bash
pip install numpy pandas scikit-learn
```

## ▶️ Usage

Run the script from the command line:

```bash
python decision-tree.py
```

The script will output the accuracy of the Decision Tree classifier on the test set.

## 📊 Output

The program prints the classification accuracy as:
```
Akurasi [accuracy_percentage]
```

(Note: "Akurasi" is Indonesian for "Accuracy")

## 📈 Model Details

- **Classifier**: DecisionTreeClassifier from scikit-learn
- **Dataset**: Iris dataset (150 samples, 4 features, 3 classes)
- **Train/Test Split**: 70/30 with random_state=42 for reproducibility
- **Features**: Sepal length, sepal width, petal length, petal width
- **Target Classes**: Iris setosa, iris versicolor, iris virginica

## 📝 Notes

- The script uses `warnings.filterwarnings('ignore')` to suppress warnings for cleaner output
- The `random_state=42` ensures reproducible train/test splits
