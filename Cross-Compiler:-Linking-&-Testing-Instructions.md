# Extracting & Linking (Read and Execute Carefully)

**1. Install Prerequisites:**
   * Update your environment: `sudo apt-get update && dist-upgrade`
   * Install Important Packages: `sudo apt install build-essential gawk gcc g++ gfortran git texinfo bison`

**2. Extract downloaded file:** `tar xf <filename e.g cross-gcc-8.3.0-pi_0-1.tar.gz>`

**3. Move extracted folder to its correct location (ie `/opt`) using cmd**: `sudo mv <extracted folder-name e.g cross-pi-gcc-8.3.0-1> /opt`


<p align="center">
<b>DO NOT CHANGE EXTRACTED FOLDER NAME FOR BEST COMPATIBILITY!</b> 
</p>


**4. Properly configure paths **Permanently** as below (_by adding it to your`.profile`_):**
   ```shell
      echo 'export PATH=/opt/<extracted folder-name e.g cross-pi-gcc-8.3.0-1>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g cross-pi-gcc-8.3.0-1>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
   ```
**5. Extra step to use Cross-Compiler Binaries with Cmake:** Enable CMake's implicit directory feature by injecting the following lines into toolchain file: (Refer Issue:[#3](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/3#issuecomment-453117354)) 

```shell
     unset(CMAKE_C_IMPLICIT_INCLUDE_DIRECTORIES)
     unset(CMAKE_CXX_IMPLICIT_INCLUDE_DIRECTORIES)
```
---

# Testing: (Post Linking) 

   `arm-linux-gnueabihf-gcc --version`
   
   `arm-linux-gnueabihf-g++ --version`
   
   `arm-linux-gnueabihf-gfortran --version`
