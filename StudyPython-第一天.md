环境的安装

1.下载python
wget https://www.python.org/ftp/python/3.6.3/Python-3.6.3.tar.xz

2.解压编译安装创建链接
tar -vxJf Python-3.6.3.tar.xz
./configure --prefix=/usr/local/python3
make
make install
ln -s /usr/local/python3/bin/python3.6 /usr/bin/python3

3.测试是否安装成功
python3 -V
