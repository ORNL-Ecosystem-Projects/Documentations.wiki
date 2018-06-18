# HDF5 and NETCDF4 Installation on Mac

For CLM model, NETCDF for FORTRAN is required. NETCDF4 is preferred and requires HDF5. HDF5 is required by PFLOTRAN. For those two libraries, parallel-enabled building is required, so they must be compiled with MPI compilers. Here is how to build them with [MPICH-3.2 built with GCC-5.4.0] (https://github.com/fmyuan/E3SM/wiki/GCC-Installation-on-Mac).

## HDF5
Here, as example, HDF5-1.8.17 is going to build, as following:
```
./configure --prefix=/usr/local/hdf5-1.8.17-mpich32-gcc54 \
--enable-parallel --enable-fortran --enable-fortran2003 --disable-production --with-zlib=/usr/local/zlib-1.2.8 --enable-shared --enable-static \
CC=/usr/local/mpich-3.2-gcc54/bin/mpicc \
CFLAGS=" -DgFortran -D_LARGEFILE64_SOURCE -D_FILE_OFFSET_BITS=64 -g -O0 -I/usr/local/mpich-3.2-gcc54/include" \
FC=/usr/local/mpich-3.2-gcc54/bin/mpif90 \
FCFLAGS=" -g -O0 -I/usr/local/mpich-3.2-gcc54/include" \
F90=/usr/local/mpich-3.2-gcc54/bin/mpif90 \
FFFLAGS=" -g -O0 -I/usr/local/mpich-3.2-gcc54/include" \
LDFLAGS=-L/usr/local/mpich-3.2-gcc54/lib

make all
make check
sudo make install
```

(1) Here only C and FORTRAN compilers are needed. For FORTRAN, it's compiled with fortran-2003 option, which is required by PFLOTRAN model.

(2) The `make check` takes some time to finish, but is necessary and a good chance to observe if GCC/MPICH built before is workable. 

(3) Here, it assumes that 'zlib' uses user-built (installed at ```/usr/local/zlib-1.2.8```). BE SURE of this is correct. The Mac OS X zlib is in: ```/opt/local/``` 

The installation folder contains a bin folder, in which a few handy HDF5 tools are useful, e.g. `h5dump` - a simple tool to convert .h5 files to ascii txt for a quick look of your data.

## NETCDF4

Until netcdf-4.1.3, all libraries of NETCDF are in one package. So the recent packages are separated and then have to build them one by one, with C library first.

### netcdf-4.4.1 ( C library and a few tools)
```
./configure --prefix=/usr/local/netcdf-4.4-mpich32-gcc54 \
--enable-netcdf4 --disable-shared --enable-static --disable-doxygen --disable-dap \
CC=/usr/local/mpich-3.2-gcc54/bin/mpicc \
CPPFLAGS=" -DgFortran -g -O2 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/zlib-1.2.8/include" \
CFLAGS=" -g -O2 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/zlib-1.2.8/include" \
LDFLAGS=" -L/usr/local/hdf5-1.8.17-mpich32-gcc54/lib -L/usr/local/zlib-1.2.8/lib"
```

NOTE:

(1) `--disable-shared ` refers to not build shared library. It appears that the shared library of this version on Mac has issues (relevant to tools `ncgen`). It's not sure if it would impact built library. But for sure, better to disable it and only use static library for your work. It means that when building program, it must explicitly write down all the libraries involved, like:
```
LDFLAGS = -L$(NETCDF_PATH)/lib -lnetcdf -L$(HDF5_PATH)/lib -lhdf5_hl -lhdf5
```
(2) `--disable-doxygen` means no user guide or alike. It's optional.

(3) `--disalbe-dap` relevant to remote access data. It's optional.

(4) Here, it assumes that 'zlib' uses user-built (installed at ```/usr/local/zlib-1.2.8```). BE SURE of this is correct. 

Then, do building and installation:
```
make all
make check
sudo make install
```
 
### netcdf-cxx4-4.3.0 (i.e. C++ library)
For building C++ library, C library is required (and remember it was built as static library above). Here, it assumes that 'zlib' uses default in the system). BE SURE of this is correct. 
```
./configure --prefix=/usr/local/netcdf-4.4-mpich32-gcc54 --disable-shared --enable-static --disable-doxygen \
CC=/usr/local/mpich-3.2-gcc54/bin/mpicc \
CXX=/usr/local/mpich-3.2-gcc54/bin/mpic++ \
CPPFLAGS=" -DgFortran -g -O0 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/netcdf-4.4-mpich32-gcc54/include" \
CFLAGS=" -g -O0 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/netcdf-4.4-mpich32-gcc54/include" \
CXXFLAGS=" -g -O0 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/netcdf-4.4-mpich32-gcc54/include" \
LDFLAGS="-L/usr/local/hdf5-1.8.17-mpich32-gcc54/lib -L/usr/local/netcdf-4.4-mpich32-gcc54/lib " \
LIBS="-lnetcdf -lhdf5_hl -lhdf5 -lz -lm"

```
Then,
```
make all
make check
sudo make install
```

### netcdf-fortran-4.4.4 (i.e. FORTRAN library)
Similarly as C++ library, C library is required. Here, it assumes that 'zlib' uses default in system). BE SURE of this is correct. 
```
./configure --prefix=/usr/local/netcdf-4.4-mpich32-gcc54 --disable-shared --enable-static --disable-doxygen \
CC=/usr/local/mpich-3.2-gcc54/bin/mpicc \
FC=/usr/local/mpich-3.2-gcc54/bin/mpif90 \
F77=/usr/local/mpich-3.2-gcc54/bin/mpif90 \
CPPFLAGS="-DgFortran -g -O0 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/netcdf-4.4-mpich32-gcc54/include" \
CFLAGS="-g -O0 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/netcdf-4.4-mpich32-gcc54/include" \
FCFLAGS="-g -O0 -I/usr/local/hdf5-1.8.17-mpich32-gcc54/include -I/usr/local/netcdf-4.4-mpich32-gcc54/include" \
LDFLAGS="-L/usr/local/hdf5-1.8.17-mpich32-gcc54/lib -L/usr/local/netcdf-4.4-mpich32-gcc54/lib " LIBS="-lnetcdf -lhdf5_hl -lhdf5 -lz -lm"
```

Then,
```
make all
make check
sudo make install
```

NOTE: all libraries are installed in ONE place, so that they can be accessed for different languages.