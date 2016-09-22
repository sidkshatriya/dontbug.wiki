These instructions are optional and are typically only required if you're using an older Linux distribution.

## Building GDB 7.11.1 from source
If **GDB 7.11.1 is not available** in your package manager then you can easily build it from source:

```bash
# get all the packages needed to build GDB
# (command works only on debian/ubuntu based systems)
$ sudo apt-get build-dep gdb -y
$ cd ~
$ git clone git clone git://sourceware.org/git/binutils-gdb.git
$ cd binutils-gdb
$ git checkout gdb-7.11.1-release
# gdb should be installed in your home directory at ~/gdb
$ ./configure --prefix=~/gdb
$ make && make install
```

## Building PHP from source
You need not build PHP from source but if your package manager does not have PHP 7.0 you might need to.

```bash
# get all the packages needed to build PHP 7.0
# this also installs mysql-client and server, if not already installed
$ sudo apt-get build-dep php7.0 -y
$ cd ~
$ git clone https://github.com/php/php-src.git
$ git checkout PHP-7.0
$ cd php-src
$ ./buildconf
# This configures PHP to be installed in the home directory at ~/php
# This is a basic configuration for development only and not production
# You may need to add more options here. Do NOT remove --enable-debug
$ ./configure --prefix=~/php --enable-mbstring --with-mysqli --with-pdo-mysql --with-zlib --with-gd --with-openssl --enable-debug --with-readline
# This installs php to ~/php and binaries to ~/php/bin (php.ini will be in ~/php/bin)
$ make && make install
# If you'd like to create/inspect the databases you create on mysql through a GUI interface then you should install phpmyadmin also
# Note: This will install system PHP packages, but dontbug will be working with our custom PHP build and not these since you're installing PHP from source
$ sudo apt-get install phpmyadmin
```
