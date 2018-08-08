Training the neural network makes use of the `Train` method of `NeuralNetwork`.

The `Train` method has the following signature:

`void Train(TrainingData td)`

This method will handle training the network on a single `TrainingData`. However, in most cases the network will display bizarre or simple minded results, such as always having the same result. This is due to the `LearningRate` of the network. This is the weight that each piece of training data holds. If the value is too high, then the network will over-train, or attempt to become too accurate for a single `TrainingData`, while becoming less accurate for all other data. Additionally, the `LRate` should be decreased over time in order to gain more accurate results. However, one should be careful to over-fit the network to the training data, such that it is unable to recognize test data with sufficient accuracy. Typical values should be less than or equal to 1.