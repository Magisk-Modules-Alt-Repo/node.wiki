[mkshrc]: https://github.com/Magisk-Modules-Alt-Repo/mkshrc
[gcc]: https://github.com/Googlers-Repo/extra/releases/tag/gcc-android-10.2.0
[nodejs]: https://github.com/Magisk-Modules-Alt-Repo/node
[foxmmm]: https://github.com/Fox2Code/FoxMagiskModuleManager/releases

Requirements:

- [Systemless Mkshrc][mkshrc]
- [Node.js for Android][nodejs]
- [GCC for Android][gcc]
- [Yarn][nodejs] (not npm)
- Python

## Install Systemless Mkshrc and Node.js

Install [Fox's Magisk Module Manager][foxmmm] and search up for `Systemless Mkshrc` and `Node.js` and install these

> Note: [Systemless Mkshrc][mkshrc] should installed first

## Install GCC for Android

```shell
curl -sL https://github.com/Googlers-Repo/extra/releases/download/gcc-android-10.2.0/gcc-installer_mkshrc_1.2.2.sh | sh
```

> This script requires [Systemless Mkshrc][mkshrc] above 1.2.2. If not, some logs might be incorrectly displayed.

## Install Python and symlinking

Run this as Termux user:
```shell
# I recommend Python 3.11 which works with GCC 10.2.0 
pkg install python
```

...and this as root user
```shell
ln -s /data/data/com.termux/files/usr/bin/python $PREFIX/bin/python
```

## Install code-server
```shell
yarn global add code-server --unsafe-perm
```

It also requires some patches... these should you run as root
```shell

```