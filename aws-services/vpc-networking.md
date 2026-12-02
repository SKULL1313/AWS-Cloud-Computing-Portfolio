# Amazon VPC – Virtual Private Cloud

## Overview

Amazon Virtual Private Cloud (VPC) allows users to create an isolated virtual network within AWS.

A VPC provides control over IP addressing, subnets, routing, and network security.

## Concepts Learned

### 1. VPC Configuration

A VPC is the foundation of AWS networking.

Key concepts:
- Creating virtual private networks.
- Understanding IPv4 CIDR blocks.
- Assigning private IP address ranges.
- Configuring network boundaries.

### 2. Public and Private Subnets

A subnet divides a VPC into smaller network segments.

**Public subnet:**
- Can communicate with the internet through an Internet Gateway when routing and security rules allow it.
- Commonly used for internet-facing resources.

**Private subnet:**
- Does not have a direct route to an Internet Gateway.
- Commonly used for databases and internal application resources.
- Can use a NAT Gateway for outbound internet access when configured appropriately.

### 3. Route Tables

Route tables determine where network traffic is directed.

Concepts practiced:
- Creating route tables.
- Associating route tables with subnets.
- Configuring routes for local VPC communication.
- Understanding default routes and internet connectivity.

### 4. Internet Gateway (IGW)

An Internet Gateway enables communication between a VPC and the internet.

For public internet access, resources also need:
- A public IP address or Elastic IP.
- A route to the Internet Gateway.
- Appropriate security group and network ACL rules.

### 5. NAT Gateway

A NAT Gateway allows resources in private subnets to initiate outbound internet connections without accepting unsolicited inbound internet connections.

Key concepts:
- Deploying a NAT Gateway in a public subnet.
- Associating an Elastic IP.
- Routing private subnet outbound traffic through the NAT Gateway.
- Understanding the difference between inbound and outbound connectivity.

### 6. Security Groups

Security groups control network traffic for AWS resources.

Examples:
- SSH access using TCP port 22.
- HTTP traffic using TCP port 80.
- Restricting access to trusted sources.

## Architecture Concepts

A typical VPC architecture can contain:

- One VPC.
- Multiple public and private subnets.
- An Internet Gateway.
- A NAT Gateway.
- Public and private route tables.
- EC2 instances in different subnets.

## Technical Skills

| Skill | Description |
|---|---|
| VPC | Creating isolated cloud networks |
| CIDR | Understanding IP address ranges |
| Subnets | Segmenting cloud networks |
| Route Tables | Managing traffic paths |
| Internet Gateway | Enabling internet connectivity |
| NAT Gateway | Enabling private subnet outbound access |
| Security Groups | Controlling network traffic |

## Key Takeaways

This experience helped me understand how AWS networking components work together.

I gained practical knowledge of network segmentation, routing, internet connectivity, and the distinction between public and private cloud resources.

## Technologies

- Amazon VPC
- Amazon EC2
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
