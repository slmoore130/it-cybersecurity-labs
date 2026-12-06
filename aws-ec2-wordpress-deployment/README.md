# AWS EC2 WordPress Deployment Using CloudFormation

## Project Overview

This hands-on cloud computing project demonstrates the deployment and configuration of a WordPress website on Amazon Web Services (AWS) using Amazon EC2 and AWS CloudFormation.

The objective was to gain practical experience with cloud infrastructure provisioning, web server configuration, database connectivity, application deployment, and troubleshooting.

**Completion Date:** December 6, 2026

## Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- AWS CloudFormation
- Amazon Linux 2023
- Apache Web Server
- MariaDB
- PHP 8.4
- WordPress
- YAML
- TCP/IP and DNS

## Environment Configuration

| Component | Configuration |
|---|---|
| AWS Region | US East (Ohio) - us-east-2 |
| Instance Type | t3.micro |
| Operating System | Amazon Linux 2023 |
| Web Server | Apache |
| Database | MariaDB |
| PHP Version | 8.4 |
| Deployment Method | AWS CloudFormation |

## Implementation Process

1. Created an AWS CloudFormation stack using a provided YAML template.
2. Provisioned an Amazon EC2 instance and associated security group.
3. Verified the EC2 instance was running and passed all three status checks.
4. Identified the public IPv4 address and public DNS hostname.
5. Verified PHP functionality through a web browser.
6. Configured WordPress database connectivity using MariaDB.
7. Completed the WordPress installation.
8. Successfully accessed the WordPress administrative dashboard.
9. Verified that the deployed WordPress website was accessible through a web browser.

## Troubleshooting

### Issue 1: Connection Timeout

Encountered a connection timeout when attempting to access the EC2 instance using HTTPS.

**Resolution:** Used HTTP to successfully access the web server and continue the WordPress installation.

### Issue 2: CloudFormation Stack Status

The CloudFormation stack remained in CREATE_IN_PROGRESS despite the website being operational.

**Investigation:** Reviewed CloudFormation events and examined the YAML template. Identified a 75-minute resource signal timeout and a commented-out cfn-signal command, explaining why the stack could remain in progress.

## Security Considerations

This deployment was conducted in a temporary educational lab environment.

For a production environment, I would implement the following security improvements:

- Restrict SSH access to authorized IP addresses.
- Configure HTTPS using TLS certificates.
- Implement strong, unique credentials.
- Securely manage database credentials.
- Apply least-privilege IAM permissions.
- Enable logging and monitoring through Amazon CloudWatch.
- Remove publicly accessible PHP diagnostic pages.
- Implement regular database backups.

## Project Results

Successfully deployed, configured, and accessed a functional WordPress website hosted on an Amazon EC2 instance.

Verified application functionality through the WordPress administrative dashboard and the live website.


## Project Screenshots

### 1. WordPress Administration Dashboard

Successful installation and access to the WordPress administration dashboard.

![WordPress Dashboard](screenshots/wordpress-dashboard.png)

### 2. Live WordPress Website

Verification of successful web application deployment.

![Live WordPress Website](screenshots/wordpress-live-website.png)

### 3. AWS EC2 Public DNS Verification

Verification of website accessibility using the Amazon EC2 public DNS endpoint.

![AWS EC2 URL](screenshots/wordpress-ec2-url.png)


## Skills Demonstrated

- Cloud infrastructure provisioning
- Infrastructure as Code (IaC)
- Linux-based web hosting
- Web application deployment
- Database connectivity
- Network troubleshooting
- Technical documentation
- Cloud security awareness

## Key Takeaways

This project strengthened my understanding of AWS cloud services, infrastructure automation, networking, web application deployment, and the importance of securing cloud environments.

## Author

**Steven Lamar Moore**

Cybersecurity Student | IT Support | Aspiring Cloud Security Engineer

Los Angeles City College
