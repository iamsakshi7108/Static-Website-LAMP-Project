### Deploying Dynamic Webserver using **LAMP** in Amazon-Linux

## Introduction:
This project demonstrates how to set up and deploy a dynamic web server using the LAMP stack (Linux, Apache, MySQL, PHP) in Amazon Linux. The LAMP stack is one of the most widely used open-source solutions for hosting dynamic websites and web applications.


### Tech Stack

Linux – Operating system (Ubuntu / Amazon-
linux)

Apache – Web server to serve HTTP requests

MySQL / MariaDB – Database server to store application data

PHP – Server-side scripting language for dynamic content

### Steps to Deploy
1. Launch EC2 instance-
![](./Pictures/L1.png)

2. Connect to EC2-
![](./Pictures/L2.png)

3. Update packages-
![](./Pictures/L3.png)

4. Install Package Maneger httpd-
![](./Pictures/L4.png)

5. Install mariadb database php and extentions -
![](./Pictures/L5.png)

6. Start and enable httpd,database and php and check the status-
![](./Pictures/L6.png)

7. Go to html folder and edit the files using vim editor-
![](./Pictures/L7.png)

8. Write your simple html and php code-
![](./Pictures/L8.png)
![](./Pictures/L9.png)

9. Test Website(Open browser and visit with Public IP address)
![](./Pictures/L10.png)
![](./Pictures/L11.png)

## Summary-
This project shows how to deploy a dynamic website on an Amazon Linux EC2 instance using Apache (httpd). It covers how to launch an EC2 instance, installing a web server,database,php and extention, uploading website files, and accessing the site via the public IP. Simple, fast, and cost-effective static hosting on AWS.
