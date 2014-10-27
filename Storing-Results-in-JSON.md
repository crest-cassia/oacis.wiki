By default, all the output files are stored in the file system.
In addition, you can store the values of the results in MongoDB.
Since the results stored in DB are easily plotted in the web-UI, you can instantly visualize the results obtained from multiple jobs.

## Preparation of the Simulator
To store the results in DB, the output file must be a [JSON](http://json.org/) file.
The output file name must be `_output.json`. If `_output.json` is included in the output files, OACIS loads this JSON file and store them in DB.

A sample output would look like the following.
```json
{
  "final_value": 0.25,
  "number_of_cycles": 5,
  "a_hash_result": {"a": 0.5, "b": 0.2, "c": 0.9}
}
```
The result must be an object. You can use any string without "." as a key. (When the key includes ".", the results are not stored in DB.)
We recommend to use a unified format in a simulator because a unified key is convenient for plotting.

Similarly, `_output.json` created by an Analyzer is also stored in DB.

## Plotting

You can plot the stored value in OACIS UI.
In the parameter set page, click "Plot" tab and you'll find a form for plot.
Select "Plot type", and what to plot.

For example, if you want to make a line plot whose x-axis is "p1" and "y-axis" is "final_value" in the result JSON, select "Line plot", "p1", and ".final_value". Then, you'll find a plot to be generated.

Note:
- The error bar in line plot shows a standard error calculated by independent runs.
- To plot a result created by an Analyzer, select "(Analyzer name).(result_key)".
