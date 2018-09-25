# GCC Installation on Mac

**UPDATED for [High Sierra (darwin 10.13.6)](https://github.com/fmyuan/E3SM/wiki/GCC-8.2-Building-on-Mac-OSX-High-Sierra-(darwin-10.13.6)#gcc-82-installation-on-mac-osx-high-sierra)**

Mac Linux-alike OS doesn't provide upgraded GNU Compliers (GCC), other than LLVM Clang. It says having a gcc and g++ compilers, but actually its Clang (compatible with GCC). Unfortunately and obviously, it doesn't work with FORTRAN code.

## GNU tools/packages, required by GCC but not provided or upgraded by Apple Inc.
It's suggested that ***nearly most recent*** stable releases are downloaded from http://ftp.gnu.org.   

(NOTE: those are actually needed for building other libraries. So in order to be automatically loaded, it's better to add the bin folder into #PATH and lib folder into #LD_LIBRARY_PATH (Mac doesn't have this environmental variable anymore, but better have one by doing so in .bashrc).

(1) **autoconf-2.69**

```
  ./configure --prefix=/usr/local/autotools
  make 
  sudo make install
```
`make check` takes a long time to finish with a lot of FAILs. It seems no problem at all.

(2) **automake-1.15**


```
  ./configure --prefix=/usr/local/autotools
  make 
  sudo make install
```
`make check` takes a long time with a few FAILs. 
  

(3) **libtools-2.4.6**


```
  ./configure --prefix=/usr/local/autotools
  make 
  sudo make install
```

(4) **make-4.2.1**

(Mac version is 3.8.1@2006)

```
  ./configure --prefix=/usr/local/autotools
  make all
  make check
  sudo make install
```

(5) **wget-1.18** 

```
  ./configure --prefix=/usr/local --without-zlib --without-ssl --without-psl CC=clang CXX=clang
  make all
  make check
  sudo make install
```
`make check` produces 1 failure relevant to 'iris' remote-connection. It seems no problem.

WGET is required by GCC to download a few external prerequisites. It may be replaced by CURL but no need to bother it. The above building will not support SSL (open SSL is available, but appears not workable with the build). 

## GCC Installation
(1) **prerequisites**

 After untar the source package, enter the source code folder and download the prerequisites
```
cd gcc-5.4.0
./contrib/download_prerequisites
```
(2)**build and install**

It's better to do the building and installing outside the source code folder.
```
mkdir gcc-5.4.0_builddir
cd gcc-5.4.0_builddir
../gcc-5.4.0/configure --prefix=/usr/local/gcc-5.4.0 --enable-bootstrap --enable-languages=c,c++,fortran,java CC=clang CXX=clang++
make all
sudo make install
```
`make all` usually takes a long time to finish.

`make check` doesn't work, if no GNU autogen package.

## MPICH Installation
For CLM and PFLOTRAN, it needs MPI. MPICH is a good choice. It MUST be built with GCC from above. 
```
./configure CC=/usr/local/gcc-5.4.0/bin/gcc \
CXX=/usr/local/gcc-5.4.0/bin/g++ \
F77=/usr/local/gcc-5.4.0/bin/gfortran \
FC=/usr/local/gcc-5.4.0/bin/gfortran \
CFLAGS="-DgFortran -D_LARGE_SOURCE -D_FILE_OFFSET_BITS=64 -I/usr/local/gcc-5.4.0/include -I/usr/local/zlib-1.2.8/include" \
CXXFLAGS="-I/usr/local/gcc-5.4.0/include -I/usr/local/zlib-1.2.8/include" \
FCFLAGS="-I/usr/local/gcc-5.4.0/include -I/usr/local/zlib-1.2.8/include" \
FFLAGS="-I/usr/local/gcc-5.4.0/include -I/usr/local/zlib-1.2.8/include" \
LDFLAGS="-L/usr/local/gcc-5.4.0/lib -L/usr/local/zlib-1.2.8/lib" \
--prefix=/usr/local/mpich-3.2-gcc54 --enable-static --enable-shared
```
NOTE: (1) higher version of ZLIB may be required (check Mac's version first), such as above the user-built zlib in /usr/local/zlib-1.2.8. If using mac's own zlib, remove those options; (2) in the configuring above, `\` is the line break sign and should be removed if in one line.

Then build and install, as following:
```
make all
make check
sudo make install
```