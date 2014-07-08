We often find our simulation program has a bug. This is especially likely to happen when the simulation program is not mature enough.
In that case, we need to re-execute the simulation runs which include bugs. So we need to record which version of the simulator is used for each run.
In this page, you will learn how to record the simulator version.

## registering "print_version_command"
- When registering a simulator, you will find a form for `print_version_command`.
- This command is invoked when each run is executed. The standard output of this command is recorded as the simulator version of that run.
    - For example, if your simulator accepts "--version" option, please fill in `~/path/to/simulator.out --version`.
    - The recorded simulator version is shown in the list of run's table.

Tips:
- If you are using git for the version control of the simulator, you can use the hash value of the commit as the simulator version. Then print_version_command looks like this.

    ```sh
    cd ~/path/to; git describe --always
    ```

- If the version information is saved in a file, the command should be

    ```sh
    cat ~/path/to/build_log.txt
    ```

## replacing the runs
- If a certain version of the simulator turned out to have a bug, you can replace the runs executed with the invalid simulator.
- Using command-line-interface (CLI), these runs are destroyed and replaced with new runs having the same parameters as the old ones.
- CLI command looks like this.

```sh
./bin/oacis_cli replace_runs -s 5226f430899e532cf6000008 -q simulator_version:0.0.1
```
(Please replace the simulator_id and the version according to your environment.)

- CLIs to destroy runs with specific versions are also provided. Please refer to the document for CLI.
