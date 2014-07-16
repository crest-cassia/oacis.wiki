## About analyzers in OACIS

### Data structure overview
Usually we need to execute a post-process against the simulation results in order to get valuable information from them.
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
- When an analyzer is executed, a temporary directory is created, and in the temporary directory the  command is executed.
  - Similar to a simulator, files created in the working directory is saved as is on the OACIS server. So your analyzer create output files on or below the current directory.
  - If the `_output.json` is included in the output files, ...

### Auto-run option
- OACIS has a function of automatic creation of analyses.
  - For a "on_run" analyzer, you can set auto-run options "yes", "first-run-only", and "no" to an analyzer.
    - When "yes", 
You can automatically create an analysis 

### Requirements for analyzers
