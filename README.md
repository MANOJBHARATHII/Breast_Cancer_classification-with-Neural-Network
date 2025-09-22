# Breast Cancer Classification with Neural Network

This project demonstrates the use of a Neural Network to classify breast cancer as malignant or benign. The model is trained using a dataset with multiple features extracted from breast mass images and aims to assist in early and accurate breast cancer detection.

## Features

- Data preprocessing and visualization
- Construction and training of a neural network for binary classification
- Model evaluation using various metrics (accuracy, confusion matrix, etc.)
- Prediction on new/unseen data

## Dataset

The dataset used is typically the [Breast Cancer Wisconsin (Diagnostic) Data Set](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29), which contains features computed from digitized images of breast mass fine needle aspirate (FNA).

## Project Structure

```
.
├── data/                 # Dataset files (CSV, etc.)
├── src/                  # Source code (model, preprocessing, etc.)
├── notebooks/            # Jupyter notebooks for experimentation
├── results/              # Output such as trained models, plots, etc.
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/MANOJBHARATHII/Breast_Cancer_classification-with-Neural-Network.git
   cd Breast_Cancer_classification-with-Neural-Network
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

- To train the model, run the main script (e.g., `python src/train.py`).
- Explore the workflow, EDA, and model building steps in the provided Jupyter Notebooks.

## Example

```python
# Example usage
from src.model import BreastCancerClassifier

model = BreastCancerClassifier()
model.train('data/breast_cancer_data.csv')
accuracy = model.evaluate()
print(f"Model Accuracy: {accuracy}")
```

## Results

The trained neural network achieves high accuracy in distinguishing between benign and malignant cases. See the `results/` directory for detailed reports and plots.

## Contributing

Contributions are welcome. Please fork the repository and submit a pull request.

## License

This project is licensed under the MIT License.

## References

- [UCI Machine Learning Repository: Breast Cancer Wisconsin (Diagnostic) Data Set](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
