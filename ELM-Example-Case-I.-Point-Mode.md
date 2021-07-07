# **ELM Examples of Setting-up, Configuring, Building, and Running I**

**__NOTE:__** 

* In these examples, there are 4 __user-defined__ ENVs variables of directories: **$E3SM_INPUTDATA, $E3SM_ROOT, $PROJECT_E3SM**, for inputdata, e3sm model source codes, and root directory for cases and runs, respectively. __USERS must have created these, and cloned both data and e3sm codes.__

* $E3SM_INPUTDATA is cloned repository of a few site-level full datasets to run offline ELM, from [pt-e3sm-inputdata](https://github.com/fmyuan/pt-e3sm-inputdata)

* Upon user's machine, $MACH_NAME is needed for E3SM. In these examples, **'mymac'** for MacOS/linux, **'wsl'** for Windows Subsystem for Linux, OR, **'cades'** for a cluster in ORNL, may be directly used. 


## - **CASE I.** Single-Point User-Defined __datm-elm__.


* **STEP 1. Create a PTELM case**

```
  cd $E3SM_ROOT/cime/scripts

  ./create_newcase -case $PROJECT_E3SM/cases/Test_elm-I1850CNPRDCTCBC -mach $MACH_NAME -compiler gnu -mpilib mpich -res ELM_USRDAT -compset I1850CNPRDCTCBC
```

NOTE: $MACH_NAME is one of machines supported in E3SM, which names could be found in $PROJECT_E3SM/cime_config/machines/config_machine.xml.

* **STEP 2. Build the case created in STEP 1 (user-defined 1 point dataset, namely '1x1pt_US-Brw' from 1985-2015)**

```  
cd $PROJECT_E3SM/cases/Test_elm-I1850CNPRDCTCBC

./xmlchange: (or, vi env_run.xml)
             DATM_MODE=CLM1PT
             DATM_CLMNCEP_YR_START=1985
             DATM_CLMNCEP_YR_END=2015
             ELM_USRDAT_NAME=1x1pt_US-Brw
             ELM_FORCE_COLDSTART=on
             ELM_ACCELERATED_SPINUP=on
  ./case.setup 
(./case.setup --clean FOR cleaning-up)

  ./case.build
(./case.build --clean FOR cleaning-up ALL components, and you may want to clean-up one or two)
```

The above steps will create a 'bld/' and '/run' directories, for model building and running, under:
```
$PROJECT_E3SM/Test_elm-I1850CNPRDCTCBC/
``` 

* **STEP 3. Run the case**

```
  ./case.submit
```


**NOTE:** THIS Case example would be simulating AmeriFlux US-Brw tower site more reasonably, if using a phenologically-modified ELM, in which upper 3 soil-layer averaged temperature is used to drive leaf-out for stressed PFTs, SEE [modified ELM phenology](https://github.com/fmyuan/E3SM/commit/fffff28226c1258f5455cc773691302bad80d621)


