# Linux Automated Backup System Using Bash Script and Cron

## Project Overview

Implemented an automated backup workflow on CentOS Stream 9. A Bash
script creates a timestamped compressed archive of source files, records
the result in a log file, and can be scheduled to run daily using Cron.
The backup archive was also restored and the restored files were
verified.

## Tools Used

-   CentOS Stream 9
-   Bash
-   TAR
-   GZIP
-   Cron
-   Linux file permissions

## Project Directory Structure

``` text
backup_project/
├── source/
│   ├── project.txt
│   ├── config.txt
│   └── test.txt
├── backups/
├── restore/
├── backup.sh
└── backup.log
```

## Implementation

### 1. Create the project directories

``` bash
mkdir -p ~/backup_project/backups
mkdir -p ~/backup_project/source
```

### 2. Create sample files for backup

``` bash
echo "Linux Automated Backup Project" > ~/backup_project/source/project.txt
echo "This is server configuration data" > ~/backup_project/source/config.txt
echo "Backup testing file" > ~/backup_project/source/test.txt
```

Check the source files:

``` bash
ls -l ~/backup_project/source/
```

### 3. Create the backup script

Open the script file:

``` bash
vi ~/backup_project/backup.sh
```

Add this final script:

``` bash
#!/bin/bash

SOURCE="$HOME/backup_project/source"
DEST="$HOME/backup_project/backups"
LOG="$HOME/backup_project/backup.log"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

if tar -czf "$DEST/backup_$DATE.tar.gz" -C "$SOURCE" .; then
    echo "$(date): Backup completed successfully" >> "$LOG"
else
    echo "$(date): Backup failed" >> "$LOG"
fi
```

Save and exit: press `Esc`, type `:wq`, and press Enter.

### 4. Give the script execute permission

``` bash
chmod +x ~/backup_project/backup.sh
```

### 5. Run the backup script

``` bash
~/backup_project/backup.sh
```

### 6. Verify the backup archive

List the generated archive and its size:

``` bash
ls -lh ~/backup_project/backups/
```

List the files stored inside the archive:

``` bash
tar -tzf ~/backup_project/backups/backup_*.tar.gz
```

### 7. Verify the backup log

``` bash
cat ~/backup_project/backup.log
```

The log records whether the backup command completed successfully or
failed.

### 8. Configure daily automatic backup with Cron

Check the Cron service:

``` bash
systemctl status crond
```

If the service is inactive, start it and enable it at boot:

``` bash
sudo systemctl enable --now crond
```

Open the current user's Cron schedule:

``` bash
crontab -e
```

Add the following line. Use the correct home-directory path for the
Linux account:

``` cron
0 21 * * * /bin/bash /home/user/backup_project/backup.sh
```

This schedules the script to run every day at 9:00 PM server time.

Verify the saved Cron entry:

``` bash
crontab -l
```

### 9. Restore files from the backup archive

Create the restore directory:

``` bash
mkdir -p ~/backup_project/restore
```

Find the newest backup archive:

``` bash
ls -t ~/backup_project/backups/backup_*.tar.gz | head -1
```

Use the exact archive path returned by the previous command. Example:

``` bash
tar -xzf /home/user/backup_project/backups/backup_2026-12-28_22-16-36.tar.gz -C ~/backup_project/restore
```

### 10. Verify the restored files

``` bash
ls -l ~/backup_project/restore/
```

The restored directory should contain:

-   `project.txt`
-   `config.txt`
-   `test.txt`

## Final Verification Commands

``` bash
ls -lh ~/backup_project/backups/
cat ~/backup_project/backup.log
crontab -l
ls -l ~/backup_project/restore/
```

## Project Outcome

-   Created a Bash script for timestamped compressed backups.
-   Used TAR and GZIP to archive source files.
-   Recorded backup success or failure in a log file.
-   Configured a daily Cron schedule.
-   Restored files from a backup archive and verified the restored
    files.

## Note

The backup script was run manually, and the archive, log, and
restoration were checked. The Cron schedule was saved and verified using
`crontab -l`; this confirms that the schedule is configured, but does
not independently confirm a scheduled run.

## Conclusion

Successfully implemented a Linux automated backup workflow using Bash
scripting, TAR/GZIP, and Cron, covering backup creation, logging,
scheduling configuration, and restoration verification.
