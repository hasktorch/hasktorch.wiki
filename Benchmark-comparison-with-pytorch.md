# Purpose

I am going to compare pytorch's resource usage with hasktorch's one.
At first check unnecessary memory leaks and overhead, then improve performance.
Following data and programs are used.

* machine type : Intel(R) Xeon(R) Gold 5117 CPU @ 2.00GHz / TESLA v100
* data : mnist
* pytorch : https://github.com/pytorch/examples/blob/master/mnist/main.py
* hasktorch : https://github.com/hasktorch/hasktorch/blob/master/examples/static-mnist-cnn/Main.hs

# Pytorch 

### resource usage

* cpu load : 1.5
* gpu utilization : 15%
* cpu memory : 2.5GB
* gpu memory : 1.7GB
* time : 3.5mins
* epoch : 14

* accurary : 99%

![](https://user-images.githubusercontent.com/2469618/81639106-f57d9300-9455-11ea-90bc-3dbf85425c08.png)
![image](https://user-images.githubusercontent.com/2469618/81639330-953b2100-9456-11ea-813e-b9a9d718ab91.png)
![perf top](https://user-images.githubusercontent.com/2469618/81788515-972bdf80-953d-11ea-92e9-163be5593ac0.png)


# Hasktorch

### resource usage

* cpu load : 56
* gpu utilization : 50%
* cpu memory : 3GB
* gpu memory : 32GB
* time : 5mins
* epoch : 421

* accurary : 80%

![image](https://user-images.githubusercontent.com/2469618/81789527-1372f280-953f-11ea-93d5-b5a83a1d9f33.png)
![](https://user-images.githubusercontent.com/2469618/81789628-37cecf00-953f-11ea-852e-03cfc7d1d613.png)

In case of using libtorch's libgomp.
![perf top](https://user-images.githubusercontent.com/2469618/81789580-2685c280-953f-11ea-9c00-82e09233f980.png)

In case of using libgomp1-dbg of ubuntu for the first time.
![](https://user-images.githubusercontent.com/2469618/81971132-912c2080-965b-11ea-86ca-7c2b84edf989.png)

In case of using libgomp1-dbg of ubuntu for the second time.
![](https://user-images.githubusercontent.com/2469618/81971805-a786ac00-965c-11ea-86d9-39d2caa3e1e3.png)
# Result

* Hasktorch's throughput per epoch is higher than pytorch's one.
   ( hasktorch = 60 epoch / min , pytorch = 5 epoch / min)
* pytorch's bottleneck of throughput is python's evaluator. Second bottleneck is libgomp which is the same as hasktorch's one.
* Hasktorch's memory usage is 18 times that of pytorch's one.
   ( hasktorch uses as much memory as system has.)
* Hasktorch's loss is not converged.

# ToDo

* Reduce memory-uasge of hasktorch.
* Match hasktorch's model to pytorch's one. The models used by pytorch and hasktorch are different. 
* Check nvprof (https://devblogs.nvidia.com/cuda-pro-tip-nvprof-your-handy-universal-gpu-profiler/).
* Can we use pytorh's profiler for hasktorch(https://pytorch.org/docs/stable/autograd.html#profiler)?
 
