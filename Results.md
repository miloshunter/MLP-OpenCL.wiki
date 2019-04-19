# For network 1

n_input  784

n_layer1  512

n_layer2  256

n_layer3  128

n_output  10

## Tensorflow CPU implementation refference
Tensorflow implementation gives average value of around: **240 microseconds** for 1 forward propagation
## Tensorflow GPU implementation refference
Tensorflow CUDA implementation gives average value of around: **96 microseconds** for 1 forward propagation

## Simple C implementation
10 measured times are: 1778, 3460, 1849, 1882, 2284, 3353, 2872, 3114, 1765, 3061

That gives average value of around: **2541 microseconds** for 1 forward propagation

## Parallelization using OpenMP
### 2 threads
10 measured times are: 1756, 2325, 1919, 1757, 2688, 1851, 1785, 1852, 1844, 1838

That gives average value of around: **1961 microseconds** for 1 forward propagation
### 4 threads
10 measured times are: 1611, 1559, 1532, 1015, 1135, 1483, 1506, 1079, 1028, 1073

That gives average value of around: **1302 microseconds** for 1 forward propagation
### 6 threads
10 measured times are: 1006, 1197, 910, 964, 1023, 832, 1205, 786, 962, 1055

That gives average value of around: **994 microseconds** for 1 forward propagation
### 10 threads
10 measured times are: 929, 1017, 981, 1007, 1071, 1348, 1066, 878, 1078, 942

That gives average value of around: **1031 microseconds** for 1 forward propagation

![](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/speedup_and_efficiency_OpenMP.png)

# For network 2

n_input  784

n_layer1  2048

n_layer2  1024

n_layer3  512

n_output  10

## Tensorflow CPU implementation refference
Tensorflow implementation gives average value of around: **240 microseconds** for 1 forward propagation
## Tensorflow GPU implementation refference
Tensorflow implementation gives average value of around: **182 microseconds** for 1 forward propagation

## Simple C implementation
10 measured times are: 1778, 3460, 1849, 1882, 2284, 3353, 2872, 3114, 1765, 3061

That gives average value of around: **2541 microseconds** for 1 forward propagation

## Parallelization using OpenMP
### 2 threads
10 measured times are: 1756, 2325, 1919, 1757, 2688, 1851, 1785, 1852, 1844, 1838

That gives average value of around: **1961 microseconds** for 1 forward propagation
### 4 threads
10 measured times are: 1611, 1559, 1532, 1015, 1135, 1483, 1506, 1079, 1028, 1073

That gives average value of around: **1302 microseconds** for 1 forward propagation
### 6 threads
10 measured times are: 1006, 1197, 910, 964, 1023, 832, 1205, 786, 962, 1055

That gives average value of around: **994 microseconds** for 1 forward propagation
### 10 threads
10 measured times are: 929, 1017, 981, 1007, 1071, 1348, 1066, 878, 1078, 942

That gives average value of around: **1031 microseconds** for 1 forward propagation

![](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/speedup_and_efficiency_OpenMP.png)



