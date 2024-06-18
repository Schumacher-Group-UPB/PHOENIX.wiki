To download and install SFML (Simple and Fast Multimedia Library) on your system, follow these steps. The instructions will cover installation on both Windows and Linux.

### Installing SFML on Windows

#### 1. **Download SFML**

1. **Go to the SFML website:**
   Visit the [SFML download page](https://www.sfml-dev.org/download.php).

2. **Choose the appropriate version:**
   Select the version of SFML that matches your compiler. For example, if you're using Visual Studio, download the Visual C++ package that corresponds to your Visual Studio version. If you use gcc, download the respective gcc package. Or just try them all until one works.

#### 2. **Install SFML**

1. **Extract the files:**
   - Extract the downloaded SFML archive to a directory of your choice, e.g., `C:\SFML`.

2. **Copy DLLs:**
   - Copy the required SFML DLLs from the `bin` directory of your SFML installation to your project's executable directory. This ensures your program can find the SFML libraries at runtime.

** Alternatively:** 
   - Add the `bin` directory to PATH. Refer to [the preparation process](https://github.com/AG-Schumacher-UPB/PULSE/wiki/Preparation-for-Building-PULSE) for details on how to do this.


### Installing SFML on Linux

#### 1. **Install SFML using package manager:**

For Debian-based distributions (e.g., Ubuntu):

```sh
sudo apt update
sudo apt install libsfml-dev
```

For Red Hat-based distributions (e.g., Fedora):

```sh
sudo dnf install SFML-devel
```

By following these steps, you should have SFML installed and set up on your system, ready for the build process.