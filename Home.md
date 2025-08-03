# MNIST Digit Classifier - Project Wiki

Welcome to the **MNIST Digit Classifier** Wiki! This project is designed to demonstrate how a simple Deep Neural Network (DNN) can accurately classify handwritten digits using the MNIST dataset. Below you'll find structured documentation to guide you through the project.

---

## 📂 Table of Contents

1. [[Project Overview](https://chatgpt.com/c/688d40b2-cee0-832e-8d94-626106fa6e90#project-overview)](#project-overview)
2. [[Project Structure](https://chatgpt.com/c/688d40b2-cee0-832e-8d94-626106fa6e90#project-structure)](#project-structure)
3. [[Installation Guide](https://chatgpt.com/c/688d40b2-cee0-832e-8d94-626106fa6e90#installation-guide)](#installation-guide)
4. [[Training the Model](https://chatgpt.com/c/688d40b2-cee0-832e-8d94-626106fa6e90#training-the-model)](#training-the-model)
5. [[Evaluating the Model](https://chatgpt.com/c/688d40b2-cee0-832e-8d94-626106fa6e90#evaluating-the-model)](#evaluating-the-model)
6. [[How it Works (Technical Breakdown)](https://chatgpt.com/c/688d40b2-cee0-832e-8d94-626106fa6e90#how-it-works-technical-breakdown)](#how-it-works-technical-breakdown)
7. [[Future Improvements](https://chatgpt.com/c/688d40b2-cee0-832e-8d94-626106fa6e90#future-improvements)](#future-improvements)

---

## Project Overview

This project implements a simple Multi-Layer Perceptron (MLP) architecture using TensorFlow and Keras to classify images of handwritten digits (0-9) from the MNIST dataset.

Key Features:

* Lightweight and CPU/GPU-friendly
* Over 98% test accuracy within minutes
* Modular project structure (data, model, train, evaluate)

---

## Project Structure

```
mnist-digit-classifier/
├── src/
│   ├── data_loader.py      # Load and preprocess dataset
│   ├── model.py            # MLP model architecture
│   ├── train.py            # Training loop
│   └── evaluate.py         # Model evaluation and predictions
├── requirements.txt        # Python dependencies
└── README.md               # Project overview and usage guide
```

---

## Installation Guide

### Prerequisites:

* Python 3.8+
* pip (Python package manager)

### Installation Steps:

```bash
# Clone the repository
git clone https://github.com/YourUsername/mnist-digit-classifier.git
cd mnist-digit-classifier

# Install dependencies
pip install -r requirements.txt
```

---

## Training the Model

To train the model from scratch:

```bash
python src/train.py
```

This will train the model on the MNIST dataset and save the trained model as `mnist_model.h5`.

---

## Evaluating the Model

To evaluate the model on test data and view predictions:

```bash
python src/evaluate.py
```

Sample Output:

```
Input: [0 0] | Ground Truth: 0 | Predicted: 0
Input: [0 1] | Ground Truth: 1 | Predicted: 1
...
```

---

## How it Works (Technical Breakdown)

1. **Data Loading**: MNIST dataset is loaded and normalized.
2. **Model Architecture**:

   * Input Layer (Flatten 28x28 images)
   * Dense Hidden Layer with ReLU activation
   * Output Layer with Softmax activation (10 classes)
3. **Training**:

   * Loss Function: Categorical Crossentropy
   * Optimizer: Adam
   * Metrics: Accuracy
4. **Evaluation**:

   * Loads the trained model
   * Predicts digit classes on test data
   * Outputs results with prediction probabilities

---

## Future Improvements

* Upgrade model architecture to use Convolutional Neural Networks (CNN)
* Deploy as a web demo (using Streamlit or Flask)
* Add interactive visualization for feature maps
* Implement model saving/loading in Keras `.keras` format

---

## Contributors

* **ChangkeunJ** (Project Author)

---

For detailed code explanations, visit the [[README.md](https://chatgpt.com/blob/main/README.md)](../blob/main/README.md) file.

Happy Learning! 🚀