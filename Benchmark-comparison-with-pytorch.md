# Purpose

I am going to compare pytorch's resource usage with hasktorch's one.
At first check unnecessary memory leaks and overhead, then improve performance.
Following data and programs are used.

* machine type : Intel(R) Xeon(R) Gold 5117 CPU @ 2.00GHz / TESLA v100
* data : mnist
* pytorch : https://github.com/pytorch/examples/blob/master/mnist/main.py
* hasktorch : https://github.com/hasktorch/hasktorch/blob/master/examples/static-mnist-cnn/Main.hs

# Pytorch 

### Resource usage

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

### Condition

* OS: nixos on docker
* ghc: 8.8.3

### Resource usage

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

In case of using libgomp1-dbg of ubuntu.
![](https://user-images.githubusercontent.com/2469618/81971132-912c2080-965b-11ea-86ca-7c2b84edf989.png)


# Hasktorch with GC for each parameter update

### Condition

* OS: ubuntu 18.04 on docker
* ghc: 8.10.1

### Resource usage

* cpu load : 56
* gpu utilization : 44%
* cpu memory : 2.4GB
* gpu memory : 3.2GB
* time : 4mins
* epoch : 288

![image](https://user-images.githubusercontent.com/2469618/81976196-28e13d00-9663-11ea-93f6-b6acf0b1cfb6.png)
![image](https://user-images.githubusercontent.com/2469618/81976233-34346880-9663-11ea-8f24-cc6631426414.png)
![image](https://user-images.githubusercontent.com/2469618/81975856-9ccf1580-9662-11ea-9e67-2f687f376e4c.png)

# Hasktorch with both GC for each parameter update and "OMP_NUM_THREADS=2"

```
root@e4ba9c9e43bf:/usr/src/hasktorch# git diff
diff --git a/examples/static-mnist/Common.hs b/examples/static-mnist/Common.hs
index 4d12d257..09071420 100644
--- a/examples/static-mnist/Common.hs
+++ b/examples/static-mnist/Common.hs
@@ -24,6 +24,8 @@ import           GHC.TypeLits.Extra
 import           System.Environment
 import           System.IO.Unsafe
 import           System.Random
+import           Control.Monad.IO.Class (MonadIO(..))
+import           System.Mem (performGC)
 
 import qualified Torch.Internal.Cast                     as ATen
 import qualified Torch.Internal.Class                    as ATen
@@ -48,11 +50,11 @@ import qualified Torch.TensorFactories         as D
 import qualified Torch.Typed.Vision as I
 
 foldLoop
-  :: forall a b m . (Num a, Enum a, Monad m) => b -> a -> (b -> a -> m b) -> m b
-foldLoop x count block = foldM block x ([1 .. count] :: [a])
+  :: forall a b m . (Num a, Enum a, Monad m, MonadIO m) => b -> a -> (b -> a -> m b) -> m b
+foldLoop x count block = foldM (\b a -> liftIO performGC >> block b a) x ([1 .. count] :: [a])
 
 foldLoop_
-  :: forall a b m . (Num a, Enum a, Monad m) => b -> a -> (b -> a -> m b) -> m ()
+  :: forall a b m . (Num a, Enum a, Monad m, MonadIO m) => b -> a -> (b -> a -> m b) -> m ()
 foldLoop_ = ((void .) .) . foldLoop
 
 crossEntropyLoss
root@e4ba9c9e43bf:/usr/src/hasktorch#  OMP_NUM_THREADS=2 ./dist-newstyle/build/x86_64-linux/ghc-8.10.1/examples-0.2.0.0/x/static-mnist-cnn/build/static-mnist-cnn/static-mnist-cnn
OMP_NUM_THREADS=2 ./dist-newstyle/build/x86_64-linux/ghc-8.10.1/examples-0.2.0.0/x/static-mnist-cnn/build/static-mnist-cnn/static-mnist-cnn
```
### Condition

* OS: ubuntu 18.04 on docker
* ghc: 8.10.1

### Resource usage

* cpu load : 2
* gpu utilization : 58%
* cpu memory : 2.2GB
* gpu memory : 3.2GB
* time : 5mins
* epoch : 528


![image](https://user-images.githubusercontent.com/2469618/81977464-051ef680-9665-11ea-9fb2-8526f74c619a.png)
![image](https://user-images.githubusercontent.com/2469618/81977496-149e3f80-9665-11ea-9a04-cb8297307486.png)
![image](https://user-images.githubusercontent.com/2469618/81977520-1e27a780-9665-11ea-890b-a690e17a5e5a.png)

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
 
