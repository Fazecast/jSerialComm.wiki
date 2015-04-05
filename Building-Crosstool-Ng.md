wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.20.0.tar.bz2
tar xjf crosstool-ng-1.20.0.tar.bz2
rm -rf crosstool-ng-1.20.0.tar.bz2
cd crosstool-ng-1.20.0
./configure --prefix=/usr
make
sudo make install

cd ..
mkdir arm-toolchain
cd arm-toolchain
ct-ng arm-unknown-linux-gnueabi
ct-ng build

vim ~/.bash_profile
Add $HOME/x-tools/arm-unknown-linux/gnueabi/bin to PATH variable
Save and quit
