# Part 1: Neural Network Fundamentals and Training Behavior Analysis

## Task 6: Final Reflection

### What role do weights and biases play in the model?

Weights determine how strongly each input feature influences the next layer's neurons. During training, the network learns to increase weights for features that are predictive of churn and reduce weights for less relevant features.Biases shift the activation function output, allowing the model to fit patterns that do not pass through the origin. Weights and biases are learnable parameters of the network and are adjusted iteratively during backpropagation to minimise the loss function.


---


### Why is an activation function required?

Activation functions introduce non-linearity into the neural networks. Without an activation function, stacking multiple dense layers would be a single linear model and the network can't learn complex relationships in dataset. Activation functions like ReLU and tanh helped the model in learning non-linear customer churn patterns and the output layer uses sigmoid to map the predictions into probabilities between 0 and 1 for binary classification.


---


### What happens when learning rate is too high or too low?

The learning rate controls how much the model updates its weights during training.

- If the learning rate is too high, the model may overshoot from the optimal solution, causing unstable training and poor convergence.
- If the learning rate is too low, the model learns very slowly and may require many epochs to converge.

In the above model, the higher learning rate (0.01) slightly reduced test accuracy compared to the baseline model, while the lower learning rate (0.0001) resulted in slower learning and higher loss values.


---


### Did your model show signs of underfitting or overfitting?

The baseline model (2 layer, 16 neurons, lr=0.001) showed mild overfitting because train accuracy (98.5%) was little higher than test accuracy (98.25%).

The deeper model (3 layers, 128 neurons) showed evident signs of overfitting as training accuracy(99.5%) was very high but test accuracy(97.50%) was slightly low along with a much higher test loss. This means that the model started memorising training patterns instead of generalising.