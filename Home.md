<h1 align="center">
  <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/logo/GCCz2.jpg" alt="Logo"/>
</h1>


# Raspberry Pi Pre-Built GCC Toolchains Docs
_This project contains Up-To-Date PreBuilt Raspberry pi optimized GCC Cross & Native Compilers Standalone ARM/ARM64 Toolchains that can save you tons of time and energy(no compiling and error handling required whatsoever) & thereby helps you get quickly started with Raspberry Pi software development._

&nbsp;

# Toolchains Installation Instructions: 

To avoid Undesired errors & compatibility Issues, strictly follow the steps given below :

### A. Native-Compiler ARM  Toolchains:
* These toolchains can be used on **Raspbian Stretch OS (Debian Version 9)** and equivalent OS only.
* [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Native-Compiler:-Installation-Instructions)

### B. Cross-Compiler ARM Toolchains: 

* These toolchains can be used on any Linux Distributions(32-bit/64-bit) for cross-compiling programs for **Raspbian Stretch OS (Debian Version 9)** and equivalent OS only.
* [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Cross-Compiler:-Installation-Instructions)

### C. 64-Bit GCC ARM64 Toolchains:

* This project now provides exclusive 64-bit ARM64 (aka AArch64) Raspberry Pi GCC Toolchains. These toolchains can be used with any [ARM64 (*aka AArch64*) supported Raspberry Pi Models/Versions with `ARMV8-A` CPU Architecture](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Supported-Raspberry-Pi-Models-with-ARMV8A-Architecture#armv8-a-64-bit-mode) that supports 64-Bit execution state AND with any Raspberry Pi 64-Bit OS flavor(*such as [`Pi64 by @bamarni`](https://github.com/bamarni/pi64)*) installed.
 
* **Native-Compiler ARM64 Toolchains:**
  *  These toolchains can be used on any Raspberry Pi 64-Bit OS flavor(*such as [`Pi64 by @bamarni`](https://github.com/bamarni/pi64)*) only.
  * [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/64-Bit-Native-Compiler:-Installation-Instructions)

* **Cross-Compiler ARM64 Toolchains:**
  *  These toolchains can be used on any Linux Distributions(32-bit/64-bit) for cross-compiling programs for any Raspberry Pi 64-Bit OS flavor(*such as [`Pi64 by @bamarni`](https://github.com/bamarni/pi64)*).
  * [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/64-Bit-Cross-Compiler:-Installation-Instructions)

### D. Exclusive  Toolchains:
* These toolchains are Beta/Experimental Toolchains which are built exclusively for testing new experimental features/enhancements for this project.
* **Current Status:** currently this project provides exclusive **Raspbian Buster OS (Debian Version 10) Cross-Compiler Toolchains with following settings:** 
  * GCC - 8.3.0
  * Binutils - 2.31.1
  * Glibc - 2.28
  * GDB - 8.3
  * Target OS - Raspbian Buster OS
  * Host OS - any Linux x64/x86 machine
  * Target Machine - Raspberry Pi Zero/W/WH and Raspberry Pi 1,2,3,4 Model A/B/A+/B+
* [**Toolchain Setup Guide >>**](https://github.com/abhiTronix/raspberry-pi-cross-compilers/wiki/Cross-Compiler:-Installation-Instructions)

### E. Obsolete  Toolchains:
* These toolchains are no longer supported, but you can them in your project at your own risk.


&nbsp;

# Toolchains description table:

Here's a reference table for various available Toolchains in this project targeting specific OS only:

**Reference:**
* **Host OS:** on which the toolchain is executed/used.
* **Target OS:** for which the toolchain generates code.


| Toolchains | Host OS | Target OS | Status | GCC versions available |
|----------|--------|-------|--------|------|
| **Cross-Compiler Toolchains** | any x64/x86 Linux machine | Raspbian Stretch OS (Debian Version 9) only | Stable/Production | 6.3.0, 8.3.0, 9.1.0, 9.2.0 |
| **Native Compiler Toolchains** | Raspbian Stretch OS (Debian Version 9) only | Raspbian Stretch OS (Debian Version 9) only | Stable/Production | 8.3.0, 9.1.0, 9.2.0 |
| **64-bit Cross-Compiler Toolchains** | any x64/x86 Linux machine | any x64 Raspberry Pi OS(like Pi64) | Stable/Production | 6.3.0, 8.3.0, 9.1.0, 9.2.0 |
| **64-bit Native-Compiler Toolchains** | any x64 Raspberry Pi OS(like Pi64) | any x64 Raspbian OS(like Pi64) | Stable/Production | 8.3.0, 9.1.0, 9.2.0 |
| **Exclusive Toolchains  (Cross-Compiler)** |  any x64/x86 Linux machine | Raspbian Buster OS (Debian Version 10) only | Beta/Testing/Experimental | 8.3.0 |  
| **Obsolete Compiler Toolchains** | Not supported | Not supported | No longer supported | 7.4.0, 8.2.0 |

&nbsp;

# Binary description:

You can easily identify each binary by its name as follows:

<h2 align="center">
  <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/gcc2.jpg" alt="binaries"/>
</h2>
