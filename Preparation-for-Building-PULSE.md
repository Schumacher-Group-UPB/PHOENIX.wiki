# Preparation

On Linux, you need to install GCC and CUDA. On Windows, preparation is a little more obscure. The Makefile requires a unix shell as well as a working Visual Studio installation. Below are detailed guides to both.

## Linux

To install GCC and CUDA on a Linux system, follow these steps:

### Installing GCC

1. **Update Package Index:**
   Open your terminal and update the package index.
   ```sh
   sudo apt update
   ```

2. **Install GCC:**
   Install the build-essential package, which includes GCC and other essential build tools.
   ```sh
   sudo apt install build-essential
   ```

3. **Verify Installation:**
   Confirm the installation by checking the GCC version.
   ```sh
   gcc --version
   ```

### Installing CUDA

1. **Download CUDA Toolkit:**
   Go to the [NVIDIA CUDA Toolkit download page](https://developer.nvidia.com/cuda-downloads) and choose your operating system, architecture, distribution, and version. Follow the instructions to download the appropriate `.deb` file.

2. **Install CUDA Toolkit:**
   Follow the instructions on the CUDA download page to install the toolkit. Here is an example for Ubuntu:
   
   ```sh
   sudo dpkg -i cuda-repo-<distro>_<version>_amd64.deb
   sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/<distro>/x86_64/7fa2af80.pub
   sudo apt update
   sudo apt install cuda
   ```

   Replace `<distro>` with your distribution (e.g., `ubuntu2004`) and `<version>` with the version you downloaded (e.g., `10.2.89-1`).

3. **Set Environment Variables:**
   Add the CUDA path to your `.bashrc` file:
   ```sh
   echo 'export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}' >> ~/.bashrc
   echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}' >> ~/.bashrc
   source ~/.bashrc
   ```

4. **Verify Installation:**
   Confirm the installation by checking the CUDA version.
   ```sh
   nvcc --version
   ```

### Additional Steps for Specific Linux Distributions

For different Linux distributions, the installation commands might vary slightly. Here are some additional examples for other distributions:

#### Fedora

**GCC:**
```sh
sudo dnf install @development-tools
```

**CUDA:**
1. Follow the instructions on the NVIDIA CUDA download page to download the `.rpm` file.
2. Install the downloaded package:
   ```sh
   sudo rpm -i cuda-repo-<distro>-<version>.rpm
   sudo dnf clean all
   sudo dnf -y module install nvidia-driver:latest-dkms
   sudo dnf -y install cuda
   ```

#### Arch Linux

**GCC:**
```sh
sudo pacman -S base-devel
```

**CUDA:**
1. Install the CUDA toolkit from the official repositories:
   ```sh
   sudo pacman -S cuda
   ```

### Post-Installation Steps

After installation, you may want to reboot your system to ensure that all environment variables are correctly set and the GPU drivers are loaded.

```sh
sudo reboot
```

By following these steps, you should have GCC and CUDA installed and ready to use on your Linux system. If you encounter any issues, refer to the official documentation for your specific Linux distribution.


## Windows

### Installing Visual Studio, CUDA, and MSYS2 on Windows

#### 1. **Install Visual Studio**

1. **Download Visual Studio:**
   Go to the [Visual Studio download page](https://visualstudio.microsoft.com/downloads/) and download the Visual Studio Installer.

2. **Install Visual Studio:**
   - Run the installer and select the components required for C++ development. Choose "Desktop Development with C++" workload.
   - Complete the installation process.

3. **Add cl.exe to PATH:**
   - Open the Start Menu and search for "Environment Variables".
   - Click on "Edit the system environment variables".
   - In the System Properties window, click on "Environment Variables...".
   - Under "System variables", find and select the `Path` variable, then click "Edit...".
   - Click "New" and add the path to your Visual Studio `vcvarsall.bat` file, typically located at:
     ```sh
     C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build
     ```
   - Also, add the path to the `cl.exe` compiler, typically:
     ```sh
     C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\<version>\bin\Hostx64\x64
     ```

4. **Verify Installation:**
   Open a new Command Prompt and type:
   ```sh
   cl
   ```
   You should see the output of the Microsoft C/C++ compiler.

#### 2. **Install CUDA Toolkit**

1. **Download CUDA Toolkit:**
   Go to the [NVIDIA CUDA Toolkit download page](https://developer.nvidia.com/cuda-downloads) and download the installer for Windows.

2. **Install CUDA Toolkit:**
   - Run the installer and follow the prompts.
   - During installation, select the default options, which will install the CUDA Toolkit, samples, and necessary drivers.

3. **Set Environment Variables for CUDA:**
   The installer usually sets these variables automatically, but you can verify:
   - Open "Environment Variables" as described earlier.
   - Ensure that the following paths are in the `Path` variable:
     ```sh
     C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.x\bin
     C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.x\libnvvp
     ```

4. **Verify Installation:**
   Open a new Command Prompt and type:
   ```sh
   nvcc --version
   ```
   You should see the CUDA compiler version information.

#### 3. **Install MSYS2**

1. **Download MSYS2:**
   Go to the [MSYS2 website](https://www.msys2.org/) and download the installer.

2. **Install MSYS2:**
   - Run the installer and follow the prompts.
   - After installation, run the MSYS2 shell from the Start Menu.

3. **Update MSYS2:**
   In the MSYS2 shell, update the package database and core system packages:
   ```sh
   pacman -Syu
   ```

4. **Install Required Packages:**
   Install development tools and mingw:
   ```sh
   pacman -S base-devel mingw-w64-x86_64-toolchain
   ```

5. **Add MSYS2 to Windows PATH:**
   - Open "Environment Variables" as described earlier.
   - Add the following path to the `Path` variable:
     ```sh
     C:\msys64\usr\bin
     ```

6. **Verify Installation:**
   Open a new Command Prompt and type:
   ```sh
   gcc --version
   ```
   You should see the GCC version information.

By following these steps, you will have Visual Studio, CUDA, and MSYS2 installed on your Windows system, with the necessary paths added to the environment variables for easy access to `cl.exe` and MSYS2 tools.