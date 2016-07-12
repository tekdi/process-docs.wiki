A failover plan ensures business continuity in case there is an outage. 

**Sites that store user uploaded data on S3/Remote Storage**

This is the recommended and a relatively simpler setup. Usually in this case, 2 or more application servers should be load balanced behind a proxy so if one of the servers goes down the other takes up all load till the faulty node is re-provisioned.

Even if a load balancing setup is not available, since crucial data is hosted remotely, and only application files are on the server, a failover machine can be very quickly brought online by provisioning one using the available Jenkins jobs.

**Sites that store user uploaded data on local disk**

In this case it is proposed that a failover server be provisioned and kept in sync by periodically running rsync. 