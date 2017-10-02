Setting up monitoring helps the Engineering team know about issues much before they affect and users. The following areas should be monitored. It is recommended to set up monitoring in a central server, or use a Cloud service for the same.

## Service Monitoring
Based on this [server stack](%5BInfrastructure%5D-Server-Architecture) the following services need to be monitored for uptime

- nginx
- apache
- php-fpm
- mysqld (if not using RDS)

Any of the service going down should raise a critial alert.

## Infrastructure Monitoring

**Disk Space Monitoring**

All servers should be monitored for disk utilization and alerts should be set up as 
- WARNING : 70%
- CRITICAL : 85%

**Response Time / Uptime Monitoring**

All Home pages should be set up for uptime monitoring with the following alert levels
- WARNING : 200 OK response, Response time greater than 3 secs
- CRITICAL : Anything but a 200 OK response or response time greater than 5 secs

**Memory (RAM)**

Monitor all nodes in the infra to ensure memory consumption is efficient. Alerts to be set up as
- WARNING : 70% for over a minute
- CRITICAL : 85% for over 30 seconds

Treat these as guidelines, they may be adjusted per project based on consumption patterns.

## Health checks 

## Performance Monitoring
The following monitoring dashboards may be set up to monitor performance
- HTTP 4xx errors
- HTTP 5xx errors
- NGINX Response time
- Requests per second

All these will help monitor the performance of the system and catch patterns that look extraordinary. This information will be then used to pinpoint performance issues and scaling opportunities.


The monitoring tool should be set up to send all alerts via email and critical ones via SMS.

**Recommended Tools**
1. [Sensu](https://sensuapp.org)
2. Grafana (https://grafana.com)
3. [Uchiwa](https://uchiwa.io)
4. [mist.io](https://mist.io)
5. [Promethus](https://prometheus.io/)