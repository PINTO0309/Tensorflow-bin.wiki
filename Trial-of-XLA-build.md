
```bash
bazel build \
--explain=verbose_explanations.txt \
--verbose_explanations \
--verbose_failures \
--subcommands=pretty_print \
--config=opt \
--config=v2 \
//tensorflow/tools/pip_package:build_pip_package
```

**rc0 for stretch**  
```
sudo nano /etc/apt/sources.list

# Add_the_following_line
deb http://raspbian.raspberrypi.org/raspbian/ buster main contrib non-free rpi

sudo apt-get update
sudo apt-get install -y g++-8 zlib1g-dev glibc-source

sudo nano /etc/apt/sources.list

# Delete_the_following_line
#deb http://raspbian.raspberrypi.org/raspbian/ buster main contrib non-free rpi

cd /usr/bin
sudo rm gcc g++
sudo ln -s gcc-8 gcc
sudo ln -s g++-8 g++
```

**1.14.0 + xla + gcc7.4**  
https://nextremer-nbo.blogspot.com/2018/09/fedora28gcc73.html?m=1  
https://qiita.com/qiitamatumoto/items/c2de3f976b86f21ce2a6  
https://qiita.com/liveralmask/items/6ed4a98ebb3bf6b7f707  
```bash
$ cd ~
$ sudo apt-get install texinfo texi2html flex
$ wget http://ftp.tsukuba.wide.ad.jp/software/gcc/releases/gcc-7.4.0/gcc-7.4.0.tar.gz
$ tar xvf gcc-7.4.0.tar.gz
$ cd gcc-7.4.0

$ ./contrib/download_prerequisites
$ mkdir build
$ cd build
$ ../configure \
--disable-bootstrap \
--enable-languages=c,c++ \
--prefix=/home/pi/gcc/7.4 \
--enable-shared \
--enable-threads=posix \
--enable-checking=release \
--disable-multilib \
--with-system-zlib \
--enable-__cxa_atexit \
--disable-libunwind-exceptions \
--enable-gnu-unique-object \
--enable-linker-build-id \
--with-gcc-major-version-only \
--with-linker-hash-style=gnu \
--enable-plugin \
--enable-initfini-array \
--with-isl \
--enable-libmpx \
--enable-gnu-indirect-function
$ make -j4
$ make install

$ /home/pi/gcc/7.4/bin/gcc -dumpspecs > specs
$ sudo nano specs

*link_libgcc:
%{!static:%{!static-libgcc:-rpath /home/pi/gcc/7.4/lib64/}} %D

$ cp specs /home/pi/gcc/7.4/lib/gcc/x86_64-redhat-linux/7/
```

```bash
$ cd ~
$ sudo apt-get install texinfo texi2html flex
$ wget https://ftp.gnu.org/gnu/gcc/gcc-5.5.0/gcc-5.5.0.tar.gz
$ tar xvf gcc-5.5.0.tar.gz
$ cd gcc-5.5.0

$ ./contrib/download_prerequisites
$ mkdir build
$ cd build
$ ../configure \
--disable-bootstrap \
--enable-languages=c,c++ \
--prefix=/home/pi/gcc/5.5 \
--enable-shared \
--enable-threads=posix \
--enable-checking=release \
--disable-multilib \
--with-system-zlib \
--enable-__cxa_atexit \
--disable-libunwind-exceptions \
--enable-gnu-unique-object \
--enable-linker-build-id \
--with-gcc-major-version-only \
--with-linker-hash-style=gnu \
--enable-plugin \
--enable-initfini-array \
--with-isl \
--enable-libmpx \
--enable-gnu-indirect-function
$ make -j4
$ make install

$ /home/pi/gcc/5.5/bin/gcc -dumpspecs > specs
$ sudo nano specs

*link_libgcc:
%{!static:%{!static-libgcc:-rpath /home/pi/gcc/5.5/lib64/}} %D

$ cp specs /home/pi/gcc/5.5/lib/gcc/x86_64-redhat-linux/7/
```

```
In file included from ../../../libgcc/../gcc/tsystem.h:87:0,
                 from ../../../libgcc/libgcc2.c:27:
/usr/include/stdio.h:27:36: fatal error: bits/libc-header-start.h: No such file or directory
compilation terminated.
In file included from ../../../libgcc/../gcc/tsystem.h:87:0,
                 from ../../../libgcc/libgcc2.c:27:
/usr/include/stdio.h:27:36: fatal error: bits/libc-header-start.h: No such file or directory
compilation terminated.
make[2]: *** [Makefile:466: _muldi3.o] Error 1
make[2]: *** Waiting for unfinished jobs....
make[2]: *** [Makefile:466: _negdi2.o] Error 1
In file included from ../../../libgcc/../gcc/tsystem.h:87:0,
                 from ../../../libgcc/libgcc2.c:27:
/usr/include/stdio.h:27:36: fatal error: bits/libc-header-start.h: No such file or directory
compilation terminated.
make[2]: *** [Makefile:466: _cmpdi2.o] Error 1
In file included from ../../../libgcc/../gcc/tsystem.h:87:0,
                 from ../../../libgcc/libgcc2.c:27:
/usr/include/stdio.h:27:36: fatal error: bits/libc-header-start.h: No such file or directory
compilation terminated.
make[2]: *** [Makefile:466: _ucmpdi2.o] Error 1
make[2]: Leaving directory '/home/pi/gcc-5.5.0/gcc-5.5.0/build/armv7l-unknown-linux-gnueabihf/libgcc'
make[1]: *** [Makefile:12966: all-target-libgcc] Error 2
make[1]: Leaving directory '/home/pi/gcc-5.5.0/gcc-5.5.0/build'
make: *** [Makefile:882: all] Error 2
```
https://gcc.gnu.org/git/?p=gcc.git;a=commitdiff;h=ec1cc0263f156f70693a62cf17b254a0029f4852
https://bugs.launchpad.net/ubuntu/+source/xen/+bug/1725390