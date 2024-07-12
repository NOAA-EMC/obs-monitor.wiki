# Image Generation

### Creating plots

Plots are created in obs-monitor using the `driver/runObsMon.sh` script.  This takes 3 arguments as input:
* -m | --model  model or experiment name (i.e. gfs, exp1, etc)
* -p | --pdate  plot date in YYYYMMDDHH.  This is the **_ending_** cycle, so a time series is this cycle and **_n_** earlier cycles.
* -y | --yaml   plot yaml file containing the requested plots (see below)

### Plot yaml file

An example of a comprehensive plot yaml file is `parm/gfs/gfs_plot.yaml`.

The format for the input plot yaml file is a header containing:
* **model** model or experiment name
* **cycle_interval** in hours
* **data** location of data files

The plot yaml file must then include one or more of these categories:
* **satellites**    radiance and ozone data sources
* **minimization**  gsi minimization data
* **observation**   conventional observational data

Each of the categories has its own requirements for format/contents.  Please see the example `parm/gfs/gfs_plot.yaml` for those formats.

### Available plot types

These are all in `parm/gfs` and probably need to be moved to `parm` or `parm/plots`.

### Data

As mentioned above the header of the input plot yaml file must include a **data** entry.  This is the location of the data directory containing one or more of these subdirectories:
* **con_data**  for conventional data
* **min_data**  for GSI minimization data
* **ozn_data**  for ozone data
* **rad_data**  for radiance data

It's necessary to populate whichever subdirectory(ies) matches the requested plots in the input plot yaml file.  Eventually a front end data arranging mechanism will be added to obs-monitor.  Until that's added these directories have to be populated manually.

NOTE:  The data subdirectories need to contain the legacy data files as well as the supporting control (*.ctl) files.

