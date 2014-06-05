## Host fields

These are the fields that each host has.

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

Note:
- SSH connection from the server OACIS is running must be established via key authentication.
  - In other words, SSH connection is established by the command `ssh -i {SSH key} {User}@{Hostname}:{Port}`.
- After each job has finished, OACIS downloads the result files from the remote host.
  - If you share the drive using NFS or other protocols, OACIS uses file copy command instead of SFTP.
