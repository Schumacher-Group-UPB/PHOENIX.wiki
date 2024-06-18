# Build Process

After completing the [preparation steps](https://github.com/AG-Schumacher-UPB/PULSE/wiki/Preparation-for-Building-PULSE) as well as [installing SFML](https://github.com/AG-Schumacher-UPB/PULSE/wiki/SFML-Rendering) if rendering is desired, you can now build PULSE using the makefile. The procedure is the same for both Linux and Windows

## **Download PULSE** 

Download the PULSE repository either manually by using the `Download ZIP` option, or by using the command line with

```sh
git clone --recursive https://github.com/AG-Schumacher-UPB/PULSE
```

## **Building PULSE**

1. Open a terminal/command line of your choice. Navigate into the PULSE directory. On windows, you can instead navigate into the PULSE directory, press right click and choose "Open Terminal here".


2. Build PULSE using the Makefile. Using the terminal, enter

   ```sh
   make [options]
   ```

   and hit enter. There are many options available, some of which are mutually exclusive:

   - Single or double precision
   ```sh
   FP32=TRUE (default) / FP32=FALSE
   ```

   - CUDA architexture. You do not have to provide this, but if you want to limit the compilation for a specific compute capability, you can provide it here
   ```sh
   ARCH=XX / ARCH=NONE (default)
   ```
   will force nvcc to use `-gencode arch=compute_XX,code=sm_XX`

   - Compiler. By default, nvcc is used as the compiler. You can specify other compilers, for example `g++` if you want to. This is mainly used to compile PULSE as a CPU variant.
   ```sh
   COMPILER=nvcc (default) / COMPILER=g++
   ```

   - CPU Support. PULSE can also be compiled for the CPU. For the CPU version, no Nvidia GPU is required. While nvcc can compile PULSE as a CPU version, using g++ is advised for better performance.
   ```sh
   CPU=TRUE / CPU=FALSE (default)
   ```

   - Output target. Change the name or path of the resulting program.
   ```sh
   TARGET=main.exe[.o] (default)
   ```

   - SFML Rendering. If you installed the SFML library and desire a pretty live view of the simulation, you can enable SFML rendering.
   ```sh
   SFML=TRUE / SFML=FALSE (default)
   ```
    Usually, this also involves specifying your SFML installation.
    ```sh
    SFML_PATH=external/SFML/ (default)
    ```


   - Commandline formatting. Because PULSE is a command line program, some formatted output is available. Only use this if your terminal supports this. If you use cmd.exe on windows, you should leave this disabled.
   ```sh
   PRETTYCMD=TRUE / PRETTYCMD=FALSE (default)
   ```
   
The final compile command should look something like this:

```sh 
make COMPILER=nvcc TARGET=pulse.exe FP32=TRUE CPU=FALSE SFML=TRUE SFML_PATH=path/to/downloaded/sfml/ PRETTYCMD=TRUE
```

For completeness, all available parameters are included in this example. When using the default values, the parameter can simply be omitted.

## Varify installation

In the same terminal, enter

```sh
./pulse.exe[.o]
```

and hit enter. When the installation was succesfull, PULSE should enter a brief simulation phase and then prompt the user with a summary. If this does not happen, something went wrong and you have to revise your steps.