The following is the recommended backup frequency ideal for more sites. If the volume of transactional data being created is high, more frequent backups should be created.

**Hourly Database Backup**

This should be automated via a Jenkins Job or cron. The backup file should be uploaded to a remote hosting location like Amazon S3 or another backups server. It should not be stored on the same machine that has the DB server. Maximum frequency of backup should be 8 Hrs. The database files should be compressed and then moved to remote server so as to reduce the space requirements.

**Daily Full site backup**

This should be automated via a Jenkins Job or cron. The backup file should be uploaded to a remote hosting location like Amazon S3 or another backup server. It should not be stored on the same machine as any of the servers.

**Log files backup**

Log files such as payments logs, error logs should be backuped and stored to remote server before every logrotate.  Lifecycle of payment related log files should be infinite while for the rest of other log files it can have have upto 6 months. 

**Recovery Point Objective (RPO)**
This is the number of hours / days for which data might be lost in case we have to restore from a latest backup. In this case you might have different RPO for database, files etc.

** Recovery Time Objective (RTO)**
This is the amount of time in hours which is needed to restore the latest backup and have the system up and running. This can be calculated by the the crash / recovery testing. 

** Backup Files Life Cycle**
The backups stored at remote server should be deleted after 30 days automatically. 



** Notes - **
1. No two backup processes timings should collapse with each other.
2. Backups should be encrypted for the security.
3. Recovery testing should happen atleast once in a month to ensure backup are happening correctly.