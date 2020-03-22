# Introduction

The reason I am writing this wiki is explaining about the detail of codegen.

The codegen generates following Files.

* Raw layer without GC(Raw FFI)
* Managed layer with GC(Managed FFI)
* High level API(High Level(Untyped))


|  Layer  |  Generated Code  |  Input   |
| ---- | ---- | ---- |
|  Raw FFI |  Torch.Internal.Unmanaged.Native  |  Declarations.yaml of Pytorch's spec  |
|  Raw FFI |  Torch.Internal.Unmanaged.Type.Tensor  |  tensor.yaml <br/>  ATen/core/TensorBody.h of Pytorch's header <br/> ./spec/cppclass/gen.sh parses header and generate yaml |
|  Managed FFI |  Torch.Internal.Managed.Native  |  Declarations.yaml of Pytorch's spec  |
|  High Level(Untyped)  |  Torch.Functional.Internal  |  Declarations.yaml of Pytorch's spec  |
|  High Level(Typed)  |  Not generated |   |


![5 layers of Hasktorch](https://user-images.githubusercontent.com/2469618/77245721-98fdb480-6c18-11ea-9aac-189a5459e14d.png)