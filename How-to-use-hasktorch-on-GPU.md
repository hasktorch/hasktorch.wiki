# Introduction

There are several environments where we can use the GPU.

Let's check compute capability before creating an instance.
https://developer.nvidia.com/cuda-gpus#compute

libtorch requires compute capability is greater than 3.5.

I will show notes to setup the enviroments.

* [Ubuntu + Nix on EC2](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#ubuntu--nix-on-ec2)
* [NixOS on EC2](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#nixos-on-ec2)
* [Ubuntu using nixpkgs on GCE](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#ubuntu-using-nixpkgs-on-gce)
* [NixOS on GCE(Not working, Looking for help)](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#nixos-on-gcenot-working)
* [Ubuntu on GKE](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#ubuntu-on-gke)
* [NixOS on GKE](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#nixos-on-gke)

# Ubuntu + Nix on EC2

Please refer to [this document](https://docs.google.com/document/d/1XiSFG4ERVnTrh-x4WR4itR4XmP9_cpHZ5Arf4-e4xfY/edit?usp=sharing).
Thanks, Randall!

# NixOS on EC2

1. Launch nixos-20.03 on EC2 and login to the instance by default user(root).

```
$ ssh -i <generated key> root@<IP of the instance>
```
Reference documentation: https://typeclasses.com/nixos-on-aws

2. Install cachix

```
$ nix-env -iA cachix -f https://cachix.org/api/v1/install; cachix use hasktorch
```

3. Install nvidia-drivers
```
$ nix-env -iA nixos.vim
$ cat /etc/nixos/configuration.nix 
{pkgs,...}:
{
  imports = [ <nixpkgs/nixos/modules/virtualisation/amazon-image.nix> ./cachix.nix ];
  ec2.hvm = true;
  services.xserver.videoDrivers = [ "nvidia" ];
  systemd.services.nvidia-control-devices = {
    wantedBy = [ "multi-user.target" ];
    serviceConfig.ExecStart = "${pkgs.linuxPackages.nvidia_x11.bin}/bin/nvidia-smi";
  };
            
  nixpkgs.config.allowUnfree = true;
  
}
$ sudo nixos-rebuild switch
```

4. Find libcuda.so, and set LD_LIBRARY_PATH to the directory

```
$ find /nix/store/|grep libcuda
/nix/store/ing7kjzfya75qf0qdqdijj9j0w3l3mky-libtorch-cu92-1.5/lib/libcudart-72ec04ea.so.9.2
/nix/store/pzswnfakxia7fapazswfkyndc889hz7s-nvidia-x11-440.82-5.4.35-lib32/lib/libcuda.so.1
/nix/store/pzswnfakxia7fapazswfkyndc889hz7s-nvidia-x11-440.82-5.4.35-lib32/lib/libcuda.so.440.82
/nix/store/pzswnfakxia7fapazswfkyndc889hz7s-nvidia-x11-440.82-5.4.35-lib32/lib/libcuda.so
/nix/store/0dgrvar0vj6xlsya0awis9s45bl9v78y-nvidia-x11-440.82-5.4.35/lib/libcuda.so.1
/nix/store/0dgrvar0vj6xlsya0awis9s45bl9v78y-nvidia-x11-440.82-5.4.35/lib/libcuda.so.440.82
/nix/store/0dgrvar0vj6xlsya0awis9s45bl9v78y-nvidia-x11-440.82-5.4.35/lib/libcuda.so
/nix/store/kgvx748ll09cvi3gjbs10iakmvsdrkia-libtorch-cu102-1.5/lib/libcudart-80664282.so.10.2
$ export LD_LIBRARY_PATH=/nix/store/0dgrvar0vj6xlsya0awis9s45bl9v78y-nvidia-x11-440.82-5.4.35/lib
```
Using `pkgs.linuxPackages.nvidia_x11` might be better than above command. 
https://github.com/grahamc/nixos-cuda-example/blob/master/cuda-samples/default.nix#L21

5. Install hasktorch

```
$ cd
$ nix-env -iA nixos.git
$ git clone https://github.com/hasktorch/hasktorch
$ cd ~/hasktorch/
$ nix-build -A hasktorch-examples_cudatoolkit_9_2 
```

6 Run a program using GPU

```
$ cd ~/hasktorch/
$ nix-env -iA nixos.wget
$ ./examples/mnist-mlp/setup-data.sh
$ export DEVICE=cuda:0
$ ./result/bin/static-mnist-mlp 
Epoch: 1. Test loss: 3.6274174e-3. Test error-rate: 0.5226
Epoch: 2. Test loss: 3.8614853e-3. Test error-rate: 0.5988
```


# Ubuntu using nixpkgs on GCE 

1. Launch ubuntu instance having GPU on GCE

2. Install nvidia-drivers on the instance
```
$ sudo apt install ubuntu-drivers-common
$ sudo apt update -qq
$ ubuntu-drivers devices
### This command shows recommended drivers.
$ sudo apt install nvidia-driver-435
### reboot
$ sudo shutdown -r now
```

3. Check GPU status by nvidia-smi

nvidia-smi shows detected GPU and the version of CUDA.

In this case, the version of cuda is 10.1, so you should use a program which is less than cuda-10.1.
```
$ nvidia-smi 
Sun Apr 26 17:16:33 2020       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 435.21       Driver Version: 435.21       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Tesla T4            Off  | 00000000:00:04.0 Off |                    0 |
| N/A   67C    P0    30W /  70W |      0MiB / 15109MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+
+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```

4. Install nix and cachix

```
$ curl -L https://nixos.org/nix/install | sh
$ nix-env -iA cachix -f https://cachix.org/api/v1/install; cachix use hasktorch
```
5. Install nixGL

When we use ubuntu, nvidia drivers are placed on `/usr/lib/x86_64-linux-gnu/`.
`/nix/store/*-nvidia-x11-*/lib` is used on nixos. nixGL sets `LD_LIBRARY_PATH` for os other than nixos.

```
$ cd
$ git clone https://github.com/guibou/nixGL.git
$ cd ~/nixGL/
$ nix-env -f ./ -iA nixGLNvidia
```

5. Install hasktorch

```
$ cd
$ git clone https://github.com/hasktorch/hasktorch
$ cd ~/hasktorch/
$ nix-build -A hasktorch-examples_cudatoolkit_9_2 
```

6 Run a program using GPU

```
$ cd ~/hasktorch/
$ ./examples/mnist-mlp/setup-data.sh
$ export DEVICE=cuda:0
$ nixGLNvidia ./result/bin/static-mnist-cnn
Epoch: 1. Test loss: 4.3995637e-3. Test error-rate: 0.8775
Epoch: 2. Test loss: 4.431295e-3. Test error-rate: 0.8775
```

# NixOS on GCE(Not working)

Note: nixos-1809 does not support tesla t4. You should upgrade image of nixos, because nixos-1809 provides nvidia-390 which does not support tesla t4. But nixos-20.03 for GCE is not provided.
So we should create nixos image by using [terraform](https://github.com/tweag/terraform-nixos/tree/master/google_image_nixos_custom) or [create-gce.sh](https://github.com/NixOS/nixpkgs/blob/master/nixos/maintainers/scripts/gce/create-gce.sh).

1. Create nixos image for GCE

```
$ gcloud compute images create nixos-18091228a4c4cbb613c-x86-64-linux --source-uri gs://nixos-cloud-images/nixos-image-18.09.1228.a4c4cbb613c-x86_64-linux.raw.tar.gz
```

2. Install nvidia-driver

```
$ nix-env -iA nixos.vim

$ cat /etc/nixos/configuration.nix 
{ pkgs, ... }:

{
  imports = [ <nixpkgs/nixos/modules/virtualisation/google-compute-image.nix> ];
  services.xserver.videoDrivers = [ "nvidia" ];
  systemd.services.nvidia-control-devices = {
    wantedBy = [ "multi-user.target" ];
    serviceConfig.ExecStart = "${pkgs.linuxPackages.nvidia_x11.bin}/bin/nvidia-smi";
  };
            
  nixpkgs.config.allowUnfree = true;
}
$ sudo nixos-rebuild switch
```


### References

* https://nixos.wiki/wiki/Nvidia
* https://nixos.wiki/wiki/Install_NixOS_on_GCE
* https://github.com/tweag/terraform-nixos/tree/master/google_image_nixos_custom


# Ubuntu on GKE

1. Launch kubenetes cluster

Note: following script uses machine-type = n1-standard-4. 
The machine's memory-size is 15GB.

```
REGION=asia-northeast1
ZONE=${REGION}-a
PROJECT=`gcloud config get-value project`
CLUSTER=test-cluster
SCOPE="https://www.googleapis.com/auth/cloud-platform"
gcloud config set compute/zone ${ZONE}
gcloud config set project ${PROJECT}
# create default cluster
gcloud container clusters create ${CLUSTER} \
     --zone asia-northeast1-a \
     --scopes ${SCOPE} \
     --enable-ip-alias --enable-autoscaling --min-nodes "1" --max-nodes "3" \
     --scopes=gke-default \
     --addons HorizontalPodAutoscaling,HttpLoadBalancing
# create node-pools of gpu
gcloud container node-pools create t4 \
     --accelerator type=nvidia-tesla-t4,count=1 \
     --machine-type n1-standard-4 \
     --zone asia-northeast1-a --cluster ${CLUSTER} \
     --num-nodes 0 --min-nodes 0 --max-nodes 2 --enable-autoscaling

# setup nvidia-driver
gcloud container clusters get-credentials ${CLUSTER} \
     --zone ${ZONE} \
     --project ${PROJECT}
kubectl apply -f https://raw.githubusercontent.com/GoogleCloudPlatform/container-engine-accelerators/master/nvidia-driver-installer/cos/daemonset-preloaded.yaml
```

2. Create container image

At first, copy your program(e.g. static-mnist-mlp) in a local directory.

Then create container-image, and upload it.

```
$ cat Dockerfile
FROM nvidia/cuda:10.0-runtime-ubuntu18.04
ARG VERSION=1.5.0

RUN apt update -qq && apt -y install wget unzip libtinfo-dev
RUN wget -qc https://download.pytorch.org/libtorch/cu92/libtorch-cxx11-abi-shared-with-deps-${VERSION}%2Bcu92.zip && \
    unzip -q libtorch-cxx11-abi-shared-with-deps-${VERSION}+cu92.zip  && \
    cp -r libtorch/* /usr/ && \
    rm -rf libtorch-*.zip libtorch
COPY . /usr/src/myapp
WORKDIR /usr/src/myapp
ENV DEVICE cuda:0
ENV LD_PRELOAD /usr/lib/libtorch_cuda.so
RUN mkdir data && cd data && \
    wget -qc http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz && \
    wget -qc http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz && \
    wget -qc http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz && \
    wget -qc http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz

RUN cp -r libs/* /lib/x86_64-linux-gnu/
CMD [ "./static-mnist-mlp" ]
$ gcloud builds submit --tag gcr.io/${PROJECT}/my-gpu:latest .
```

3. Write a job for kubernetes, and run it.

```
$ cat job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: my-gpu
spec:
  completions: 1
  parallelism: 1
  template:
    spec:
      containers:
      - name: my-gpu
        image: gcr.io/test-cluster/my-gpu:latest
        resources:
          limits:
            nvidia.com/gpu: 1
      nodeSelector:
        cloud.google.com/gke-accelerator: nvidia-tesla-t4
      restartPolicy: Never
$ kubectl apply -f job.yaml
$ kubectl logs -f job/my-gpu
Epoch: 1. Test loss: 3.4368816e-3. Test error-rate: 0.5372
..
$ kubectl get pods
NAME           READY   STATUS      RESTARTS   AGE
my-gpu-vz8wq   0/1     Completed   0          22m
$ kubectl delete -f job.yaml
```

4. Debug

If you have problems, try the following commands.

```
$ kubectl get pods
$ kubectl describe pod
```

### References
* https://cloud.google.com/kubernetes-engine/docs/how-to/gpus
 

# NixOS on GKE

1. Launch GKE

See [Ubuntu on GKE](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#ubuntu-on-gke)


2. Create container image

Set NVIDIA_* variables to use `/dev/nvidia-uvm`.

```
$ cat > Dockerfile
FROM nixos/nix

RUN nix-channel --add https://nixos.org/channels/nixpkgs-unstable nixpkgs
RUN nix-channel --update

RUN mkdir -p ~/.config/nixpkgs
RUN echo "{allowUnfree=true;}" > ~/.config/nixpkgs/config.nix
RUN nix-env -i nvidia-x11-440.82-5.4.38
RUN nix-env -iA cachix -f https://cachix.org/api/v1/install; cachix use hasktorch
RUN nix-env -iA hasktorch-examples_cudatoolkit_10_2 -f https://github.com/hasktorch/hasktorch/tarball/master
ENV DEVICE=cuda:0
RUN mkdir data && cd data && \
    wget -qc http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz && \
    wget -qc http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz && \
    wget -qc http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz && \
    wget -qc http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz
ENV LD_LIBRARY_PATH /nix/store/7jf4b835sa5d49nfdvy0qx16lnnvgdfj-nvidia-x11-440.82-5.4.38/lib
ENV NCCL_VERSION "2.4.8"
ENV NVIDIA_DRIVER_CAPABILITIES "compute,utility"
ENV NVIDIA_REQUIRE_CUDA "cuda>=10.2 brand=tesla,driver>=384,driver<385 brand=tesla,driver>=396,driver<397 brand=tesla,driver>=410,driver<411"
ENV NVIDIA_VISIBLE_DEVICES all
CMD [ "static-mnist-mlp" ]
$ gcloud builds submit --tag gcr.io/${PROJECT}/my-gpu:latest .
```

3. Write a job for kubernetes, and run it.

See [Ubuntu on GKE](https://github.com/hasktorch/hasktorch/wiki/How-to-use-hasktorch-on-GPU#ubuntu-on-gke)

### References
* https://gitlab.com/nvidia/container-images/cuda/-/blob/ubuntu16.04/10.1/base/Dockerfile#L31-33
* https://github.com/NVIDIA/nvidia-docker/issues/997