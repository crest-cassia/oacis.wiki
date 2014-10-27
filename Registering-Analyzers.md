## About analyzers in OACIS

### Data structure overview
Usually we need to execute a post-process against the simulation results in order to get information from them.
Such post-processes are called "analyzer" in OACIS.

- There are two types of analyzers you can define.
  - One is to analyze the result for a run ("on_run" type), and the other is to analyze the results for all the runs in a certain parameter set ("on_parameter_set" type).
    - Examples of the "on_run" analysis include visualizing the results from snapshots of the simulations, making a plot of the results, and calculating the average value of a time-series data.
    - The "on_parameter_set" analysis is typically calculating the ensemble averages and their statistical errors.
- In OACIS, the collection created by an analyzer is called "analysis".
  - The relation between "analyzer" and "analysis" is similar to the relation between "simulator" and  "run".

[[/images/LayeredDataWithAnalysis.png|align=center|height=400px]]

This figure shows an overview of the data structure including analyzer and analysis.
- An analyzer belongs to a simulator.
    - In this figure, two analyzers ("AnalyzerA" and "AnalyzerB") are added to "SampleSimulator".
    - AnalyzerA and AnalyzerB are "on_run" and "on_parameter_set" type, respectively.
- An analysis belongs to either run or parameter_set depending on the type of the analyzer.
    - In this figure, "Analysis1", "Analysis2", and "Analysis3" belongs to runs. These are made by "AnalyzerA" whose type is "on_run".
    - "Analysis4" belongs to a parameter_set. This analysis was created by "AnalyzerB" which is "on_parameter_set" type.
- Although not explicitly shown in this figure, multiple analyses are created for a run or a parameter_set.

You can assign a set of parameters to an analysis.
For example, let us consider an analyzer which calculates a time average for a time-series result.
Usually an initial interval is removed from the analysis to let the time series equilibrated.
In such case, you can specify the skip duration by making your analyzer accept a parameter.
You can set the definition of these parameters when registering an analyzer.

### How analyzers are executed

- Analyzer processes are executed as background jobs on the server where OACIS is running, i.e., localhost.
  - Therefore, analyzer must be set up in advance so that OACIS can properly execute the analyzer on the OACIS server.
    - When registering an analyzer, you need to set the command to execute the analyzer on localhost.
  - When you create an analysis, the analyzers are automatically executed in order of creation.
- Likewise simulators, the results of the analyzers are stored automatically, and you can access them from a web-browser.
  - Elapsed times, execution date and other meta-information are also stored similarly.
- When an analyzer is executed, a temporary directory (called "work directory) is created, and in this  directory the analyzer command is executed.
  - Similar to a simulator, files created in the working directory is saved as is on the OACIS server. So your analyzer must create the output files under the current directory.
  - If the `_output.json` is included in the output files, the file is parsed and stored in `result` field of the analysis.
- The analyzed files (result files of runs) are also copied into the work directory.
  - How these files are copied depend on the type of the analyzer. Details are shown later.

### An example of on_run analyzer

Here, let us register an analyzer which create a plot of a time series.
We assume the simulator creates a result file which shows time series in the following format.
The first and second column shows the time step and the data respectively.

```
1 0.25
2 0.3
3 0.4
...
```

When an analyzer is executed, the results of the run is copied below `_input/` directory.
An analyzer should be implemented so that it reads the file in this directory.

For example, let us create a plot using gnuplot.
Create a .plt file as follows and save it in a path (e.g. '~/path/to/plot_timeseries.plt').

```
set term postscript eps
set output "sample.eps"
plot "_input/time_series.dat"
```

Now, let us register this analyzer to OACIS.
Click [About] tab of the simulator, and then you'll see a button to register a new analyzer.
Click it, and fill in the form as follows.

| Field  | input           |
|:------:|:----------------|
| Name   | sample_analyzer |
| Type   | on_run          |
| Command| gnuplot ~/path/to/plot_timeseries.plt |

Other field is explained later.

After registering analyzer, you can execute analyzer after a Run is finished.
The result of analysis is also accessible from a web-browser as the result of runs.

If you set "auto_run" field to "yes", the analyzer is executed automatically after a run finished successfully.
If you choose "first run only", the analyzer is executed automatically for the first successfully finished run for each parameter set.

If an analyzer receive parameters, the parameters are written into "_input.json" file in the following format.
"analysis_parameters" and "simulation_parameters" respectively correspond to the parameters of analysis and run.

```
{
 "analysis_parameters": {
   "x": 0.1,
   "y": 2
 },
 "simulation_parameters": {
   "L": 32,
   "T": 0.5
 }
}
```

### An example of on_parameter_set analyzer

Analyzer for a parameter set is similar to that for a run except for the files stored in "_input" directory and the format of "_input.json".

Files of the runs are stored as follows.

```
_input/
  #{run_id1}/
    xxx.txt
    yyy.txt       # result files of run_id1
  #{run_id2}/
    xxx.txt
    yyy.txt       # result files of run_id2
 .....
```

The input parameter is given by "_input.json" in the following format.

```
{
  "analysis_parameters": {
    "x": 0.1,
    "y": 2
  },
  "simulation_parameters": {
    "L": 32,
    "T": 0.5
  },
  "run_ids": [
    "run_id1",
    "run_id2",
    "run_id3"
  ]
}
```

You can choose "yes" or "no" for "auto_run" field.
If "yes", it is automatically executed when all the runs belonging to a parameter set becomes either "finished" or "failed".

## Requirements for the analyzers

Similar to simulators, there is a requirement for the analyzers registered in OACIS.

1. Output files must be created under the current directory or its subdirectory.
  - OACIS creates a temporary directory when executing an analyzer. All the files in the temporary directory is included in the database.

## Fields of analyzer

| Filed                  | Description                                       |
|------------------------|---------------------------------------------------|
|Name                    |Name of the analyzer. It must be unique in a simulator. |
|Type                    |"on_run" or "on_parameter_set"                     |
|Definition of Parameters |Definitions of input parameters of the analyzer. can be empty. |
|Command                 |A command to execute analyzer.                     |
|Pirnt version command   |A command to print analyzer version.               |
|Auto Run                |Whether analyzer is executed automatically or not. |
|Description             |An explanation of the simulator.                   |

#### Note
- **Name**:
  - It must consist of ascii characters, numbers, and underscores. It must be unique in a simulator.
- **Definition of parameters**:
  - If the analyzer does not require a parameter, leave it blank.
  - Each parameter definition consists of name, type, default value, and its description.
    - Name is the name of the parameter. It must be unique in the simulator.
    - For type, you can select from "Integer", "Float", "String", and "Boolean".
    - Default value is the default value of the parameter.
    - Description is an optional field. It is an explanation of that parameter.
- **Command**:
  - This command is called when executing the analyzer.
  - Since the job is executed in a temporary work directory, please specify the command by an absolute path or a relative path from home directory.
    - e.g., ~/path/to/simulator.out
- **Print version command**:
  - A command to print the version of the analyzer to the standard output.
    - for example, `~/path/to/analyzer.out –version`
    - if your simulator is managed using git, `cd ~/path/to && git describe --always` is one reasonable choice.
- **Descriptoin**:
  - An optional field.
  - Fill in an explanation about the analyzer.