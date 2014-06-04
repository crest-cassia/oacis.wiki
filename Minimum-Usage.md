In this page, a basic tutorial for OACIS is shown.
Here, we are going to register a sample simulator and submit a job to a host.
You will find the basic usage of OACIS.

## Table of Contents
0. about a sample simulator
1. registering a Host
2. registering a Simulator
3. creating a ParameterSet
4. submitting a job
5. checking job status
6. accessing the job results

### about a sample simulator

To execute a simulator, first you need to prepare a simulator by yourself.
Let's consider a sample simulator which has input parameters "p1"(Integer), "p2"(Float), and a random number seed.

Please prepare your simulator so that it accepts its parameters as command line arguments as follows.

```sh
~/path/to/my_simulator.out {p1} {p2} {seed}
```
where `{p1}`, `{p2}`, and `{seed}` are expanded to be actual values.

Simulators must be built on the remote host in advance by yourself.
OACIS does not prepare your executables. What OACIS knows about a simulator is the command to run the simulator, i.e., `~/path/to/my_simulator.out` in this case.

The result files created by the simulator must be in the current directory.
When running a simulator, OACIS creates a work directory for each run, and the simulation command is executed there.
All the output files included in the work directory or its subdirectory are stored after the job finishes.

To summarize, the requirements for the simulators are
- receive parameters as command line arguments
- create output files in the current directory

(Optional) You can give input parameters in JSON format instead of command line arguments. Please see advanced usage page. (TODO)

### registering a Host

To execute a simulator, you need to register a host on which simulators are executed.
Because OACIS connects to the remote host via ssh key authentication, please set up your remote host so that it allows the key authentication from the server where OACIS is running. (To do this, copy and paste your public key to ~/.ssh/authorized_keys on the remote server and `chmod 600 ~/.ssh/authorized_keys`.)

Let's register "localhost" as a sample in this tutorial. Edit "authorized_keys" file to include your public key.

Click [Host] in the navigation bar, and click [New Host] button to register a new host. Please fill in the fields as follows. (Leave other fields default values.)

- Name: localhost  (You can set an arbitrary name.)
- Hostname: localhost
- User: <your user name>
- Work base dir: "~/oacis_work" (You can set an arbitrary empty directory here.)

"Work base dir" can be any empty directory which is writable. Below this directory, the jobs are executed.


## Host fields
|field               |explanation                        |
|--------------------|-----------------------------------|
|Name          |Name of this host used in OACIS. You can specify any name, but must be unique. |
|Hostname      |hostname or IP address                                                         |
|User          |user name on the remote host.                                                  |
|Port          |port number to which SSH is connecting. (default: 22)                          |
|SSH key       |path to the SSH private key. (default: ~/.ssh/id_rsa)                          |
|Scheduler Type |Job scheduler type. You can select from none(do not use a scheduler), torque, pjm, or pjm_k. |
|Work base dir |A path to the work directory on remote host. Simulations are executed below this directory. |
|Mounted work base dir |If the work directory on the remote host is mounted on the OACIS server, set the path to mounted work base dir. File copies are executed by copy instead of SFTP to improve the performance. |
|Max num jobs  |Jobs are submitted to the host up to this number. (default: 1)                 |
|MPI processes |Minimum and maximum numbers of MPI processes. When creating a run, the number of MPI processes is limited to this range. |
|OMP threads   |Same as above but for OpenMP threads.                                          |
|Template      |Template for generating a job script. Variables shown as `<%= ... %>` are expanded. |
|Definition of Host Parameters |Variables used in the template. These are called "host parameters". Name of the variable, its default value, and its format (specified in regular expression) must be given. |
|Executable simulators |Simulators executable on the host.                                     |
