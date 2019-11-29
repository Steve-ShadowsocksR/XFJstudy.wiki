【libsodium安装-2019.5.31最新版】:
1.yum -y groupinstall "Development Tools"
2.wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.18-stable.tar.gz
3.tar -zxf libsodium-1.0.18-stable.tar.gz
4.cd libsodium-stable
5../configure --prefix=/usr
6.make && make check
7.sudo make install
8.sudo ldconfig
9.cd .. && rm -rf libsodium-${Libsodiumr_ver}.tar.gz && rm -rf libsodium-${Libsodiumr_ver}