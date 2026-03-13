# Single Layer Perceptrons Workshop - CSCN8010

## Project Submission Details

**Group:** Group 2  
**Contributors:** Ali Cihan Ozdemir (9091405), Lohith Reddy Danda (9054470)

**Contribution Note:** Roshan did not attend the laboratory session and provided zero contribution to this project.

**Repository:** [https://github.com/alicih4n/SingleLayerPerceptrons_Workshop.git](https://github.com/alicih4n/SingleLayerPerceptrons_Workshop.git)

---

## Project Overview

This project implements Single Layer Perceptrons using PyTorch and TensorFlow, demonstrating fundamental concepts of artificial neural networks as part of the CSCN8010 Deep Learning Fundamentals course. The workshop covers the mathematical foundations of perceptrons, activation functions, and practical implementations through interactive Jupyter Notebook exercises.

The implementation includes:
- Biological to artificial neuron analogies
- Mathematical modeling of single-layer perceptrons
- Various activation functions (Sigmoid, Tanh, ReLU, Step)
- Gradient descent optimization and backpropagation
- Real-world case studies (Canada's Wonderland decision model)

---

## Challenge Summary: Prostate Cancer Prediction ANN

### Overview
The final challenge implements an Artificial Neural Network (ANN) for prostate cancer prediction using clinical features:

- **Input Features:**
  - x₁ = High PSA Level (1/0)
  - x₂ = Age > 60 (1/0)
  - x₃ = Family History (1/0)

### Clinical Feature Weighting
The model employs weighted inputs to capture clinical importance:
- **PSA Level (weight: 2.5):** Primary diagnostic marker with highest predictive weight
- **Family History (weight: 2.0):** Genetic predisposition factor
- **Age (weight: 1.5):** Risk factor for elderly patients
- **Bias (-3.0):** Acts as threshold requiring strong clinical indicators

### Implementation Logic
1. **Forward Pass:** Compute weighted sum: z = w₁x₁ + w₂x₂ + w₃x₃ + b
2. **Activation:** Apply Sigmoid function: ŷ = σ(z)
3. **Loss Calculation:** Squared Error: L = (y - ŷ)²
4. **Backpropagation:** Use PyTorch autograd for gradient computation and weight updates

---

## Setup Instructions

### Prerequisites
- Python 3.8 or higher
- Virtual environment (venv/virtualenv)

### Installation Steps

1. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Activate the Jupyter kernel:**
   ```bash
   python -m ipykernel install --user --name=venv
   ```

---

## How to Run

1. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook SingleLayerPerceptrons_Workshop.ipynb
   ```

2. **Select the kernel:**
   - Click on "Kernel" → "Change kernel" → Select "venv" (or ".venv")

3. **Execute cells:**
   - Run cells sequentially from top to bottom
   - Code cells can be executed with Shift + Enter

---

## Directory Structure

```
SingleLayerPerceptrons_Workshop/
├── SingleLayerPerceptrons_Workshop.ipynb   # Main workshop notebook
├── Wonderland_ANN_Case_Study.ipynb           # Supplementary case study
├── requirements.txt                          # Python dependencies
├── README.md                                 # This file
├── Submission_Summary.md                     # One-page submission summary
├── images/                                   # Workshop visual assets
│   ├── BioNeurons.png
│   ├── NeuronSpikes.png
│   ├── DL_HighLevelView.png
│   └── [additional diagram files]
└── Base64-Encoded-Images/                   # Base64 encoded reference images
```

---

## Technical Details

### Key Technologies
- **PyTorch:** Deep learning framework for tensor operations and autograd
- **TensorFlow:** Alternative framework for neural network implementation
- **NumPy:** Numerical computing and array operations
- **Matplotlib:** Data visualization

### Learning Outcomes
- Understanding perceptron architecture and mathematical foundations
- Implementing forward and backward propagation
- Applying gradient descent for weight optimization
- Building binary classification models

---

## License

This project is developed for educational purposes as part of CSCN8010 coursework.

---

**Last Updated:** March 2026  
**Group:** Group 2
