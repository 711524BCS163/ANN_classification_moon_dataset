# ANN Binary Classification Using Make Moons Dataset

## 📌 Project Overview

This project implements an Artificial Neural Network (ANN) for binary classification using the Make Moons dataset from Scikit-learn.

The model learns to classify data points into two different classes (0 and 1) using a neural network built with TensorFlow and Keras.

The project demonstrates fundamental deep learning concepts, including data preprocessing, neural network architecture, model training, evaluation, and prediction.

## 🎯 Objectives

- Understand Artificial Neural Networks (ANN).
- Perform binary classification using deep learning.
- Generate a synthetic dataset using Scikit-learn.
- Build and train a neural network using TensorFlow/Keras.
- Evaluate model performance using classification metrics.
- Visualize training accuracy, loss, and confusion matrix.

## 🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## 📂 Dataset Description

The Make Moons dataset is a synthetic binary classification dataset containing two interleaving moon-shaped distributions.

**Dataset Details:**
- Total Samples: 1000
- Input Features: 2
- Target Classes: 2 (0 and 1)
- Noise: 0.2
- Training Data: 80%
- Testing Data: 20%

The dataset is generated using `make_moons()` from Scikit-learn.

## 🧠 ANN Model Architecture

The neural network consists of the following layers:

| Layer | Neurons | Activation Function |
|---|---:|---|
| Input Layer | 2 | None |
| Hidden Layer 1 | 16 | ReLU |
| Hidden Layer 2 | 8 | ReLU |
| Output Layer | 1 | Sigmoid |

**Model Configuration:**
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 100
- Batch Size: 32

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Generate the Make Moons dataset.
3. Visualize the dataset.
4. Split data into training and testing sets.
5. Apply feature scaling using StandardScaler.
6. Build the ANN model.
7. Compile the model using Adam optimizer and Binary Crossentropy.
8. Train the model for 100 epochs.
9. Evaluate model performance.
10. Generate predictions for test and new data.
11. Visualize accuracy, loss, and confusion matrix.

## 📊 Model Evaluation

The model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Training and Validation Accuracy
- Training and Validation Loss

## 📈 Results

The trained ANN model learns the nonlinear decision boundary between the two moon-shaped classes.

The project generates the following visualizations:

- Make Moons Dataset Visualization
- Confusion Matrix
- Training vs Validation Accuracy
- Training vs Validation Loss
- ANN Prediction Results

Expected test accuracy is approximately 90–98%, depending on the training process and data split.

## 🚀 How to Run the Project

**Step 1:** Open Google Colab.

https://colab.research.google.com/

**Step 2:** Create a new notebook.

**Step 3:** Copy and paste the project code into a code cell.

**Step 4:** Run the cell.

**Step 5:** Observe the model training, evaluation metrics, and visualizations.

## 📁 Project Structure

```text
ANN-Make-Moons-Classification/
│
├── ANN_Make_Moons_Classification.ipynb
└── README.md
```

## 🔮 Future Improvements

- Experiment with different neural network architectures.
- Tune the number of hidden layers and neurons.
- Apply hyperparameter optimization.
- Compare ANN performance with Logistic Regression and Random Forest.
- Improve classification accuracy by tuning model parameters.

## 👨‍💻 Author

**Someshwar M**

GitHub: https://github.com/711524BCS163

## 📜 License

This project is developed for educational and learning purposes.
