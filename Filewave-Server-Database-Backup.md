To properly backup the FW Server Postres DB, the following are options.

`/root/backups/backup_server_osx_linux.sh setup daily "/root/backups/fw-backups"`

Set a cron job to run a backup daily, or weekly can be substituted.

To set a manual backup, run the following command:

`. backup_server_osx_linux.sh run "/root/backups/fw-backups/" manual`