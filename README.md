# Task 1 – Ansible Configuration Management

## Project Overview
This project uses Ansible to automate Docker installation and Nginx deployment on an AWS EC2 Ubuntu instance.

## Technologies Used
- AWS EC2
- Ubuntu Linux
- Ansible
- Docker
- Nginx
- WSL Ubuntu

## Project Structure

```text
ansible-docker-deployment/
│
├── inventory/
│   └── hosts.ini
│
├── playbooks/
│   └── docker-deploy.yml
│
├── screenshots/
│
├── .gitignore
└── README.md
```

## Implementation Steps

1. Create an Ubuntu EC2 instance on AWS.
2. Configure SSH access from WSL Ubuntu.
3. Install Ansible on the local machine.
4. Create an inventory file with EC2 connection details.
5. Verify the connection using the Ansible ping module.
6. Install Docker using an Ansible playbook.
7. Pull the Nginx image from Docker Hub.
8. Run the Nginx container on port 80.
9. Verify the running container and access the Nginx webpage using the EC2 public IP.

## Commands Used

**Check Ansible connection:**

```bash
ansible webservers -i inventory/hosts.ini -m ping
```

**Install Docker collection:**

```bash
ansible-galaxy collection install community.docker
```

**Run the playbook:**

```bash
ansible-playbook -i inventory/hosts.ini playbooks/docker-deploy.yml
```

**Verify Docker container:**

```bash
ansible webservers -i inventory/hosts.ini -b -a "docker ps"
```

## Result

Successfully automated Docker installation and Nginx deployment on AWS EC2 using Ansible. The Nginx webpage is accessible through the EC2 public IP address.

## Screenshots

Implementation screenshots are available in the `screenshots` folder.

## Security

- Private SSH keys are not uploaded to GitHub.
- AWS credentials are kept outside the repository.
- Sensitive files are excluded using `.gitignore`.

## Conclusion

This project demonstrates how Ansible automates server configuration and Docker application deployment, reducing manual work and improving consistency.



## SCREENSHOTS

## 1:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/ac9a11b6eb59b509eb4a25117e720bb68be87460/1.png)




## 2:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/ccf206dfa126f8e1a89ddf4646834fc670c546df/2.png)

## 3:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/7ac367f67103c3d0426bc91358a2585fa101ab0f/3.png)

## 4:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/247b36a29981d9b695334260fc11d9ddaeb4259c/4.png)


## 5:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/026ea706d1ca9d699ad272e065c14c6cb66728f8/5.png)

## 6:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/a70f7f15a6fe87fc8d87408e978a2ba62a15f9f7/6.png)

## 7:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/bdb6d14d9c01ca0d309e9cfa22167dc3bd7940a5/7.png)


## 8:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/fd36c96e0c41e33357355d470730b995d1744065/8.png)


## 9:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/a2b17b88a00e32814e14b2f22daf5e37b457b05c/9.png)

## 10:
![image alt](https://github.com/sair85765/ansible-docker-deployment/blob/e9895d44f34005fafa31e6e5d8960b14035606de/10.png)
