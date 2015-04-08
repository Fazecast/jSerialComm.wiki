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

In order to configure this tool to build for ARM-based architectures, you will need the crosstool-ng configuration file (`jSerialComm.config`) found in the `src/main/cpp/Linux` sub-directory of this project. For the following instructions, assume that this subdirectory can be found at `{LINUX_SUBDIR}`. Run the following commands from a Linux terminal to build the required toolchain:

```
mkdir arm-build
cd arm-build
ct-ng arm-unknown-linux-gnueabi
cp -f {LINUX_SUBDIR}/jSerialComm.config .config
ct-ng build
cd ..
rm -rf arm-build
```

And finally, add the new toolchain to your path by adding `$HOME/x-tools/arm32-unknown-linux-gnueabi/bin` to your `$PATH` variable in the `~/.bash_profile` file.