# Building ELM with PFLOTRAN library

## (1) Building PFLOTRAN library
See [PFLOTRAN-ELM interface](https://github.com/fmyuan/pflotran-elm-interface#how-do-i-get-set-up)

## (2) Creating a new ELM new case
See [point ELM case example](https://github.com/fmyuan/E3SM/wiki/ALM-on-Mac-OSX:-environments,-building,-and-running#ii-case-1-single-point-user-defined-datm-clm)

## (3) Modifying configuration for coupling with PFLOTRAN
Three E3SM configuration files to be modified as following under CASE directory, e.g. the case built above
```
cd $HOME/project_acme/cases/testalm

```

### I. `env_build.xml` (to configure PETSc library)

Edit this file (any editor, e.g. vi)
```
vi env_build.xml

  <group id="build_component_clm">
    <entry id="CLM_USE_PETSC" value="TRUE">
      <type>logical</type>

```
OR, use the tool called 'xmlchange'
```  
./xmlchange --id CLM_USE_PETSC --val TRUE 
```


### II. `env_mach_specific.xml` (to switch on ELM building with PFLOTRAN library)
e.g.
```  
./xmlchange --id CLM_PFLOTRAN_COUPLED --val TRUE 
```

Usually, the PETSc library path and PFLOTRAN source directory are pre-defined in machine file. If not, they can be modified in `env_mach_specific.xml`,
```
./xmlchange --id PETSC_PATH --val /software/user_tools/current/cades-ccsi/petsc4pf/openmpi-1.10-gcc-5.3
./xmlchange --id CLM_PFLOTRAN_SOURCE_DIR --val /lustre/or-hydra/cades-ccsi/proj-shared/models/pflotran-interface/src/clm-pflotran 

```

### III. `env_run.xml` (to switch on run-time ELM-PFLOTRAN coupling)
IF cloning this folked (and specific-modified) [E3SM](https://github.com/fmyuan/E3SM), you may modify `env_run.xml` to switch run-time ELM-PFLOTRAN interface as following, 
```
./xmlchange --id CLM_INTERFACE_MODE --val pflotran
```

IF cloning E3SM master, you must modify 'user_nl_clm' by adding at least two items,
```
vi user_nl_clm

 use_clm_interface = .true.
 use_pflotran = .true.

```


## (4) (optional) PFLOTRAN input decks

## (5) Submit ELM as usual