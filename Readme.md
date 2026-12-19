# 📌 **Server Setup and Monitoring Scripts**

#### This repository contains various scripts and documentation for automating server setup, monitoring system health, and performing maintenance tasks.

**Start here:** [Linux Automation Labs](./Linux-Automation-Labs.md) has three step-by-step exercises for a disposable Linux VM, with expected results and cleanup commands.

## 📂 **Contents**

### Below is the list of available scripts and their descriptions:

  | File Name                           | Description                                        |
  | ----------------------------------- | -------------------------------------------------- |
  | [MySQL backup and restore drill](./Linux-Automation-Labs.md#1-back-up-and-verify-a-mysql-restore) | Back up a test database with a limited account, restore into a disposable database, and verify the result. |
  | [Health check job runner](./Linux-Automation-Labs.md#2-run-a-health-check-with-locking-bounded-retries-and-alerts) | Prevent overlapping runs, bound retries and runtime, and detect failures or missed runs. |
  | [Cron vs. systemd timer](./Linux-Automation-Labs.md#3-compare-cron-with-a-persistent-systemd-timer) | Schedule the same health check both ways and compare logging and missed-run behavior. |
  | [Automaticpackageupdates](https://github.com/Hameed-Akshal/cron-job/blob/main/Automaticpackageupdates.md)      | Automates system package updates.                  |
  | [DatabaseComparison](https://github.com/Hameed-Akshal/cron-job/blob/main/DatabaseComparison.md)           | Compares different database states or versions.    |
  | [Databasebackupscript](https://github.com/Hameed-Akshal/cron-job/blob/main/Databasebackupscript.md)         | Script for database backups.                       |
  | [Email\_Notify](https://github.com/Hameed-Akshal/cron-job/blob/main/Email_Notify.md)                | Sends email notifications based on system events.  |
  | [HTTPResponsetimesmeasurement](https://github.com/Hameed-Akshal/cron-job/blob/main/HTTPresponsetimesmeasurement.md) | Monitors HTTP response times.                      |
  | [Listeningportscheck](https://github.com/Hameed-Akshal/cron-job/blob/main/Listeningportscheck.md)          | Checks for open and listening ports on the system. |
  | [Systemuptimecheck](https://github.com/Hameed-Akshal/cron-job/blob/main/Systemuptimecheck.md)            | Script to check system uptime.                     |
  | [check\_service\_health](https://github.com/Hameed-Akshal/cron-job/blob/main/check_service_health.md)       | Monitors the health status of system services.     |
  | [diskusage](https://github.com/Hameed-Akshal/cron-job/blob/main/diskusage.md)                    | Reports disk usage statistics.                     |
  | [monitor-system](https://github.com/Hameed-Akshal/cron-job/blob/main/monitor-system.md)               | General system monitoring script.                  |
  | [networkconnectivitycheck](https://github.com/Hameed-Akshal/cron-job/blob/main/networconnecttivitycheck.md)     | Checks network connectivity.                       | 
  | [docker_socket_cron](https://github.com/Hameed-Akshal/cron-job/blob/main/docker_socket_cron.md) | Guide to setting up a cron job to modify Docker socket permissions at reboot. | 

## 🚀 **Usage**

### Each script file contains instructions on how to use it. Click on the respective links above to explore more. For any questions, feel free to raise an issue or contribute!

