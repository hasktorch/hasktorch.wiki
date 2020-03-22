# Introduction

The reason I am writing this wiki is explaining about the detail of codegen.

The codegen generates following Files.

* Raw layer without GC(Raw FFI)
* Managed layer with GC(Managed FFI)
* High level API(High Level(Untyped))


|  Layer  |  Generated Code  |  Input  |   Maintainer of Input-File  |
| ---- | ---- | ---- |---- |
|  Raw FFI |  Torch.Internal.Unmanaged.Native  |  Declarations.yaml | Pytorch  |
|  Managed FFI |  Torch.Internal.Managed.Native  |  Declarations.yaml | Pytorch  |
|  High Level(Untyped)  |  Torch.Functional.Internal  |  Declarations.yaml | Pytorch  |
|  High Level(Typed)  |  Not generated |   |   |


![5 layers of Hasktorch](https://user-images.githubusercontent.com/2469618/77245721-98fdb480-6c18-11ea-9aac-189a5459e14d.png)