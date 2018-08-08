## Constructors

`NeuralNetwork(int[] neuronCount, int inputs, int outputs, double LRate = 5)`

> `neuronCount` - An array of the number of neurons in the input and hidden layers
>
> `inputs` - The number of inputs to the network. Does not have to match the number of input neurons.
>
> `outputs` - The number of neurons in the output layer.
>
> `LRate` - The Learning rate of the network, or how much it values each individual `TrainingData` If it is too high, the network will not train correctly.

`NeuralNetwork(NeuralNetwork n)`

>Clones a `NeuralNetwork`
>
>`n` - The network to clone

`NeuralNetwork()`

>Blank constructor for Deserialization (loading from a file then converting into a Network).


## Methods

`double GetAverageError(TrainingData[] td)`

> Gets the average error for a set of training data
>
> `td` - An array of `TrainingData` structs that will be tested
>
> Returns - a double signifying the average squared error of the network


`double GetTotalError(TrainingData td)`

> Gets the error for a single `TrainingData`
> 
> `td` - TrainingData to test
> 
> Returns - The square error for the `TrainingData` passed in.


`void Train(TrainingData td)`

> Train the network on a single piece of training data
>
> 'td' - `TrainingData` to train the network on


`string GetLayout()`

> Gets a string representing the layout of the neural network
>
> Returns - A string representing the layout of the network, in the following format:
>    `<layer 0 size>,<layer 1 size>,<...>`


`static bool HaveSameLayout(NeuralNetwork a, NeuralNetwork b)`

> Returns true if both Neural Networks have the same layout
>
> `a` - First Neural Network
>
> `b` - Second Neural Network
>
> Returns - True if both Neural Networks have the same layout, but they may not be identical