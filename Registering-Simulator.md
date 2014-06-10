## Requirements for the simulators

There are several requirements for the simulators registered in OACIS.

1. Output files must be created under the current directory or its subdirectory.
  - OACIS creates a temporary directory when executing a simulator. All the files in the temporary directory is included in the database.
2. Receive input parameters by command line arguments or JSON file.
  - When you give parameters using the command line arguments, the parameters are put into the command line in the defined order.
    - For example, a simulator having parameters `p1`, `p2` and `p3`, the command to execute a job is like
      ```sh
      ~/path/to/simulator.out {p1} {p2} {p3} {seed}
      ```
      where `seed` is the random number seed.
  - When you give parameters using JSON format, ...


## Fields of simulator

| Filed                  | Description                                       |
|------------------------|---------------------------------------------------|
|Name                    |Name of the simulator. It must be unique.          |
|Definition of Parameters |Definitions of input parameters of the simulator. |
|Preprocess Script       |A command that is executed when each job is submitted. |
|Command                 |A command to execute simulation.
|Pirnt version command   |A command to print simulator version.              |
|Input type              |Select "Argument" or "JSON". Format of the input parameters. |
|Support mpi             |If set to true, the simulation command is executed with `mpiexec` |
|Support omp             |If set to true, "OMP_NUM_THREADS" environment variable is set in a job script. |
|Description             |An explanation of the simulator.                   |
|Executable_on           |Hosts on which the simulator is executed.          |

#### Note
- **Name**:
  - It must consist of ascii characters, numbers, and underscores. It must be unique.
- **Definition of parameters**:
  - Each simulator has several parameter definitions each of which corresponds to each parameter.
  - Each parameter definition consists of name, type, default value, and its description.
    - Name is the name of the parameter. It must be unique in the simulator.
    - For type, you can select from "Integer", "Float", "String", and "Boolean".
    - Default value is the default value of the parameter.
    - Description is an optional field. It is an explanation of that parameter.
  - You may append a parameter definition after you created a simulator.
    - For example, when you want to extend the simulator to have another control parameter, you can append another parameter definition. Then, the values of the new parameter for existing parameter sets are set to its default value.
- **Preprocess script**:
  - command that is executed before each simulation job is submitted. This command is usually used for preparing some input files.
  - This is executed in a login node.
  - Leave it blank if you do not have to execute a command.
- **Command**:
  - This command is embedded in the job script.
  - Since the job is executed in a temporary work directory, please specify the command by an absolute path or a relative path from home directory.
    - e.g., ~/path/to/simulator.out
  - If you want to run this simulator at several hosts, the path of the simulator must be same for all hosts because the same command is used.
    - Specifying the path by a relative path from the home directory is a good practice since an absolute path may be different for each host.
- **Print version command**:
  - A command to print the version of the simulator to the standard output.
    - for example, `~/path/to/simulator.out –version`
    - if your simulator is managed using git, `cd ~/path/to && git describe --always` is one reasonable choice.
- **Support MPI**, **Support OMP**:
  - If your simulator is executed as a MPI (and/or OpenMP) job, please check these to be true.
    - If support_MPI is checked, the command is executed using `mpiexec` command.
  - If these are checked, you can specify number of processes (threads) when creating a run.
    - The number of MPI processes is embedded in the job script like `mpiexec -n {num_procs} {command} ...`.
    - The number of OMP threads is embedded in the job script like `export OMP_NUM_THREADS={omp_threads}`.
- **Descriptoin**:
  - An optional field.
  - Fill in an explanation about the simulator. The explanation is shown in the simulator page.
    - The [markdown syntax](http://daringfireball.net/projects/markdown/syntax) is available.
