# Overview

We do daily database exports for 2 purposes:
* Backing up the full database into files (with the intent of transferring these files off-site at some point)
* Dumping the full database minus the *users* table to distribute the data openly. The `users` table is excluded as it contains password hashes that we need to keep secret.

In addition, we provide a daily archive of all game related images (screenshots, boxarts, etc) via a ZIP file.

# Implementation

## Database dumps

The dumps are made using the `mysqldump` command, as documented [in the 1and1 help](https://help.1and1.com/hosting-c37630/databases-c85147/mysql-database-c37730/back-up-your-mysql-database-using-ssh-a595905.html):

```
/usr/bin/mysqldump --no-create-db=true --host=$DB_HOST --password=$DB_PASS --user=$DB_USER $DB_NAME | gzip > "$HOME/data/database-backups/$(date +\%Y-\%m-\%d).sql.gz"
```

The name of the file is automatically generated using the current date via the `$()` shell expansion. Escaping the `\%` is needed as '%' has a special meaning in cron (see below).

The public dump is made with the same command, but with the additional flag `--ignore-table=$DB_NAME.users` to ignore the `users` table. In addition the `users` table structure (DDL) is dumped, allowing people to re-recreate it but empty.

## Scheduling

Dumps are run via the server crontab, as documented [in the 1and1 help](https://help.1and1.com/hosting-c37630/scripts-and-programming-languages-c85099/cron-jobs-c37727/create-a-cron-job-a595882.html):

```
$ crontab -l

MAILTO=...

DB_HOST=...
DB_USER=...
DB_PASS=...
DB_NAME=...

# Internal backup of all tables
@daily /usr/bin/mysqldump --no-create-db=true --host=$DB_HOST --password=$DB_PASS --user=$DB_USER $DB_NAME | gzip > "$HOME/data/database-backups/$(date +\%Y-\%m-\%d).sql.gz"

# Dump of the database without the user table (containing password hashes)
# to distribute the database publicly
@weekly /usr/bin/mysqldump --no-create-db=true --host=$DB_HOST --password=$DB_PASS --user=$DB_USER $DB_NAME --ignore-table=$DB_NAME.users | gzip > "$HOME/data/database-dumps/$(date +\%Y-\%m-\%d).sql.gz"
# Dump the users table structure only, so that we provide a complete
# DB structure
@weekly /usr/bin/mysqldump --no-create-db=true --host=$DB_HOST --password=$DB_PASS --user=$DB_USER --no-data $DB_NAME users | gzip > "$HOME/data/database-dumps/$(date +\%Y-\%m-\%d)-users-ddl.sql.gz"
```

At the time of writing internal backups are done daily (`@daily`), public dumps weekly (`@weekly`).

The `MAILTO` option list emails that will receive the output of the scripts. Scripts are silent by default and only output information when there's an error, so that we only get an email when there's a problem rather than every day.

## Images archive

This is achieved in a similar fashion via a cron job to create a ZIP file:

```
# Archive of all images
@weekly /usr/bin/zip -qr "$HOME/data/database-dumps/$(date +\%Y-\%m-\%d)-images.zip" $HOME/data/images/*
```

## Purging of old dumps and image archive

A purge script has been written to remove old dumps, and is also called via the crontab:

```
# Purge of backups older than 1 year and dumps older than 30 days
@daily /usr/bin/php7.1-cli $HOME/php/admin/administration/purge_db_dumps.php -i=P1Y -q $HOME/data/database-backups
@daily /usr/bin/php7.1-cli $HOME/php/admin/administration/purge_db_dumps.php -q $HOME/data/database-dumps
```

Backups are kept for 1 year, open source dumps for 30 days (including the images ZIP archive which lives in the same `database-dumps/` folder).