# Install obs-monitor

Obs-monitor will run on hera, orion, and wcoss2.  A custom python environment which will simplify installation is planned, but not yet implemented.  Until that is available the setup steps for each supported machine are described below.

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

### orion

