<h1 align="center">
  <img alt="Raspberry Pi Toolchains Logo" src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/gcc/GCC.png">
</h1>

#  Raspberry Pi GCC Desktop Toolchains Setup Guide 

These toolchains can be used directly on x86 & x86_64 [Raspberry Pi Desktop Buster OS](https://www.raspberrypi.org/downloads/raspberry-pi-desktop/) for compiling programs for it. 

&nbsp;

---

### Important ⚠️ 

* _These instructions are exclusively for GCC version 10.2.0._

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
  sudo apt-get install build-essential gawk gcc g++ gfortran git texinfo bison  wget bzip2 libncurses-dev libssl-dev openssl zlib1g-dev
  ```

&nbsp;

&nbsp;


## B. Download Binary

Compressed pre-compiled GCC Toolchain binaries can be easily be downloaded from the project's [**SourceForge Repository**](https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/) by clicking links given in the following table:

| Toolchains Binaries | Status | GCC versions |
| ---------- | -------- | ------ |
| **Raspberry Pi GCC x86 Toolchains (Buster)** | Beta/Experimental | [10.2.0 (x86)][dc-x86-1020] |
| **Raspberry Pi GCC x86_64 Toolchains (Buster)** | Beta/Experimental | [10.2.0 (x86_64)][dc-x86_64-1020] |

&nbsp;

&nbsp;

## C. Extracting and Linking Binary

_These Raspberry toolchains have the **same standardized headers with no hardcoded paths**, thereby can be directly used for an immediate application OR can be installed permanently for on a daily basis usage._

### C{x86 | x86_64}. Temporary Installation: Use these binaries directly _(Recommended)_

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```shellsession
  tar xf <filename e.g desktop-gcc-10.2.0-pi_2-3.tar.gz>
  ```

* **Linking:**

   * **Setup paths as follows:**
   
   ```shellsession
   PATH=/<extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}>/bin:$PATH
   LD_LIBRARY_PATH=/<extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}>/lib:$LD_LIBRARY_PATH
   ```
   * **Setup Important Symlinks as follows:**
  ```shellsession
    
   sudo ln -sf /usr/include/arm-linux-gnueabihf/asm/* /usr/include/asm
   sudo ln -sf /usr/include/arm-linux-gnueabihf/gnu/* /usr/include/gnu
   sudo ln -sf /usr/include/arm-linux-gnueabihf/bits/* /usr/include/bits
   sudo ln -sf /usr/include/arm-linux-gnueabihf/sys/* /usr/include/sys
   sudo ln -sf /usr/include/arm-linux-gnueabihf/openssl/* /usr/include/openssl
   sudo ln -sf /usr/lib/arm-linux-gnueabihf/crtn.o /usr/lib/crtn.o
   sudo ln -sf /usr/lib/arm-linux-gnueabihf/crt{x86 | x86_64}.o /usr/lib/crt{x86 | x86_64}.o
   sudo ln -sf /usr/lib/arm-linux-gnueabihf/crti.o /usr/lib/crti.o
  ```

&nbsp;

### C2.  Permanent Installation:

* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```shellsession
  tar xf <filename e.g desktop-gcc-10.2.0-pi_2-3.tar.gz>
  ```

* **Configuring:** Move extracted folder to any location (**for e.g. `/opt`**) by using following command: 

  ```shellsession
  sudo mv <extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}> /opt
  ```

* **Linking:** Properly link Path/Environment Variables permanently with either of the following given methods:

   * **Appending variables to your `.profile`**: (*Recommended*)

     ```shellsession
      echo 'export PATH=/opt/<extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
     ```
   * **Appending variables to your `.bashrc`:** :warning: Some Linux users reported some trouble with configuring path variables at `.profile` that doesn't seem to work for them. If you encounter a similar problem, try setting/configure by adding paths to your `.bashrc` file instead of as follows:

     ```shellsession
      echo 'export PATH=/opt/<extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}>/bin:$PATH' >> .bashrc
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}>/lib:$LD_LIBRARY_PATH' >> .bashrc
      source .bashrc
     ```
* **Setup Important Symlinks as follows:**
  ```shellsession
    
   sudo ln -sf /usr/include/arm-linux-gnueabihf/asm/* /usr/include/asm
   sudo ln -sf /usr/include/arm-linux-gnueabihf/gnu/* /usr/include/gnu
   sudo ln -sf /usr/include/arm-linux-gnueabihf/bits/* /usr/include/bits
   sudo ln -sf /usr/include/arm-linux-gnueabihf/sys/* /usr/include/sys
   sudo ln -sf /usr/include/arm-linux-gnueabihf/openssl/* /usr/include/openssl
   sudo ln -sf /usr/lib/arm-linux-gnueabihf/crtn.o /usr/lib/crtn.o
   sudo ln -sf /usr/lib/arm-linux-gnueabihf/crt{x86 | x86_64}.o /usr/lib/crt{x86 | x86_64}.o
   sudo ln -sf /usr/lib/arm-linux-gnueabihf/crti.o /usr/lib/crti.o
  ```

&nbsp;

&nbsp;

## D. Advanced Information
* **Extra Step to use these binaries(temporarily) as your default native GCC Compiler(*instead of default GCC `6.3.0`*) at the time of compilation:** *(_For more info. refer [#{x86 | x86_64}6](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/{x86 | x86_64}6), thanks [@krcroft](https://github.com/krcroft)_)*
   ```shellsession
   export AR="gcc-ar-10.2.0"
   export CC="gcc-10.2.0"
   export CXX="g++-10.2.0"
   export CPP="cpp-10.2.0"
   export FC="gfortran-10.2.0"
   export RANLIB="gcc-ranlib-10.2.0"
   export LD="$CXX"
   ```
* **Further, To enable Link-time-optimization (LTO):**
   ```shellsession
   GCCPATH="/<extracted folder-name e.g pi-gcc-10.2.0-{x86 | x86_64}>/libexec/gcc/arm-linux-gnueabihf/10.2.0"
   export ARFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   export RANLIBFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   ```

   **NOTE: :bulb:** _LTO also needs g++ to be the linker, and it can be enabled at compile-time by setting `-flto=$(nproc)` and `-fno-fat-lto-objects` flags in CFLAGS, CXXFLAGS, and LDFLAGS respectively._


[cc-stretch-630]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Stretch/GCC%206.3.0/
[cc-stretch-920]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Stretch/GCC%209.2.0/
[cc-stretch-930]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Stretch/GCC%209.3.0/
[cc-buster-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%208.3.0/
[cc-buster-920]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%209.2.0/
[cc-buster-930]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%209.3.0/
[nc-stretch-920]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Stretch/
[nc-buster-920]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Buster/
[nc-stretch-930]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Stretch/
[nc-buster-930]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Buster/
[cc-64-630]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/GCC%206.3.0/
[cc-64-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/GCC%208.3.0/
[cc-64-920]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/GCC%209.2.0/
[cc-64-930]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/GCC%209.3.0/
[nc-64-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/GCC%208.3.0/
[nc-64-920]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/GCC%209.2.0/
[nc-64-930]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/GCC%209.3.0/
[dc-x86-{x86 | x86_64}020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Exclusive-Experimental%20Toolchains/Desktop/x86/GCC%20{x86 | x86_64}0.2.0/
[dc-x86_64-{x86 | x86_64}020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Exclusive-Experimental%20Toolchains/Desktop/x86_64/GCC%20{x86 | x86_64}0.2.0/