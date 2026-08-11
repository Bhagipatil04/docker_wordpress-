# Containerized WordPress Environment

## Introduction:
   Cotainerized WordPress Application is a containerized web application that runs WordPress and MySQL using Docker containers. Docker provides an isolated and portable environment for the application, while Docker volumes ensure persistent storage for WordPress files and database data. This project demonstrates Docker containerization, networking, volumes, and WordPress_MySQL integration.

## Architecture Diagram:
  ![](./img/wordpress.png)

## Deployment Steps:
  1. launch ec2 instance

  2. connect instance through ssh key

  3.go to docker hub and download mysql images  

  4.run the mysql command

  5.again go in docker hub and download wordpress image

  6.run wordpress command

  ![](./img/1.png)

  ![](./img/2.png)

  7.Copy public ip and paste on browser

  ![](./img/3.png)

  ![](./img/4.png)

  ![](./img/5.png)

  ![](./img/6.png)

## Summary:
    This project demonstrates the deployment of a WordPress application using Docker and MySQL containers. Docker networking is used for communication between the WordPress and MySQL containers, providing a simple and isolated application environment.
