![Server Architecture](https://docs.google.com/drawings/d/110VfYX_nAUYSiBtnab1ncnDmAGmy1yxS8eENV3qxjAw/pub?w=960&amp;h=720)

The Joomla application runs on a LAMP Stack. In addition, NGINX is used as a reverse proxy and load balancer in front of the single or multiple Apache servers. This document outlines the specifics of the typical setup for large Joomla deployments. This is to be used for setting up a new environment as needed. 

## Linux
We're using Ubuntu 14.04 which is a LTS release.

## Apache
We use Apache 2.4.x since it supports using PHP-FPM, this setup is supposed to have several advantages over the traditional mpm_worker setup as [documented here](https://wiki.apache.org/httpd/PHP-FPM). Apache needs to be configured to listen on port 81.

## PHP
PHP 7 is preferred since it is significantly faster than PHP 5.6. The following PHP modules are needed for Joomla to work. Some of these might already be installed along with PHP. However, since currently most sites run on PHP 5.6 we should have both versions of the setup script - that can set up either a 5.6 or a 7.0 environment.

* php-mysqli
* php-curl
* php-xml
* php-json
* php-gd
* php-mcrypt
* php-mbstring
* php-zip
* php-fpm
* php-cli
* php-dev
* php-common
* php-imap

## Apache + PHP Connection Handling
PHP+FPM is the chosen interface between Apache & PHP, for various advantages described in the above link. 

Reference links 

* https://wiki.apache.org/httpd/PHP-FPM
* http://www.geoffstratton.com/ubuntu-14-web-server-apache-and-php

## MySQL
If hosting on an Amazon Environment, it's recommended to use RDS for MySQL. In this case, the environment provisioning involves setting up a DB instance and creating a database in it. If not, A MySQL / MariaDB server to be set up.

## NGINX (Reverse Proxy)
NGINX is the public facing server that handles all traffic, and proxies the Apache server. It is set up to run on Port 80.

References
* https://www.digitalocean.com/community/tutorials/how-to-configure-nginx-as-a-reverse-proxy-for-apache

# Automating server setup

Ansible plays are available to automate setting up of a server stack as described above. The reference playbooks can be (found here)[https://github.com/techjoomla/infra-automation].

Additionally, best practices on setting up automated server provisionging using Jenkins jobs are also (documented here)[jenkins-jobs-best-practices]