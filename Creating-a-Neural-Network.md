To create a neural network, use the `NeuralNetwork` class.

The NeuralNetwork class has the following constructor:

`NeuralNetwork(int[] neuronCount, int inputs, int outputs)`

The `neuronCount` array is an array holding the number of neurons in the input and hidden layers. The `outputs` parameter will add an additional layer on the end of the network with the correct number of outputs. For example, if you want a network with 10 inputs, 3 layers, in the format of 5 input neurons, 4 hidden neurons, and 3 output neurons, the constructor would be written as:

`NeuralNetwork nn = new NeuralNetwork(new int[]{5, 4}, 10, 3);`
