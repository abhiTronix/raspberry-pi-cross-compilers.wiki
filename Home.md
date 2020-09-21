<h1 align="center">
  <img alt="Raspberry Pi Toolchains Logo" src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/gcc/GCC.png">
</h1>


# Raspberry Pi GCC Toolchains Docs

This project provides the latest, automated, CI maintained, precompiled Raspberry Pi CPU optimized GCC Cross & Native (ARM & ARM64) Compressed Standalone Toolchains & Build-Scripts, that is fastest to setup and saves you tons of time and thereby helps you to get quickly started with software development with Pi.

&nbsp;

# Toolchains Setup Instructions: 

To avoid Undesired errors & compatibility Issues, strictly follow the steps given below :

### A. Raspberry Pi GCC Native-Compiler ARM Toolchains:

These ARM toolchains can be used directly on any Raspberry Pi 32-bit OSes for compiling programs for it.

* **Stretch:** Used and generate code for Raspbian Stretch OS (Debian Version 9) and equivalent OS only.
* **Buster:** Used and generate code for Raspbian Buster OS (Debian Version 10) and equivalent OS only.
* [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Native-Compiler:-Installation-Instructions)

### B. Raspberry Pi GCC Cross-Compiler ARM Toolchains: 

These ARM toolchains can be used on any Linux Distributions (32-bit/64-bit) for cross-compiling programs for Raspberry Pi 32-bit OSes.

* **Stretch:** Generates programs for Raspbian Stretch OS (Debian Version 9) and equivalent OS only.
* **Buster:** Generates programs for Raspbian Buster OS (Debian Version 10) and equivalent OS only.
* [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Cross-Compiler:-Installation-Instructions)

### C. Bonus Raspberry Pi GCC 64-Bit ARM64 Toolchains:

* This project now provides exclusive 64-bit ARM64 (aka AArch64) Raspberry Pi GCC Toolchains. These ARM64 toolchains can be used to compile programs for any Raspberry Pi 64-Bit OS flavors with 64-bit kernel _(such as [Pi64 by @bamarni](https://github.com/bamarni/pi64))_ .

* **Supported Pi Models:** These toolchains can be used with any Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture that supports 64-Bit execution state. _You can find complete all supported Pi's list [here](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode)_.
 
* **C1. Raspberry Pi GCC 64-Bit Native-Compiler Toolchains:**
  * These ARM64 can be used directly on any Raspberry Pi 64-Bit OS flavors with 64-bit kernel only _(such as [Pi64 by @bamarni](https://github.com/bamarni/pi64))_ for compiling programs for it.
  * [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/64-Bit-Native-Compiler:-Installation-Instructions)

* **C2. Raspberry Pi GCC 64-Bit Cross-Compiler Toolchains:**
  *  These ARM64 can be used on any Linux Distributions (32-bit/64-bit) for cross-compiling programs for any Raspberry Pi 64-Bit OS flavors with 64-bit kernel only _(such as [Pi64 by @bamarni](https://github.com/bamarni/pi64))_.
  * [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/64-Bit-Cross-Compiler:-Installation-Instructions)

### D. Exclusive  Toolchains:

These toolchains are **Beta/Experimental** Toolchains which are built exclusively for testing new _experimental fixes/features/enhancements_ for this project.

* **D1. Raspberry Pi GCC Desktop Toolchains:**
  These toolchains can be used directly on **x86 & x86_64 [Raspberry Pi Desktop OS](https://www.raspberrypi.org/downloads/raspberry-pi-desktop/)** for compiling programs for it.
  * These toolchains support Buster Desktop OS only.  
  * [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/64-Bit-Cross-Compiler:-Installation-Instructions)

&nbsp;

# Toolchains description table:

**Here's a reference table for various CI generated OS targetted precompiled Toolchain Binaries available with this project:**

* **References:**
  * **Host OS:** on which the toolchain is executed/used.
  * **Target OS:** for which the toolchain generates code.

<br>

| Toolchains | Host OS | Target OS | Current Status | Precompiled GCC versions available |
| :---------- | :--------: | :-------: | :--------: | :------------------------: |
| **Raspberry Pi GCC Cross-Compiler Toolchains(Stretch)** | any x64/x86 Linux machine | Raspbian Stretch OS (Debian Version 9) only | Stable/Production | 6.3.0,  9.3.0, 10.2.0 |
| **Raspberry Pi GCC Cross-Compiler Toolchains(Buster)** | any x64/x86 Linux machine | Raspbian Buster OS (Debian Version 10) only | Stable/Production | 8.3.0, 9.3.0, 10.2.0 |
| **Raspberry Pi GCC Native-Compiler Toolchains(Stretch)** | Raspbian Stretch OS (Debian Version 9) only | Raspbian Stretch OS (Debian Version 9) only | Stable/Production | 9.3.0, 10.2.0 |
| **Raspberry Pi GCC Native-Compiler Toolchains(Buster)** | Raspbian Buster OS (Debian Version 10) only | Raspbian Buster OS (Debian Version 10) only | Stable/Production | 9.3.0, 10.2.0 |
| **Raspberry Pi GCC 64-Bit Cross-Compiler Toolchains** | any x64/x86 Linux machine | any x64 Raspberry Pi OS(like Pi64) | Stable/Production | 6.3.0, 8.3.0, 9.3.0, 10.2.0 |
| **Raspberry Pi GCC 64-Bit Native-Compiler Toolchains** | any x64 Raspberry Pi OS(like Pi64) | any x64 Raspbian OS(like Pi64) | Stable/Production | 8.3.0, 9.3.0, 10.2.0 |
| **Exclusive/Experimental Toolchains** |  x86/x86_64 Pi Desktop | x86/x86_64 Pi Desktop | Beta/Experimental | 10.2.0 | 

&nbsp;

# Binary description:

You can easily identify each binary by its name as follows:

<h2 align=center><img alt="Binary Description" title="Toolchain Binaries Description" src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/gcc/gcc-large.png"></h2>

