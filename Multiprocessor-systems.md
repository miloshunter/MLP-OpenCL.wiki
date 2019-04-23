#  Multiprocessor systems
## 1. Types of multiprocessor systems
## 2. How to parallelize MLP
## 3. Different libraries and methods for parallelization
### 3.1 OpenMP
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

### 3.1 OpenCL
In OpenCL, one must write both Kernel (that does calculations on GPU Processing Elements) and Host API that handles and memory flow and execution of Kernels.