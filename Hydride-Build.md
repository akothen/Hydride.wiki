This page talks about how to build Hydride from scratch.

First install Rosette and Hydride package for Racket. The instruction is given in [README.md](https://github.com/AkashIwnK/Hydride/blob/main/README.md). Remeber to always setup the environment by sourcing setup.sh.

To build Hydride backend for Halide, an LLVM 12.x is needed. The shell [frontends/halide/install.sh](https://github.com/AkashIwnK/Hydride/blob/560ff1d320618b0f7d6f89dc2b6e8c6b6a611e9a/frontends/halide/install.sh) in armdev branch gives an example Makefile, which downloads LLVM 12.x to frontends/halide/ and build LLVM as well as Halide in **this** folder. 

The last step is to build legalizer for the target. The file [codegen-generator/tools/low-level-codegen/CMakeLists.txt](https://github.com/AkashIwnK/Hydride/blob/560ff1d320618b0f7d6f89dc2b6e8c6b6a611e9a/codegen-generator/tools/low-level-codegen/CMakeLists.txt) gives an example to build legalizer for ARM.

For example, one can build legalizer under codegen-generator/tools/low-level-codegen/build, both [setup.sh](https://github.com/AkashIwnK/Hydride/blob/560ff1d320618b0f7d6f89dc2b6e8c6b6a611e9a/setup.sh#L14-L19) and [Makefile](https://github.com/AkashIwnK/Hydride/blob/armdev/Makefile#L77-L79) is configured for this case. Notice that both leglaizer.so(.dylib) and wrappers.ll are all needed and should be export into environment.

So far, one can use Hydride (with Halide) by using Makefiles under benchmarks folder.