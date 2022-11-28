## Introduction

AutoMLIR (Auto-Multi-Level Intermediate Representation) is a partially auto-generated and extensible compiler infrastructure. AutoMLIR uses Hydride, a novel compiler that automatically generates retargetable instructions for a language-independent compiler IR (intermediate representation) like LLVM (Low-Level Virtual Machine) IR and uses program synthesis to automatically generate these instructions from Domain-specific compilers such as Halide and MLIR. This allows domain-specific compilers like MLIR, Halide, etc. to evolve automatically as ISAs evolve over time.

<img width="627" alt="Screen Shot 2022-11-27 at 10 01 42 PM" src="https://user-images.githubusercontent.com/51676633/204191431-0c4c9b3a-9e53-4c24-a564-06c0c40b6643.png">

## Current MLIR workflow for CPUs

<img width="622" alt="Screen Shot 2022-11-27 at 10 03 03 PM" src="https://user-images.githubusercontent.com/51676633/204191555-c8ea2d66-e9a0-4b8d-b77f-5c78bb617961.png">


## AutoMLIR workflow

![automlir_workflow](https://user-images.githubusercontent.com/51676633/204190316-0ae785cc-da07-4f18-8b21-80f0296e05b6.jpg)
