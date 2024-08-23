# Image Generation

### Plot process overview

Plots in obs-monitor are created in a three step process.  
1. The user provides a **plot yaml** file as input.  This tells obs-monitor where the data is located and which plot template(s) (described below) are to be used.  
2. Obs-monitor then expands the requested plot template(s), dynamically inserting the requested date and data information to create temporary yaml files.  
3. These temporary files then are fed into `eva` which ingests the requested data and generates the plot(s).

### Plot driver script

The plot process is initiated when the user runs the `obs-monitor/driver/runObsMon.sh` script.  This script takes 3 arguments as input:
* -m | --model  model or experiment name (i.e. gfs, exp1, etc, default is 'gfs')
* -p | --pdate  plot date in YYYYMMDDHH.  This is the **_ending_** cycle, so a time series is this cycle and **_n_** earlier cycles.  This must be specified; there is no default.
* -y | --yaml   plot yaml file containing the requested plots (see below) 

### Plot yaml file

An example of a comprehensive plot yaml file is `obs-monitor/parm/gfs/gfs_plot.yaml`.

The format for the input plot yaml file is a header containing:
* **model** model or experiment name
* **cycle_interval** in hours
* **data** location of data files

The plot yaml file must then include one or more of these categories:
* **satellites**    radiance and ozone data sources
* **minimization**  gsi minimization data
* **observation**   conventional observational data

Each of the categories has its own requirements for format/contents.  Please see the example `obs-monitor/parm/gfs/gfs_plot.yaml` for those formats.  Note that precise indentation is a requirement of yaml.  

### Available plot templates

The input yaml file will contain a `plot_list` dictionary which must include a plot name.  This name corresponds to the available plot templates located in `obs-monitor/parm/templates`.  Note that the name in the yaml file will be all in lower case, space delineated, and with no file extension, while the actual template name is in initial lower case, then camel case with the file extension (i.e. `min summary` refers to `minSummary.yaml`).   Again please see `obs-monitor/parm/gfs/gfs_plot.yaml` for additional examples of this usage.

  ``` 
     plot_list:
       plot: min summary
  ```

### Data

The header of the input plot yaml file must include a **data** entry.  This is the location of the data directory containing one or more of these subdirectories:
* **con_data**  for conventional data
* **min_data**  for GSI minimization data
* **ozn_data**  for ozone data
* **rad_data**  for radiance data

It's necessary to populate whichever subdirectory(ies) matches the requested plots in the input plot yaml file.  Note that a front end data arranging mechanism will be added to obs-monitor, but until that is available these directories have to be populated manually.

**NOTE**:  The data subdirectories need to contain both the legacy data files as well and the associated control (*.ctl) files.


### Output

* Plots will be in subdirectories of the working space:  `stmp/obsmon/${model}/Plot/[line_plots|map_plots]`.
* Log files will be placed in `ptmp/OM_logs/${model}`.

**NOTE**:  stmp and ptmp definitions are located in `Obs-Monitor/parm/OM_config`.

Future updates will move the plots to a designated location and (optionally) remove the working directory.