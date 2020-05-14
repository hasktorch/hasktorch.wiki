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

## Default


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

## With GC for each parameter update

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

## With both GC for each parameter update and "OMP_NUM_THREADS=2"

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

## Low latency GC, GC for each parameter update and "OMP_NUM_THREADS=2"

### Condition

* OS: ubuntu 18.04 on docker
* ghc: 8.10.1

GPU memory is not released.

```
root@e4ba9c9e43bf:/usr/src/hasktorch# ./dist-newstyle/build/x86_64-linux/ghc-8.10.1/examples-0.2.0.0/x/static-mnist-cnn/build/static-mnist-cnn/static-mnist-cnn +RTS --nonmoving-gc
Epoch: 1. Test loss: 22.152094. Test error-rate: 0.2549
Epoch: 2. Test loss: 17.16184. Test error-rate: 0.2771
Epoch: 3. Test loss: 12.41416. Test error-rate: 0.2479
Epoch: 4. Test loss: 11.773245. Test error-rate: 0.2379
Epoch: 5. Test loss: 1.8763112. Test error-rate: 0.8625
Epoch: 6. Test loss: 5.428904e-2. Test error-rate: 0.8701
Epoch: 7. Test loss: 3.9147776e-2. Test error-rate: 0.8732
Epoch: 8. Test loss: 2.7746635e-2. Test error-rate: 0.8716
Epoch: 9. Test loss: 2.030449e-2. Test error-rate: 0.8716
Epoch: 10. Test loss: 1.7905999e-2. Test error-rate: 0.8716
Epoch: 11. Test loss: 1.743675e-2. Test error-rate: 0.8716
Epoch: 12. Test loss: 1.6938092e-2. Test error-rate: 0.8716
Epoch: 13. Test loss: 1.6436843e-2. Test error-rate: 0.8716
Epoch: 14. Test loss: 1.5905434e-2. Test error-rate: 0.8716
static-mnist-cnn: CppStdException "Too many calls to performGC, Exception: CUDA out of memory. Tried to allocate 24.00 MiB (GPU 0; 31.75 GiB total capacity; 29.91 GiB already allocated; 12.19 MiB free; 30.28 GiB reserved in total by PyTorch) (malloc at ../c10/cuda/CUDACachingAllocator.cpp:289)\nframe #0: c10::Error::Error(c10::SourceLocation, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&) + 0x6a (0x7f0676d36aaa in /usr/lib/libc10.so)\nframe #1: <unknown function> + 0x227cd (0x7f066582d7cd in /usr/lib/libc10_cuda.so)\nframe #2: <unknown function> + 0x23603 (0x7f066582e603 in /usr/lib/libc10_cuda.so)\nframe #3: at::native::empty_cuda(c10::ArrayRef<long>, c10::TensorOptions const&, c10::optional<c10::MemoryFormat>) + 0x2a9 (0x7f0679ddab69 in /usr/lib/libtorch_cuda.so)\nframe #4: <unknown function> + 0x3929715 (0x7f067a881715 in /usr/lib/libtorch_cuda.so)\nframe #5: <unknown function> + 0x398d78f (0x7f067a8e578f in /usr/lib/libtorch_cuda.so)\nframe #6: <unknown function> + 0x1141dbd (0x7f0668a29dbd in /usr/lib/libtorch_cpu.so)\nframe #7: <unknown function> + 0x114224f (0x7f0668a2a24f in /usr/lib/libtorch_cpu.so)\nframe #8: <unknown function> + 0xed233a (0x7f06687ba33a in /usr/lib/libtorch_cpu.so)\nframe #9: at::TensorIterator::fast_set_up() + 0x569 (0x7f06687bb5d9 in /usr/lib/libtorch_cpu.so)\nframe #10: at::TensorIterator::build() + 0x5b (0x7f06687bc43b in /usr/lib/libtorch_cpu.so)\nframe #11: at::TensorIterator::binary_op(at::Tensor&, at::Tensor const&, at::Tensor const&, bool) + 0x146 (0x7f06687bcc76 in /usr/lib/libtorch_cpu.so)\nframe #12: <unknown function> + 0x1adb75f (0x7f0678a3375f in /usr/lib/libtorch_cuda.so)\nframe #13: at::native::threshold_backward_cuda(at::Tensor const&, at::Tensor const&, c10::Scalar) + 0x57 (0x7f0678a34ec7 in /usr/lib/libtorch_cuda.so)\nframe #14: <unknown function> + 0x39405c9 (0x7f067a8985c9 in /usr/lib/libtorch_cuda.so)\nframe #15: <unknown function> + 0x399130a (0x7f067a8e930a in /usr/lib/libtorch_cuda.so)\nframe #16: <unknown function> + 0x2e8655d (0x7f066a76e55d in /usr/lib/libtorch_cpu.so)\nframe #17: <unknown function> + 0x11b21ba (0x7f0668a9a1ba in /usr/lib/libtorch_cpu.so)\nframe #18: <unknown function> + 0x29f8c1c (0x7f066a2e0c1c in /usr/lib/libtorch_cpu.so)\nframe #19: torch::autograd::generated::ReluBackward0::apply(std::vector<at::Tensor, std::allocator<at::Tensor> >&&) + 0x101 (0x7f066a2e0df1 in /usr/lib/libtorch_cpu.so)\nframe #20: <unknown function> + 0x2eba5fd (0x7f066a7a25fd in /usr/lib/libtorch_cpu.so)\nframe #21: torch::autograd::Engine::evaluate_function(std::shared_ptr<torch::autograd::GraphTask>&, torch::autograd::Node*, torch::autograd::InputBuffer&) + 0x1a6b (0x7f066a7a069b in /usr/lib/libtorch_cpu.so)\nframe #22: torch::autograd::Engine::thread_main(std::shared_ptr<torch::autograd::GraphTask> const&, bool) + 0x1c1 (0x7f066a7a0e91 in /usr/lib/libtorch_cpu.so)\nframe #23: torch::autograd::Engine::thread_init(int) + 0x49 (0x7f066a798339 in /usr/lib/libtorch_cpu.so)\nframe #24: <unknown function> + 0xbda50 (0x7f066761ca50 in /usr/lib/x86_64-linux-gnu/libstdc++.so.6)\nframe #25: <unknown function> + 0x76db (0x7f06668f16db in /lib/x86_64-linux-gnu/libpthread.so.0)\nframe #26: clone + 0x3f (0x7f0665de388f in /lib/x86_64-linux-gnu/libc.so.6)\n; type: torch::utils::FutureError"
```

![image](https://user-images.githubusercontent.com/2469618/81983922-10771f80-966f-11ea-915f-d5bf7a2b9c08.png)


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
 
