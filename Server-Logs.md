Following things should be logged by server -
1. **Ngninx** - 404 error for static files, but it should not log any 200 response for any static file such as css, js , images etc
2. **Apache**
3. **PHP-FPM** - Errors and slow script executions should be logged. Such as any code taking more than 5 sec to complete should be logged.
4. **MySQL** - Errors and slow queries executions should be logged. Such as any query taking more than 1 sec to respond should be logged.

Following things should be logged by coding - 
1. **Payment Statuses** - All payment gateways communications and their responses should be logged via code.
2. **Error Handling through Exceptions** - Eg - If a code requires some parameters and if it is not fulfilled, then error / notices should be logged. This will help in finding the flows in code that were left unintentionally.

**Notes - **
1. You should prefer debugging with the help of log files rather than accessing prod db and coding files.
2. Please make sure these log files are backup before log rotation is done, So as to ensure we do not loose critical information which could help in debugging a issue. Please read (this section for backup policy)[https://github.com/tekdi/process-docs/wiki/Backups].
 
