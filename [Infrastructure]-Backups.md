For backups, it is important to decide the RPO & RPT and communicate to all stakeholders. It is also important to know the different types of backups that can be configured
- Database only backup
- Backup of user uploaded information only
- Backup of code files only
- Full backup of all 3 above

## Recovery Point Objective (RPO)
This is the number of hours / days for which data might be lost in case we have to restore from a latest backup. 

Suggested RPO for Database & user uploaded files : 6 hours
The backup cron job should be adjusted such that the backup happens during a time of least traffic. If possible, the backup should be taken from a slave database, so that end user experience is not compromised.

Additionally, as a safety measure, also set up a daily full backup

## Recovery Time Objective (RTO)
This is the amount of time in hours which is needed to restore the latest backup and have the system up and running. This can be calculated by the the crash / recovery testing. 

The following is the recommended backup frequency ideal for more sites. If the volume of transactional data being created is high, more frequent backups should be created.

## Backup storage and crons
This should be automated via a Jenkins Job or cron. The backup file should be uploaded to a remote hosting location like Amazon S3 or another backups server. It should not be stored on the same machine that has the DB server. The database files should be compressed and then moved to remote server so as to reduce the space requirements.

## Full site backup
This should be automated via a Jenkins Job or cron. The backup file should be uploaded to a remote hosting location like Amazon S3 or another backup server. It should not be stored on the same machine as any of the servers.

## Log files backup
Log files such as payments logs, error logs should be backed up to a remote server after log rotation. Lifecycle of payment related log files should be lifetime.

## Backup Files Life Cycle
It's recommended to set up a lifecycle for backup files such that they are deleted after 6 months. For log files, set up logrotate such that the logs stay on the server for 30 days, and after that they are moved to remote storage with the default lifecycle.

## Testing Backups
Backups should be tested periodically to ensure they are good. Test each type pf backup once a month to ensure recoverability.

## Backup guidelines
1. No two backup processes timings should collapse with each other
2. Backups should be encrypted for the security