# Raspberry Pi 64-Bit ARM64 Native Compiler Toolchain Installation Instructions 📑 

----

#### :warning:Important Note:
* **These 64-Bit Compiler Toolchain Binaries will work with [Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode) that supports 64-Bit execution state(*You can find all supported Raspberry Pi Models [here](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#the-supported-raspberry-pi-models-are-as-follows)*) and with Raspberry Pi 64-Bit OS flavors(*such as [`Pi64 by @bamarni`](https://github.com/bamarni/pi64)*) installed.**
* **These instructions are exclusively for GCC 64-Bit Cross Compiler version 9.1.0 but will work with all 64-bit compiler versions available with this project.**

----

### A. Prerequisites:
* **Update your environment:** 
  ```sh
  sudo apt-get update && dist-upgrade
  ```
* **Install Important Packages(_including default gcc_):**

  ```shell
  sudo apt-get install build-essential gawk gcc g++ gfortran git texinfo bison libncurses-dev
  ```

### B. Download Binary:
* **Visting download page on Browser:** You can easily visit downloading page and find suitable cross-binaries for your Machine. Click Link given below:
<h3 align=center><a href="https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/">
<img alt="Download Raspberry-pi-cross-compilers" src="https://a.fsdn.com/con/app/sf-download-button" height="40%"/></a></h3>

* **Through Terminal:** You can also download files directly from your terminal with **`wget`** as follows:
  ```bash
  wget 'https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Bonus%20Raspberry%20Pi%20GCC%2064-Bit%20Toolchains/Raspberry%20Pi%20GCC%2064-Bit%20Native-Compiler%20Toolchains/GCC%209.1.0/native-gcc-9.1.0-pi_64.tar.gz'
  ```


### C. Extracting and Configuring Binary:
* **Extraction:** Extract using **`tar`** terminal command as follows:

  ```bash
  tar xf <filename e.g native-gcc-9.1.0-pi_64.tar.gz>
  ```
* **Configuring:** Move extracted folder to its correct location (**i.e. `/opt`**) by using following command: 
  <h3 align="center">:warning: DO NOT CHANGE EXTRACTED FOLDER NAME FOR BEST COMPATIBILITY!</h3>

  ```bash
  sudo mv <extracted folder-name e.g native-pi-gcc-9.1.0-2> /opt
  ```

### D. Linking:

* **Properly link Path/Environment Variables as follows:**

   * **Permanently** (_by appending variables it to your`.profile`_): 
      ```shell
      echo 'export PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.1.0-2>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.1.0-2>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
      ```
  * **Temporarily** (_will get deleted after Pi shutdown/restarted_):
     ```shell
     export PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.1.0-2>/bin:$PATH
     export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-9.1.0-2>/lib:$LD_LIBRARY_PATH
     ```
* **Finally manage Important Links as follows:**
  ```shell
   sudo ln -s /usr/include/arm-linux-gnueabihf/sys /usr/include/sys   
   sudo ln -s /usr/include/arm-linux-gnueabihf/bits /usr/include/bits   
   sudo ln -s /usr/include/arm-linux-gnueabihf/gnu /usr/include/gnu   
   sudo ln -s /usr/include/arm-linux-gnueabihf/asm /usr/include/asm   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crti.o /usr/lib/crti.o   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crt1.o /usr/lib/crt1.o   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crtn.o /usr/lib/crtn.o 

  ```  
### E. Bonus: 
* **Extra Step to use these binaries(temporarily) as your default native GCC Compiler(*instead of default GCC `6.3.0`*) at the time of compilation:** *(_For more info. refer [#16](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/16), thanks [@krcroft](https://github.com/krcroft)_)*
   ```shell
   export AR="gcc-ar-9.1.0"
   export CC="gcc-9.1.0"
   export CXX="g++-9.1.0"
   export CPP="cpp-9.1.0"
   export FC="gfortran-9.1.0"
   export RANLIB="gcc-ranlib-9.1.0"
   export LD="$CXX"
   ```
* **Further, To enable Link-time-optimization (LTO):**
   ```shell
   GCCPATH="/opt/<extracted folder-name e.g native-pi-gcc-9.1.0-2>/libexec/gcc/arm-linux-gnueabihf/9.1.0"
   export ARFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   export RANLIBFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   ```
  ---

  **NOTE: :bulb:** _LTO also needs g++ to be the linker, and it can be enabled at compile-time by setting `-flto=$(nproc)` and `-fno-fat-lto-objects` flags in CFLAGS, CXXFLAGS, and LDFLAGS respectively._

  ---