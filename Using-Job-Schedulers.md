When using HPCs, it is usually required to submit a job using a job scheduler such as Torque.
Here, the way to submit a job through a job scheduler is described.

## About XSUB
- To use a job scheduler, we need to introduce the program **XSUB**.
- XSUB is a wrapper script to support various job schedulers and is available at https://github.com/crest-cassia/xsub.
  - Because job schedulers often have its own I/O format, we usually have to change job scripts to conform with its dialect.
  - XSUB is a wrapper script to absorb the difference between various job schedulers.
<img src="https://cloud.githubusercontent.com/assets/5601253/3930847/998bb65e-244d-11e4-867f-fc5a786b7f97.png" width="500px"/>

## Using XSUB

1. First, install XSUB on computational hosts. Then **xsub**, **xstat**, **xdel** commands are available.
  - OACIS uses these commands to submit a job, get status, and cancel a job.
    - XSUB is designed so that it is extendable to support various schedulers.
  - For the installation procedure of XSUB, please refer to [README](https://github.com/crest-cassia/xsub/blob/master/README.md) of xsub.
  - Please note that OACIS executes _xsub_ commands from **bash**. Please edit `~/.bashrc` so that PATH contains `xsub/bin` directory.
2. Edit Host on OACIS and select **scheduler_type** to be **xsub**.
  - OACIS get a list of required parameters for xsub when saving a Host.
    - For example, a host has a torque scheduler, parameters _"mpi_procs", "omp_threads", "ppn", "elapsed"_ are required.
3. When creating a Run, a form for setting host parameters appears.