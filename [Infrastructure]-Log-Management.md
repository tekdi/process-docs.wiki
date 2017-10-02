Creating and using logs help analyse problems better. Make it a habit to write logging code where necessary so that the same can be used to pinpoint issues when the system does not work as expected. 

In addition, make plenty use of existing logs like error and access logs from servers.

# Configuring server logging
Based on [this server architecture](%5BInfrastructure%5D-Server-Architecture), the following needs to be logged

## NGINX

### Non-production environments
- Access logs
- Error logs

### Production
- Access logs, however ensure only 404 errors are logged for static files. Also skip favicon logging
- Error logs

## Apache
Error logs only for all environments

## PHP-FPM
### Non-production environments
- Access logs
- Error logs
- Slow script executions should be logged with a 5 second threshold

### Production
- Error logs

## MySQL
### Non-production environments
- Slow query logs with a 1 second threshold

### Production
- Error logs

# Logging in code
Writing log lines from your code will help you print debug information to analyse when there is a problem. Example, when making an API call in the code, printing the response code and error if any will help why a remote service is failing. Some of the key things that must be logged - 

## Payment Statuses
All payment gateways communications and their responses should be logged via code.

## Error Handling through Exceptions
Eg - If a code requires some parameters and if it is not fulfilled, then error / notices should be logged. This will help in finding the flows in code that were left unintentionally.

1. You should prefer debugging with the help of log files rather than accessing prod db and coding files.
2. Please make sure these log files are backup before log rotation is done, So as to ensure we do not loose critical information which could help in debugging a issue. Refer the Backups section of this documentation for backup guidelines.
3. Never print sensitive information like passwords or keys in log lines. 
 
