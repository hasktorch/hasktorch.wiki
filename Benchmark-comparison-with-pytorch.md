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

* accurary : 99%

![](https://user-images.githubusercontent.com/2469618/81639106-f57d9300-9455-11ea-90bc-3dbf85425c08.png)
![image](https://user-images.githubusercontent.com/2469618/81639330-953b2100-9456-11ea-813e-b9a9d718ab91.png)
![perf top](https://user-images.githubusercontent.com/2469618/81788515-972bdf80-953d-11ea-92e9-163be5593ac0.png)


# Hasktorch

