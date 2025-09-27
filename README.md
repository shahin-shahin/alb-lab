# Application Load Balancer in AWS using Terraform
In this lab, you will learn how to set up an Application Load Balancer (ALB) in AWS using Terraform. The ALB is a crucial component for distributing incoming application traffic across multiple targets, such as EC2 instances, in multiple availability zones. This ensures high availability, scalability, and fault tolerance for your applications.

# What is an Application Load Balancer (ALB)?

An Application Load Balancer (ALB) is a Layer 7 load balancer provided by AWS. It routes HTTP and HTTPS (Layer 7) traffic to targets such as EC2 instances, microservices, and containers within a VPC. ALB operates at the application layer, making routing decisions based on content. It is particularly useful for applications that require advanced routing, host-based or path-based routing, and WebSocket support.

<img width="1501" height="851" alt="image" src="https://github.com/user-attachments/assets/c4e597fd-705d-4ebc-af71-5925cef6ece6" />
In this lab, we'll deploy an ALB to balance traffic across two web servers, ensuring that incoming requests are distributed evenly.

# Task Description
Set up an Application Load Balancer in AWS using Terraform to distribute traffic between two EC2 instances running a simple web server.

# Components to be Created:
VPC with public subnets.
Security Groups for ALB and EC2 instances.
EC2 instances running Apache web servers.
Application Load Balancer (ALB).
Target Group and Listener for ALB.


# key generate

ssh-keygen -t rsa -b 2048 -f ~/.ssh/web_key -N ""

