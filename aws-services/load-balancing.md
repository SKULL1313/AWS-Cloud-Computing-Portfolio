# AWS Elastic Load Balancing

## Overview

Elastic Load Balancing (ELB) automatically distributes incoming application traffic across multiple targets, such as EC2 instances.

It helps improve application availability, scalability, and fault tolerance.

## Concepts Learned

### 1. Application Load Balancer (ALB)

An Application Load Balancer operates at the application layer (Layer 7) and distributes HTTP and HTTPS traffic.

Key concepts:
- Creating an internet-facing load balancer.
- Configuring listeners.
- Forwarding traffic to target groups.
- Understanding load balancing across multiple servers.

### 2. Target Groups

A target group contains the resources that receive traffic from a load balancer.

Concepts explored:
- Creating target groups.
- Registering EC2 instances.
- Configuring health checks.
- Monitoring target health.

### 3. Health Checks

Health checks allow a load balancer to determine whether registered targets are healthy.

Key concepts:
- Configuring health check paths.
- Monitoring target status.
- Understanding healthy and unhealthy targets.
- Routing traffic to healthy targets.

### 4. High Availability

Running multiple application servers helps reduce dependence on a single instance.

Concepts explored:
- Deploying multiple EC2 instances.
- Distributing traffic across targets.
- Understanding Availability Zones.
- Observing how an application can remain accessible when one server becomes unavailable.

## Practical Experience

Worked with a multi-instance web server architecture using:

- Amazon EC2
- Amazon Linux
- Apache HTTP Server
- Application Load Balancer
- Target Groups
- Health Checks

The environment involved deploying two web servers and registering both instances with a target group.

Both targets became healthy, and the load balancer successfully distributed incoming web traffic.

A test involving the removal of one server demonstrated that the remaining healthy server could continue serving requests.

## Architecture

Client
  |
  v
Application Load Balancer
  |
  v
Target Group
  |
  +------------------+
  |                  |
  v                  v
Web Server 1      Web Server 2
  EC2 Instance      EC2 Instance

## Technical Skills

| Skill | Description |
|---|---|
| ELB | Understanding traffic distribution |
| ALB | Configuring application load balancing |
| EC2 | Deploying web servers |
| Target Groups | Registering application targets |
| Health Checks | Monitoring server availability |
| Apache | Hosting web content |
| Availability Zones | Understanding infrastructure redundancy |

## Key Takeaways

This experience helped me understand how load balancing improves application availability.

I gained practical exposure to deploying multiple web servers, configuring target groups, monitoring health checks, and testing application availability when an instance becomes unavailable.

## Technologies

- AWS Elastic Load Balancing
- Application Load Balancer
- Amazon EC2
- Amazon Linux
- Apache HTTP Server
- Target Groups
- Health Checks
