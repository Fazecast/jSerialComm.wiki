In order to build for the Solaris Operating System, you will need one Linux-based cross-compiler for the x86_64 hardware architecture and one for all Sparc-based architectures. This page will provide instructions on how to create the required cross-compilers using a Linux distribution as the host.

Before starting, you will need to obtain the Solaris system header files for both architectures, either from [[here|http://fazecast.github.io/jSerialComm/external/SolarisSystemHeaders.tgz]] or from the Solaris 10 Installation DVDs. You will also need to obtain a copy of [[GCC v7.3.0|https://ftp.gnu.org/gnu/gcc/gcc-7.3.0/gcc-7.3.0.tar.gz]] and [[Binutils v.2.30.0|https://ftp.gnu.org/gnu/binutils/binutils-2.30.tar.gz]]. Once these items have been acquired, place them in a directory called `~/buildcc`, and prepare your host system to build the cross-compilers by issuing the following commands:

```
mkdir ~/x-tools && cd ~/x-tools
tar xvhf ../buildcc/SolarisSystemHeaders.tgz
cd ~/buildcc
```

_Please Note: If you are obtaining the Solaris system headers directly from the Solaris Installation DVDs instead of the provided tarball, you will need to manually extract the contents of `SUNWhea` and `SUNWarc` to `~/x-tools/$TARGET/sysroot` for both architectures, where `$TARGET` is one of either `x86_64-sun-solaris2.10` or `sparc-sun-solaris2.10`. Additionally, you will need to extract the various versions of `libc.so.1` from `SUNWcslr` to `~/x-tools/$TARGET/sysroot/lib` and create symlinks to them as `libc.so` in `~/x-tools/$TARGET/sysroot/usr/lib`._

Once your host build system has been set up, prepare to build the x86_64 Solaris cross-compiler by issuing the following commands in order:

```
export TARGET=x86_64-sun-solaris2.10
export PREFIX="$HOME/x-tools/$TARGET"
export SYSROOT="$PREFIX/sysroot"
export PATH="$PREFIX/bin:$PATH"
```

First, build the binutils package from source via the following commands:

```
mkdir build-binutils && cd build-binutils
../binutils-2.30.0/configure --prefix="$PREFIX" --target="$TARGET" --with-sysroot="$SYSROOT" --disable-nls --disable-werror
make && make install
cd .. && rm -rf build-binutils
```

Next, build the GCC cross-compiler by issuing the following:

```
mkdir build-gcc && cd build-gcc
../gcc-7.3.0/configure --prefix="$PREFIX" --target="$TARGET" --with-sysroot="$SYSROOT" --disable-nls --enable-languages=c --with-gnu-as --with-gnu-ld
make all-gcc all-target-libgcc
make install-gcc install-target-libgcc
cd .. && rm -rf build-gcc
```

Repeat the previous steps to build the Solaris cross-compiler for the Sparc system architecture, like so:

```
export TARGET=sparc-sun-solaris2.10
export PREFIX="$HOME/x-tools/$TARGET"
export SYSROOT="$PREFIX/sysroot"
export PATH="$PREFIX/bin:$PATH"
```

Continue by building the binutils package followed by GCC. At this point, you should have both working cross-compilers installed to `~/x-tools/$TARGET/bin`. Add the new toolchains to your path by adding `$HOME/x-tools/x86_64-sun-solaris2.10/bin` and `$HOME/x-tools/sparc-sun-solaris2.10/bin` to your $PATH variable in the` ~/.bash_profile` or `~/.bashrc` file.