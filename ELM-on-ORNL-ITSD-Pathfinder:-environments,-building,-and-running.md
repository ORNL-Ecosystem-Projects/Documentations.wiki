# ELM on ORNL ITSD Pathfinder: environments, building, and running

**UPDATED: ```2026-05-06``` for the most recent E3SM master with modified machine settings**

****NOTE: this is for CCSI users, with an account associated with Project hpcl-cli185 only.****

****System Docs: https://docs.cades.ornl.gov/pathfinder/pf-overview/ **** 

## I. Environments

### I-1. project-shared disk spaces 

***It's suggested that some apps for project-shared may be installed in the following directory.***
```
     /projects/hpcl-cli185/proj-shared/ccsi-apps/
```

Currently there are two sets of software packages under, e.g.
 
(1) PETSc, ALQUIMIA, etc. for PFLOTRAN users; 
```
    /projects/hpcl-cli185/proj-shared/ccsi-apps/petsc-3.x-noopt
    /projects/hpcl-cli185/proj-shared/ccsi-apps/alquimia-pflotran/v2021/alquimia
    /projects/hpcl-cli185/proj-shared/ccsi-apps/alquimia-pflotran/v2021/pflotran
```

(2) ATS tools and executables (excluding sources and builds) modulized. 
```
/projects/hpcl-cli185/proj-shared/ccsi-apps/ats-dev/
```


*** Project user accessible spaces, BUT not writable by other than creator***. THIS implies that creator must do house-cleaning from time to time.
```
     /projects/hpcl-cli185/proj-shared
```

*** Project user scratch spaces, only accessible by creator***. THIS implies that creator must do house-cleaning from time to time.
```
     /scratch/hpcl-cli185/
```

***ONE all user accessible spaces, BUT not writable by other than creator***.
```
    /projects/hpcl-cli185/world-shared
```


 LOGIN node: pflogin.ornl.gov
 
i.e. access by `ssh USERID@pflogin.ornl.gov`

Note: ...../proj-shared, ...../world-shared, are for what they are supposed to.

###  I-2. ENV suggestions
     
(1)  It's suggested to edit your own .bashrc, when first time login.
    
(2)  Suggested .bashrc for ELM currently as following,

```
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

module purge

#ccsi shared project, hpcl-cli185, directory
export CCSI_DIR=/projects/hpcl-cli185
export CCSI_PROJSHARED=$CCSI_DIR/proj-shared
export CCSI_WORLDSHARED=$CCSI_DIR/world-shared
export CCSI_SCRATCH=$CCSI_DIR/users/$USER

# default python
module load miniforge3/24.11.3-0

# Perl5 XML::LibXML, by Dan R.
export PERL5_ROOT=/software/baseline/nsp/spack-envs/core-25.05/opt/gcc-8.5.0.core/perl-5.40.0-pwv5237oq3rfrgdyou22rp4sf3dywvuz
PATH="$PERL5_ROOT/bin${PATH:+:${PATH}}"; export PATH;
PERL_LOCAL_LIB_ROOT="/projects/hpcl-cli185/users/zdr/perl/pathfinder/local"
PERL5LIB="$PERL_LOCAL_LIB_ROOT/lib/perl5${PERL5LIB:+:$PERL5_ROOT/lib/perl5$PERL5LIB:+:${PERL5LIB}}"; export PERL5LIB


# default apps
module load DefApps
# basics when login - appears that module DefApps are loaded, i.e. the following modules
#  1) Core/25.05   2) gcc/12.4.0   3) openmpi/5.0.5   4) DefApps
export OPENMPI_DIR=${OLCF_OPENMPI_ROOT}

# other basics
module load cmake/3.30.5
module load openblas/0.3.28
export BLASLAPACK_LIBDIR=${OLCF_OPENBLAS_ROOT}/lib

module load wget

# User specific aliases and functions

# (optional) NCO tool package
module load nco

# libs for ELM and PFLOTRAN
module load hdf5/1.14.5-mpi
module load netcdf-c/4.9.2-mpi-h5f
module load netcdf-fortran/4.6.1-mpi-h5f
module load netcdf-cxx/4.2-mpi
module load parallel-netcdf/1.12.3-mpi
export HDF5_PATH=${OLCF_HDF5_ROOT}
export NETCDF_C_PATH=${OLCF_NETCDF_C_ROOT}
export NETCDF_FORTRAN_PATH=${OLCF_NETCDF_FORTRAN_ROOT}
export NETCDF_CXX_PATH=${OLCF_NETCDF_CXX_ROOT}
export PNETCDF_PATH=${OLCF_PARALLEL_NETCDF_ROOT}

# petsc 3.21
export PETSC_DIR=/projects/hpcl-cli185/proj-shared/ccsi-apps/petsc-3.x-noopt
export PETSC_ARCH=

 
```

### I-3. E3SM codes & Input data

#### for pathfinder machine settings 
There is specific branch for our system, https://github.com/E3SM-Project/E3SM.git, branch ```fmyuan/ornl-pathfinder-machine-settings``` [```trunk E3SM for pathfinder```](https://github.com/E3SM-Project/E3SM/tree/fmyuan/ornl-pathfinder-machine-settings)

for example, if you'd like model to be in your proj-shared directory like:
```
cd /projects/hpcl-cli185/proj-shared/$USER/models/
git clone https://github.com/E3SM-Project/E3SM.git

cd E3SM
git cherry-pick d400c94783ede71cf070de1c9d94be1c9977c150
git cherry-pick c760182a8e4432ee7d08400c140d0be3cb1cc9f7
(this will be for 'pathfinder' machine settings)
```

#### E3SM external submodule initiate and update
There are a bunch of external models as E3SM's submodules, which must be updated after git clone source codes above.

```
git submodule init
git submodule update -f --recursive
```
VERY likely, the updating will have troubles when you first time to do so. 

The suggested methods to solve this issue is to set up a ssh authorization key in your github.com account, and then copy its public key to your cades-baseline home. It's little bit inconvenient. Alternatively, simply edit the file under 'E3SM/.git/config', replacing all 'git@github.com:' to 'https://github.com/', or using the following perl command:
```
cd .git
perl -pi -e 's/com:/com\//g' ./.git/config
perl -pi -e 's/git@/https:\/\//g' ./.gitconfig

```



#### E3SM input data on CADES-baseline
```
/projects/hpcl-cli185/world-shared/e3sm/inputdata/
```
We try to keep a minimal but full copy of E3SM inputdata in this folder. 

##### **Additionally,** for site-level or project-specific purpose, the following site-specific input data may be used.
```
/projects/hpcl-cli185/proj-shared/pt-e3sm-inputdata
```


## +++++++++++++++++++++++++++++++++++

## II. CASE 1: single-point user-defined datm-clm (3 Examples).

### -----------------------------------------------------------------

**NOTE:** For ELM CUSTOMIZED configuration with options of [*CPL_BYPASS & User-defined PFT*](https://github.com/ORNL-Ecosystem-Projects/Documentations/wiki/ELM-Example-Case-I.-Point-Mode)

**NOTE:** For this example and other to work, it is needed to clone [*pt-e3sm-inputdata repository*](https://github.com/fmyuan/pt-e3sm-inputdata)
