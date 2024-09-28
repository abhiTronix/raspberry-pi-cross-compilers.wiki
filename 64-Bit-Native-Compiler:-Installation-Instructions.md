<h1 align="center">
  <img alt="Raspberry Pi Toolchains Logo" src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/gcc/GCC.png">
</h1>

<h1 align="center">
  Raspberry Pi 64-Bit OS : GCC Native-Compiler ARM64 Toolchains Setup Guide
</h1>

> This project now provides exclusive 64-bit ARM64 (aka AArch64) Raspberry Pi GCC Toolchains. These ARM64 Toolchains can be used directly on any Raspberry Pi 64-Bit OS flavors with 64-bit kernel only _(such as [Raspberry Pi OS (64-bit)](https://downloads.raspberrypi.com/raspios_arm64/images/))_ for compiling programs for it.

&nbsp;

> [!WARNING]
> The Stretch (Debian Version 9) 32-bit/64-bit toolchains are no longer supported!

* **Buster:** Used and generate code for Raspberry Pi Buster 64-bit OS (a.k.a Debian Version 10) and any equivalent OS only.
* **Bullseye:** Used and generate code for Raspberry Pi Bullseye 64-bit OS (a.k.a Debian Version 11) and any equivalent OS only.
* **Bookworm:** Used and generate code for Raspberry Pi Bookworm 64-bit OS (a.k.a Debian Version 12) and any equivalent OS only.

&nbsp;

> [!NOTE]
> **Supported Pi Models:** These toolchains can be used with any Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture that supports 64-Bit execution state. You can find complete all supported Pi's list [here](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode).

> [!IMPORTANT]
> * _These instructions are exclusively for GCC version `14.2.0` but will work with any native-compiler version available with this project._
> * _These instructions are Linux-machines specific only._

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
Our pre-compiled [TAR][tar]-[PIGZ][pigz] compressed and OS-targeted GCC Toolchain binaries can easily be downloaded from the project's [SourceForge Repository](https://sourceforge.net/p/raspberry-pi-cross-compilers/) or by clicking the links provided in the following table:

<a href="https://sourceforge.net/p/raspberry-pi-cross-compilers/"><img alt="Download Raspberry Pi GCC Toolchains" src="https://sourceforge.net/sflogo.php?type=17&group_id=3021982" width=200></a>

> [!NOTE]
> * **Host OS:** on which the toolchain is executed/used.
> * **Target OS:** for which the toolchain generates code.

> [!WARNING]
> The Stretch (Debian Version 9) 32-bit/64-bit toolchains are no longer supported!

| Toolchains | Host OS | Target OS | Current Status | Precompiled GCC versions available |
| :---------- | :--------: | :-------: | :--------: | :------------------------: |
| **Raspberry Pi GCC 64-Bit Native-Compiler Toolchains (Buster)** | Buster **64-bit OS** (Debian Version 10) only | Buster **64-bit OS** (Debian Version 10) only | Stable/Production | [13.3.0][nc-buster64-1330], [14.2.0][nc-buster64-1420] |
| **Raspberry Pi GCC 64-Bit Native-Compiler Toolchains (Bullseye)** | Bullseye **64-bit OS** (Debian Version 11) only | Bullseye **64-bit OS** (Debian Version 11) only | Stable/Production | [13.3.0][nc-bullseye64-1330], [14.2.0][nc-bullseye64-1420] |
| **Raspberry Pi GCC 64-Bit Native-Compiler Toolchains (Bookworm)** | Bookworm **64-bit OS** (Debian Version 12) only | Bookworm **64-bit OS** (Debian Version 12) only | Stable/Production | [13.3.0][nc-bookworm64-1330], [14.2.0][nc-bookworm64-1420] |


&nbsp;

&nbsp;

## C. Extracting and Linking Binary

These Raspberry toolchains have the **same standardized headers with no hardcoded paths**, thereby can be directly used for immediate application OR can be installed permanently for on a daily basis usage:

### C1. Temporary Installation: Use these binaries directly _(Recommended)_


* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```shellsession
  tar xf <filename e.g native-gcc-14.2.0-pi_64.tar.gz>
  ```

* **Linking:**

   * **Setup paths as follows:**
   
     ```shellsession
     PATH=/<extracted folder-name e.g native-pi-gcc-14.2.0-64>/bin:$PATH
     LD_LIBRARY_PATH=/<extracted folder-name e.g native-pi-gcc-14.2.0-64>/lib:$LD_LIBRARY_PATH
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
  tar xf <filename e.g native-gcc-14.2.0-pi_64.tar.gz>
  ```

* **Configuring:** Move extracted folder to any location (**for e.g. `/opt`**) by using following command: 

  ```shellsession
  sudo mv <extracted folder-name e.g native-pi-gcc-14.2.0-64> /opt
  ```

* **Linking:** Properly link Path/Environment Variables permanently with either of the following given methods:

   * **Appending variables to your `.profile`**: (*Recommended*)

     ```shellsession
      echo 'export PATH=/opt/<extracted folder-name e.g native-pi-gcc-14.2.0-64>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-14.2.0-64>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
     ```
   * **Appending variables to your `.bashrc`:** :warning: Some Linux users reported some trouble with configuring path variables at `.profile` that doesn't seem to work for them. If you encounter a similar problem, try setting/configure by adding paths to your `.bashrc` file instead of as follows:

     ```shellsession
      echo 'export PATH=/opt/<extracted folder-name e.g native-pi-gcc-14.2.0-64>/bin:$PATH' >> .bashrc
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-14.2.0-64>/lib:$LD_LIBRARY_PATH' >> .bashrc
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

* **Extra Step to use these binaries(temporarily) as your default native GCC Compiler(*instead of default GCC `12.2.0`*) at the time of compilation:** *(_For more info. refer [#16](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/16), thanks [@krcroft](https://github.com/krcroft)_)*
   ```shellsession
   export AR="gcc-ar-14.2.0"
   export CC="gcc-14.2.0"
   export CXX="g++-14.2.0"
   export CPP="cpp-14.2.0"
   export FC="gfortran-14.2.0"
   export RANLIB="gcc-ranlib-14.2.0"
   export LD="$CXX"
   ```
* **Further, To enable Link-time-optimization (LTO):**
   ```shellsession
   GCCPATH="/<extracted folder-name e.g native-pi-gcc-14.2.0-1>/libexec/gcc/aarch64-linux-gnu/14.2.0"
   export ARFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   export RANLIBFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   ```

> [!NOTE]
> LTO also needs g++ to be the linker, and it can be enabled at compile-time by setting `-flto=$(nproc)` and `-fno-fat-lto-objects` flags in CFLAGS, CXXFLAGS, and LDFLAGS respectively.

[downloads]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files
[license]:https://github.com/abhiTronix/raspberry-pi-cross-compilers/blob/master/LICENSE
[kofi]:https://ko-fi.com/W7W8WTYO
[gnu]:https://gcc.gnu.org/
[pi-project]:https://www.raspberrypi.org/
[sf-project]:https://sourceforge.net
[git-action]:https://github.com/features/actions
[tar]:https://www.gnu.org/software/tar/
[pigz]:https://zlib.net/pigz/

[cc-buster-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%208.3.0/
[cc-buster-1220]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%2012.2.0/
[cc-buster-1020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%2010.2.0/
[cc-buster-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%2013.3.0/
[cc-buster-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Buster/GCC%2014.2.0/

[nc-buster-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Buster/GCC%2013.3.0/
[nc-buster-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Buster/GCC%2014.2.0/

[cc-bullseye-1020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.2.0/
[cc-bullseye-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bullseye/GCC%2013.3.0/
[cc-bullseye-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bullseye/GCC%2014.2.0/
[cc-bullseye-1220]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bullseye/GCC%2012.2.0/

[nc-bullseye-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Bullseye/GCC%2013.3.0/
[nc-bullseye-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Bullseye/GCC%2014.2.0/


[cc-bookworm-1220]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bookworm/GCC%2012.2.0/
[cc-bookworm-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bookworm/GCC%2013.3.0/
[cc-bookworm-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compiler%20Toolchains/Bookworm/GCC%2014.2.0/

[nc-bookworm-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Bookworm/GCC%2014.2.0/
[nc-bookworm-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Native-Compiler%20Toolchains/Bookworm/GCC%2013.3.0/


[dc-x86-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Exclusive-Experimental%20Toolchains/Desktop/x86/GCC%2014.2.0/
[dc-x86_64-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Exclusive-Experimental%20Toolchains/Desktop/x86_64/GCC%2014.2.0/


[cc-buster64-830]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%208.3.0/
[cc-buster64-1020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%2010.2.0/
[cc-buster64-1220]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%2012.2.0/
[cc-buster64-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%2013.3.0/
[cc-buster64-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Buster/GCC%2014.2.0/

[nc-buster64-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Buster/GCC%2013.3.0/
[nc-buster64-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Buster/GCC%2014.2.0/


[cc-bullseye64-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2013.3.0/
[cc-bullseye64-1220]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2012.2.0/
[cc-bullseye64-1020]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2010.2.0/
[cc-bullseye64-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bullseye/GCC%2014.2.0/

[nc-bullseye64-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Bullseye/GCC%2013.3.0/
[nc-bullseye64-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Bullseye/GCC%2014.2.0/


[cc-bookworm64-1220]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bookworm/GCC%2012.2.0/
[cc-bookworm64-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bookworm/GCC%2013.3.0/
[cc-bookworm64-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Cross-Compiler%20Toolchains/Bookworm/GCC%2014.2.0/

[nc-bookworm64-1330]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Bookworm/GCC%2013.3.0/
[nc-bookworm64-1420]:https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/Bookworm/GCC%2014.2.0/
