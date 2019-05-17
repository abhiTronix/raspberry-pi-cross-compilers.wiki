## Raspberry Pi Native Compiler Toolchain Testing 🔬 

After successful [Native Toolchain Binary installation](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Native-Compiler:-Testing#raspberry-pi-native-compiler-toolchain-testing-), you can easily test/cross-check/verify those binaries as follows:

### Try following commands in your terminal:

**Tip:bulb:: `'Right-Click'` select `'Open image in new tab'` to see the full-size image.**

* **Test GCC Support** with `gcc-9.1.0 --version` command, check if the output is similar as follows:

![native gcc](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/native_gcc.png)
* **Test G++ Support** with `g++-9.1.0 --version` command, check if the output is similar as follows:

![native g++](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/native_g++.png)
* **Test GFORTRAN Support** with `gfortran- --version` command, check if the output is similar as follows:

![native gfortran](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/native_gfortran.png)