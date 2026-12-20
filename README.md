# CIFAR-10 ANN Hyperparameter Optimization

## Project Overview

This project focuses on image classification using Artificial Neural Networks (ANNs) on the CIFAR-10 dataset.

The main goal is to build different ANN models, apply hyperparameter optimization methods, and compare their performance.

The project includes:
- Building a Baseline ANN.
- Hyperparameter tuning using KerasTuner.
- Building a Wide & Deep Network.
- Hyperparameter optimization using a Genetic Algorithm (GA).
- Evaluating and comparing all models.

## Dataset

The CIFAR-10 dataset contains 60,000 color images in 10 different classes.

Each image has a size of 32 × 32 pixels with 3 color channels.

For this project, the original training and test data were combined and then split into three new sets:

| Dataset | Number of Samples | Percentage |
|---|---:|---:|
| Training | 40,800 | 68% |
| Validation | 10,200 | 17% |
| Test | 9,000 | 15% |

Images were normalized, and each image was flattened into a 1D array of 3,072 features before being used by the ANN models.

**Note:** This project uses fully connected neural networks, not Convolutional Neural Networks (CNNs).

## Models and Methods

Four models were built and evaluated:

1. **Baseline ANN:** A basic Artificial Neural Network used as a starting point.
2. **KerasTuner ANN:** An ANN with hyperparameters selected using KerasTuner.
3. **Wide & Deep Network:** A network that combines a direct path (wide part) with hidden layers (deep part).
4. **GA-optimized ANN:** An ANN whose hyperparameters were selected using a Genetic Algorithm.

## Evaluation Metrics

The models were evaluated using the following metrics:

- **Accuracy:** Measures the percentage of correct predictions.
- **Macro F1-score:** Calculates the average F1-score across all classes, giving each class equal importance.
- **ROC-AUC:** Measures how well the model separates different classes. For multiclass classification, the One-vs-Rest (OvR) method and Macro averaging were used.

All models were evaluated on the training, validation, and test sets.

## Test Results

| Model | Accuracy | Macro F1 | ROC-AUC |
|---|---:|---:|---:|
| KerasTuner ANN | **47.88%** | **47.89%** | **87.76%** |
| Baseline ANN | 46.74% | 47.03% | 87.49% |
| GA-optimized ANN | 46.30% | 46.36% | 86.33% |
| Wide & Deep | 41.16% | 41.60% | 83.44% |

## Results and Findings

- The KerasTuner ANN achieved the best test results among the four models.
- The Baseline ANN performed slightly below the KerasTuner model.
- The Genetic Algorithm found a set of hyperparameters, but its final test results were lower than those of the Baseline and KerasTuner models.
- The Wide & Deep Network had the lowest test scores.

These results show that hyperparameter optimization does not always improve model performance.

## Limitations

- Flattening images removes their spatial information. CNNs are designed to learn these visual patterns more effectively.
- The models used different architectures and optimization methods, so the comparison is not fully controlled.
- The Genetic Algorithm search used a smaller data sample than the KerasTuner search.
- The test set was created from a new split of the combined original CIFAR-10 data. Therefore, these results are not directly comparable with results reported on the official CIFAR-10 test set.

## Technologies Used

- Python
- TensorFlow and Keras
- Scikit-learn
- KerasTuner
- SciKeras
- sklearn-genetic-opt
- NumPy
- Pandas
- Matplotlib

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install the required Python packages.
3. Run the notebook cells in order.
4. The CIFAR-10 dataset is loaded using Keras datasets.

## Project Type

This project was completed as part of my Deep Learning practice and covers ANN model building, hyperparameter optimization, and model evaluation.
