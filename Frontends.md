
Possible compilation work-flows:
| Source language        | compilation work-flows       | comparison | comments            |
|------------------------|------------------------------|------------|---------------------|
| *SPIR-V* (binary/text) | SPIR-V front-end             | fast       | only for SPIRV-LLVM |
| *LLVM IR* binary       | LLVM library front-end<br>`llvm-spirv` + SPIR-V front-end | fast <br> fast | least error-prone <br> only for SPIRV-LLVM |
| *LLVM IR* text         | `llvm-as` + either front-end |            | not implemented     |
| OpenCL C               | `clang` (with PCH) + LLVM library front-end <br> `clang` (with PCH) + `llvm-spirv` + SPIR-V front-end<br>`clang` + `llvm-link` (vc4cl std-lib module) + LLVM library front-end | default<br>fast<br>fast | slow on RPi with default clang<br> only for SPIRV-LLVM<br>fast on RPi with default clang |


Compilation work-flows for version of clang:

"Default" clang
* SPIR-V: *not supported*
* LLVM IR: LLVM library front-end
* OpenCL C: `clang` + `llvm-link` + LLVM front-end

SPIRV-LLVM
* SPIR-V: SPIR-V front-end
* LLVM IR: LLVM library front-end or `llvm-spirv` + SPIR-V front-end
* OpenCL C: `clang` (with PCH) + `llvm-spirv` + SPIR-V front-end or `clang` (with PCH) + LLVM library front-end


| Frontend         | LLVM IR parser        | SPIR-V reader    | LLVM library                     |
|------------------|-----------------------|------------------|----------------------------------|
| Input formats    | LLVM IR text          | SPIR-V text/bin  | LLVM IR text/bin                 |
| Speed            | slow                  | fast             | faster                           |
| Supported LLVMs  | Standard / SPIRV      | SPIRV            | Standard / SPIRV                 |
| Runtime deps     | any supported CLang   | SPIRV-LLVM CLang | any CLang, matching LLVM library |
| Development deps | -                     | SPIRV-Tools      | LLVM headers                     |
| Configuration    | `LLVMIR_FRONTEND` set | `SPIRV_FRONTEND` set, <br> `SPIRV_COMPILER_ROOT` found | `LLVMLIB_FRONTEND` set, <br> `LLVM_CONFIG_PATH` found |
| Supports linking | no                    | yes              | no                               |


### LLVM IR parser
- Parses textual representation of LLVM IR module
- Poor performance due to 1) textual parsing and 2) huge amounts of text (e.g. "standard" CLang outputs all functions into module, resulting in > 7MB of file to parse)
- Supports both versions of CLang/LLVM by accepting both version of LLVM IR

### SPIR-V reader
- Uses [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools) to parse SPIR-V module, which is automatically downloaded/built and statically shared into VC4C
- Requires additional pre-compilation step to convert LLVM IR (generated from OpenCL C source-code) to SPIR-V
- Supports linking of SPIR-V modules via the SPIRV-Tools project

### LLVM library
- Uses the LLVM library to parse the LLVM IR module
- Only supports one LLVM version at a time, depending on against which library the front-end is linked against
- Supports linking of LLVM IR modules via `llvm-link` tool provided by LLVM
- Supports linking against static and shared LLVM libraries. For static linkage, the LLVM library does not need to be available at run-time
- The location the LLVM library and headers as well as the type of library (shared, static) to include is automatically obtained from the `llvm-config` tool found at `LLVM_CONFIG_PATH`. If `LLVM_CONFIG_PATH` is not set, the CMake `find_package` mechanism is used to retrieve the LLVM configuration.
