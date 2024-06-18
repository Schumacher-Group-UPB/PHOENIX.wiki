### Installing Git on Windows

#### Step 1: Download Git for Windows

1. **Visit the Git website:**
   Go to the official Git website at [https://git-scm.com/](https://git-scm.com/).

2. **Download the Git installer:**
   Click on the "Download" button, and the website should automatically detect your operating system and offer you the appropriate version. Download the installer.

#### Step 2: Install Git

1. **Run the installer:**
   Once the download is complete, run the installer. You may need to grant administrative permissions to proceed.

2. **Follow the installation wizard:**
   - **Select Destination Location:** Choose the installation directory or leave it as the default.
   - **Select Components:** You can choose to create a desktop icon and other options. By default, the necessary components are pre-selected.
   - **Select Start Menu Folder:** Choose the Start Menu folder for the Git shortcuts or leave it as the default.
   - **Adjusting your PATH environment:** Choose the recommended option, "Git from the command line and also from 3rd-party software."
   - **Choosing the SSH executable:** Use the bundled OpenSSH.
   - **Choosing HTTPS transport backend:** Use the OpenSSL library.
   - **Configuring the line ending conversions:** Choose the appropriate option for your workflow. "Checkout Windows-style, commit Unix-style line endings" is a safe default.
   - **Configuring the terminal emulator:** Use MinTTY (the default terminal emulator for MSYS2).
   - **Configuring extra options:** Enable any additional features you need, such as system caching or credential manager.

3. **Complete the installation:**
   - Review your selections and click "Install" to begin the installation process.
   - Once the installation is complete, click "Finish."

#### Step 3: Verify the Installation

1. **Open a Command Prompt or Git Bash:**
   - You can use either Command Prompt or Git Bash. Git Bash provides a Unix-like terminal that many find useful for Git commands.

2. **Check the Git version:**
   ```sh
   git --version
   ```
   You should see the version of Git you installed.

#### Step 4: Basic Configuration

1. **Set your username and email:**
   ```sh
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

2. **Verify your configuration:**
   ```sh
   git config --list
   ```
   This command lists all the configuration settings, ensuring your name and email are set correctly.

### Installing Git on Linux

#### Step 1: Update Package Index

Open your terminal and update the package index.

- For Debian-based distributions (e.g., Ubuntu):
  ```sh
  sudo apt update
  ```

- For Red Hat-based distributions (e.g., Fedora):
  ```sh
  sudo dnf check-update
  ```

#### Step 2: Install Git

- **Debian-based distributions (e.g., Ubuntu):**
  ```sh
  sudo apt install git
  ```

- **Red Hat-based distributions (e.g., Fedora):**
  ```sh
  sudo dnf install git
  ```

- **Arch Linux:**
  ```sh
  sudo pacman -S git
  ```

- **OpenSUSE:**
  ```sh
  sudo zypper install git
  ```

#### Step 3: Verify the Installation

1. **Check the Git version:**
   ```sh
   git --version
   ```
   You should see the version of Git you installed.

#### Step 4: Basic Configuration

1. **Set your username and email:**
   ```sh
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

2. **Verify your configuration:**
   ```sh
   git config --list
   ```
   This command lists all the configuration settings, ensuring your name and email are set correctly.

By following these steps, you will have Git installed and configured on both Windows and Linux systems, ready for use.