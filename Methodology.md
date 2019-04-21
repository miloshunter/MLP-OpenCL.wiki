Here the some sort of "diary" will be kept. I will write which steps I am doing and why.

# 1) Tensorflow
First, a Tensorflow implementation will be done and .h and .c files are going to be exported in order to prepare for C implementation. Both the network parameters (weights & biases) and the actual computations of the hidden layers will be used, so the result can be checked right away.

# 2) Simple C implementation
Simple C implementation would be used for reference on what computation times are when the program is written sequentially
# 3) Parallel C implementation
## 3.1) Using OpenMP
Simple C implementation is easily parallelized for multi-core CPU using OpenMP.
Just by adding following "pragma" before nested for loop for calculating fully-connected layers:
One must provide OpenMP information about variables, which are private, and which are global to all generated threads. Also for OpenMP scheduler, user can change how the threads are generated and job is distributed. In this case, we have static distribution that works best, because nothing changes during calculations.

```C
 #pragma omp parallel private(i,j) shared(Y, X, out_matrix, input_matrix, weights, biases)
    {
        #pragma omp for schedule(static)
        for(i = 0; i < Y; i++)
        {
            for(j = 0; j < X; j++)
            {
                out_matrix[i] += input_matrix[j]* (*((weights+i*X) + j));
            }
            out_matrix[i] += biases[i];
        }
    }
```
# 4) OpenCL implementation
## 4.1) Write documentation about OpenCL
## 4.2) Implement MLP in OpenCL
