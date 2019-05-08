# Final. For network3 with _layer_ size [784, 4096, 2048, 2048, 10]

On a single core, it takes around **60k** microseconds.

Using OpenMP and CPU best time is around **12k** microseconds. 

Processor used for this testing is Ryzen 5 2600x with 6 cores and 12 threads.

The graph shows speedup and efficiency:
![](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/speedup_and_efficiency_OpenMP_network3.png)

On a GPU, using OpenCL, one forward propagation takes around **4.7k** microseconds.

Thre GPU used for testing is Nvidia GTX 1060 6GB.

That gives us speedup of around **12.7** using **OpenCL and GPU**. Best speedup that i could get from **OpenMP and CPU** implementation is around **5**.

**Improved** code... One propagation can be done in around 3500 microseconds. Then the speedup is around **17**.

Important note is that this is not optimized code. I'm just scratching the surface of multiprocessor system programming.

## GPU profiling 
Calculating layer: 2
Global work size: 4096 + 2048
        Creating buffers time = 4.000000 microseconds 
        Writting input to GPU time = 18.000000 microseconds 
        Creating kernel time = 2.000000 microseconds 
        Setting kernel args time = 1.000000 microseconds 

Prepare mul time = 40.000000 microseconds 

Calculate mul time = 587.000000 microseconds 

Prepare add time = 20.000000 microseconds 

Calculate add time = 806.000000 microseconds 

Read calculated time = 19.000000 microseconds 

Add bias time = 5.000000 microseconds 

Activation function time = 5.000000 microseconds

Total layer time = 1507.000000 microseconds

Here we can see that for network of this size, copying of data is negligible.

But the adding could be improved...!!!!


--------------------------------------------------------------------------------
# Other OpenMP tests...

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

## OpenCL GPU
Time for GPU with OpenCL is around 2200 microseconds. Which is worse than OpenMP implementation and just barely better than simple C implementation.
In order to find bottle-neck, profiling will be done.

I was reading and rebuilding Kernel every time... So that is fixed. New timing is: 928 us... And speedup is around 2.7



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
10 measured times are: 23228, 21692, 22104, 21739, 22420, 22939, 25494, 25036, 25045, 24636

That gives average value of around: **23433 microseconds** for 1 forward propagation

## Parallelization using OpenMP
### 2 threads
10 measured times are: 13243, 13118, 13662, 13025, 13114, 13128, 13354, 12981, 15816, 12877

That gives average value of around: **13431 microseconds** for 1 forward propagation
### 4 threads
10 measured times are: 9519, 9602, 9541, 9970, 6604, 6596, 9031, 9165, 6812, 6645

That gives average value of around: **8348 microseconds** for 1 forward propagation
### 6 threads
10 measured times are: 6440, 8153, 7787, 7788, 7808, 7761, 7731, 7441, 7737, 6041

That gives average value of around: **7468 microseconds** for 1 forward propagation
### 10 threads
10 measured times are: 5642, 8412, 5520, 8668, 5501, 7579, 7436, 7136, 5232, 6145

That gives average value of around: **6727 microseconds** for 1 forward propagation
### 12 threads
10 measured times are: 12485, 10528, 11325, 11930, 12065, 10228, 9878, 11010, 10985, 11180

That gives average value of around: **11161 microseconds** for 1 forward propagation

![](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/speedup_and_efficiency_OpenMP_network2.png)


## OpenCL implementation
Around 1800 microseconds, which is faster than OpenMP as expected
Speedup is around 13



