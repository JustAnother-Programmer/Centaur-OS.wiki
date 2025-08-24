# Intro
This guide will explain the process of compiling Centaur OS from source. This is useful for people who wish to make changes before running the OS or for developers looking to contribute to the OS.

This guide and the resources discussed assume you following this process on Linux.

# Prerequisites
Here is a list of all of the packages required for following this guide.
## Packages:
* nasm
* build-essential
* bison
* flex
* libgmp3-dev
* libmpc-dev
* libmpfr-dev
* texinfo
* libisl-dev

# Compiling GCC cross-compiler
To begin the build process for Centaur OS you will need a cross-compiler. In this guide we will cover compiling GCC and binutils.

1. Download the source code for [GCC](https://ftp.gnu.org/gnu/gcc/) and [Binutils](https://ftp.gnu.org/gnu/binutils/). The latest version should work fine. I will update this page if something changes and a specific version is required.

2. Create a 'src' folder in your home directory and extract both the GCC and binutils source into this folder. Inside the 'src' folder you should now have the GCC-x.y.z and binutils-x.y.z folders where x.y.z is the version number you downloaded.

3. Export the path variables to tell make where we want to put our new compiler.

```bash
export PREFIX="$HOME/opt/cross"
export TARGET=i686-elf
export PATH="$PREFIX/bin:$PATH"
```

4. Build binutils by following the below commands. Replace x.y.z with the version number you downloaded.

```bash
cd $HOME/src

mkdir build-binutils
cd build-binutils
../binutils-x.y.z/configure --target=$TARGET --prefix="$PREFIX" --with-sysroot --disable-nls --disable-werror
make
make install
```

5. Build GCC. Replace x.y.z with the version number you downloaded. 

```bash
cd $HOME/src

# The $PREFIX/bin dir _must_ be in the PATH. We did that above.
which -- $TARGET-as || echo $TARGET-as is not in the PATH

mkdir build-gcc
cd build-gcc
../gcc-x.y.z/configure --target=$TARGET --prefix="$PREFIX" --disable-nls --enable-languages=c,c++ --without-headers --disable-hosted-libstdcxx
make all-gcc
make all-target-libgcc
make all-target-libstdc++-v3
make install-gcc
make install-target-libgcc
make install-target-libstdc++-v3
```

6. Once the build process has finished you should now have a working cross-compiler that you can use to build Centaur OS. You can check this by running the below command:

```bash
$HOME/opt/cross/bin/$TARGET-gcc --version
```

_The process for creating the cross-compiler is from [The OS Dev wiki](https://wiki.osdev.org/GCC_Cross-Compiler)_

# Building the OS
Now we have a functional cross-compiler we can build the operating system.

1. Begin by downloading the source from github.
2. Once you have the source for the OS we need to create a location in **mnt** to load data into the OS filesystem. To do this, run the below command:
```bash
sudo mkdir /mnt/d
```
3. Now we are ready to run the build script, this script will handle running all the necessary make commands and creation of the needed directories to output the built items to. To do this, mark the **build.sh** script executable as a program and run the below command while inside the Centaur OS directory:
```bash
./build.sh
```