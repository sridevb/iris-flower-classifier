# Iris Flower Classifier

A beginner-friendly machine learning project that predicts Iris flower species using four flower measurements.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Dataset
The Iris dataset contains 150 samples belonging to three species:
- Setosa
- Versicolor
- Virginica

Features include sepal length, sepal width, petal length and petal width.

## Models Implemented
1. Baseline Classifier (Most Frequent)
2. k-Nearest Neighbors (k = 5)
3. Decision Tree Classifier

The dataset was split into 80% training data and 20% testing data, using stratified sampling.

## Results (Test Set)

| Model | Test Accuracy |
|---|---:|
| Baseline | 33.33% |
| k-NN (k = 5) | 93.33% |
| Decision Tree | 93.33% |

## Confusion Matrix

![Decision Tree Confusion Matrix](decision_tree_confusion_matrix.png)

The Decision Tree correctly classified 28 out of 30 test samples.

## Conclusion

Both k-NN and Decision Tree achieved 93.33% test accuracy, significantly outperforming the baseline model. Both models correctly classified 28 out of 30 test samples. I selected Decision Tree because its classification rules are easier to interpret. However, both models showed equal accuracy on this test split.

## How to Run

1. Download or clone this repository.
2. Open `iris_starter.ipynb` using Google Colab or Jupyter Notebook.
3. Run all notebook cells from beginning to end.

The Iris dataset is available directly through Scikit-learn, so no separate dataset download is required.
