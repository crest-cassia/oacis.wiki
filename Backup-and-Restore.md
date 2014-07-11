Simulation resuls managed by OACIS are stored in a file system and MonogDB.
Here, how to backup and restore the data on OACIS is shown.
- Note:
  - `public directory` (you can see it on OACIS home dirctory) contains all directory according to simulators, parameter_sets, runs, analyzers and analyses, where we call the records on MongoDB `collection`.
  - Here, we use db_name "oacis_development" (you can find the db_name in config/mongoid.yml.).

## Backup `collections`

After you input the following command, you can get collection data in "./dump" directory.

1. Backup all `collection`

  Input the following command.

  ``` sh
  mongodump --db oacis_development
  ```

2. Backup a specified `collection`

  If you want to backup a specificated `collection`, input the following command

  ``` sh
  #get ObjectId of Simulator
  mongo oacis_development --eval 'db.simulators.find( { name: "ToyProblem01"}).map( function(u) { return u._id; } )'
  > ObjectId("526638c781e31e98cf000001")

  #get Simulator collection
  mongodump --db oacis_development --collection simulators -q '{_id: ObjectId("526638c781e31e98cf000001")}'
  #get ParameterSet collection
  mongodump --db oacis_development --collection parameter_sets -q '{simulator_id: ObjectId("526638c781e31e98cf000001")}'
  #get Run collection
  mongodump --db oacis_development --collection runs -q '{simulator_id: ObjectId("526638c781e31e98cf000001")}'

  #get ObjectIds of Analyzers
  mongo oacis_development --eval 'db.analyzers.find( { simulator_id: ObjectId("526638c781e31e98cf000001")} ).map( function(u) { return u._id; } )'
  > ObjectId("526638c781e31e98cf000004"),ObjectId("52fde12081e31ed67f00008b")

  #get Analyzer collection
  mongodump --db oacis_development --collection analyzers -q '{_id: { $in: [ObjectId("526638c781e31e98cf000004"),ObjectId("52fde12081e31ed67f00008b")]} }'
  #get Analysis collection
  mongodump --db oacis_development --collection analyses -q '{analyzer_id: { $in: [ObjectId("526638c781e31e98cf000004"),ObjectId("52fde12081e31ed67f00008b")]} }'
  ```

3. Backup `collections` related with a simulator

  If you want to backup `collections` related with a simulator, use a script `db_backup.rb`.

  ```sh
  #change directory to OACIS home
  cd /path/to/OACIS
  ./bin/db_backup.rb
  > Enter a name of Simulator
  SampleSimulator[Enter]
  ```

## Restore `collections`

  Input the following command.

```sh
mongorestore --db oacis_development /path/to/DB_data/dump/oacis_development
```

Tips:

  - Initialize db

    Input the following command.

    ```sh
    mongo  oacis_development --eval 'db.dropDatabase();'
    ```

  - Enabled OACIS functions via restoring `collections`
    - Display plots
    - Display parameter_set list, run list
    - E.t.c.

  - Enabled OACIS functions after restoring `collections` and restoring `public directory`
    - View files in result directory
    - Create new ParameterSet and/or Run
    - Download archives(.tar.bz2)

  - Overwritting collections
    - It is not recommended since OACIS will not run and may not work again without reinstalling it.
    - From the above reason, you should initialize db before restoring `collections`.
    - However, it is probably possible to restore collections which includes different names of simulators.
      - This is because the ObjectId is always unique when the simulator name is not same. See detail in [MongoDB ObjectId](http://docs.mongodb.org/manual/reference/object-id/).

  - Change the db_name before restoring `collections`
    - It is not recommended since you can not access to previous collections.

    ```sh
    #change directory to OACIS home
    cd /path/to/OACIS
    vim config/mongoid.yml
    ```

    ```diff
    - database: oacis_development
    + database: oacis_new
    ```

## Backup `public directory`

For example, OACIS archives result directories as following.


| `collection`    | id                       | path                                                                                                                            |
| --------------- |:------------------------:| :------------------------------------------------------------------------------------------------------------------------------ |
| Simulator       | 526638c781e31e98cf000001 | ./public/Result_development/526638c781e31e98cf000001                                                                            |
| ParameterSet    | 5327fbc281e31e035f000001 | ./public/Result_development/526638c781e31e98cf000001/5327fbc281e31e035f000001                                                   |
| Run             | 5327fbc281e31e035f000002 | ./public/Result_development/526638c781e31e98cf000001/5327fbc281e31e035f000001/5327fbc281e31e035f000002                          |
| Analysis on Run | 5384627781e31ea7d7000002 | ./public/Result_development/526638c781e31e98cf000001/5327fbc281e31e035f000001/5327fbc281e31e035f000002/5384627781e31ea7d7000002 |

Moreover, ziped archive files on Simulator(526638c781e31e98cf000001) are stored under the Simulator path.
Therefore, backup or restore file system so as to copy from or copy to all directories and files under public/Result_development/Simulator_path.

1. Backup all `public directory`

  - difference copy to local host

  ```sh
  rsync -av -P --delete /path/to/OACIS/public/Reuslt_development/526638c781e31e98cf000001 /path/to/backup_dir/Reuslt_development/
  ```

  - difference copy to remote host
  ```sh
  rsync -av -P --delete  -e "ssh -i ~/.ssh/id_rsa" /path/to/OACIS/public/Reuslt_development/526638c781e31e98cf000001 /path/to/backup_dir/Reuslt_development/
  ```

  - Tips:

    - By using `cp -r` or `scp -r`, the directory structure may not same as `public directory` structure.

2. Restore `public directory`

  - difference copy from local host

  ```sh
  rsync -av -P /path/to/backup_dir/Reuslt_development/526638c781e31e98cf000001 /path/to/OACIS/public/Reuslt_development/
  ```

  - difference copy from remote host

  ```sh
  rsync -avz -P -e "ssh -i ~/.ssh/id_rsa" username@oacishost:/path/to/backup_dir/Reuslt_development/526638c781e31e98cf000001 /path/to/OACIS/public/Reuslt_development/
  ```

  - Tips:

    - Initialize `public directory`

    ```sh
    rm -rf /path/to/OACIS/public/Result_development/*
    ```

      - Note: `collection` is not initialized when the above command. (See Initialize db on the above page.)

#### References
- MongoDB mongodump: (http://docs.mongodb.org/manual/reference/program/mongodump/)
- MongoDB mongorestore: (http://docs.mongodb.org/manual/reference/program/mongorestore/)
- MongoDB ObjectID: (http://docs.mongodb.org/manual/reference/object-id/)

### READ_ONLY Mode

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
