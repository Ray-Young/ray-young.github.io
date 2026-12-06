---
layout: post
title: "Deploying a Java Web App with Elastic Beanstalk and RDS"
date: 2017-04-27
comments: true
tags: [AWS]
---

This note records how I deployed a small Java web service in 2017. I used AWS Elastic Beanstalk to run the web application and Amazon RDS for its MySQL database.

> AWS consoles and service workflows have changed since this post was written. Treat the screenshots and steps as historical context, and consult the current AWS documentation before deploying an application.

## Deploy with Elastic Beanstalk

Elastic Beanstalk handled much of the application environment setup for my Tomcat-based project. I uploaded the WAR package and used the environment URL to reach the service.

![Elastic Beanstalk environment][1]

## Connect an RDS database

The project used Amazon RDS, AWS's relational database service, for MySQL. The database endpoint and credentials were configured for the application environment.

![RDS and Elastic Beanstalk configuration][2]

To connect from a MySQL client, provide the database endpoint and username, then let the client prompt for the password:

```bash
mysql --host="$RDS_ENDPOINT" --user="$DB_USER" --password
```

Use the endpoint and login information configured for your database. Avoid placing a password directly in the command line, where it may be saved in shell history or visible to other processes.

## Elastic Beanstalk, RDS, and EC2

In this project, managed services reduced the amount of server setup I had to do myself. EC2 provides virtual machine instances; Elastic Beanstalk manages an application environment on AWS infrastructure; RDS manages relational database instances. The right choice depends on how much control and management responsibility a project needs.

The original AWS documentation I followed is [here][3].

[1]: {{ '/assets/AWS/elastic_beanslack.png' | relative_url }}
[2]: {{ '/assets/AWS/rds_elastic_bean_config.png' | relative_url }}
[3]: https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/java-rds.html
