# Configuration Management Using Ansible

Automating Linux server configuration and software management using Ansible playbooks.

---

## Project Overview

Managing servers manually becomes difficult as infrastructure grows. This project demonstrates how configuration management can be automated using **Ansible**, allowing software installation, system updates, and service management to be performed consistently and repeatedly through code.

The objective of this project is to apply Infrastructure as Code (IaC) principles and build a reproducible server configuration workflow similar to those used in real-world DevOps environments.

---

## Objectives

* Install and configure Ansible
* Create an Ansible inventory
* Write reusable playbooks
* Automate software installation and service management
* Verify server configuration automatically

---

## Technologies Used

* Ansible
* Fedora Linux
* YAML
* Git
* GitHub

---

## Project Structure

```text id="d0n7c2"
ansible-configuration-management/
├── inventory/
│   └── hosts
├── group_vars/
│   └── all.yml
├── playbooks/
│   ├── system-update.yml
│   ├── install-nginx.yml
│   └── install-docker.yml
├── screenshots/
├── README.md
└── .gitignore
```

---

## Inventory Configuration

```ini id="w0h6em"
[local]
localhost ansible_connection=local
```

The project uses the local machine as the managed node to demonstrate Ansible automation without requiring a separate remote server.

---

## Playbooks Included

### System Update

Updates all installed packages to their latest versions.

```bash id="g4qz4o"
ansible-playbook -i inventory/hosts playbooks/system-update.yml
```

### Install and Configure Nginx

* Installs Nginx
* Starts the service
* Enables it at boot

```bash id="0m3r72"
ansible-playbook -i inventory/hosts playbooks/install-nginx.yml
```

### Install and Configure Docker

* Installs Docker
* Starts the service
* Enables it at boot

```bash id="ie7uql"
ansible-playbook -i inventory/hosts playbooks/install-docker.yml
```

---

## Verify Configuration

Check Nginx:

```bash id="dtflwv"
systemctl status nginx
```

Check Docker:

```bash id="r9s7go"
systemctl status docker
```

Verify Ansible connectivity:

```bash id="jvszdw"
ansible -i inventory/hosts local -m ping
```

Expected output:

```text id="j4zbzl"
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## Screenshots

The `screenshots/` directory contains:

* Ansible installation verification
* Inventory connectivity test
* Playbook execution results
* Service verification
* Final project structure

---

## Learning Outcomes

Through this project I gained practical experience with:

* Configuration Management
* Infrastructure as Code (IaC)
* Ansible Inventory Management
* Writing and Executing Playbooks
* Linux Service Management
* Automation and Repeatability
* Version Control using Git and GitHub

---

## Future Improvements

* Configure multiple remote servers
* Use Ansible Roles for modular playbooks
* Automate user and firewall configuration
* Integrate Ansible with CI/CD pipelines
* Deploy applications using Ansible

---

## Author

**Regan J**

Computer Engineering Student | DevOps & Cloud Enthusiast

GitHub: https://github.com/ItzMeBeasT

---

This project was built as part of my hands-on DevOps learning journey to understand how modern infrastructure can be configured and managed through automation.
