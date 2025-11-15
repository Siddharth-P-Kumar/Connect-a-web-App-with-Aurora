<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Connect a Web App with Aurora

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-databases-webapp)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

## Connect a Web App to Amazon Aurora

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-webapp_1709b26b)

---

## Introducing Today's Project!

### What is Amazon Aurora?

Amazon Aurora is a managed relational database compatible with MySQL and PostgreSQL. It’s useful for high performance, scalability, and reduced database management overhead.


### How I used Amazon Aurora in this project

In today's project, I used Amazon Aurora to store data from a web application running on an EC2 instance connected to the Aurora database.


### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how smoothly the EC2 instance connected to the Aurora database, making data transfer from the web app easier than anticipated.


### This project took me...

This project took me approximately 1 hour to complete, including setting up the EC2 instance, configuring the Aurora database, integrating the web app, and testing the data flow.


---

## Creating a Web App

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-webapp_b7999168)

To connect to my EC2 instance, I used SSH with my `.pem` key and the instance's public DNS. I set the key permissions using `chmod 400` to meet security requirements, allowing a secure connection to the server.


To help me create my web app, I first installed `httpd`, `php`, `php-mysqli`, and `mariadb105` on the EC2 instance to set up a web server and enable PHP and database connectivity.


---

## Connecting my Web App to Aurora

I set up my EC2 instance's connection details to my database by adding the Aurora database’s endpoint, username, password, and database name into my PHP code. This allowed the web app to connect and interact with the database.


![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-webapp_1709b25b)

---

## My Web App Upgrade

Next, I upgraded my web app by adding HTML code with text fields to allow users to input information directly through the web page.


![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-webapp_2709b25b)

---

## Testing my Web App

To make sure my web app was working correctly, I accessed my EC2 instance, installed MySQL, ran queries, and confirmed that the data entered through the web page appeared correctly in the employees table.


![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-databases-webapp_1409z22b)

---

---
