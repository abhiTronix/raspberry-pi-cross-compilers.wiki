## Raspberry Pi 64-Bit Native Compiler Toolchain Testing 🔬 

After successful [Cross 64-Bit Toolchain Binary installation](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/64-Bit-Cross-Compiler:-Installation-Instructions#raspberry-pi-64-bit-cross-compiler-toolchain-installation-instructions-), you can easily test/cross-check/verify those binaries as follows:

----

#### :warning:Important Note:
* **These 64-Bit Compiler Toolchain Binaries will only compile programs for [Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode) that supports 64-Bit execution state(*You can find all supported Raspberry Pi Models [here](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#the-supported-raspberry-pi-models-are-as-follows)*) and with Raspberry Pi 64-Bit OS flavors(*such as [`Pi64 by @bamarni`](https://github.com/bamarni/pi64)*) installed.**
* **These instructions are exclusively for GCC 64-Bit Cross Compiler version 9.1.0 but will work with all 64-bit compiler versions available with this project.**

----

### Try following commands in your terminal:

**Tip:bulb:: `'Right-Click'` select `'Open image in new tab'` to see the full-size image.**

* **Test GCC Support** with `aarch64-linux-gnu-gcc-9.1.0 -v` command, check if the output is similar as follows:

![cross 64 gcc](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross_64_gcc.png)
* **Test G++ Support** with `aarch64-linux-gnu-g++-9.1.0 -v` command, check if the output is similar as follows:

![cross 64 g++](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross_64_g++.png)
* **Test GFORTRAN Support** with `aarch64-linux-gnu-gfortran -v` command, check if the output is similar as follows:

![cross 64 gfortran](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross_64_gfortran.png)
* **Test GDB Debugger Support** with `aarch64-linux-gnu-gdb -v` command, check if the output is similar as follows:

![cross 64 gfortran](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/cross_64_gdb.png)