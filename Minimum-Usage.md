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

There are a few other requirements for the simulator. These are shown in [[Registering-Simualtor]] page.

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

You will find what the other fields are at [[Registering-Host]] page.

Please make directory "~/oacis_work" in advance. Below this directory, work directories for each job are created.

### registering a simulator

1. Click [Simulators] button in the navigation bar.
2. Click [New simulator] button and you will find a form to register a new simulator.
3. Fill the form as follows. Leave other fields default. Meaning of other fields are shown in [[Registering-Simulator]] page.
  - Name: "a_sample_simulator"
  - Definition of parameters:
    - name: "p1", type: "Integer", default: 0, description: (leave it blank)
    - name: "p2", type: "Float", default: 5.0, description: (leave it blank)
  - Command: ~/path/to/simulator.out  (Change this according to your environment.)
  - Executable_on: "localhost"
4. Click [Create Simulator] button and you will find a new simulator is registered to OACIS.

