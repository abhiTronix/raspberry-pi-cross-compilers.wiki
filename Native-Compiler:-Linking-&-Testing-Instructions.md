# Extracting & Linking (Read and Execute Carefully)

1. Install Prerequisites:
   * Update your environment: `sudo apt-get update && dist-upgrade`
   *    Install Important Packages(_including default gcc_): `sudo apt install build-essential gawk gcc g++ gfortran git texinfo bison`

2. Extract downloaded file: `tar xf <filename e.g native-gcc-8.3.0-pi_0-1.tar.gz>`

3. Move extracted folder to its correct location (ie `/opt`) using cmd: `sudo mv <extracted folder-name e.g native-pi-gcc-8.3.0-1> /opt`

### DO NOT CHANGE EXTRACTED FOLDER NAME FOR BEST COMPATIBILITY! 

4. Properly configure paths **Permanently** as below (_by adding it to your`.bashrc`_): 
   ```
      echo 'export PATH=/opt/<extracted folder-name e.g native-pi-gcc-8.3.0-1>/bin:$PATH' >> .bashrc  
      echo 'export LD_LIBRARY_PATH=/opt/<extracted folder-name e.g native-pi-gcc-8.3.0-1>/lib:$LD_LIBRARY_PATH' >> .bashrc
      source .bashrc
   ```
5. Manage Important Links as below:
   ```
   sudo ln -s /usr/include/arm-linux-gnueabihf/sys /usr/include/sys   
   sudo ln -s /usr/include/arm-linux-gnueabihf/bits /usr/include/bits   
   sudo ln -s /usr/include/arm-linux-gnueabihf/gnu /usr/include/gnu   
   sudo ln -s /usr/include/arm-linux-gnueabihf/asm /usr/include/asm   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crti.o /usr/lib/crti.o   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crt1.o /usr/lib/crt1.o   
   sudo ln -s /usr/lib/arm-linux-gnueabihf/crtn.o /usr/lib/crtn.o 

   ```
---

# Testing: (Post Linking) 

   `gcc-8.3.0 --version`
   
   `g++-8.3.0 --version`
   
   `gfortran-8.3.0 --version`
