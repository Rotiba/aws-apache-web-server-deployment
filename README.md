# AWS Apache Web Server Deployment

## Project Overview

A hands-on AWS cloud infrastructure project
demonstrating the deployment, configuration and
administration of an Apache HTTP web server
on Amazon EC2 using Amazon Linux 2023.

This project provides detailed documentation of
the web server deployment completed during my
AWS Solutions Architect practical training.

## Project Objectives

- Deploy an Apache web server on Amazon EC2.
- Configure Linux software packages.
- Manage Linux system services.
- Configure security group inbound rules.
- Enable HTTP connectivity.
- Verify web server accessibility.
- Troubleshoot server and network connectivity.
- Apply cloud security best practices.

## Technologies Used

- Amazon EC2
- Amazon Linux 2023
- Apache HTTP Server
- AWS Security Groups
- EC2 Instance Connect
- SSH
- Linux Bash Shell
- DNF Package Manager
- Systemd
- HTTP and TCP/IP

## AWS Region

Europe (London) - eu-west-2

## Architecture Diagram

```mermaid
flowchart TD
    Client[Client Web Browser]
    Admin[System Administrator]
    Internet((Internet))

    subgraph AWS[AWS Cloud - London Region]
        SG[EC2 Security Group]

        subgraph EC2[Amazon EC2 Instance]
            Linux[Amazon Linux 2023]
            Apache[Apache HTTP Server]
            Root[Web Document Root]
            Linux --> Apache
            Apache --> Root
        end
    end

    Client -->|HTTP Port 80| Internet
    Admin -->|SSH Port 22| Internet
    Internet --> SG
    SG --> Apache
    SG --> Linux
```

## Practical Implementation

### Step 1 - EC2 Instance Deployment

- Launched an Amazon EC2 instance.
- Selected Amazon Linux 2023.
- Configured network connectivity.
- Established access using EC2 Instance Connect.

### Step 2 - Install Apache

The following commands document the installation
procedure for Amazon Linux 2023.

```bash
sudo dnf update -y
sudo dnf install httpd -y
```

### Step 3 - Start Apache Service

```bash
sudo systemctl start httpd
```

### Step 4 - Enable Automatic Startup

```bash
sudo systemctl enable httpd
```

### Step 5 - Verify Service Status

```bash
sudo systemctl status httpd
```

### Step 6 - Configure Security Group

| Type | Protocol | Port | Recommended Source |
|---|---|---|---|
| SSH | TCP | 22 | Authorised SSH source |
| HTTP | TCP | 80 | 0.0.0.0/0 for public demo |

SSH access should be restricted to authorised
sources.

### Step 7 - Verify Browser Connectivity

Access the EC2 public IPv4 address using a browser.

```text
http://EC2-PUBLIC-IP
```

The Apache default web page was successfully
displayed during the practical lab.

## Additional Linux Reference Commands

The following commands can be used for further
administration and troubleshooting.

### Verify Local HTTP Connectivity

```bash
curl http://localhost
```

### Check Listening Ports

```bash
sudo ss -tulnp
```

### Check Network Configuration

```bash
ip addr
ip route
```

### Check Apache Configuration

```bash
sudo apachectl configtest
```

### Review Apache Logs

```bash
sudo journalctl -u httpd
sudo tail -n 50 /var/log/httpd/error_log
sudo tail -n 50 /var/log/httpd/access_log
```

## Web Server Document Root

The default Apache document root is:

```text
/var/www/html/
```

Custom website files can be deployed to this
directory in a future practical exercise.

## Troubleshooting Guide

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| Website not loading | Port 80 blocked | Review security group |
| Connection timeout | Routing or firewall issue | Verify network connectivity |
| Connection refused | Apache not running | Check service status |
| HTTP 403 | File permissions | Review directory permissions |
| SSH timeout | Incorrect access rules | Review SSH configuration |

## Practical Results

- Successfully deployed an EC2 instance.
- Established remote Linux server access.
- Installed Apache HTTP Server.
- Started and enabled the Apache service.
- Configured HTTP connectivity.
- Successfully accessed the Apache default page
  through a web browser.

## Security Best Practices

- Restrict SSH access to authorised sources.
- Apply operating system security updates.
- Avoid publishing credentials and private keys.
- Use HTTPS for production websites.
- Apply least-privilege access controls.
- Monitor web server access and error logs.
- Remove unused cloud resources.

## Cost Management

Terminate unused EC2 instances and review
associated EBS volumes and public IPv4 resources
to avoid unnecessary AWS charges.

## Skills Demonstrated

- AWS Cloud Infrastructure
- Linux System Administration
- Apache Web Server Administration
- Cloud Web Hosting
- Network Security
- HTTP Connectivity
- Infrastructure Troubleshooting
- Technical Documentation

## Future Enhancements

- Custom HTML website deployment
- HTTPS and SSL/TLS configuration
- Application Load Balancer
- Auto Scaling Groups
- Amazon Route 53
- Amazon CloudWatch monitoring
- Terraform infrastructure automation

## Author

Rotiba Oluwafemi David

Network Infrastructure and Cloud Technology Professional

AWS Solutions Architect Learning Portfolio
Apache web server deployment and troubleshooting documentation
