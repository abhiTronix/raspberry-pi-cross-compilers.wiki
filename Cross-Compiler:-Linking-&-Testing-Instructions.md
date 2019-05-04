## Extracting & Linking (Read and Execute Carefully)

### 1. Install Prerequisites:
* **Update your environment:** 
  ```sh
  sudo apt-get update && dist-upgrade
  ```
* **Install Important Packages:**
  ```shell
  sudo apt install build-essential gawk gcc g++ gfortran git texinfo bison
  ```

### 2. Extract & downloaded file:
* **Extract using command:** 
  ```bash
  tar xf <filename e.g cross-gcc-8.3.0-pi_0-1.tar.gz>
  ```
* **then Move extracted folder to its correct location (**i.e. `/opt`**) using command**: 
  ```bash
  sudo mv <extracted folder-name e.g cross-pi-gcc-8.3.0-1> /opt
  ```

<p align="center">
<b> :warning: DO NOT CHANGE EXTRACTED FOLDER NAME FOR BEST COMPATIBILITY! </b> 
</p>

### 4. Properly configure path variables:
*  **Permanently as below (_by adding it to your`.profile`_):**

   ```shell
      echo 'export PATH=/opt/<extracted folder-name e.g cross-pi-gcc-8.3.0-1>/bin:$PATH' >> .profile  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g cross-pi-gcc-8.3.0-1>/lib:$LD_LIBRARY_PATH' >> .profile
      source .profile
   ```
----
###  Note :bulb:: 
Some linux users reported some trouble with configuring path variables(`PATH` and `LD_LIBRARY_PATH`) at `.profile` file and doesn't seems to work for them. ***If you encounter the similar problem, try setting/configure by adding paths to your `.bashrc` file instead as follows:***
```shell
 echo 'export PATH=/opt/<extracted folder-name e.g cross-pi-gcc-8.3.0-1>/bin:$PATH' >> .bashrc
 echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g cross-pi-gcc-8.3.0-1>/lib:$LD_LIBRARY_PATH' >> .bashrc
 source .bashrc
```
----

### 5. An extra step to use Cross-Compiler Binaries with Cmake:
* Enable CMake's implicit directory feature by injecting the following lines into toolchain file: (Refer Issue:[#3](https://github.com/abhiTronix/raspberry-pi-cross-compilers/issues/3#issuecomment-453117354)) 

```cmake
     unset(CMAKE_C_IMPLICIT_INCLUDE_DIRECTORIES)
     unset(CMAKE_CXX_IMPLICIT_INCLUDE_DIRECTORIES)
```

&nbsp; 

## Testing: (Post Linking) 

### Paste these command after installation, to verify your binaries:

   `arm-linux-gnueabihf-gcc --version`
   
   `arm-linux-gnueabihf-g++ --version`
   
   `arm-linux-gnueabihf-gfortran --version`
