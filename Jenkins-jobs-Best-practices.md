This document describes the various Jenkins jobs and their purpose that need to be set up for automated provisioning and deployment for a project.

All of the jobs use Ansible code. Developers should copy the files from this repository into their own project repository and create the appropriate ansible inventory based on the network topology for the respective project.

## Proxy (NGINX) Install and Provisioning
This job uses the appropriate ansible playbooks to install NGINX on the target machine. Also, based on the configuration it also sets up the virtual host and SSL certificate if available. This job is run to install and set up NGINX and can be run again if any changes need to be applied to the NGINX configuration.

Depending on the topology, NGINX and Apache could be on the same physical instance or on separate ones.

## Apache Install and Provisioning
This job uses the appropriate ansible playbooks to install Apache, PHP and set up PHP-FPM on the target machine. Also, based on the configuration it also sets up the Apache virtual host and a FPM pool. This job is run to install and set up Apache and can be run again if any changes need to be applied to the Apache or FPM configuration or when additional PHP modules need to be installed.

Depending on the topology, NGINX and Apache could be on the same physical instance or on separate ones.

## Build Job
The build job should be set to poll the project GIT repository every 5 minutes, and if a change is found, it will create a build artifact using the project's code.

## Dev Deploy Job
The dev deploy job copies the artifact from the build job, and uses the ansible deploy playbook to deploy the application code on the target machine(s) which host the application. The ansible code has configuration that defines the folder, Joomla configuration variables and other things that are needed during deploying the code to the servers.

The dev deploy job also artifacts the copied artifact, so that it can be used in the QA Deploy Job.

Because of the 5 minute polling, the dev deployment automatically happens after changes are pushed into git.

## QA Deploy Job
The QA job is similar to the dev job, but it copies the artifact from the dev job instead of the build job. The QA job should not be automated, it should be manually run by the QA team before beginning testing.

The QA deploy job also artifacts the copied artifact, so that it can be used in the Prod Deploy Job.

## Prod Deploy Job
The Prod job is similar to the QA job, but it copies the artifact from the QA job instead of the build job. The QA job should not be automated, it should be manually run by the QA once they have verified that the last QA build has been tested and found to be fit to be deployed to production.