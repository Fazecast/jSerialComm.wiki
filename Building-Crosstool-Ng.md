In order to cross-compile for all applicable target architectures, we recommend using the crosstool-ng tool that can be downloaded from [[here|http://crosstool-ng.org]]. Installation of this tool can be achieved via the following commands:

```
cd ~
wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.24.0.tar.bz2
tar xjf crosstool-ng-1.24.0.tar.bz2
rm -rf crosstool-ng-1.24.0.tar.bz2
cd crosstool-ng-1.24.0
./configure --prefix=/usr
make
sudo make install
cd ..
rm -rf crosstool-ng-1.24.0
```

In order to configure this tool to build for Linux-based architectures, you will need the crosstool-ng configuration files (`*.config`) found in the `src/main/c/Linux` sub-directory of this project. For the following instructions, assume that this subdirectory can be found at `{LINUX_SUBDIR}`. Run the following commands from a Linux terminal to build the required toolchains:

```
mkdir build
cd build
cp -f {LINUX_SUBDIR}/jSerialComm32.config .config
ct-ng build
```

```
cp -f {LINUX_SUBDIR}/jSerialComm32HF.config .config
ct-ng build
```

```
cp -f {LINUX_SUBDIR}/jSerialComm64.config .config
ct-ng build
```

```
cp -f {LINUX_SUBDIR}/jSerialCommPPC64LE.config .config
ct-ng build
```

```
cp -f {LINUX_SUBDIR}/jSerialCommx86.config .config
ct-ng build
```

```
cp -f {LINUX_SUBDIR}/jSerialCommx86_64.config .config
ct-ng build
cd ..
rm -rf build
```

Finally, include the new toolchains in your path by adding `$HOME/x-tools/i486-unknown-linux-gnu/bin`, `$HOME/x-tools/x86_64-unknown-linux-gnu/bin`, `$HOME/x-tools/arm-unknown-linux-gnueabi/bin`, `$HOME/x-tools/arm-unknown-linux-gnueabihf/bin`, `$HOME/x-tools/aarch64-unknown-linux-gnu/bin`, and `$HOME/x-tools/powerpc64le-unknown-linux-gnu/bin` to your `$PATH` variable in the `~/.bash_profile` or `~/.bashrc` file.