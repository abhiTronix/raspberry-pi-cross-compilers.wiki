# Toolchain Binaries Reference Tree:

**To get an idea of each toolchain binary on [SourceForge](https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/), you can check out following reference tree:**

```shellsession
Raspberry Pi GCC Toolchains
.
|-- Bonus\ Raspberry\ Pi\ GCC\ 64-Bit\ Toolchains
|   |-- Raspberry\ Pi\ GCC\ 64-Bit\ Cross-Compiler\ Toolchains
|   |   |-- Bookworm
|   |   |   |-- GCC\ 12.2.0
|   |   |   |   `-- cross-gcc-12.2.0-pi_64.tar.gz
|   |   |   |-- GCC\ 13.3.0
|   |   |   |   `-- cross-gcc-13.3.0-pi_64.tar.gz
|   |   |   `-- GCC\ 14.2.0
|   |   |       `-- cross-gcc-14.2.0-pi_64.tar.gz
|   |   |-- Bullseye
|   |   |   |-- GCC\ 10.2.0
|   |   |   |   `-- cross-gcc-10.2.0-pi_64.tar.gz
|   |   |   |-- GCC\ 12.2.0
|   |   |   |   `-- cross-gcc-12.2.0-pi_64.tar.gz
|   |   |   |-- GCC\ 13.3.0
|   |   |   |   `-- cross-gcc-13.3.0-pi_64.tar.gz
|   |   |   `-- GCC\ 14.2.0
|   |   |       `-- cross-gcc-14.2.0-pi_64.tar.gz
|   |   `-- Buster
|   |       |-- GCC\ 10.2.0
|   |       |   `-- cross-gcc-10.2.0-pi_64.tar.gz
|   |       |-- GCC\ 12.2.0
|   |       |   `-- cross-gcc-12.2.0-pi_64.tar.gz
|   |       |-- GCC\ 13.3.0
|   |       |   `-- cross-gcc-13.3.0-pi_64.tar.gz
|   |       |-- GCC\ 14.2.0
|   |       |   `-- cross-gcc-14.2.0-pi_64.tar.gz
|   |       `-- GCC\ 8.3.0
|   |           `-- cross-gcc-8.3.0-pi_64.tar.gz
|   `-- Raspberry\ Pi\ GCC\ 64-Bit\ Native-Compiler\ Toolchains
|       |-- Bookworm
|       |   |-- GCC\ 13.3.0
|       |   |   `-- native-gcc-13.3.0-pi_64.tar.gz
|       |   `-- GCC\ 14.2.0
|       |       `-- native-gcc-14.2.0-pi_64.tar.gz
|       |-- Bullseye
|       |   |-- GCC\ 13.3.0
|       |   |   `-- native-gcc-13.3.0-pi_64.tar.gz
|       |   `-- GCC\ 14.2.0
|       |       `-- native-gcc-14.2.0-pi_64.tar.gz
|       `-- Buster
|           |-- GCC\ 13.3.0
|           |   `-- native-gcc-13.3.0-pi_64.tar.gz
|           `-- GCC\ 14.2.0
|               `-- native-gcc-14.2.0-pi_64.tar.gz
|-- Exclusive-Experimental\ Toolchains
|   `-- Desktop
|       |-- x86
|       |   `-- GCC\ 14.2.0
|       |       `-- desktop-gcc-14.2.0-pi_x86.tar.gz
|       `-- x86_64
|           `-- GCC\ 14.2.0
|               `-- desktop-gcc-14.2.0-pi_x86_64.tar.gz
|-- Raspberry\ Pi\ GCC\ Cross-Compiler\ Toolchains
|   |-- Bookworm
|   |   |-- GCC\ 12.2.0
|   |   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   |   `-- cross-gcc-12.2.0-pi_0-1.tar.gz
|   |   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   |   `-- cross-gcc-12.2.0-pi_2-3.tar.gz
|   |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|   |   |       `-- cross-gcc-12.2.0-pi_3+.tar.gz
|   |   |-- GCC\ 13.3.0
|   |   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   |   `-- cross-gcc-13.3.0-pi_0-1.tar.gz
|   |   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   |   `-- cross-gcc-13.3.0-pi_2-3.tar.gz
|   |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|   |   |       `-- cross-gcc-13.3.0-pi_3+.tar.gz
|   |   `-- GCC\ 14.2.0
|   |       |-- Raspberry\ Pi\ 1,\ Zero
|   |       |   `-- cross-gcc-14.2.0-pi_0-1.tar.gz
|   |       |-- Raspberry\ Pi\ 2,\ 3
|   |       |   `-- cross-gcc-14.2.0-pi_2-3.tar.gz
|   |       `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|   |           `-- cross-gcc-14.2.0-pi_3+.tar.gz
|   |-- Bullseye
|   |   |-- GCC\ 10.2.0
|   |   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   |   `-- cross-gcc-10.2.0-pi_0-1.tar.gz
|   |   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   |   `-- cross-gcc-10.2.0-pi_2-3.tar.gz
|   |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|   |   |       `-- cross-gcc-10.2.0-pi_3+.tar.gz
|   |   |-- GCC\ 12.2.0
|   |   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   |   `-- cross-gcc-12.2.0-pi_0-1.tar.gz
|   |   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   |   `-- cross-gcc-12.2.0-pi_2-3.tar.gz
|   |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|   |   |       `-- cross-gcc-12.2.0-pi_3+.tar.gz
|   |   |-- GCC\ 13.3.0
|   |   |   |-- Raspberry\ Pi\ 1,\ Zero
|   |   |   |   `-- cross-gcc-13.3.0-pi_0-1.tar.gz
|   |   |   |-- Raspberry\ Pi\ 2,\ 3
|   |   |   |   `-- cross-gcc-13.3.0-pi_2-3.tar.gz
|   |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|   |   |       `-- cross-gcc-13.3.0-pi_3+.tar.gz
|   |   `-- GCC\ 14.2.0
|   |       |-- Raspberry\ Pi\ 1,\ Zero
|   |       |   `-- cross-gcc-14.2.0-pi_0-1.tar.gz
|   |       |-- Raspberry\ Pi\ 2,\ 3
|   |       |   `-- cross-gcc-14.2.0-pi_2-3.tar.gz
|   |       `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|   |           `-- cross-gcc-14.2.0-pi_3+.tar.gz
|   `-- Buster
|       |-- GCC\ 10.2.0
|       |   |-- Raspberry\ Pi\ 1,\ Zero
|       |   |   `-- cross-gcc-10.2.0-pi_0-1.tar.gz
|       |   |-- Raspberry\ Pi\ 2,\ 3
|       |   |   `-- cross-gcc-10.2.0-pi_2-3.tar.gz
|       |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|       |       `-- cross-gcc-10.2.0-pi_3+.tar.gz
|       |-- GCC\ 12.2.0
|       |   |-- Raspberry\ Pi\ 1,\ Zero
|       |   |   `-- cross-gcc-12.2.0-pi_0-1.tar.gz
|       |   |-- Raspberry\ Pi\ 2,\ 3
|       |   |   `-- cross-gcc-12.2.0-pi_2-3.tar.gz
|       |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|       |       `-- cross-gcc-12.2.0-pi_3+.tar.gz
|       |-- GCC\ 13.3.0
|       |   |-- Raspberry\ Pi\ 1,\ Zero
|       |   |   `-- cross-gcc-13.3.0-pi_0-1.tar.gz
|       |   |-- Raspberry\ Pi\ 2,\ 3
|       |   |   `-- cross-gcc-13.3.0-pi_2-3.tar.gz
|       |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|       |       `-- cross-gcc-13.3.0-pi_3+.tar.gz
|       |-- GCC\ 14.2.0
|       |   |-- Raspberry\ Pi\ 1,\ Zero
|       |   |   `-- cross-gcc-14.2.0-pi_0-1.tar.gz
|       |   |-- Raspberry\ Pi\ 2,\ 3
|       |   |   `-- cross-gcc-14.2.0-pi_2-3.tar.gz
|       |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|       |       `-- cross-gcc-14.2.0-pi_3+.tar.gz
|       `-- GCC\ 8.3.0
|           |-- Raspberry\ Pi\ 1,\ Zero
|           |   `-- cross-gcc-8.3.0-pi_0-1.tar.gz
|           |-- Raspberry\ Pi\ 2,\ 3
|           |   `-- cross-gcc-8.3.0-pi_2-3.tar.gz
|           `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
|               `-- cross-gcc-8.3.0-pi_3+.tar.gz
`-- Raspberry\ Pi\ GCC\ Native-Compiler\ Toolchains
    |-- Bookworm
    |   |-- GCC\ 13.3.0
    |   |   |-- Raspberry\ Pi\ 1,\ Zero
    |   |   |   `-- native-gcc-13.3.0-pi_0-1.tar.gz
    |   |   |-- Raspberry\ Pi\ 2,\ 3
    |   |   |   `-- native-gcc-13.3.0-pi_2-3.tar.gz
    |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
    |   |       `-- native-gcc-13.3.0-pi_3+.tar.gz
    |   `-- GCC\ 14.2.0
    |       |-- Raspberry\ Pi\ 1,\ Zero
    |       |   `-- native-gcc-14.2.0-pi_0-1.tar.gz
    |       |-- Raspberry\ Pi\ 2,\ 3
    |       |   `-- native-gcc-14.2.0-pi_2-3.tar.gz
    |       `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
    |           `-- native-gcc-14.2.0-pi_3+.tar.gz
    |-- Bullseye
    |   |-- GCC\ 13.3.0
    |   |   |-- Raspberry\ Pi\ 1,\ Zero
    |   |   |   `-- native-gcc-13.3.0-pi_0-1.tar.gz
    |   |   |-- Raspberry\ Pi\ 2,\ 3
    |   |   |   `-- native-gcc-13.3.0-pi_2-3.tar.gz
    |   |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
    |   |       `-- native-gcc-13.3.0-pi_3+.tar.gz
    |   `-- GCC\ 14.2.0
    |       |-- Raspberry\ Pi\ 1,\ Zero
    |       |   `-- native-gcc-14.2.0-pi_0-1.tar.gz
    |       |-- Raspberry\ Pi\ 2,\ 3
    |       |   `-- native-gcc-14.2.0-pi_2-3.tar.gz
    |       `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
    |           `-- native-gcc-14.2.0-pi_3+.tar.gz
    `-- Buster
        |-- GCC\ 13.3.0
        |   |-- Raspberry\ Pi\ 1,\ Zero
        |   |   `-- native-gcc-13.3.0-pi_0-1.tar.gz
        |   |-- Raspberry\ Pi\ 2,\ 3
        |   |   `-- native-gcc-13.3.0-pi_2-3.tar.gz
        |   `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
        |       `-- native-gcc-13.3.0-pi_3+.tar.gz
        `-- GCC\ 14.2.0
            |-- Raspberry\ Pi\ 1,\ Zero
            |   `-- native-gcc-14.2.0-pi_0-1.tar.gz
            |-- Raspberry\ Pi\ 2,\ 3
            |   `-- native-gcc-14.2.0-pi_2-3.tar.gz
            `-- Raspberry\ Pi\ 3A+,\ 3B+,\ 4,\ 5
                `-- native-gcc-14.2.0-pi_3+.tar.gz

113 directories, 74 files
```