# **PETsc Library Build for Various PLATFORMS**

## *Current Version for PFLOTRAN*

Please check the following site:
`https://bitbucket.org/pflotran/pflotran-dev/wiki/Installation/Linux`

 Usually the library for coupling ALM-PFLOTRAN may be older. Please check the relevant user-note on version. Currently it's like the following (3.7.2):

>  
git clone https://bitbucket.org/petsc/petsc petsc-git
> 
cd petsc-git
>  
git checkout 1a9d3c3c50abf60098813fdf7291fe3540415115



## ***Titan (OLCF)***

*updated: 2016-Nov-07*

The installation has already done in the following directory. Currently we only have library for GCC 4.9.3.
`/lustre/atlas/proj-shared/cli112/petsc/petsc-gnu49/`
 
The scripts to do the installation:

* **STEP 1.** run the bash script:  *petsc_gnu49config.sh*

   
```
 #!/bin/sh -v
  
  MPICH_DIR=/opt/cray/mpt/7.4.0/gni/mpich-gnu/4.9 
  NETCDF_DIR=/opt/cray/netcdf-hdf5parallel/4.4.0/gnu/4.9
  HDF5_DIR=/opt/cray/hdf5-parallel/1.8.16/gnu/4.9
 
  echo $MPICH_DIR
  echo $NETCDF_DIR
  echo $HDF5_DIR
    
  BLASLAPACK_LIB=/opt/cray/libsci/16.06.1/gnu/4.9/x86_64/lib/libsci_gnu_49.a
  INSTALL_DIR=/lustre/atlas/proj-shared/cli112/petsc/petsc-gnu49
     
 cd ./petsc-git
  
 ./configure --prefix=$INSTALL_DIR \
           --configModules=PETSc.Configure --optionsModule=PETSc.compilerOptions \ 
           --known-mpi-shared-libraries=0 \
           --with-ar=ar --with-cc=cc --with-clib-autodetect=0 --with-cxx=CC \
           --with-cxxlib-autodetect=0 \
           --with-fc=ftn --with-fortran-datatypes=0 --with-fortran-interfaces=0 --with-fortranlib-autodetect=0 \
           --with-ranlib=ranlib  --with-shared-ld=ar \
           --with-c2html=0 --with-shared-libraries=0 --with-debugging=0 --with-x=0 \
           --with-batch=1 --with-clean=1 \
           --with-netcdf-dir=$NETCDF_DIR \
           --with-hdf5-dir=$HDF5_DIR --with-hdf5=1 \
           --with-mpi-dir=$MPICH_DIR \
           --download-cmake=0 \
           --with-blas-lapack-lib=$BLASLAPACK_LIB \
           --download-metis=yes \
           --download-parmetis=yes \
           PETSC_DIR=/lustre/atlas/world-shared/cli112/petsc/petsc-git \
           PETSC_ARCH=arch-titan-gnu49-opt \
           COPTFLAGS="-O3 -msse3 -fPIC " CXXOPTFLAGS="-O3 -msse3 -fpic " \
           FOPTFLAGS="-O3 -msse3 -fPIC " FCOPTFLAGS="-O3 -msse3 -fpic "
 

```  
  

 >  # NOTES:


>  

>  # (1) The self-package downloading IS not always working as expected

>  #  BETTER to use the system-provided library/include package, e.g.  above configuration will use Titan's own cmake-2.8.10. Otherwise, the following downloading is required.

>  #            --download-cmake=yes \

>  #            --download-metis=yes \

>  #            --download-parmetis=yes \

>  #            --download-fblaslapack=yes \

>  # (2) The key is to make all building absolutely consistent in COMPILERs and its options, including libraries.

>  


* **STEP 2.** After configuration script running, it will give instruction on how to re-configure using BATCH system on Titan.  Like using the following PBS script:  

```

#!/bin/sh -f

#PBS -A cli112
#PBS -N petsc_conftest
#PBS -q batch
#PBS -l nodes=1
#PBS -l walltime=00:10:00

cd /lustre/atlas1/cli112/world-shared/petsc/petsc-git
date
aprun -n 1 ./conftest-arch-titan-gnu49-opt

```

* **STEP 3.** 'cd' into Petsc source code directory (e.g., ./petsc-git shown above), run the python script:  *reconfigure-xxxx-.py*  

* **STEP 4.** Following the instructions to finish build/install/check.

## ***CADES (OLCF)***

## ***OIC (ORNL)***

## ***Mac OX***

Usually, Mac (darwin) doesn't have cmake, and its gnumake is old. 

For cmake, the recent 3.6.2 version is workable (http://www.cmake.org), and easy to install on Mac, but be specific of its install path for using in PETSc configuration. 

*Refer to:*  [gcc/mpich installation](gcc-installation-on-mac).

*Refer to:* [HDF5 installation] (hdf5 and netcdf4 installation on mac) .

**STEP 1.** Configuration (bash script to be implemented upper folder of source folder of petsc which git-cloned, e.g. /Users/f9y/mybitbucket/petsc as shown in the script. You must modify this!!!)
```
#!/bin/sh -v

MPICH_DIR=/usr/local/mpich-3.2-gcc54
HDF5_DIR=/usr/local/hdf5-1.8.17-mpich32-gcc54

echo $MPICH_DIR
echo $HDF5_DIR

# darwin OS default folder for a few math tools.
BLASLAPACK_LIB_DIR=/System/Library/Frameworks/Accelerate.framework/Versions/A/Frameworks/vecLib.framework/Versions/A

# cmake 3.6.2 direct installation. 
CMAKE_DIR=/usr/local/CMake.app/Contents
INSTALL_DIR=/usr/local/petsc-mpich32-gcc54

cd ./petsc
git checkout 1a9d3c3c50abf60098813fdf7291fe3540415115

./configure --prefix=$INSTALL_DIR \
           --configModules=PETSc.Configure --optionsModule=PETSc.compilerOptions \
           --with-c2html=0 --with-shared-libraries=0 --with-debugging=1 --with-x=0 \
           --with-clean=1 \
           --with-hdf5-dir=$HDF5_DIR --with-hdf5=1 \
           --with-mpi-dir=$MPICH_DIR --known-mpi-shared-libraries=0 \
           --with-blas-lapack-dir=$BLASLAPACK_LIB_DIR \
           --with-cmake-dir=$CMAKE_DIR \
           --download-metis=yes \
           --download-parmetis=yes \
           LIBS="-L/usr/local/zlib-1.2.8/lib -lz -lm" \
           PETSC_DIR=/Users/f9y/mybitbucket/petsc \
           PETSC_ARCH=arch-darwin-gcc54-debug

```
 
**STEP 2.** make and install (following the instructions when configuration done above, again must edit PETSC_DIR as it is defined)
```
cd ./petsc
make PETSC_DIR=/Users/f9y/mybitbucket/petsc PETSC_ARCH=arch-darwin-gcc54-debug all
sudo make PETSC_DIR=/Users/f9y/mybitbucket/petsc PETSC_ARCH=arch-darwin-gcc54-debug install
make PETSC_DIR=/usr/local/petsc-mpich32-gcc54 PETSC_ARCH="" test
make PETSC_DIR=/usr/local/petsc-mpich32-gcc54 PETSC_ARCH= streams

sudo cp -rf arch-darwin-gcc54-debug /usr/local/petsc-mpich32-gcc54/
```
NOTE: The last copy is optional, but better to do so that the installation is totally independent of building directory.


## ***Mira (ALCF)***  
