<h1 align="center">
  <img alt="Raspberry Pi Toolchains Logo" src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/gcc/GCC.png">
</h1>

# Raspberry Pi GCC 64-Bit Native-Compiler Toolchains Setup Guide

This project now provides exclusive 64-bit ARM64 (aka AArch64) Raspberry Pi GCC Toolchains. These ARM64 can be used directly on any Raspberry Pi 64-Bit OS flavors with 64-bit kernel only _(such as [Raspbian Buster 64-bit OS](https://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2020-08-24/))_ for compiling programs for it.

* **Stretch:** Used and generate code for Raspbian Stretch 64-bit OS (a.k.a Debian Version 9) and any equivalent OS only.
* **Buster:** Used and generate code for Raspbian Buster 64-bit OS (a.k.a Debian Version 10) and any equivalent OS only.
* **Bullseye:** Used and generate code for Raspbian Bullseye 64-bit OS (a.k.a Debian Version 11) and any equivalent OS only.

### Supported Pi Models:

These toolchains can be used with any Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture that supports 64-Bit execution state. You can find complete all supported Pi's list [here](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode).


&nbsp;

---

### Important ⚠️ 

* _These instructions are exclusively for GCC version 9.2.0 but will work with any compiler version available with this project._

* _**These instructions are Linux-machines specific only.**_

---

&nbsp;

### Table of content

* [A. Prerequisites](#a-prerequisites)
* [B. Download Binary](#b-download-binary)
* [C. Extracting and Linking Binary](#c-extracting-and-linking-binary)
  * [C1. Temporary Installation](#c1-temporary-installation-use-these-binaries-directly-recommended)
  * [C2. Permanent Installation](#c2--permanent-installation)
* [D. Advanced Information](#d-advanced-information)

&nbsp;

&nbsp;

## A. Prerequisites

* **Update your environment:** 
  ```shellsession
  sudo apt update && sudo apt dist-upgrade
  ```
* **Install Important Packages(_including default gcc_):**

  ```shellsession
  sudo apt-get install build-essential gawk gcc g++ gfortran git texinfo bison libncurses-dev
  ```

&nbsp;

&nbsp;

## B. Download Binary
Compressed pre-compiled GCC Toolchain binaries can be easily be downloaded from the project's [**SourceForge Repository**](https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/) by clicking links given in the following table:

**References:**
* **Host OS:** on which the toolchain is executed/used.
* **Target OS:** for which the toolchain generates code.

| Toolchains | Host OS | Target OS | Current Status | Precompiled GCC versions available |
| :---------- | :--------: | :-------: | :--------: | :------------------------: |
| **Raspberry Pi GCC 64-Bit Native-Compiler Toolchains (Stretch)** | Stretch **64-bit OS** (Debian Version 9) only | Stretch **64-bit OS** (Debian Version 9) only | Stable/Production | [9.4.0][nc-stretch64-940], [10.3.0][nc-stretch64-1030] |
| **Raspberry Pi GCC 64-Bit Native-Compiler Toolchains (Buster)** | Buster **64-bit OS** (Debian Version 10) only | Buster **64-bit OS** (Debian Version 10) only | Stable/Production | [9.4.0][nc-buster64-940], [10.3.0][nc-buster64-1030] |
| **Raspberry Pi GCC 64-Bit Native-Compiler Toolchains (Bullseye)** | Bullseye **64-bit OS** (Debian Version 11) only | Bullseye **64-bit OS** (Debian Version 11) only | Stable/Production | [10.3.0][nc-bullseye64-1030] |

&nbsp;

&nbsp;

## C. Extracting and Linking Binary

_These Raspberry toolchains have the **same standardized headers with no hardcoded paths**, thereby can be directly used for immediate application OR can be installed permanently for on a daily basis usage._

### C1. Temporary Installation: Use these binaries directly _(Recommended)_


* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```shellsession
  tar xf <filename e.g native-gcc-9.2.0-pi_64.tar.gz>
  ```

* **Linking:**

   * **Setup paths as follows:**
   
     ```shellsession
     PATH=/<extracted folder-name e.g native-pi-gcc-9.2.0-64>/bin:$PATH
     LD_LIBRARY_PATH=/<extracted folder-name e.g native-pi-gcc-9.2.0-64>/lib:$LD_LIBRARY_PATH
     ```

   * **Setup Important Symlinks as follows:**
       Our toolchains requires few additional symbolic links to work properly. Therefore, to create all required symbolic link reliably, we need to download `SSymlinker` bash script as follows:

      ```shellsession
      wget https://raw.githubusercontent.com/abhiTronix/raspberry-pi-cross-compilers/master/utils/SSymlinker
      ```

      Once it is downloaded, you just need to make it executable, and then run it for each path manually using the following commands:

      ```shellsession
      sudo chmod +x SSymlinker
      ./SSymlinker -s /usr/include/aarch64-linux-gnu/asm -d /usr/include
      ./SSymlinker -s /usr/include/aarch64-linux-gnu/gnu -d /usr/include
      ./SSymlinker -s /usr/include/aarch64-linux-gnu/bits -d /usr/include
      ./SSymlinker -s /usr/include/aarch64-linux-gnu/sys -d /usr/include
      ./SSymlinker -s /usr/include/aarch64-linux-gnu/openssl -d /usr/include
      ./SSymlinker -s /usr/lib/aarch64-linux-gnu/crtn.o -d /usr/lib/crtn.o
      ./SSymlinker -s /usr/lib/aarch64-linux-gnu/crt1.o -d /usr/lib/crt1.o
      ./SSymlinker -s /usr/lib/aarch64-linux-gnu/crti.o -d /usr/lib/crti.o
      ```

&nbsp;

### C2.  Permanent Installation:

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```shellsession
  tar xf <filename e.g native-gcc-9.2.0-pi_64.tar.gz>
  ```

* **Configuring:** Move extracted folder to any location (**for e.g. `/opt`**) by using following command: 

  ```shellsession
  sudo mv <extracted folder-name e.g native-pi-gcc-9.2.0-64> /opt
  ```

* **Linking:** Properly link Path/Environment Variables permanently with either of the following given methods:

   * **Appending variables to your `.profile`**: (*Recommended*)

     ```shellsession
      echo 'export PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.2.0-64>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.2.0-64>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
     ```
   * **Appending variables to your `.bashrc`:** :warning: Some Linux users reported some trouble with configuring path variables at `.profile` that doesn't seem to work for them. If you encounter a similar problem, try setting/configure by adding paths to your `.bashrc` file instead of as follows:

     ```shellsession
      echo 'export PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.2.0-64>/bin:$PATH' >> .bashrc
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.2.0-64>/lib:$LD_LIBRARY_PATH' >> .bashrc
      source .bashrc
     ```

* **Setup Important Symlinks as follows:**
  ```shellsession
    
   sudo ln -sf /usr/include/aarch64-linux-gnu/asm/* /usr/include/asm
   sudo ln -sf /usr/include/aarch64-linux-gnu/gnu/* /usr/include/gnu
   sudo ln -sf /usr/include/aarch64-linux-gnu/bits/* /usr/include/bits
   sudo ln -sf /usr/include/aarch64-linux-gnu/sys/* /usr/include/sys
   sudo ln -sf /usr/include/aarch64-linux-gnu/openssl/* /usr/include/openssl
   sudo ln -sf /usr/lib/aarch64-linux-gnu/crtn.o /usr/lib/crtn.o
   sudo ln -sf /usr/lib/aarch64-linux-gnu/crt1.o /usr/lib/crt1.o
   sudo ln -sf /usr/lib/aarch64-linux-gnu/crti.o /usr/lib/crti.o
  ```

&nbsp;

&nbsp;

## D. Advanced Information
* **Extra Step to use these binaries(temporarily) as your default native GCC Compiler(*instead of default GCC `6.3.0`*) at the time of compilation:** *(_For more info. refer [#16](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/16), thanks [@krcroft](https://github.com/krcroft)_)*
   ```shellsession
   export AR="gcc-ar-9.2.0"
   export CC="gcc-9.2.0"
   export CXX="g++-9.2.0"
   export CPP="cpp-9.2.0"
   export FC="gfortran-9.2.0"
   export RANLIB="gcc-ranlib-9.2.0"
   export LD="$CXX"
   ```
* **Further, To enable Link-time-optimization (LTO):**
   ```shellsession
   GCCPATH="/<extracted folder-name e.g native-pi-gcc-9.2.0-1>/libexec/gcc/aarch64-linux-gnu/9.2.0"
   export ARFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   export RANLIBFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   ```

   **NOTE: :bulb:** _LTO also needs g++ to be the linker, and it can be enabled at compile-time by setting `-flto=$(nproc)` and `-fno-fat-lto-objects` flags in CFLAGS, CXXFLAGS, and LDFLAGS respectively._



[cc-stretch-630]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Stretch/GCC%206.3.0/
[cc-stretch-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Stretch/GCC%209.4.0/
[cc-stretch-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Stretch/GCC%2010.3.0/
[nc-stretch-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Stretch/GCC%209.4.0/
[nc-stretch-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Stretch/GCC%2010.3.0/

[cc-buster-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%208.3.0/
[cc-buster-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%209.4.0/
[cc-buster-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%2010.3.0/
[nc-buster-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Buster/GCC%2010.3.0/
[nc-buster-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Buster/GCC%209.4.0/


[cc-bullseye-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bullseye/GCC%208.3.0/
[cc-bullseye-1020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.2.0/
[cc-bullseye-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.3.0/
[nc-bullseye-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Bullseye/GCC%2010.3.0/

[dc-x86-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Exclusive-Experimental%20Toolchains/Desktop/x86/GCC%2010.3.0/
[dc-x86_64-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Exclusive-Experimental%20Toolchains/Desktop/x86_64/GCC%2010.3.0/

[cc-stretch64-630]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Stretch/GCC%206.3.0/
[cc-stretch64-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Stretch/GCC%2010.3.0/
[cc-stretch64-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Stretch/GCC%209.4.0/
[nc-stretch64-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Stretch/GCC%2010.3.0/
[nc-stretch64-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Stretch/GCC%209.4.0/

[cc-buster64-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%208.3.0/
[cc-buster64-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%2010.3.0/
[cc-buster64-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%209.4.0/
[nc-buster64-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Buster/GCC%2010.3.0/
[nc-buster64-940]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Buster/GCC%209.4.0/

[cc-bullseye64-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%208.3.0/
[cc-bullseye64-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.3.0/
[cc-bullseye64-1020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.2.0/
[nc-bullseye64-1030]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Bullseye/GCC%2010.3.0/