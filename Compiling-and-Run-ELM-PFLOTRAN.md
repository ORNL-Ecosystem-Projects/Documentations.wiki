# Building ELM with PFLOTRAN library

## (1) Building PFLOTRAN library
See [PFLOTRAN-ELM interface](https://github.com/fmyuan/pflotran-elm-interface#how-do-i-get-set-up)

## (2) Creating a new ELM new case
See [point ELM case example](https://github.com/fmyuan/E3SM/wiki/ALM-on-Mac-OSX:-environments,-building,-and-running#ii-case-1-single-point-user-defined-datm-clm)

## (3) Modifying configuration for coupling with PFLOTRAN
Three E3SM configuration files to be modified as following under CASE directory

### I. `env_build.xml` (to configure PETSc library)
`

`

### II. `env_mach_specific.xml` (to switch on ELM building with PFLOTRAN library)

### III. `env_run.xml` (to switch on run-time ELM-PFLOTRAN coupling)


## (4) (optional) PFLOTRAN input decks

## (5) Submit ELM as usual