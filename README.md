# 3-Tier Web Application on AWS

## Table of Contents

• [Introduction](#introduction)

• [Architecture Overview](#architecture-overview)

• [Step 1: Prepare NFS Server](#step-1-prepare-nfs-server)

• [Step 2: Configure Database Server](#step-2-configure-database-server)

• [Step 3: Prepare Web Servers](#step-3-prepare-web-servers)

• [Step 4: Deploy Tooling Application](#step-4-deploy-tooling-application)

• [Business Impact](#business-impact)

• [Conclusion](#conclusion)


## Introduction

This project implements a complete 3-Tier DevOps Tooling Service Solution deployed on AWS, showcasing real-world infrastructure design and DevOps engineering practices. It consists of a Red Hat Enterprise Linux 9 NFS Storage Tier, an Ubuntu 24.04 MySQL Database Tier, and multiple RHEL9 Web Servers running Apache + PHP.

The architecture is designed to be scalable, stateless, and production-ready, allowing multiple web servers to share application files via NFS while using a centralized MySQL database. This solution demonstrates hands-on experience with:

    •	AWS infrastructure provisioning (EC2, security groups, networking, subnets)

    •	Linux server administration on Red Hat & Ubuntu

    •	LVM storage setup and XFS formatting for enterprise storage management

    •	NFS server configuration for shared application and logging directories

    •	MySQL database configuration, remote access, and secure user management

    •	Apache + PHP deployment with Remi repository on RHEL9

    •	Stateless web server design for scalable distributed applications

    •	Git/GitHub source control and structured project      workflow

This project mirrors how real companies build and scale internal tooling platforms centralizing data, ensuring consistency, and enabling multiple web servers to operate seamlessly. It is an excellent demonstration of cloud architecture, Linux engineering, and DevOps deployment skills.

![001-Tools.png](images/001-Tools.png)


## Architecture Overview

	•	Client Tier: Users access the web application via browser.

	•	Web Tier: Multiple Red Hat Enterprise Linux 9 servers running Apache and PHP.

	•	Database Tier: Single MySQL server on Ubuntu 24.04.

	•	Storage Tier: NFS server on RHEL 9 providing shared storage for web servers.

Data Flow:

	•	Web servers serve content from NFS.

	•	Web servers read/write dynamic data from MySQL database.

	•	Logs and application files are centrally stored on NFS, maintaining stateless web servers.

![01-architecture.png](images/01-architecture.png)

## Step 1: Prepare NFS Server

	1.	Launch a new EC2 instance with RHEL 9.

![02-instances.png](images/02-instances.png)

	2.	Configure LVM with XFS format:

	•	Create 3 Logical Volumes: lv-opt, lv-apps, lv-logs

	•	Mount points:

	•	/mnt/apps → Web Server apps

	•	/mnt/logs → Web Server logs

	•	/mnt/opt → Jenkins server

![03-LVS-mounted-points.png](images/03-LVs-mounted-points.png)

3.	Install and configure NFS server:

```
sudo yum -y update
sudo yum install nfs-utils -y
sudo systemctl start nfs-server.service
sudo systemctl enable nfs-server.service
sudo systemctl status nfs-server.service
```

![04-NFS-install.png](images/04-NFS-install.png)

4.	Set permissions for Web Servers:
```
sudo chown -R nobody: /mnt/apps /mnt/logs /mnt/opt
sudo chmod -R 777 /mnt/apps /mnt/logs /mnt/opt
sudo systemctl restart nfs-server.service
```
![05-permision-set-up.png](images/05-permission-set-up.png)

5.	Export NFS mounts for Web Servers’ subnet (example CIDR: 172.31.32.0/20):

```
sudo vi /etc/exports
```
```
/mnt/apps <Subnet-CIDR>(rw,sync,no_all_squash,no_root_squash)
/mnt/logs <Subnet-CIDR>(rw,sync,no_all_squash,no_root_squash)
/mnt/opt <Subnet-CIDR>(rw,sync,no_all_squash,no_root_squash)
```
```
sudo exportfs -arv
```

![06-NFS-access-configuration.png](images/06-NFS-access-configuration.png)

## 6.	Open NFS ports in Security Groups:

   • TCP 111, UDP 111, TCP 2049, UDP 2049

![07-NFS-security-group-config.png](images/07-NFS-security-group-config.png)

## Step 2: Configure Database Server

    1.	Launch a new EC2 instance with Ubuntu 24.04.

	2.	Install MySQL server.

	3.	Create a database tooling.

	4.	Create a database user webaccess and grant permissions only for the Web Servers’ subnet.  

![08-DB-server-update-and-install.png](images/08-DB-server-update-and-install.png)

![09=MySQL-status.png](images/09-MySQL-status.png)

![10-MySQL-creation.png](images/10-MySQL-creation.png)

![011-mysql-tooling.png](images/011-mysql-tooling.png)


## Step 3: Prepare Web Servers

 Goal:  Ensure Web Servers are stateless and serve content from shared NFS storage.

	1.	Launch 3 EC2 instances with RHEL 9.

	2.	Install NFS client:

  ```
  sudo yum install nfs-utils nfs4-acl-tools -y
  ```
![11-web1-install-NFS-Client.png](images/11-web1-Install-NFS-Client.png)

  3.	Mount /var/www to NFS server’s export for apps:

```
sudo mkdir /var/www
sudo mount -t nfs -o rw,nosuid <NFS-Server-Private-IP>:/mnt/apps /var/www
```
![12-mounted-NFS-shared-directory.png](images/12-mounted-NFS-shared-directory.png)

4.	Make mount persistent:

```
sudo vi /etc/fstab
<NFS-Server-Private-IP>:/mnt/apps /var/www nfs defaults 0 0
```

5.	Install Apache, PHP, and required PHP modules:

```
sudo yum install httpd -y
```
```
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
```
```
sudo dnf install dnf-utils http://rpms.remirepo.net/enterprise/remi-release-9.rpm
```

```
sudo dnf module reset php
sudo dnf module enable php:remi-7.4
sudo dnf install php php-opcache php-gd php-curl php-mysqlnd
sudo systemctl start php-fpm
sudo systemctl enable php-fpm
sudo setsebool -P httpd_execmem 1
```
![13-0-apache-install.png](images/13-0-apache-install.png)

![13-apache-install.png](images/13-apache-install.png)

![14-apache-verify.png](images/14-apache-verify.png)


## 6.	Repeat steps 1–5 for all three Web Servers.

7.	Verify NFS mounts by checking /var/www on Web Servers and /mnt/apps on NFS Server. Test by creating a file:

```
touch /var/www/test.txt
```
![15-create-touch-test.txt.png](images/15-create-touch-test.txt.png)

![16-verify-test.txt-w2.png](images/16-verify-test.txt-w2.png)

![17-verify-test.txt-w3.png](images/17-verify-test.txt-w3.png)

It should be visible on all Web Servers.

8.	Mount Apache log folder to NFS server (/mnt/logs) and ensure it persists after reboot.

![18-nfs-server-exports.png](images/18-nfs-server-exports.png)

## Step 4: Deploy Tooling Application

	1.	Obtain the Tooling Source Code

Clone the repository directly to the web server:
```
git clone https://github.com/Oluwasomidotun0502/tooling.git /var/www/html
```

	2.	Deploy Code to Web Servers

Ensure the code is placed under /var/www/html on all Web Servers.

![19-web1-html-directory-listing.png](images/19-web1-html-directory-listing.png)

![20-web2-html-directory-listing.png](images/20-web2-html-directory-listing.png)

![21-web3-html-directory-listing.png](images/21-web3-html-directory-listing.png)

![22-web1-nfs-html-mount.png](images/22-web1-nfs-html-mount.png)

![23-web2-nfs-html-mount.png](images/23-web2-nfs-html-mount.png)

![24-web3-nfs-html-mount.png](images/24--web3-html-mount.png)

	3.	Open Port 80

Update Security Groups to allow TCP traffic on port 80 for HTTP access.

	4.	If encountering 403 Error:

```
sudo setenforce 0
sudo vi /etc/sysconfig/selinux
```
# set SELINUX=disabled
```
sudo systemctl restart httpd
```

![27-httpd-installation-output.png](images/27-httpd-installation-output.png)

## 5.	Update /var/www/html/functions.php with database connection details.

6.	Apply SQL script to database:

```
mysql -h <DB-Private-IP> -u <db-username> -p < tooling-db.sql
```

7.	Create admin user in MySQL:

```
INSERT INTO 'users' ('id','username','password','email','user_type','status')
VALUES (1, 'myuser', '5f4dcc3b5aa765d61d8327deb882cf99', 'user@mail.com', 'admin', '1');
```
![25-mysql-users-initial-query.png](images/25-mysql-users-initial-query.png)

![26-mysql-insert-user.png](images/26-mysql-insert-user.png)

8.	Access website with your Web Server Public IP/DNS:

http://<Web-Server-Public-IP-or-DNS>/index.php

Login with username: myuser and password: password.

![28-webserver.png](images/28-webserver.png)

![29-webserver-login.png](images/29-webserver-login.png)

![30-webserver-homepage.png](images/30-webserver-homepage.png)


## Business Impact

With this architecture, any business gains:

	•	High scalability → easily add or remove servers

	•	Centralized storage & logs → simpler management

	•	Consistent application behavior → all servers share the same data

	•	Improved reliability → stateless servers reduce downtime

	•	Better maintainability → clean separation of tiers

This mirrors how enterprise grade platforms architecture applications for millions of users.



## Conclusion

This project successfully demonstrates how to design and deploy a scalable, resilient, and production-ready 3-tier web application using AWS, RHEL 9, MySQL, and NFS. By separating the application into dedicated tiers and centralizing storage and database operations, the system becomes easier to manage, highly scalable, and capable of supporting real-world business workloads.

The completed implementation provides:

	•	Stateless and scalable Web Servers

	•	A reliable and accessible central database

	•	Unified shared storage for application files and logs

	•	A fully functioning PHP-based tooling application

This architecture forms the foundation for modern cloud infrastructure used by enterprises today.

