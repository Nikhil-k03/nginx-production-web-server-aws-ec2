# NGINX Production Web Server Deployment on AWS EC2

This project demonstrates the deployment and configuration of a production-style NGINX web server on an AWS EC2 instance using Amazon Linux.

The goal of this project was to understand how NGINX works as a high-performance web server, reverse proxy, and load balancer while learning practical DevOps skills such as server configuration, multi-site hosting, and web infrastructure management.

## Technologies Used

- AWS EC2
- Amazon Linux
- NGINX Web Server
- HTML & CSS
- Linux CLI
- Domain & DNS configuration

## Project Features

This project implements several real-world NGINX configurations including:

• Static website hosting on AWS EC2  
• Hosting multiple websites using NGINX server blocks  
• Custom 404 error page configuration  
• Reverse proxy configuration  
• Load balancing concepts using NGINX  
• Basic server configuration and management using Linux  

## Project Architecture

Internet
   ↓
Domain / Public IP
   ↓
AWS EC2 (Amazon Linux)
   ↓
NGINX Web Server
   ↓
Multiple Hosted Websites

## Learning Outcomes

Through this project I learned:

- Setting up and managing cloud servers
- Installing and configuring NGINX
- Hosting multiple websites on a single server
- Managing Linux file systems and permissions
- Implementing reverse proxy architecture
- Understanding load balancing concepts
- Creating custom error pages for web servers

## Screenshots

![installing nginx and running it on our ec2](<Screenshot 2026-03-06 021244.png>)

![creating a directory with name TechWithNikhil.com for hmtl file for website 01](<Screenshot 2026-03-06 145823.png>)

![backing up nginx.conf file so that we can work on it from scratch](<Screenshot 2026-03-06 150623.png>)

![configuring nginx.conf to host TechWithNikhil.online for port 80](<Screenshot 2026-03-06 150725.png>)

![Website 01 is launched ](<Screenshot 2026-03-06 031440.png>)

![creating another directory with name devops.com for website 02](<Screenshot 2026-03-06 160315.png>)

![after creating html and css files in devops.com i have configured nginx.conf for hosting website 02 on port 8080](<Screenshot 2026-03-06 163613.png>)

![both websites in running ](<Screenshot 2026-03-06 164201.png>),(<Screenshot 2026-03-06 165849.png>)

![created an 404.html file for error](<Screenshot 2026-03-06 173817.png>)

![configuring nginx.conf for 404.html error page](<Screenshot 2026-03-06 174505.png>)

![error 404](<Screenshot 2026-03-06 174823.png>)

![installing certbot ,stoping nginx and downloading certification for secure server  ](<Screenshot 2026-03-06 184341.png>),(<Screenshot 2026-03-06 212725.png>)

![configuring nginx for secure connection to website](<Screenshot 2026-03-06 213928.png>)

![configuring security groups in ec2 to allow inbound traffic from https ](<Screenshot 2026-03-06 214408.png>)

![connection is secured](<Screenshot 2026-03-06 214445.png>)

## Author

Nikhil Kumar  