In order to cross-compile for ARM, we recommend using the crosstool-ng tool that can be downloaded from [[here|http://crosstool-ng.org]]. Installation of this tool can be achieved via the following commands:

```
cd ~
wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.23.0.tar.bz2
tar xjf crosstool-ng-1.23.0.tar.bz2
rm -rf crosstool-ng-1.23.0.tar.bz2
cd crosstool-ng-1.23.0
./configure --prefix=/usr
make
sudo make install
cd ..
rm -rf crosstool-ng-1.23.0.tar.bz2
```

In order to configure this tool to build for ARM-based architectures, you will need the crosstool-ng configuration files (`jSerialComm32.config`, `jSerialComm32HF.config` and `jSerialComm64.config`) found in the `src/main/c/Linux` sub-directory of this project. For the following instructions, assume that this subdirectory can be found at `{LINUX_SUBDIR}`. Run the following commands from a Linux terminal to build the required toolchains:

```
mkdir arm-build
cd arm-build
ct-ng arm-unknown-linux-gnueabi
cp -f {LINUX_SUBDIR}/jSerialComm32.config .config
ct-ng build
```

```
cp -f {LINUX_SUBDIR}/jSerialComm32HF.config .config
ct-ng build
```

```
ct-ng aarch64-unknown-linux-gnueabi
cp -f {LINUX_SUBDIR}/jSerialComm64.config .config
ct-ng build
cd ..
rm -rf arm-build
```

And finally, add the new toolchains to your path by adding `$HOME/x-tools/arm32-unknown-linux-gnueabi/bin`, `$HOME/x-tools/arm32hf-unknown-linux-gnueabi/bin`, and `$HOME/x-tools/aarch64-unknown-linux-gnueabi/bin` to your `$PATH` variable in the `~/.bash_profile` of `~/.bashrc` file.