# Toolchain Binaries Reference Tree:

**To get an idea of each Binary, you can check out following reference tree.**

```bash
Raspberry Pi GCC Cross & Native Compilers
.
|-- Bonus\ Raspberry\ Pi\ GCC\ 64-Bit\ Toolchains
|   |-- README.md
|   |-- Raspberry\ Pi\ GCC\ 64-Bit\ Cross-Compiler\ Toolchains
|   |   |-- GCC\ 6.3.0
|   |   |   `-- cross-gcc-6.3.0-pi_64.tar.gz
|   |   |-- GCC\ 8.3.0
|   |   |   `-- cross-gcc-8.3.0-pi_64.tar.gz
|   |   |-- GCC\ 9.1.0
|   |   |   `-- cross-gcc-9.1.0-pi_64.tar.gz
|   |   `-- GCC\ 9.2.0
|   |       `-- cross-gcc-9.2.0-pi_64.tar.gz
|   `-- Raspberry\ Pi\ GCC\ 64-Bit\ Native-Compiler\ Toolchains
|       |-- GCC\ 8.3.0
|       |   `-- native-gcc-8.3.0-pi_64.tar.gz
|       |-- GCC\ 9.1.0
|       |   `-- native-gcc-9.1.0-pi_64.tar.gz
|       `-- GCC\ 9.2.0
|           `-- native-gcc-9.2.0-pi_64.tar.gz
|
|-- Exclusive\ \ Toolchains
|   `-- Raspbian\ Buster\ Cross-Compiler\ Toolchains
|       |-- GCC\ 8.3.0
|       |   |-- Raspberry\ Pi\ 1,\ Zero
|       |   |   `-- cross-gcc-8.3.0-pi_0-1.tar.gz
|       |   |-- Raspberry\ Pi\ 2,\ 3
|       |   |   `-- cross-gcc-8.3.0-pi_2-3.tar.gz
|       |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4
|       |       `-- cross-gcc-8.3.0-pi_3+.tar.gz
|       `-- README.md
|
|-- README.md
|
|-- Raspberry\ Pi\ GCC\ Cross-Compiler\ Toolchains
|   |-- GCC\ 6.3.0
|   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   `-- cross-gcc-6.3.0-pi_0-1.tar.gz
|   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   `-- cross-gcc-6.3.0-pi_2-3.tar.gz
|   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4
|   |       `-- cross-gcc-6.3.0-pi_3+.tar.gz
|   |-- GCC\ 8.3.0
|   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   `-- cross-gcc-8.3.0-pi_0-1.tar.gz
|   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   `-- cross-gcc-8.3.0-pi_2-3.tar.gz
|   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4
|   |       `-- cross-gcc-8.3.0-pi_3+.tar.gz
|   |-- GCC\ 9.1.0
|   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   `-- cross-gcc-9.1.0-pi_0-1.tar.gz
|   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   `-- cross-gcc-9.1.0-pi_2-3.tar.gz
|   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4
|   |       `-- cross-gcc-9.1.0-pi_3+.tar.gz
|   |-- GCC\ 9.2.0
|   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   `-- cross-gcc-9.2.0-pi_0-1.tar.gz
|   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   `-- cross-gcc-9.2.0-pi_2-3.tar.gz
|   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4
|   |       `-- cross-gcc-9.2.0-pi_3+.tar.gz
|   `-- README.md
|
|-- Raspberry\ Pi\ GCC\ Native-Compiler\ Toolchains
|   |-- GCC\ 8.3.0
|   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   `-- native-gcc-8.3.0-pi_0-1.tar.gz
|   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   `-- native-gcc-8.3.0-pi_2-3.tar.gz
|   |   `-- Raspberry\ Pi\ 3A+,\ 3B+
|   |       `-- native-gcc-8.3.0-pi_3+.tar.gz
|   |-- GCC\ 9.1.0
|   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   `-- native-gcc-9.1.0-pi_0-1.tar.gz
|   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   `-- native-gcc-9.1.0-pi_2-3.tar.gz
|   |   `-- Raspberry\ Pi\ 3A+,\ 3B+
|   |       `-- native-gcc-9.1.0-pi_3+.tar.gz
|   |-- GCC\ 9.2.0
|   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   `-- native-gcc-9.2.0-pi_0-1.tar.gz
|   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   `-- native-gcc-9.2.0-pi_2-3.tar.gz
|   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4
|   |       `-- native-gcc-9.2.0-pi_3+.tar.gz
|   `-- README.md
|
`-- Obslete\ Binaries
    |-- GCC\ 7.4.0
    |   |-- Obsolete\ Cross-Compiler\ Toolchains
    |   |   |-- Raspberry\ Pi\ 1,\ Zero
    |   |   |   `-- cross-gcc-7.4.0-pi_0-1.tar.gz
    |   |   |-- Raspberry\ Pi\ 2,\ 3
    |   |   |   `-- cross-gcc-7.4.0-pi_2-3.tar.gz
    |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+
    |   |       `-- cross-gcc-7.4.0-pi_3+.tar.gz
    |   `-- Obsolete\ Native-Compiler\ Toolchains
    |       |-- Raspberry\ Pi\ 1,\ Zero
    |       |   `-- native-gcc-7.4.0-pi_0-1.tar.gz
    |       |-- Raspberry\ Pi\ 2,\ 3
    |       |   `-- native-gcc-7.4.0-pi_2-3.tar.gz
    |       `-- Raspberry\ Pi\ 3A+,\ 3B+
    |           `-- native-gcc-7.4.0-pi_3+.tar.gz
    |-- GCC\ 8.2.0
    |   |-- Obsolete\ Cross-Compiler\ Toolchains
    |   |   |-- Raspberry\ Pi\ 1,\ Zero
    |   |   |   `-- cross-gcc-8.2.0-pi_0-1.tar.gz
    |   |   |-- Raspberry\ Pi\ 2,\ 3
    |   |   |   `-- cross-gcc-8.2.0-pi_2-3.tar.gz
    |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+
    |   |       `-- cross-gcc-8.2.0-pi_3+.tar.gz
    |   `-- Obsolete\ Native-Compiler\ Toolchains
    |       |-- Raspberry\ Pi\ 1,\ Zero
    |       |   `-- native-gcc-8.2.0-pi_0-1.tar.gz
    |       |-- Raspberry\ Pi\ 2,\ 3
    |       |   `-- native-gcc-8.2.0-pi_2-3.tar.gz
    |       `-- Raspberry\ Pi\ 3A+,\ 3B+
    |           `-- native-gcc-8.2.0-pi_3+.tar.gz
    `-- README.md

65 directories, 49 files

```