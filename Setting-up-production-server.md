## Install docker on amazon linux 2 (a lot of issues)
![fc51af68f30228cf2bc666bbe4496087](https://user-images.githubusercontent.com/66833685/195836015-1fa2bb35-aa31-4240-8869-6dd39415b43f.png)

port 80 being used...
service nginx stop

## Create backup of the db
To create a backup dump of the Postgres database, run the following shell command: 

`docker exec -t name_of_db_container pg_dumpall -c -U nexpo > name_of_dump.sql`

**NOTE:** Store the dump file on a secure and private instance as it contains sensitive data about the content of the db. 

## Restore db from backup
To restore the db from a backup dump, run the following shell command: 

`cat name_of_dump.sql | docker exec -i name_of_db_container psql -U nexpo`

## Generate migration-script
To generate a script that applies generated migrations to the db, run the following shell command: 

`dotnet ef migrations script --idempotent > name_of_migration.sql`

**NOTE**: Remove the two first lines in the generated script as they are simply just output from the build-process. 

## Apply migration to db
To apply the migration to the production db, use the generated script and run the following shell command: 

`cat name_of_migration.sql | docker exec -i name_of_db_container psql -U nexpo`