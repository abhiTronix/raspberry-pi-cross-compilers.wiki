## Raspberry Pi 64-Bit Native Compiler Toolchain Testing 🔬 

After successful [Native 64-Bit Toolchain Binary installation](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/64-Bit-Native-Compiler:-Installation-Instructions#raspberry-pi-64-bit-native-compiler-toolchain-installation-instructions-), you can easily test/cross-check/verify those binaries as follows:

----

#### :warning:Important Note:
* **These 64-Bit Compiler Toolchain Binaries will work with [Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode) that supports 64-Bit execution state(*You can find all supported Raspberry Pi Models [here](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#the-supported-raspberry-pi-models-are-as-follows)*) and with Raspberry Pi 64-Bit OS flavors(*such as [`Pi64 by @bamarni`](https://github.com/bamarni/pi64)*) installed.**

* **You can verify your system is aarch64 with `uname -a` command, check if the output is similar as follows(*Tested on Pi64*):**

![uname 64](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/native_64_uname.png)

----

### Try following commands in your terminal:

**Tip:bulb:: `'Right-Click'` select `'Open image in new tab'` to see the full-size image.**

* **Test GCC Support** with `gcc-9.1.0 -v` command, check if the output is similar as follows:

![native 64 gcc](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/native_64_gcc.png)
* **Test G++ Support** with `g++-9.1.0 -v` command, check if the output is similar as follows:

![native 64 g++](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/native_64_g++.png)
* **Test GFORTRAN Support** with `gfortran-9.1.0 -v` command, check if the output is similar as follows:

![native 64 gfortran](https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/screenshot/gcc/native_64_gfortran.png)