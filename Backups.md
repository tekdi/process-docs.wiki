The following is the recommended backup frequency ideal for more sites. If the volume of transactional data being created is high, more frequent backups should be created.

**Hourly Database Backup**

This should be automated via a Jenkins Job or cron. The backup file should be uploaded to a remote hosting location like Amazon S3 or another backups server It should not be stored on the same machine that has the DB server.

**Daily Full site backup**

This should be automated via a Jenkins Job or cron. The backup file should be uploaded to a remote hosting location like Amazon S3 or another backup server. It should not be stored on the same machine as any of the servers.