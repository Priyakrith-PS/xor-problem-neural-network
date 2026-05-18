# Solving XOR with a Neural Network

Solves the classic XOR problem — which is not linearly separable and cannot be learned by a single-layer perceptron — using a small neural network with one hidden layer. Implements forward and backward pass entirely from scratch.

## Network
`Input(2) → Hidden(4, Sigmoid) → Output(1, Sigmoid)`

## Results
After 5000 epochs the network correctly maps all XOR inputs:

| Input | Expected | Predicted |
|---|---|---|
| (0, 0) | 0 | 0.10 |
| (0, 1) | 1 | 0.86 |
| (1, 0) | 1 | 0.85 |
| (1, 1) | 0 | 0.18 |

## What's covered
- Why single-layer perceptrons fail on XOR
- Manual backpropagation through Sigmoid layers
- MSE loss + gradient descent training
- Loss convergence visualization

## Tech
Python, NumPy, Matplotlib

## Run
```bash
jupyter notebook xor_problem_neural_network.ipynb
```
