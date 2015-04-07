In order to cross-compile for ARM, we recommend using the crosstool-ng tool that can be downloaded from [[here|http://crosstool-ng.org]]. Installation of this tool can be achieved via the following commands:

```
cd ~
wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.20.0.tar.bz2
tar xjf crosstool-ng-1.20.0.tar.bz2
rm -rf crosstool-ng-1.20.0.tar.bz2
cd crosstool-ng-1.20.0
./configure --prefix=/usr
make
sudo make install
cd ..
rm -rf crosstool-ng-1.20.0
```

In order to configure this tool to build for ARM-based architectures, run the following commands from a Linux terminal to build the four required toolchains:

```
mkdir armhf-unknown-linux-gnueabi
cd armhf-unknown-linux-gnueabi
ct-ng arm-unknown-linux-gnueabi
ct-ng menuconfig:
    - Disable compilers: gcj, fortran
    - Target: suffix=hf
    - Target: float=hardware
ct-ng build
```

```
cd ..
mkdir armsf-unknown-linux-gnueabi
cd armsf-unknown-linux-gnueabi
ct-ng arm-unknown-linux-gnueabi
ct-ng menuconfig:
    - Disable compilers: gcj, fortran
    - Target: suffix=sf
    - Target: float=softfp
ct-ng build
```

```
cd ..
mkdir armsoft-unknown-linux-gnueabi
cd armsoft-unknown-linux-gnueabi
ct-ng arm-unknown-linux-gnueabi
ct-ng menuconfig:
    - Disable compilers: gcj, fortran
    - Target: suffix=soft
    - Target: float=soft
ct-ng build
```

```
cd ..
mkdir arm64-unknown-linux-gnueabi
cd arm64-unknown-linux-gnueabi
ct-ng arm-unknown-linux-gnueabi
ct-ng menuconfig:
    - Disable compilers: gcj, fortran
    - Target: suffix=64
    - Target: bits=64
ct-ng build
```

And finally, add the new toolchains to your path by adding `$HOME/x-tools/armsf-unknown-linux-gnueabi/bin`, `$HOME/x-tools/armhf-unknown-linux-gnueabi/bin`, `$HOME/x-tools/armsoft-unknown-linux-gnueabi/bin`, and `$HOME/x-tools/arm64-unknown-linux-gnueabi/bin` to your `$PATH` variable in the `~/.bash_profile` file.
