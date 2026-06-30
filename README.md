# Configuration Management Using Ansible

Automating Linux server configuration and Nginx deployment using Ansible playbooks.

---

## Project Overview

This project demonstrates how server configuration can be automated using **Ansible** instead of performing repetitive manual administration tasks.

The project applies **Infrastructure as Code (IaC)** principles to install and configure software, manage Linux services, and deploy a custom web page through reusable Ansible playbooks.

---

## Objectives

* Install and configure Ansible
* Create an Ansible inventory
* Automate Linux server configuration
* Install and configure Nginx
* Deploy a custom web page automatically
* Verify server configuration using Ansible

---

## Technologies Used

* Ansible
* Fedora Linux
* YAML
* Nginx
* Git
* GitHub

---

## Project Structure

```text
ansible-configuration-management/
├── files/
│   └── index.html
├── inventory/
│   └── hosts
├── group_vars/
│   └── all.yml
├── playbooks/
│   ├── system-update.yml
│   └── install-nginx.yml
├── screenshots/
├── README.md
└── .gitignore
```

---

## Inventory Configuration

```ini
[local]
localhost ansible_connection=local
```

The local machine acts as the managed node, allowing Ansible automation without requiring a separate server.

---

## Playbooks

### System Update

Refreshes system packages and updates package metadata.

```bash
ansible-playbook -i inventory/hosts playbooks/system-update.yml
```

### Install and Configure Nginx

This playbook:

* Installs Nginx
* Starts the Nginx service
* Enables Nginx on boot
* Deploys a custom HTML page
* Restarts the service automatically

```bash
ansible-playbook -i inventory/hosts playbooks/install-nginx.yml
```

---

## Verify Configuration

Check service status:

```bash
systemctl status nginx
```

Check inventory connectivity:

```bash
ansible -i inventory/hosts local -m ping
```

Open the webpage:

```text
http://localhost
```

---

## Screenshots

The `screenshots/` directory contains:

* Ansible installation verification
* Project structure
* Inventory configuration
* Inventory ping test
* Playbook execution
* Nginx service status
* Custom webpage deployment

---

## Learning Outcomes

Through this project I gained practical experience with:

* Configuration Management
* Infrastructure as Code (IaC)
* Ansible Inventories
* Writing and Executing Playbooks
* Linux Service Management
* Automation and Repeatability
* Version Control using Git and GitHub

---

## Future Improvements

* Configure multiple remote servers
* Use Ansible Roles for modular playbooks
* Automate firewall and user management
* Integrate Ansible with CI/CD pipelines
* Deploy containerized applications

---

## Author

**Regan J**

Computer Engineering Student | DevOps & Cloud Enthusiast

GitHub: https://github.com/ItzMeBeasT

---

This project was built as part of my hands-on DevOps learning journey to understand how modern infrastructure can be configured and managed through automation.

