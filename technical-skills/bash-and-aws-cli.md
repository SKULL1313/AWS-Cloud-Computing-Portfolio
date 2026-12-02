# Bash Scripting and AWS CLI Automation

## Overview

Bash is a command-line scripting language commonly used to automate tasks in Linux environments.

The AWS Command Line Interface (AWS CLI) allows users to manage AWS services directly from a terminal.

Together, Bash and AWS CLI can automate cloud infrastructure operations.

## Concepts Learned

### 1. Linux Command Line

Developed familiarity with navigating and managing Linux environments.

Commands explored:
- `pwd` – Display the current directory.
- `ls` – List files and directories.
- `cd` – Navigate directories.
- `mkdir` – Create directories.
- `nano` – Edit files.
- `chmod` – Modify file permissions.
- `ps` – Display running processes.
- `top` – Monitor system activity.

### 2. Bash Scripting

Bash scripts allow multiple commands to be executed automatically.

Concepts explored:
- Creating shell scripts.
- Using variables.
- Executing commands.
- Applying conditional logic.
- Managing file permissions.
- Automating repetitive operations.

### 3. AWS CLI

The AWS CLI provides terminal-based access to AWS services.

Concepts explored:
- Configuring AWS CLI.
- Understanding AWS credentials and Regions.
- Retrieving EC2 instance information.
- Working with AMIs.
- Retrieving VPC and subnet information.
- Creating security groups.
- Launching EC2 instances.

### 4. Infrastructure Automation

Explored how scripts can automate infrastructure deployment.

Automation concepts:
- Retrieving an existing EC2 instance's AMI information.
- Identifying network resources.
- Creating security groups.
- Launching additional EC2 instances.
- Applying resource tags.
- Waiting for instances to reach a running state.
- Retrieving instance information.

## Practical Experience

Worked with a Bash automation workflow that used AWS CLI commands to create and configure cloud infrastructure.

The workflow involved:

1. Retrieving information about an existing EC2 instance.
2. Identifying its AMI and Availability Zone.
3. Locating relevant VPC and subnet resources.
4. Creating a security group.
5. Configuring SSH access.
6. Launching another EC2 instance.
7. Applying resource tags.
8. Waiting for the instance to become available.

This demonstrated how infrastructure tasks can be automated using scripts instead of performing every operation manually through the AWS Management Console.

## Security Best Practices

- Never hardcode AWS credentials in scripts.
- Use IAM roles and temporary credentials where possible.
- Restrict SSH access to trusted IP addresses.
- Validate commands before executing them.
- Avoid exposing sensitive infrastructure information.
- Review scripts before running them.

## Technical Skills

| Skill | Description |
|---|---|
| Bash | Writing automation scripts |
| Linux | Command-line administration |
| AWS CLI | Managing AWS resources |
| EC2 | Automating instance deployment |
| IAM | Understanding permissions |
| Networking | Retrieving VPC and subnet information |
| Automation | Reducing repetitive manual tasks |

## Key Takeaways

This experience helped me understand how cloud infrastructure can be managed programmatically.

I gained practical exposure to combining Linux shell scripting with AWS CLI commands to automate EC2 deployment and configuration tasks.

## Technologies

- Bash
- Linux
- AWS CLI
- Amazon EC2
- Amazon VPC
- IAM
