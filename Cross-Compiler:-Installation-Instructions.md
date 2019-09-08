# Raspberry Pi Cross Compiler Toolchain Installation Instruction 📑 


**Note::bulb: These instructions are exclusively for GCC Cross Compiler version 9.1.0 but will work with all compiler versions available with this project.**

&nbsp;

## A. Prerequisites:
* **Update your environment:** 
  ```sh
  sudo apt-get update && dist-upgrade
  ```
* **Install Important Packages:**

  ```shell
  sudo apt-get install build-essential gawk gcc g++ gfortran git texinfo bison libncurses-dev
  ```

&nbsp;

## B. Download Binary:
* **Visting download page on Browser:** You can easily visit downloading page and find suitable cross-binaries for your Machine. Click Link given below:
<h3 align=center><a href="https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/">
<img alt="Download Raspberry-pi-cross-compilers" src="https://a.fsdn.com/con/app/sf-download-button" height="40%"/></a></h3>

* **Through Terminal:** You can also download files directly from your terminal with **`wget`** as follows:
  ```bash
  wget 'https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/GCC%209.1.0/Raspberry%20Pi%202%2C%203/cross-gcc-9.1.0-pi_2-3.tar.gz'
  ```
&nbsp;

## C. Extracting and Linking Binary:

### 1. Temporary Installation: Use these binaries directly (Recommended)

This repository now provides **Free-Standing Cross-Compiler Toolchains** that gives a common setup for everyone, the same standardized headers with **no hardcoded paths**, therefore same solutions for everyone.

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```bash
  tar xf <filename e.g cross-gcc-9.1.0-pi_2-3.tar.gz>
  ```

* **Linking:**
   
   ```bash
   PATH=/<extracted folder-name e.g cross-pi-gcc-9.1.0-1>/bin:$PATH
   LD_LIBRARY_PATH=/<extracted folder-name e.g cross-pi-gcc-9.1.0-1>/lib:$LD_LIBRARY_PATH
   ```

&nbsp;

### 2. Permanent Installation:

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```bash
  tar xf <filename e.g cross-gcc-9.1.0-pi_2-3.tar.gz>
  ```
* **Configuring:** Move extracted folder to any location (**for e.g. `/opt`**) by using following command: 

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

## D. Bonus: 
* **Extra flag required while using custom SYSROOT Folder during build:**

  While using a seperate custom SYSROOT Folder for your builds (_for example in case of [QT](https://www.qt.io/) builds_), kindly **add `-no-gcc-sysroot` flag to your _configure_ command** to avoid undesired errors and failures. _**For more information refer issue [#27](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/27)**_


* **Extra step to use Cross-Compiler Binaries with CMAKE:**

  Enable CMAKES's implicit directory feature by injecting the following lines into toolchain file: ***(Refer Issue:[#3](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/3#issuecomment-453117354))*** 

  ```cmake
  unset(CMAKE_C_IMPLICIT_INCLUDE_DIRECTORIES)
  unset(CMAKE_CXX_IMPLICIT_INCLUDE_DIRECTORIES)
  ```

