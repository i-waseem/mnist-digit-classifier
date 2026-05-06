# MNIST Digit Classification with PyTorch

A multi-class image classification project built to solidify 
understanding of core deep learning concepts including Neural 
Networks, Backpropagation, Gradient Descent, and real world 
model limitations.

---

## Project Highlights

- 98.16% accuracy on clean MNIST test set
- Real world testing on 28 custom handwritten photos
- Data augmentation pipeline to improve real world performance
- Honest analysis of distribution shift and model limitations

---

## Concepts Covered

- Multi-Layer Perceptron (MLP) architecture
- Activation Functions (ReLU)
- CrossEntropyLoss and Softmax
- Backpropagation and Gradient Descent
- Adam Optimiser
- Distribution Shift
- Data Augmentation
- Fine Tuning
- Catastrophic Forgetting

---

## Model Architecture

Input (784) → Linear → ReLU → Linear → ReLU → Output (10)
256 neurons      128 neurons

## Results

| Test Type | Accuracy |
|---|---|
| MNIST Clean Test Set | 98.16% |
| Real World - No Preprocessing | 10.71% |
| Real World - With Preprocessing | 10.71% |
| Real World - After Fine Tuning | 28.57% |

---

## The Real World Challenge

Most MNIST tutorials stop at 98% accuracy.
This project goes further by testing the model on real 
handwritten photos and demonstrating the distribution shift 
problem — one of the most important concepts in production ML.

---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/YOURUSERNAME/mnist-digit-classifier
cd mnist-digit-classifier
```

2. Install dependencies
```bash
pip install torch torchvision matplotlib scikit-learn pillow
```

3. Open the notebook
```bash
jupyter notebook mnist_classifier.ipynb
```

4. Run all cells in order

---

## Dependencies

- Python 3.x
- PyTorch
- Torchvision
- Matplotlib
- Scikit-learn
- Pillow
- NumPy

---


## Author

Built as part of a self directed ML/AI learning journey.