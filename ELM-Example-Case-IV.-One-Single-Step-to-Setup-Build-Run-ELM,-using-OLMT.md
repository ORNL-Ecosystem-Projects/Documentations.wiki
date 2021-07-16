# **ELM Examples of Setting-up, Configuring, Building, and Running IV. OLMT usage**

**__NOTE:__** 

* In these examples, there are 4 __user-defined__ ENVs variables of directories: **$E3SM_INPUTDATA, $E3SM_ROOT, $PROJECT_E3SM**, for inputdata, e3sm model source codes, and root directory for cases and runs, respectively. __USERS must have created these, and cloned both data and e3sm codes.__

* $E3SM_INPUTDATA is cloned repository of a few site-level full datasets to run offline ELM, from [pt-e3sm-inputdata](https://github.com/fmyuan/pt-e3sm-inputdata)

* Upon user's machine, $MACH_NAME is needed for E3SM. In these examples, **'mymac'** for MacOS/linux, **'wsl'** for Windows Subsystem for Linux, OR, **'cades'** for a cluster in ORNL, may be directly used. 


*

**HERE we demonstrate OLMT, developed by Dr. Daniel Ricciuto at ORNL, usage on Setting-up/Building/Running point-mode ELM. The example is for NGEE-Artic Site - Kougarok Road Mileage 64 (K64), Seward Penisula, AK.**

## ++++++++++++++++++++++++++++++++++++++++++++

*OLMT cloning:*

```
git clone https://github.com/dmricciuto/OLMT.git
```

For this example to work, please check out a branch:

```
git checkout Arctic-userpft
```

NOTE: OLMT essentially are a package of python scripts. Users don't need too much knowledge of python, but it would be very helpful if have. A simple command to get help is, e.g.:

```
python site_fullrun.py --help
```


## ++++++++++++++++++++++++++++++++++++++++++++

## **CASE IV**: single-point user-defined ```satm-elm``` (CPL_BYPASS metdata_type of ```'GSWP3```), using OLMT.

Here it's an example bash script to run OLMT, similar to [OLMT NGEE example](https://github.com/dmricciuto/OLMT/blob/master/examples/site_fullrun_userdata_example.sh), except for forcing data:

```
python ./site_fullrun.py \
      --site AK-K64G --sitegroup NGEEArctic --caseidprefix TestOMLT \
      --nyears_ad_spinup 200 --nyears_final_spinup 600 --tstep 1 \
      --machine $MACH_NAME --compiler gnu --mpilib mpich \
      --cpl_bypass --gswp3 \
      --model_root $E3SM_ROOT \
      --caseroot $PROJECT_E3SM/cases \
      --ccsm_input $E3SM_INPUTDATA \
      --runroot $PROJECT_E3SM/scratch \
      --spinup_vars \
      --nopointdata \
      --metdir $E3SM_INPUTDATA/atm/datm7/atm_forcing.datm7.GSWP3.0.5d.v2.c180716_kougarok-Grid/cpl_bypass_full \
      --domainfile $E3SM_INPUTDATA/share/domains/domain.clm/domain.lnd.1x1pt_kougarok-GRID_navy.nc \
      --surffile $E3SM_INPUTDATA/lnd/clm2/surfdata_map/surfdata_1x1pt_kougarok-GRID_simyr1850_c360x720_171002.nc \
      --landusefile $E3SM_INPUTDATA/lnd/clm2/surfdata_map/landuse.timeseries_1x1pt_kougarok-GRID_simyr1850-2015_c180423.nc

```

** NOTE**: E3SM model is from branch: https://github.com/E3SM-Project/E3SM.git, [branch for WSL](https://github.com/E3SM-Project/E3SM/tree/fmyuan/WSL-machine-settings). Additionally, with -DCPL_BYPASS in makefile, need to `git cherry-pick 60ee663282` to fix a bug.

**HERE**: 

*It uses point-extracted met. forcing from global half-degree datasets. 





