#  Multi-Layer Perceptron
## 1. Theoretical basis
## 2. Implementation overview

Implementation will be done in C language, but for training and making test vectors Tensorflow will be used.

Architecture of the network is following:

    input = 784    -    Input is gray-scale picture 28x28, which is flattened to 1x784 input vector

    layer_1 = 512  -    Fully connected layers with N neurons and Relu activation function

    layer_2 = 256

    layer_3 = 128

    output  = 10    -    Fully connected with softmax activation function


![Network architecture](https://assets.digitalocean.com/articles/handwriting_tensorflow_python3/cnwitLM.png)

Variables will be organized in following matter:

weights = {

        'w1':  [n_input, n_hidden1]

        'w2':  [n_hidden1, n_hidden2]

        'w3':  [n_hidden2, n_hidden3]

        'wout': [n_hidden3, n_output]  }

biases = {

        'b1':  [n_hidden1]

        'b2':  [n_hidden2]

        'b3':  [n_hidden3]

        'bout': [n_output]  }

