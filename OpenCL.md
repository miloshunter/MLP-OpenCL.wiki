OpenCL is a specification that enables programmers to write parallel code on all sorts of devices and platforms.

My idea is to research how the OpenCL works from the high level of abstraction first. And then get to know how it implements on my GPU.

In the next few chapters, the basics that I figured out will be written, as a simple documentation so I can reference it when needed.

This is mostly based on the OpenCL 1.2 [specification](https://www.khronos.org/registry/OpenCL/specs/opencl-1.2.pdf) and the talk from Youtube videos in this [playlist](https://www.youtube.com/watch?v=8D6yhpiQVVI&list=PLhqBhHU0mKh9zeei8cdnEe4I5e6ZMNlqy).

# 1. High-level overview
In the High-level overview the big picture will be presented.

![Overview](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/Overview.png)

The Host is the main "brain" of the application and the Devices are the "workers" that need to do computationally intensive operations.

Host is using Host API to control the device. Device is running code that is compiled from OpenCL C (language based on C99 standard). 

First, the underlying models will be covered: Device, Memory and Execution model. After that we will get brief overview of how to actually write some code.

## 1.1 Device model - how the device looks like
Defines how the inside of a device should look like. This is a specification, so manufacturer should realise their devices to be compliant with this specification.
![Device Model](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/Device.png)

In this image, we see that device consists of Global memory, Constant memory and lots of Compute Units.
Global memory is the read-write memory that is mostly used. Constant memory is fast but small read-only memory that can be used for data that is not changing, but is used very often. For example lookup tables.
All of the other memories are not persistent. That means that they are "scratch" memories used only temporarily for calculations. But everything should be copied to Global memory in order to be saved and then sent to Host.

Next, we will take a closer look into the compute units.
![ComputeUnit](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/ComputeUnit.png)

Each compute unit consists of Local memory, Processing Elements with each having its own Private Memory.

Local memory is visible by all of the Processing Elements within that Compute Unit.
Processing element is the actual "worker" and all of the processing happens in it. Private memory is a small portion of memory, that is accessible only to one Processing element. It should keep temporary results used while calculating operation because it is fastest accessible memory.


## 1.2 Memory model - how the device and host see and transfer data
The Host copies data to/from Global Memory of the device. The OpenCL C code that is ran on device is responsible for copying data to Local/Private memories if needed.

![memory model](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/opencl_memory_model.png)


## 1.3 Execution model - how the work gets done on devices
### **Kernel Functions**
Kernels or kernel functions are the actual code (OpenCL C) that is ran on Processing Elements. They are written in OpenCL C and Host compiles them before sending them to device.

Kernels receive two inputs: 1) Ordinary argument list with pointers to data from Global memory 2) External execution parameters that control parallelism

Role of the Host in Kernel Execution is following:
 - Coordinates execution (does not participate)
 - Provides arguments to the kernel
 - Provides execution parameters to launch the Kernel
 - Collects the data that has been processed

When the kernel is submitted for execution by the host, and ***index space*** is defined. An instance of the kernel executes for ***each point*** in this index space. This kernel instance is called a ***work-item*** and it is identified by a unique ID. Each work-item executes the same code, but the specific path or data vary based on the ID of a work item.

One example is for simple for-loop that adds two arrays:
```C
for (i = 0; i < N; i++){
    z[i] = x[i] + y[i];
}
```
We have to add two numbers ***N*** times. So, we have to invoke Kernel for adding two numbers N times. That means that our Index Space is going to be 1 dimensional, and contain N different points.

Kernel will be invoked N times, and each ***Work Item*** will add two numbers from array that correlate with their Unique ID. Simple Kernel would look like this:
```C
__kernel void add_num(__global double *x,
                        __global double *y,
                        __global double *z){

    // Get Unique ID from first dimension
    int i = get_global_id(0);
    
    z[i] = x[i] + y[i];
}
```
Work-items are organized into ***work-groups***. The work-groups provide a more coarse-grained
decomposition of the index space. Work-groups are assigned a unique work-group ID with the
same dimensionality as the index space used for the work-items. Work-items are assigned a
unique local ID within a work-group so that a single work-item can be uniquely identified by its
global ID or by a combination of its local ID and work-group ID. The work-items in a given
work-group execute concurrently on the processing elements of a single compute unit.

### ***NDRange execution*** ###
![NDRange](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/ndrange.png)

The index space supported in OpenCL is called an NDRange. An NDRange is an N-dimensional
index space, where N is one, two or three.

NDRange deffinitions:

 - Work-item: invocation of the kernel for a particular index

 - Global ID: Globally unique ID for work-item (from index space)

 - Global Work Size: the number of work-items (per dimension)

 - Work Dimension: the dimension of the index space

***Work-Groups***

Work-items are organized into work-groups. The work-items in a given work-group execute concurrently on the processing elements of a single compute unit. Compute Units local memory is shared by all PEs.

Work-group size depends on physical implementation of a compute units and is Device-Specific.

# 2. The Host API
The Host API handles the behaviour of devices. It prepares calculations, starts them, collects results...

Overview of the most important Host API objects will be presented.
![Class Diagram](https://github.com/miloshunter/MLP-OpenCL/blob/master/documentation/OpenCLclassDiagram.jpg)

## 2.1 The Platform
 - Searches for implementations of a OpenCL

 - Exposes devices to Host

 - Used to discover and analyse available devices (the platform version, the version of a device, the version of the OpenCL C language supported on a device)

## 2.2 The Context
 - Context is created for a particular platform

 - The context is a container. It includes a set of devices, the memory accessible to those devices, the corresponding memory properties and one or more command-queues used to schedule execution of a kernel(s) or operations on memory objects

## 2.3 The Program object
 - The Programs are essentially the collections of kernels

 - Kernels are either compiled in Host OpenCL application, or loaded as binary

 - Programs are device specific


Host commands can be dependent on other commands. There is a possibility to put command in a queue that waits for another command to finish. In this way, we can make dependencies.

# 3. OpenCL C
OpenCL C language is used to create kernels that are executed on OpenCL compatible devices.
It is based on C99 standard, but with small changes and additions.

One notable change is that it has built-in Vector data types.

For example double_4_ + double_4_ adds 4 numbers of double type. Vectors can be 2, 3, 4, 8, and 16 long. All of the standard operations are element-wise.

***Address Space Qualifiers***

Remember that the kernels are executed on Device, where we have few different memory options. To define address space one must prefix with: ***__private***, ***__global***, ***__local*** and ***__constant***.

Pointers can only be assigned is they are in the same address space.


# 4. OpenCL GPU model