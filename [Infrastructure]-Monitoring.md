Setting up monitoring helps the Engineering team know about issues much before they affect and users. The following areas should be monitored. It is recommended to set up monitoring in a central server, or use a Cloud service for the same.

## Service Monitoring

## Infrastructure Monitoring

**Disk Space Monitoring**
All servers should be monitored for disk utilization and alerts should be set up as 
- WARNING : 70%
- CRITICAL : 85%

**Response Time / Uptime Monitoring**
All Home pages should be set up for uptime monitoring with the following alert levels
- WARNING : 200 OK response, Response time greater than 3 secs
- CRITICAL : Anything but a 200 OK response or response time greater than 5 secs


## Health checks 

## Performance Monitoring


The monitoring tool should be set up to send all alerts via email and critical ones via SMS.

**Recommended Tools**
1. [Sensu](https://sensuapp.org)
2. Grafana (https://grafana.com)
3. [Uchiwa](https://uchiwa.io)
4. [mist.io](https://mist.io)
5. [Promethus](https://prometheus.io/)