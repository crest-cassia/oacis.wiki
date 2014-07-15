## About analyzers in OACIS

Usually we need to analyze the simulation results to interpret the simulation results.
We can define such post-processes called "analyzer".

There are two types of analyzers in OACIS.
One is to analyze the result for a run ("on_run" type), and the other is to analyze the results for all the runs in a certain parameter set ("on_parameter_set" type).

Examples of the "on_run" analysis include visualizing the results from snapshots of the simulations, making a plot of the results, and calculating the average value of a time-series data.
The "on_parameter_set" analysis is typically calculating the ensemble averages and their statistical errors.

In OACIS, the collection created by an analyzer is called "analysis".
The relation between "analyzer" and "analysis" is similar to the relation between "simulator" and  "run".
