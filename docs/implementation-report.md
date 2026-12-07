# Task 1: Ansible Configuration Management – Docker and Nginx Deployment

## 1. Aim
To automate the installation and configuration of Docker on an AWS EC2 instance using Ansible and deploy an Nginx web server through a Docker container.

## 2. Tools and Technologies Used
- AWS EC2 – Cloud virtual machine
- Ubuntu Linux – Operating system
- Ansible – Configuration management and automation
- Docker – Containerization platform
- Nginx – Web server
- Git and GitHub – Version control and project hosting
- WSL Ubuntu – Local Ansible control machine

## 3. Implementation
1. I create an AWS EC2 instance running Ubuntu.
2. I configure SSH access from my WSL Ubuntu environment using the EC2 private key.
3. I install Ansible on the control machine and create an inventory file containing the EC2 host details.
4. I verify connectivity using Ansible's ping module.
5. I install the required `community.docker` collection.
6. I create an Ansible playbook to update the package cache, install Docker, and enable the Docker service.
7. I use Ansible Docker modules to pull the Nginx image and run a container with port 80 exposed.
8. I verify the deployment using the `docker ps` command and access the Nginx webpage through the EC2 public IP.
9. I organize the implementation files and prepare the project for GitHub.

## 4. Problems Faced and Solutions
- **SSH key permission issue:** I set the private key permission to `400` using `chmod 400`.
- **Inventory configuration issue:** I corrected the inventory file with the proper EC2 host, username, and private key path.
- **Docker permission issue:** I used Ansible privilege escalation with the `-b` option to execute Docker commands with elevated privileges.
- **Python interpreter warning:** I verified that Ansible still connects and executes successfully despite the informational interpreter warning.

## 5. Result
I successfully automate Docker installation and Nginx container deployment on AWS EC2 using Ansible. The Nginx container runs successfully, and I access the default Nginx webpage through the EC2 public IP address.

## 6. Conclusion
This task demonstrates how Ansible simplifies server configuration and application deployment by using reusable playbooks. It reduces manual effort and makes the deployment process consistent and repeatable.
