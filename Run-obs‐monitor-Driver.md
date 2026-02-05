# Running Observation Monitoring Driver

The following instructions provide steps on how to run the `obs-monitor` driver. 

1. Clone the obs-monitor repository and cd into the directory:

```git clone --recursive https://github.com/NOAA-EMC/obs-monitor.git && cd obs-monitor```


2. Set up the ursa module files:
```
module use modulefiles
module load obs-monitor/ursa
```

3. Once the environment is set up, we need to run `../obs-monitor/dev/workflow/generate_workflow_xml.py`. Run:

```cd dev/workflow```

There are sample yamls available for the different observation types on ursa. Use these sample yamls to model your own. For this example,  the atmos sample yaml is being used to create the following on Ursa:

```
pslot: "obsmon_gdas"
component: "atmos"       # list or comma-separated string both ok
start_date: "202601261200"        # YYYYMMDDHHMM
end_date: "202601270000"        # YYYYMMDDHHMM
interval_hours: 6
cycles: 3

paths:
  obsmondir: "/path/to/obs-monitor"
  expdir: "/path/to/obsmon_exp_atmos"
  rundir: "/path/to/obsmon_runtime_atmos"
  comroot: "/path/to/obsmon_save_atmos"
  dataroot: "/path/to/dataroot"

run: "gdas"
hpc:
  account: "da-cpu"
  queue: "batch"
  scheduler: "slurm"
resources:
  walltime: "00:15:00"
  task_nodes: "1:ppn=1:tpp=1"
  task_mem: "4G"

flags:
  copy_data: false
  keep_data: True
  create_stubs: True
```

4. Run the following to produce the rocoto workflow:

`python generate_workflow_xml.py -y <user’s_yaml>.yaml`

When completed, there should be output letting you know where the rocoto workflow was written to.


cd to your EXPDIR/PSLOT directory that was just created above and confirm a $PSLOT_obsmon_rocoto.xml file has been created. Check out the XML and make sure your inputs from above match what is in the file. Then, load the rocoto module if it is not already loaded:

`module load rocoto/1.3.7`

5. Run rocoto and submit the job:

`rocotorun -w $PSLOT_obsmon_rocoto.xml -d $PSLOT_obsmon_rocoto.db`

Log files will be saved in $COMROOT. Any errors from here on out will be in this logger.

Figures will be created in your $RUNDIR directory and then copied over to $COMROOT in a directory as `/gdas.YYYYMMDD/..` This directory mirrors that of global-workflow. 