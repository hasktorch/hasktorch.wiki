# Motivation

To debug/monitor Hasktorch's memory allocation, we provide the system using prometheus(dcgm and node-exporter) + grafana. The system shows resource-usage of both CPU and GPU.

Hasktorch's memory allocation consists of GHC's allocation and libtorch's one.
libtorch allocates memory on both CPU and GPU.
Hasktorch uses GC to manage libtorch's shared pointers.
When GC is called, the shared pointers should be released.
But GHC's memory profiler and cuda's one can not show these allocations same time.
This system improves the situation.

# Architecture

```
dcgmi -> dcgm-exporter(daemon) -> /var/lib/node-exporter/dcgm.prom(file)
hasktorch's program -> /var/lib/node-exporter/ghc.prom(file)
/var/lib/node-exporter/{dcgm,ghc}.prom  -> node-exporter(daemon) -> promethus(daemon)
promethus(daemon) -> grafana(web server)
```
ToDo: Write UML for the diagram.

# Setup to get CUDA's metrics.

1. Install [datacenter-gpu-manager](https://docs.nvidia.com/datacenter/dcgm/latest/dcgm-user-guide/getting-started.html).
  We need `dcgmi` command to get CUDA's metrics.
2. Install [dcgm-exporter](https://github.com/NVIDIA/gpu-monitoring-tools/tree/master/exporters/prometheus-dcgm/dcgm-exporter).
  This program writes the file of '/var/lib/node-exporter/dcgm.prom'.
  The file includes metrics for node-exporter.
3. Install prometheus-node-exporter.
  node-exporter provides metrics for promethus by TCP/IP.
4. Install prometheus and grafana-server.

# Setup to get GHC's metrics.

1. Install [prometheus-client](http://hackage.haskell.org/package/prometheus-client) and [prometheus-metrics-ghc](http://hackage.haskell.org/package/prometheus-metrics-ghc).
2. Change your program to output GHC's merics in '/var/lib/node-exporter/ghc.prom'.

  See https://github.com/hasktorch/hasktorch/pull/241

# Setup dashboard of grafana

1. Paste following json-file to setup dashboard. 
 https://gist.github.com/junjihashimoto/c244a89cf815434f4409bc6acbf3a2c3

![Dashboard of grafana](https://user-images.githubusercontent.com/2469618/68619964-d9814f00-050f-11ea-9685-f8a21837d8a9.png)

# ToDo

It is not so easy to setup this system. I would like to provide nix packages to setup it.


# Other Related Tools

* [nvtop](https://github.com/Syllo/nvtop)
* [gpustat](https://github.com/wookayin/gpustat)
* nvidia-smi with watch e.g. `watch -n 1 nvidia-smi`

### References

* https://unix.stackexchange.com/questions/38560/gpu-usage-monitoring-cuda

