Simulation resuls managed by OACIS are stored in a file system and MonogDB.
Here, the procedures for creating a backup and restoring the data are shown.

- Note:
  - All the output files are stored under `public` directory which you can find in OACIS home directory.
  - Records are stored in db named "oacis_development" by default.
    - If you changed the name of the db, please change the commands shown in this page appropriately.

## Making a backup

### Backup of DB

The following command makes a serialized files into "./dump" directory.

- to dump all the collections, run the following command

  ``` sh
  mongodump --db oacis_development
  ```

- to dump the collections which belongs to a simulator, use db_backup command in the bin directory

  ```sh
  ./bin/db_backup.rb   # you are asked to input the name of the simulator
  ```

### Backup of files

Result files are stored in `public/Result_development` directory.
Under this directory, sub-directories are created for each simulator where results for each simulator are stored.

- to make a backup for all the simulators, make a copy of the "Result_development" directory.
  - please refer to the help of rsync for the command-line options

  ```sh
  rsync -av -P --delete /path/to/OACIS/public/Result_development /backup_dir
  ```
  - Tips:

    - We recommend to use `rsync` rather than `cp -r` or `scp -r` because the directory structure may change when a directory already exists in the target directory.

- to make a backup for a specific simulator, make a copy of "Result_development/{simulator_id}" directory.

  ```sh
  rsync -av -P --delete /path/to/OACIS/public/Result_development/XXXX /backup_dir/Result_development
  ```

## Restoring the data

### Restoring DB
- Run the following command,
  - IMPORTANT! : the command deletes all the collections used in OACIS. Please make sure the database is properly dumped before running the command.

```sh
# clear the existing collection first.
mongo  oacis_development --eval 'db.dropDatabase();'
mongorestore --db oacis_development /path/to/DB_data/dump/oacis_development
```

### Restoring files

- To restore `public directory`, run the following command

  ```sh
  rsync -av -P /backup_dir/Result_development /path/to/OACIS/public
  ```

  - Tips: to initialize public directory

    ```sh
    rm -rf /path/to/OACIS/public/Result_development/*
    ```

#### References
- MongoDB mongodump: (http://docs.mongodb.org/manual/reference/program/mongodump/)
- MongoDB mongorestore: (http://docs.mongodb.org/manual/reference/program/mongorestore/)
- MongoDB ObjectID: (http://docs.mongodb.org/manual/reference/object-id/)

## READ_ONLY Mode

[[/images/sync_oacis.pdf|align=center|height=400px]]

Considering to share your simulation results with remote researchers, you can run OACIS on a public host.
In the above case, to make the public host be safe, you should run OACIS with READ_ONLY mode.
When OACIS is running with READ_ONLY mode, users can only view the list of ParameterSet, the results on Run, and so on.

- Disable actions
  - Create, Edit and Destroy for all objects including Host.

- How to run OACIS with READ_ONLY mode

  - Start OASIC with the following command.

  ```sh
  bundle exec rake daemon:start OACIS_READ_ONLY=1
  ```
- Tips:

  - Shearing your results

    You can run two OACIS processes on local host and public host. Then you can backup OACIS on local host and restore the data on public host on a periodic basis. This is a simple way to share your data with the others.