# 64-Bit Cross-Compiler ARM64 Toolchains Setup Guide

----

#### :warning: Important Note:
* **These 64-Bit Compiler Toolchain Binaries will only compile programs for [Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode) that supports 64-Bit execution state(*You can find all supported Raspberry Pi Models [here](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#the-supported-raspberry-pi-models-are-as-follows)*) and with Raspberry Pi 64-Bit OS flavors(*such as [`Pi64 by @bamarni`](https://github.com/bamarni/pi64)*) installed.**
* **Note::bulb: These instructions are exclusively for GCC Cross Compiler version 9.2.0 but will work with any compiler version available with this project.**

---

&nbsp;

## A. Prerequisites:
* **Update your environment:** 
  ```sh
  sudo apt update && sudo apt dist-upgrade
  ```
* **Install Important Packages:**

  ```shell
  sudo apt-get install build-essential gawk gcc g++ gfortran git texinfo bison libncurses-dev
  ```
&nbsp;

## B. Download Binary:
You can easily visit downloading page and find suitable cross-binaries for your Machine. Click Link given below:
<h3 align=center><a href="https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/">
<img alt="Download Raspberry-pi-cross-compilers" src="https://a.fsdn.com/con/app/sf-download-button" height="40%"/></a></h3>

&nbsp;

## C. Extracting and Linking Binary:

### :point_right: Temporary Installation: Use these binaries directly (Recommended)

This repository now provides **Free-Standing Cross-Compiler Toolchains** that gives a common setup for everyone, the same standardized headers with **no hardcoded paths**, therefore the same solutions for everyone.

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```bash
  tar xf <filename e.g cross-gcc-9.2.0-pi_64.tar.gz>
  ```

* **Linking:**
   
   ```bash
   PATH=/<extracted folder-name e.g cross-pi-gcc-9.2.0-64>/bin:$PATH
   LD_LIBRARY_PATH=/<extracted folder-name e.g cross-pi-gcc-9.2.0-64>/lib:$LD_LIBRARY_PATH
   ```

&nbsp;

### :point_right: Permanent Installation:

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```bash
  tar xf <filename e.g cross-gcc-9.2.0-pi_64.tar.gz>
  ```
* **Configuring:** Move extracted folder to any location (**for e.g. `/opt`**) by using following command: 

  ```bash
  sudo mv <extracted folder-name e.g cross-pi-gcc-9.2.0-64> /opt
  ```
* **Linking:** Properly link Path/Environment Variables permanently with either of the following given methods:

   * **Appending variables to your `.profile`**: (*Recommended*)

     ```shell
      echo 'export PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.2.0-64>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.2.0-64>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
     ```
   * **Appending variables to your `.bashrc`:** :warning: Some Linux users reported some trouble with configuring path variables at `.profile` that doesn't seem to work for them. If you encounter a similar problem, try setting/configure by adding paths to your `.bashrc` file instead of as follows:

     ```shell
      echo 'export PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.2.0-64>/bin:$PATH' >> .bashrc
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g cross-pi-gcc-9.2.0-64>/lib:$LD_LIBRARY_PATH' >> .bashrc
      source .bashrc
     ```

&nbsp;

## D. Bonus: 
* **Extra step to use Cross-Compiler Binaries with CMAKE:**
  Enable CMAKES's implicit directory feature by injecting the following lines into toolchain file: ***(Refer Issue:[#3](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/3#issuecomment-453117354))*** 

  ```cmake
  unset(CMAKE_C_IMPLICIT_INCLUDE_DIRECTORIES)
  unset(CMAKE_CXX_IMPLICIT_INCLUDE_DIRECTORIES)
  ```
