## Raspberry Pi Cross Compiler Toolchain Testing 🔬 

After successful [Cross Toolchain Binary installation](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Cross-Compiler:-Installation-Instructions#raspberry-pi-cross-compiler-toolchain-installation-instruction-), you can easily test/cross-check/verify those binaries as follows:

----

**Note::bulb: These instructions are exclusively for GCC Cross Compiler version 9.1.0 but will work with all compiler versions available with this project.**

----

### Try following commands in your terminal:

**Tip:bulb:: `'Right-Click'` select `'Open image in new tab'` to see the full-size image.**

* **Test GCC Support** with `arm-linux-gnueabihf-gcc -v` command, check if the output is similar as follows:

![cross gcc](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross-gcc.png)
* **Test G++ Support** with `arm-linux-gnueabihf-g++ -v` command, check if the output is similar as follows:

![cross g++](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross-g++.png)
* **Test GFORTRAN Support** with `arm-linux-gnueabihf-gfortran -v` command, check if the output is similar as follows:

![cross gfortran](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross-gfortran.png)
* **Test GDB Debugger Support** with `arm-linux-gnueabihf-gdb -v` command, check if the output is similar as follows:

![cross gfortran](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross-gdb.png)