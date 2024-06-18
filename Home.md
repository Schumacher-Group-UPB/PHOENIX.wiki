# Welcome to the PULSE wiki!

PULSE is a command line program and simulates polariton condensates using the two dimensional Schrödinger equation!

1. **Install Dependencies**. You need at least a working CUDA installation. Refer to the [preparation section](https://github.com/AG-Schumacher-UPB/PULSE/wiki/Preparation-for-Building-PULSE) for details on how to install CUDA.

2. **Download PULSE** by navigating to the [release section](https://github.com/AG-Schumacher-UPB/PULSE/releases) of this repository. Download a version of your liking. We provide precompiled versions with GPU (`_gpu_`) or CPU (`_cpu_`) support, as well as single precision floating point numbers (`_fp32`) and double precision floating point numbers (`_fp64_`). If you desire live rendering of your simulation, choose a version with SFML support (`_sfml_`). Note, that you need [a working SFML installation](https://github.com/AG-Schumacher-UPB/PULSE/wiki/SFML-Rendering) (DLL Section) for these versions to work.

3. **Test PULSE** by opening a terminal at the program's location, or by nagivating into the PULSE directory manually. Enter
   ```sh
   pulse.exe[.o] --help
   ```
   to get a summary of the available command line options.

We also a comprehensive set of instructions to manually build PULSE:

1. [Installing Git](https://github.com/AG-Schumacher-UPB/PULSE/wiki/Installing-Git)

2. [Preparation](https://github.com/AG-Schumacher-UPB/PULSE/wiki/Preparation-for-Building-PULSE)

3. [Optional: Install SFML](https://github.com/AG-Schumacher-UPB/PULSE/wiki/SFML-Rendering)

4. [Building PULSE](https://github.com/AG-Schumacher-UPB/PULSE/wiki/Building-PULSE)

