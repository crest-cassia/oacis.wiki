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

[[/images/sync_oacis.png|align=center|height=300px]]

When you want to share your results with the researcher at a remote site, READ_ONLY mode of OACIS is quite useful.
If you launch OACIS in READ_ONLY mode, creating collections (simulators, parameter sets, runs, hosts, analyzers, and analyses) are prohibited, so it is not possible to submit a job or register a simulator.
Therefore, you can more safely run OACIS server in a public network. (If you want to limit accessible people, please add authentication.)

Typical work flow is the following. (See the above figure.)

1. A researcher submit jobs to his computational server.
    - the results are stored in his OACIS.
2. The researcher synchronize his data to the remote OACIS server using backup and restore commands.
    - OACIS server in the public network is in READ_ONLY mode.
3. Collaborators see the results uploaded by the researcher.
4. The researcher regularly synchronizes the remote server.

''IMPORTANT'': Again, please let me emphasize that you should not launch OACIS in a public network without READ_ONLY mode because a malicious user can invoke any commands.

To launch OACIS in READ_ONLY mode, create `config/user_config.yml` file as follows and restart the server.

```user_config.yml
---
read_only: true
```

To synchronize result files, the following is a sample script.

```sh
#!/bin/bash -eu
mongodump --db oacis_development
rsync -av --delete public/Result_development remote_server:/path/to/oacis/public
rsync -av --delete dump remote_server:/path/to/oacis
ssh remote_server "mongo oacis_development --eval 'db.dropDatabase();'"
ssh remote_server "mongorestore --db oacis_development /path/to/oacis/dump/oacis_development"
```
