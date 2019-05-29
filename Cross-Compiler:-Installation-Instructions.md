# Raspberry Pi Cross Compiler Toolchain Installation Instruction 📑 


**Note::bulb: These instructions are exclusively for GCC Cross Compiler version 9.1.0 but will work with all compiler versions available with this project.**

&nbsp;

### A. Prerequisites:
* **Update your environment:** 
  ```sh
  sudo apt-get update && dist-upgrade
  ```
* **Install Important Packages:**

  ```shell
  sudo apt-get install build-essential gawk gcc g++ gfortran git texinfo bison libncurses-dev
  ```

&nbsp;

### B. Download Binary:
* **Visting download page on Browser:** You can easily visit downloading page and find suitable cross-binaries for your Machine. Click Link given below:
<h3 align=center><a href="https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/">
<img alt="Download Raspberry-pi-cross-compilers" src="https://a.fsdn.com/con/app/sf-download-button" height="40%"/></a></h3>

* **Through Terminal:** You can also download files directly from your terminal with **`wget`** as follows:
  ```bash
  wget 'https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/GCC%209.1.0/Raspberry%20Pi%202%2C%203/cross-gcc-9.1.0-pi_2-3.tar.gz'
  ```
&nbsp;

### C. Extracting and Linking Binary:

### 1. Temporarily: Just use these binaries directly (Recommended)

This repository now provides **Free-Standing Cross-Compiler Toolchains** that gives a common setup for everyone, the same standardized headers,therefore the same problems have the same solutions for everyone.

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```bash
  tar xf <filename e.g cross-gcc-9.1.0-pi_2-3.tar.gz>
  ```

* **Linking:**
   
   ```bash
   PATH=/<extracted folder-name e.g native-pi-gcc-9.1.0-1>/bin:$PATH
   LD_LIBRARY_PATH=/<extracted folder-name e.g native-pi-gcc-9.1.0-1>/lib:$LD_LIBRARY_PATH
   ```

&nbsp;

### 2. Parmanently:

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```bash
  tar xf <filename e.g cross-gcc-9.1.0-pi_2-3.tar.gz>
  ```
* **Configuring:** Move extracted folder to its correct location (**i.e. `/opt`**) by using following command: 
  <h3 align="center">:warning: DO NOT CHANGE EXTRACTED FOLDER NAME FOR BEST COMPATIBILITY!</h3>

  ```bash
  sudo mv <extracted folder-name e.g cross-pi-gcc-9.1.0-1> /opt
  ```
* **Linking:** Properly link Path/Environment Variables permanently with either of the following given methods:

   * **Appending variables to your `.profile`**: (*Recommended*)

     ```shell
      echo 'export PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.1.0-1>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.1.0-1>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
     ```
   * **Appending variables to your `.bashrc`:** :warning: Some Linux users reported some trouble with configuring path variables at `.profile` that doesn't seem to work for them. If you encounter a similar problem, try setting/configure by adding paths to your `.bashrc` file instead of as follows:

    ```shell
     echo 'export PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.1.0-1>/bin:$PATH' >> .bashrc
     echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.1.0-1>/lib:$LD_LIBRARY_PATH' >> .bashrc
     source .bashrc
    ```

&nbsp;

### E. Bonus: 
* **Extra step to use Cross-Compiler Binaries with CMAKE:**
  Enable CMAKES's implicit directory feature by injecting the following lines into toolchain file: ***(Refer Issue:[#3](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/3#issuecomment-453117354))*** 

  ```cmake
  unset(CMAKE_C_IMPLICIT_INCLUDE_DIRECTORIES)
  unset(CMAKE_CXX_IMPLICIT_INCLUDE_DIRECTORIES)
  ```
