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
(If you just want to see what is going on, use `echo` command.)

The result files created by the simulator must be in the current directory.
When running a simulator, OACIS creates a work directory for each run, and the simulation command is executed there.
All the output files included in the work directory or its subdirectory are stored after the job finishes.

To summarize, the requirements for the simulators are
- receive parameters as command line arguments
  - the last argument is the random number seed
- create output files in the current directory or its sub-directories

There are a few other requirements for the simulator. These are shown in [[Registering Simulator]] page.

(Optional) You can give input parameters in JSON format instead of command line arguments. Please see advanced usage page. (TODO)

### registering a Host

To execute a simulator, you need to register a host on which simulators are executed.
Because OACIS connects to the remote host via **ssh key authentication**, please set up your remote host so that it allows the key authentication from the server where OACIS is running.
(To do this, copy and paste your public key to ~/.ssh/authorized_keys on the remote server and `chmod 600 ~/.ssh/authorized_keys`. In case your key requires a passphrase, use ssh-agent.)

Let's register "localhost" as a sample in this tutorial. Edit "authorized_keys" file to include your public key. Check the connection by `ssh localhost`. It is ready if you can login without password authentication.

Click [Host] in the navigation bar, and click [New Host] button to register a new host. Please fill in the fields as follows. (Leave other fields default values.)

- Name: localhost  (You can set an arbitrary name.)
- Hostname: localhost
- User: {your user name}
- Work base dir: "~/oacis_work" (You can set an arbitrary empty directory here.)

[[images/minimum_usage/creating_host.png|align=center|width=400px]]

You will find the details of other fields at [[Registering-Host]] page.

Please make directory "~/oacis_work" in advance. Below this directory, work directories for each job are created.

### creating a Simulator

1. Click [Simulators] button in the navigation bar.
2. Click [New simulator] button and you will find a form to register a new simulator.
3. Fill the form as follows. Leave the other fields default. Explanations for these fields are shown in [[Registering-Simulator]] page.
  - Name: "a_sample_simulator"
  - Definition of parameters:
    - name: "p1", type: "Integer", default: 0, description: (you may leave it blank)
    - name: "p2", type: "Float", default: 5.0, description: (you may leave it blank)
  - Command: ~/path/to/simulator.out  (Change this according to your environment.)
  - Executable_on: "localhost"
4. Click [Create Simulator] button and you will find a new simulator is registered to OACIS.

[[images/minimum_usage/creating_simulator.png|align=center|width=400px]]

### creating a ParameterSet

If you click a simulator in the simulator index page, you will find a list of parameter sets. Since no parameter sets have been created, you will find an empty list.

At the bottom of that page, a button [New Parameter Set] is displayed. Click it and you will find a form to create a parameter set.

Please fill in {p1: 3, p2: 1.0} and click [Create] button. Then a new parameter set is created.

Tips:
- you can also create a run in this form. To create a run, please select number of runs up to which runs are created.
- You can create multiple parameter set at once. If you input comma separated values, multiple parameter sets are created.
  - For example, if you input {p1: "1,2,3,4,5", p2: "1.0,2.0"}, 10 parameter sets are created.
  - The number of parameter sets you can create at once is limited to 100 to prevent huge number of parameter sets are wrongly created by input errors.
    - If the number of created parameter sets exceeds 100, you will get an error message.
  [[images/minimum_usage/creating_parameter_set.png|align=center|width=400px]]

### creating a Run (job submission)

Create a run to submit a simulation job.
In "Create New Runs" form, select number of runs and a host to submit to. Here please select "localhost".

[[images/minimum_usage/creating_run.png|align=center|width=400px]]

After you created a job, the job will automatically submitted to the specified host.

### checking job status

Clicking "Jobs" button in the navigation bar shows you a list of jobs.
The status of the job is "created" when the job is created.
When submitted to the remote host, the status of the run changed to "submitted".
After the job starts, the status becomes "running" and then it becomes "finished" or "failed" depending on the return code of the simulator.
In the list, runs having each status are shown.

[[images/minimum_usage/checking_job_status.png|align=center|width=400px]]

### accessing the job results

After the job is finished, you can access the result file at each run's page.
In that page, links to all the result files are shown. If a figure file is included, a thumbnail is shown in that page.
If you click "About" tab, detailed information such as execution date and elapsed times are shown.
The path where the result files are stored are also shown.

[[images/minimum_usage/accessing_job_results.png|align=center|width=400px]]
