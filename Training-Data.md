The `TrainingData` struct is used to train the neural network. It contains two arrays of doubles, for the Inputs to the network and the Outputs to the network. It can be used to both train and test the network.

The constructor for the `TrainingData` struct is as follows:

`TrainingData(double[] input, double[] output)`

In order to create training data from a file, you will need to write a class to parse the file and create `TrainingData` structs from it.