# Build a PFLOTRAN Library For ELM (ALM, CLM formerly)

## UPDATED: ```2019-01-17```

## **(1)** git clone the repository, using your ucams/xcams 3-digit id and associated password.
```
git clone https://code.ornl.gov/alm-pflotran/pflotran-interface pflotran-interface
``` 

## **(2)** git checkout branch to 'default-release-v3.7' (NOTE: this is the default when you git clone)
```
cd pflotran-interface
git checkout default-release-v3.7 #optional
```

**2019-01-17 UPDATE:**, branch ```default-release-v3.8```, ```default-release-v3.9```, and ```default-thc-light``` (updated to pflotran-dev on Dec. 20, 2018), are all workable with ```ELM v.1.1 or above```. Please refere a short modidfied instruction [here](https://code.ornl.gov/alm-pflotran/pflotran-interface/blob/default-release-v3.9/src/clm-pflotran/Readme.md)

## **(3a)** if not coupled with CLM, this repository should be a ```stand-alone PFLOTRAN``` model

- the Source code directory: 
```
cd ./src/pflotran
```

- build it by issuing command:
```
make PETSC_DIR=$PETSC_DIR th_characteristic_curves=TRUE pflotran
(where $PETSC_DIR is your PETSC_DIR directory, e.g. ```/software/user_tools/current/cades-ccsi/petsc4pf/openmpi-1.10-gcc-5.3``` for this version of PFLOTRAN)
```

## **(3b)** if coupling CLM with PFLOTRAN, need to build a library named as ```libpflotran.a```.
```
cd ./src/clm-pflotran
```

***FIRST***, run the script ```link_files.sh``` to softlink PFLOTRAN source code files (*.F90).
```
bash link_files.sh

(OR, bash ```remove_linked_files.sh``` 
to unlink PFLOTRAN source code files, and only leave CLM-PFLOTRAN interface codes)
```

**2019-01-17 UPDATE:**, FOR branch ```default-release-v3.8 and above```, the script link_files.sh and remove_linked_files.sh are changed and moved into makefile. So do following to softlink PFLOTRAN source code files (*.F90).
```
make link_common_src

(OR, make clean_common_src 
to unlink PFLOTRAN source code files, and only leave CLM-PFLOTRAN interface codes)
```

***SECONDLY***, build the library
```
make PETSC_DIR=$PETSC_DIR th_characteristic_curves=TRUE smoothing2=TRUE libpflotran.a

(OR, make PETSC_DIR=$PETSC_DIR th_characteristic_curves=TRUE smoothing2=TRUE debugbuild=TRUE libpflotran.a
for a library with '-g -O0')

```

**2019-01-17 UPDATE:**, FOR branch ```default-release-v3.8 and above```, the ```th_characteristic_curves=TRUE``` option in the make command is default now, so no need to include it anymore.


***FINALLY***, build ELM (ALM, CLM) with this library, [like here](https://code.ornl.gov/alm-pflotran/clm-pf-tools/wikis/ELM-on-cades,-or-condo:-environments,-building,-and-running).

## -
## THE specific Modifications E3SM machine configuration to couple with PFLOTRAN
 ***NOTE:those modifications have already done in our repositories such as [here in github.com](https://github.com/fmyuan/E3SM/tree/maint-1.0)*** 


**2019-01-17 UPDATE:**, For PFLOTRAN branch ```default-release-v3.8 and above```, the following settings have been modified and already incorporated into machine files and makefile for CADES. Please refer to a short [Readme here](https://code.ornl.gov/alm-pflotran/pflotran-interface/blob/default-release-v3.9/src/clm-pflotran/Readme.md).



*I.* **Macro (CLM)** or **Macro.make (ALM)** modified for coupling build -
```
ifeq ($(MODEL), clm) 
  ifeq ($(CLM_PFLOTRAN_COLMODE), TRUE) 
    ifeq ($(CLM_PFLOTRAN_COUPLED), TRUE) 
       CPPDEFS +=  -DCOLUMN_MODE 
    endif
  endif

  ifeq ($(CLM_PFLOTRAN_COUPLED), TRUE) 
     FFLAGS +=  -I$(CLM_PFLOTRAN_SOURCE_DIR)
     CPPDEFS +=  -DCLM_PFLOTRAN 
  endif
endif

......

ifeq ($(MODEL), driver) 
  ifeq ($(CLM_PFLOTRAN_COUPLED), TRUE) 
     LDFLAGS +=  -L$(CLM_PFLOTRAN_SOURCE_DIR) -lpflotran $(PETSC_LIB)
  endif
endif

```

*NOTE*: Modified Macro above requires ***4*** alias, setted as following.




*II.* **Makefile**
```
# Set PETSc info if it is being used
ifeq ($(strip $(USE_PETSC)), TRUE)
  ifdef PETSC_PATH
    ifndef INC_PETSC
      INC_PETSC:=$(PETSC_PATH)/include
    endif
    ifndef LIB_PETSC
      LIB_PETSC:=$(PETSC_PATH)/lib
    endif
  else
    $(error PETSC_PATH must be defined when USE_PETSC is TRUE)
  endif

  # Get the "PETSC_LIB" list an env var (UPDATED: 2017-May-19)
  # include $(PETSC_PATH)/conf/variables
  # (1) petsc-git-version: 1a9d3c3c50abf60098813fdf7291fe3540415115
  # (2) in this petsc package, "PETSC_LIB" contains "-L$LIB_PETSC"
  include $(PETSC_PATH)/lib/petsc/conf/variables
  
endif

```

*III.* **config_compilers.xml** editing for all or specific compilers. *NOTE*: if this added, No need to modify 'Macro' or 'Macro.make' under case directory. 

```
<!-- hacking of mach/compiler generated 'Macros.make' for coupling with pflotran -->
<!-- ideally it should go with CLM configuration -->
<compiler>
  <ADD_FFLAGS MODEL="clm" CLM_PFLOTRAN_COUPLED="TRUE"> -I$(CLM_PFLOTRAN_SOURCE_DIR)</ADD_FFLAGS>
  <ADD_CPPDEFS MODEL="clm" CLM_PFLOTRAN_COUPLED="TRUE"> -DCLM_PFLOTRAN </ADD_CPPDEFS>
  <ADD_CPPDEFS MODEL="clm" CLM_PFLOTRAN_COUPLED="TRUE" CLM_PFLOTRAN_COLMODE="TRUE"> -DCOLUMN_MODE </ADD_CPPDEFS>
  <ADD_LDFLAGS MODEL="driver" CLM_PFLOTRAN_COUPLED="TRUE"> -L$(CLM_PFLOTRAN_SOURCE_DIR) -lpflotran $(PETSC_LIB)</ADD_LDFLAGS>
</compiler>
<!-- end of hacking 'Macros.make' for coupling with pflotran -->

```


*IV.* **config_machines.xml** editing for each supported machine. *NOTE*: after './case.setup', edit 'env_mach_specific.xml' to turn on options.

```
      <!-- for CLM-PFLOTRAN coupling, the PETSC_PATH must be defined specifically upon machines -->
      <environment_variables>
        <env name="PETSC_PATH" compiler="gnu" mpilib="openmpi">/software/user_tools/current/cades-ccsi/petsc4pf/openmpi-1.10-gcc-5.3</env>      
        <!-- hack for PFLOTRAN coupling (this is a temporary solution, and user must manually edit env_mach_specific.xml after case.setup)-->
        <env name="CLM_PFLOTRAN_COUPLED">FALSE</env>
        <env name="CLM_PFLOTRAN_COLMODE">FALSE</env>
        <env name="CLM_PFLOTRAN_SOURCE_DIR">/lustre/or-hydra/cades-ccsi/proj-shared/models/pflotran-interface/src/clm-pflotran</env>
      </environment_variables>       

```



*V.* Specifically, for **ALM** building automatically with PFLOTRAN:
(TODO)




***UPDATED: 2019-01-17***