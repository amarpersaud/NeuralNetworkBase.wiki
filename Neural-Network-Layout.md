This library makes use of Feed Forward Neural Networks. In a FFNN, the output of each layer is fed directly into the input of the next layer, and the output of the last layer is taken as the output of the whole network.

A single perceptron is composed of 3 basic parts: 
* Weights and a Bias
* A summing function
* An activation function

The weights are numbers that are multiplied by the inputs in order to create a weighted sum. This allows the neuron to value a certain input higher than other inputs. After these numbers are summed, they are passed through an activation function, which ensures that the numbers are within a certain range. The activation function used in this network is the standard sigmoid function, which has a range of 0 to 1. The purpose of this activation function is to prevent the numbers from exploding to infinity as they pass through the network.