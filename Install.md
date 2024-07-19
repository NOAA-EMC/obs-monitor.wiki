# Install obs-monitor

Obs-monitor will run on hera, orion, and wcoss2.  A custom python environment which will simplify installation is planned.  Until that is available the setup steps for each supported machine are described below.

### wcoss2
1.  Clone obs-monitor, eva, emcpy, and wxflow repositories.  This example uses `/lfs/h2/emc/da/noscrub/$USER` as the installation location.

```git clone --recursive https://github.com/noaa-emc/obs-monitor.git
git clone --recursive https://github.com/noaa-emc/emcpy.git
git clone --recursive https://github.com/jcsda-internal/eva.git
git clone --recursive https://github.com/noaa-emc/wxflow.git
cd emcpy
pip install --no-dependencies --target /lfs/h2/emc/da/noscrub/$USER/eva/opt ./
cd ../eva
pip install --no-dependencies --target /lfs/h2/emc/da/noscrub/$USER/eva/opt ./
cd ../wxflow
pip install --no-dependencies --target /lfs/h2/emc/da/noscrub/$USER/eva/opt ./
```

2.  Load required modules and paths:
```module reset

module load libfabric/1.11.0.0.
module load PrgEnv-intel/8.3.3
module load craype
module load cray-pals
module load git/2.29.0
module load intel/19.1.3.304
module load python/3.10.4
module load ve/evs/1.0

export PATH=$PATH:/lfs/h2/emc/da/noscrub/$USER/eva/opt/bin
export PYTHONPATH=$PYTHONPATH:/lfs/h2/emc/da/noscrub/$USER/eva/opt/
```

### hera

1.  Clone obs-monitor, eva, and emcpy repositories.  This example uses `/scratch1/NCEPDEV/da/$USER/noscrub/git` as the installation location.

```cd /scratch1/NCEPDEV/da/$USER/noscrub/git
git clone --recursive https://github.com/noaa-emc/obs-monitor.git
git clone --recursive https://github.com/noaa-emc/emcpy.git
git clone --recursive https://github.com/jcsda-internal/eva.git

cd emcpy
pip install --upgrade --no-dependencies --target /scratch1/NCEPDEV/da/$USER/noscrub/$USER/eva/opt ./
cd ../eva
pip install --upgrade --no-dependencies --target /scratch1/NCEPDEV/da/$USER/noscrub/$USER/eva/opt ./
```
2. Load required modules and paths:

```
module unload anaconda
MODULEPATH=/scratch1/NCEPDEV/nems/role.epic/spack-stack/spack-stack-1.6.0/envs/unified-env-rocky8/install/modulefiles/Core:${MODULEPATH}
module load stack-intel/2021.5.0
module load python/3.10.13
module load proj/9.2.1

source /scratch1/NCEPDEV/da/python/envs/eva/bin/activate

export PYTHONPATH="/scratch1/NCEPDEV/da/python/gdasapp/wxflow/20240307/src"
export PATH=/scratch1/NCEPDEV/da/$USER/noscrub/eva/opt/bin:$PATH
export PYTHONPATH=$PYTHONPATH:/scratch1/NCEPDEV/da/$USER/noscrub/eva/opt/
```

### orion/hercules

1. Load required modules and clone obs-monitor, eva, and emcpy repositories.  This example uses `/work/noaa/da/$USER/noscrub/git` as the installation location.

```
module use /work2/noaa/da/python/opt/modulefiles/stack
module load git-lfs/3.1.2
module load hpc/1.2.0
module load miniconda3/4.6.14
module load eva/1.0.0

cd /work/noaa/da/$USER/noscrub/git
git clone --recursive https://github.com/noaa-emc/obs-monitor.git
git clone --recursive https://github.com/noaa-emc/emcpy.git
git clone --recursive https://github.com/jcsda-internal/eva.git
```
2. Install emcpy and eva, set PATH and PYTHONPATH

```
cd ../eva
pip install --upgrade --target /work/noaa/da/$USER/noscrub/eva/opt ./
cd emcpy
pip install --upgrade --target /work/noaa/da/$USER/noscrub/eva/opt ./

export PYTHONPATH=/work/noaa/da/$USER/noscrub/eva/opt:$PYTHONPATH
export PATH=/work/noaa/da/$USER/noscrub/eva/opt/bin:$PATH

```