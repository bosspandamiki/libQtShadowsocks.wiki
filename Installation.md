## Microsoft Windows ##

Pre-built binaries are provided for 64-bit Windows (Requires Vista or later version). The project supports Windows XP but you'll have to build it yourself.

No prebuilt libraries are provided for Windows because of various compilers, Qt and Botan library versions.

## Fedora/Red Hat Enterprise Linux/CentOS ##

Requirement: Latest version of Fedora or Red Hat Enterprise Linux >= 7

You can install this library and the client via [librehat/shadowsocks project in Copr](http://copr.fedoraproject.org/coprs/librehat/shadowsocks/).

## Debian/Ubuntu/Linux Mint/Deepin ##

Requirement: Debian >= 7 or Ubuntu 14.04, 16.04 and later (15.04 and 15.10 are not supported)

For Ubuntu users, please use [PPA](https://code.launchpad.net/~hzwhuang/+archive/ubuntu/ss-qt5).

For Debian and other Debian-based distributions, build deb packages from `stable` branch via commands below:

```bash
sudo apt-get install cmake qtbase5-dev libbotan1.10-dev #skip this part if you've already installed these packages
dpkg-buildpackage -uc -us -b
```

Then install `libqtshadowsocks` and `shadowsocks-libqtshadowsocks` deb packages using command `dpkg -i`.

## Other Operating Systems ##
Check [Compiling](https://github.com/librehat/libQtShadowsocks/wiki/Compiling) page.