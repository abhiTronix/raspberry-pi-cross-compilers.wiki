# Extracting & Linking (Read and Execute Carefully)

### These instructions are exclusively for Native GCC version 8.3.0 but will work with all versions available with this repository. Just change the version to your downloaded binary version (e.g 8.2.0 | 7.4.0)
    

### 1. Install Prerequisites:

   * Update your environment: `sudo apt-get update && dist-upgrade`
   * Install Important Packages(_including default gcc_): `sudo apt install build-essential gawk gcc g++ gfortran git texinfo bison`

### 2. Extract downloaded file:

```bash
tar xf <filename e.g native-gcc-8.3.0-pi_0-1.tar.gz>
```

### 3. Move extracted folder:

**Move to its correct location (ie `/opt`) using cmd:** `sudo mv <extracted folder-name e.g native-pi-gcc-8.3.0-1> /opt`

<h3>
<p align="center">
<b>:warning: DO NOT CHANGE EXTRACTED FOLDER NAME FOR BEST COMPATIBILITY! :warning:</b> 
</p>
<h3>

### 4. Properly configure paths:
  * **Permanently as below** (_by adding it to your`.profile`_): 
      ```shell
      echo 'export PATH=/opt/<extracted folder-name e.g native-pi-gcc-8.3.0-1>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-8.3.0-1>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
      ```
   * **Temporarily as below** (_will get deleted after Pi shutdown/restarted_):
     ```shell
     export PATH=/opt/<extracted folder-name e.g native-pi-gcc-8.3.0-1>/bin:$PATH
     export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-8.3.0-1>/lib:$LD_LIBRARY_PATH
     ```
### 5. Manage Important Links as below:
```shell
   sudo ln -s /usr/include/arm-linux-gnueabihf/sys /usr/include/sys   
   sudo ln -s /usr/include/arm-linux-gnueabihf/bits /usr/include/bits   
   sudo ln -s /usr/include/arm-linux-gnueabihf/gnu /usr/include/gnu   
   sudo ln -s /usr/include/arm-linux-gnueabihf/asm /usr/include/asm   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crti.o /usr/lib/crti.o   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crt1.o /usr/lib/crt1.o   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crtn.o /usr/lib/crtn.o 

```
### 6. Extra Step: 
**To use these binaries temporarily as your default native GCC Compiler at the time of compilation:** (_For more info. refer [#16](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/16), thanks [@krcroft](https://github.com/krcroft)_)
   ```shell
   export AR="gcc-ar-8.3.0"
   export CC="gcc-8.3.0"
   export CXX="g++-8.3.0"
   export CPP="cpp-8.3.0"
   export FC="gfortran-8.3.0"
   export RANLIB="gcc-ranlib-8.3.0"
   export LD="$CXX"
   ```
**Further, To enable Link-time-optimization (LTO):**
   ```shell
   GCCPATH="/opt/<extracted folder-name e.g native-pi-gcc-8.3.0-1>/libexec/gcc/arm-linux-gnueabihf/8.3.0"
   export ARFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   export RANLIBFLAGS="--plugin $GCCPATH/liblto_plugin.so"
   ```
**NOTE: :bulb:** _LTO also needs g++ to be the linker, and it can be enabled at compile-time by setting `-flto=$(nproc)` and `-fno-fat-lto-objects` flags in CFLAGS, CXXFLAGS, and LDFLAGS respectively._


&nbsp; 


# Testing: (Post Linking) 

### Try these command in your terminal, to verify your binaries:

   `gcc-8.3.0 --version`
   
   `g++-8.3.0 --version`
   
   `gfortran-8.3.0 --version`

***
