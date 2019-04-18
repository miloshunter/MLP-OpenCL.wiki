#  Multi-Layer Perceptron
## 1. Theoretical basis
## 2. Implementation overview

Implementation will be done in C language, but for training and making test vectors Tensorflow will be used.

Architecture of the network is following:

    input = 784    -    Input is gray-scale picture 28x28, which is flattened to 1x784 input vector

    hidden1 = 512  -    Fully connected layer with 512 neurons and Relu activation function

    hidden2 = 256  -    Fully connected

    hidden3 = 128  -    Fully connected

    n_output = 10    -    Fully connected with softmax activation function


![Network architecture](https://assets.digitalocean.com/articles/handwriting_tensorflow_python3/cnwitLM.png)