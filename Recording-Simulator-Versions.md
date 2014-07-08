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

