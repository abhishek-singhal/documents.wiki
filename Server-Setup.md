# Introduction
This page explains how to get a server on which Java/PHP/Python applications can be deployed along with setting virtual host, proxy, applying SSL certificates, etc. configurations.

This guide will be based on Linux.

# How to get a server?
There are many different platforms that provide servers like
- AWS - EC2
- GCP - Compute Engine
- Or, you can get a machine yourself.

# Installation
Depending upon the use case, you might need many different software/tools to enable your server. Let's start from the beginning.

## Apache2
Apache2 is one of the goto software to start your own web-server.
```
sudo apt-get install apache2
```
This will install the Apache2 package in your Linux machine.

## Tomcat8
Tomcat8 is used to host Java Applications

```
sudo apt-get install tomcat8
```
## Java
To install Oracle Java, you need to create an account on their website before downloading it. Hence, we will focus on installing OpenJDK rather than Oracle's JDK.
```
sudo apt-get install openjdk-8-jdk
```
For more information, [Click Here](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04)

## Maven
Always create WAR files so that multiple applications can be deployed on the same Tomcat Server. Make sure to add ServletInitializor in your Spring Boot Application.
```
sudo apt-get install maven
mvn -version
mvn clean package
```
## Python3
Python web application can also be hosted on Apache2 with some additional plugins.

Install Python3 and Pip
```
sudo apt-get install python3
sudo apt-get install python3-pip
```
Install `mod-wsgi` plugin for running python web applications on apache2 and enable it
```
sudo apt-get install libapache2-mod-wsgi-py3
sudo a2enmod wsgi
```

## SSL Certificates
To get free SSL certificates for your websites, you can use [LetsEncrypt](https://letsencrypt.org/)
```
sudo apt-get install software-properties-common
sudo add-apt-repository universe
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get install certbot python-certbot-apache
sudo certbot --apache
```
For more information, [Click Here](https://certbot.eff.org/lets-encrypt/ubuntubionic-apache)

# Configurations