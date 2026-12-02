# AWS IAM – Identity and Access Management

## Overview

AWS Identity and Access Management (IAM) is a service that allows administrators to manage access to AWS resources.

IAM controls who can access AWS services and what actions they are allowed to perform.

## Concepts Learned

### 1. IAM Users

IAM users represent identities that can access AWS resources.

Key concepts:
- Understanding user identities.
- Managing access credentials.
- Assigning permissions.
- Understanding why individual credentials should be protected.

### 2. IAM Roles

IAM roles provide temporary credentials to trusted entities, such as AWS services, applications, or users.

Concepts explored:
- Creating IAM roles.
- Assigning roles to EC2 instances.
- Understanding role-based permissions.
- Using instance roles to avoid storing long-term credentials on servers.

### 3. IAM Policies

IAM policies are JSON documents that define permissions.

A policy can specify:
- Which AWS actions are allowed or denied.
- Which resources those actions apply to.
- Under what conditions access is permitted.

### 4. Least-Privilege Access

The principle of least privilege means granting only the permissions necessary to complete a task.

Benefits:
- Reduces security risks.
- Limits accidental changes.
- Restricts unauthorized access.
- Improves cloud security.

### 5. EC2 Automation with IAM

IAM roles can allow EC2 instances to perform authorized AWS operations.

Concepts explored:
- Associating an IAM role with an EC2 instance.
- Creating policies for specific EC2 actions.
- Using instance metadata to obtain temporary credentials.
- Automating authorized instance-management tasks.

## IAM Security Best Practices

- Never publish AWS access keys or secret keys.
- Avoid hardcoding credentials in scripts.
- Prefer IAM roles and temporary credentials.
- Apply least-privilege permissions.
- Enable multi-factor authentication where appropriate.
- Rotate or revoke credentials when necessary.
- Review policies regularly.

## Technical Skills

| Skill | Description |
|---|---|
| IAM Users | Managing identities |
| IAM Roles | Providing temporary AWS access |
| IAM Policies | Defining permissions |
| Least Privilege | Restricting unnecessary access |
| EC2 Roles | Granting instances AWS permissions |
| JSON | Understanding policy structure |

## Key Takeaways

This experience helped me understand how AWS manages identity and access across cloud resources.

I also explored how IAM roles and policies can be used to authorize EC2 automation while reducing the need to store long-term credentials.

## Technologies

- AWS IAM
- Amazon EC2
- IAM Policies
- IAM Roles
- JSON
- Instance Metadata Service
