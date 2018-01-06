# Overview

We do daily database exports for 2 purposes:
* Backing up the full database into files (with the intent of transferring these files off-site at some point)
* Dumping the full database minus the *users* table to distribute the data openly. The `users` table is excluded as it contains password hashes that we need to keep secret.

# Implementation

## Dumps

The dumps are made using the `mysqldump` command, as documented [in the 1and1 help](https://help.1and1.com/hosting-c37630/databases-c85147/mysql-database-c37730/back-up-your-mysql-database-using-ssh-a595905.html):

```
/usr/bin/mysqldump --no-create-db=true --host=$DB_HOST --password=$DB_PASS --user=$DB_USER $DB_NAME | gzip > "$HOME/data/database-backups/$(date +\%Y-\%m-\%d).sql.gz"
```

The name of the file is automatically using the current date via the `$()` shell expansion. Escaping the `\%` is needed as '%' has a special meaning in cron (see below).

The public dump is made with the same command, but with the additional flag `--ignore-table=$DB_NAME.users` to ignore the `users` table.

## Scheduling

Dumps are run daily via the server crontab, as documented [in the 1and1 help](https://help.1and1.com/hosting-c37630/scripts-and-programming-languages-c85099/cron-jobs-c37727/create-a-cron-job-a595882.html):

```
$ crontab -l

DB_HOST=...
DB_USER=...
DB_PASS=...
DB_NAME=...

# Daily internal backup of all tables
@daily /usr/bin/mysqldump --no-create-db=true --host=$DB_HOST --password=$DB_PASS --user=$DB_USER $DB_NAME | gzip > "$HOME/data/database-backups/$(date +\%Y-\%m-\%d).sql.gz"

# Daily dump of the database without the user table (containing password hashes)
# to distribute the database publicly
@daily /usr/bin/mysqldump --no-create-db=true --host=$DB_HOST --password=$DB_PASS --user=$DB_USER $DB_NAME --ignore-table=$DB_NAME.users | gzip > "$HOME/data/database-dumps/$(date +\%Y-\%m-\%d).sql.gz"
```

They are set to run once a day (`@daily`).

## Game images archive

In addition, we provide a daily archive of all game related images (screenshots, boxarts, etc). This is achieved in a similar fashion via a cron job to create a ZIP file:

```
# Daily archive of game images
@daily /usr/bin/zip -qr "$HOME/data/database-dumps/$(date +\%Y-\%m-\%d)-game-images.zip" $HOME/data/images/game_*
```

## Purging of old dumps and image archive

A purge script has been written to remove old dumps (> 30d), and is also called via the crontab:

```
# Daily purge of backups and dumps older than 30d
@daily /usr/bin/php5.5-cli $HOME/php/admin/administration/purge_db_dumps.php $HOME/data/database-backups
@daily /usr/bin/php5.5-cli $HOME/php/admin/administration/purge_db_dumps.php $HOME/data/database-dumps
```