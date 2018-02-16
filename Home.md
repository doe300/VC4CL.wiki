# VC4CL
VC4CL stands for **V**ideo**C**ore **IV** Open**CL** and is an open-source OpenCL implementation for the VideoCore IV GPU in the Raspberry Pi models.


## General information

* Download and installation [[instructions|How-to-get]]
* A short overview of the [[hardware components|Hardware]] in the VideoCore IV GPU
* hardware-specific [[performance|Performance]] considerations
* Current status of the [[OpenCL conformance test suite|OpenCL-CTS]]
* List of tested [[libraries|Libraries]] and their status of support
* List of available (and partially tested) [[benchmarks|Benchmarks]]
* Collection of [[limitations|Limitations]] of the various parts of the implementation 

## Host-side pages

* Status of the host-side [[runtime library|RuntimeLibrary]] with notes on implementation details and expected behavior

## Compiler pages

* [[Unsupported|NotSupported]] OpenCL C language features
* Comparison of the implemented [[front-ends|Frontends]]

## Device-side pages

* [[Implementation status|StandardLibrary]] (including how functions are implemented) of the device-side standard library
* Current status of the [[numerical compliance|NumericalCompliance]] of the mathematical functions

## Development pages

* [[Contributing|Contributing]] guidelines
* [[Cross compilation|CrossCompile]] instructions
* [[Draft|Images]] of a concept to support the various OpenCL image-types
* [[Thanks|Thanks]] to all the people providing the required information for me to create this implementation

## Specifications and papers

* [OpenCL 1.2 specification](https://www.khronos.org/registry/OpenCL/specs/opencl-1.2.pdf)
* [OpenCL 1.2 extensions](https://www.khronos.org/registry/OpenCL/specs/opencl-1.2-extensions.pdf) specification
* [SPIR-V 1.2](https://www.khronos.org/registry/spir-v/specs/1.2/SPIRV.html) specification
* The [VideoCore IV](https://docs.broadcom.com/docs/12358545) specification
* The original [Master's thesis](https://github.com/doe300/VC4C/blob/master/doc/thesis.pdf) this project was created for