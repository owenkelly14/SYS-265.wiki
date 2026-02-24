# Automation with Ansible Lab  
**SYS-265 – Owen Kelly**

---

# Deliverable 14 – Wiki Link

Tech Journal / Wiki Link:  
👉 https://github.com/owenkelly14/SYS-265/wiki

---

# Lab Overview

This lab demonstrates automated configuration management using Ansible.  
The controller manages:

- Rocky Linux hosts
- Windows hosts via SSH
- Webmin deployment
- Apache deployment using Galaxy roles
- Windows software deployment using Chocolatey

The objective was to automate cross-platform system configuration using repeatable, idempotent playbooks.

---

# 1️⃣ Installing Ansible (Controller: controller01-owen)

Controller OS: Rocky Linux

## Install Ansible

```bash
sudo dnf install epel-release -y
sudo dnf install ansible -y
```

Verify:

```bash
ansible --version
```

---

# 2️⃣ Preparing Linux Hosts for Automation

Hosts:
- ansible01-owen
- ansible02-owen

## Create Automation User

```bash
sudo useradd deployer
sudo passwd deployer
sudo usermod -aG wheel deployer
```

## Enable SSH and Start Service

```bash
sudo systemctl enable sshd
sudo systemctl start sshd
```

## Copy SSH Key from Controller

On controller:

```bash
ssh-keygen
ssh-copy-id deployer@ansible01-owen
ssh-copy-id deployer@ansible02-owen
```

Test:

```bash
ssh deployer@ansible01-owen
```

---

# 3️⃣ Preparing Windows Hosts for Automation

Hosts:
- mgmt01-owen
- wks01-owen

## Install OpenSSH Server (PowerShell as Administrator)

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

## Open Firewall for SSH

```powershell
New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

## Install Chocolatey

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

Verify:

```powershell
choco -v
```

---

# 4️⃣ Ansible Configuration

## ansible.cfg

Created in `/home/deployer/ansible/ansible.cfg`

```ini
[defaults]
host_key_checking = false
inventory = inventory.txt
```

---

## inventory.txt

```ini
[linux]
ansible01-owen
ansible02-owen

[webmin]
ansible02-owen

[apache]
ansible01-owen

[windows]
mgmt01-owen
wks01-owen

[windows:vars]
ansible_shell_type=powershell
```

---

# 5️⃣ Testing Connectivity

## Linux Ping Test

```bash
ansible all -m ping
```

## Windows Ping Test

```bash
ansible windows -m win_ping -u owen.local\\owen.kelly-adm --ask-pass
```

---

# 6️⃣ Deploying Webmin (Rocky Linux)

## webmin.yml

```yaml
- hosts: webmin
  become: yes
  tasks:

    - name: Install required packages
      dnf:
        name:
          - wget
          - perl
          - perl-Net-SSLeay
          - openssl
        state: present

    - name: Create Webmin repo file
      copy:
        dest: /etc/yum.repos.d/webmin.repo
        content: |
          [Webmin]
          name=Webmin Distribution Neutral
          baseurl=https://download.webmin.com/download/yum
          enabled=1
          gpgcheck=1
          gpgkey=https://download.webmin.com/jcameron-key.asc

    - name: Import Webmin GPG key
      rpm_key:
        key: https://download.webmin.com/jcameron-key.asc
        state: present

    - name: Install Webmin
      dnf:
        name: webmin
        state: present
```

Run:

```bash
ansible-playbook webmin.yml
```

Access Webmin:

```
https://ansible02-owen:10000
```

---

# 7️⃣ Deploy Apache Using Ansible Galaxy Role

## Install Role

```bash
ansible-galaxy install geerlingguy.apache
```

## apache.yml

```yaml
- hosts: apache
  become: yes
  roles:
    - geerlingguy.apache
```

Run:

```bash
ansible-playbook apache.yml
```

Verify:

```
http://ansible01-owen
```

---

# 8️⃣ Deploy Windows Software (Chocolatey)

## roles/windows_software.yml

```yaml
- name: install windows applications
  hosts: windows
  gather_facts: no
  tasks:

    - name: Install Firefox, 7zip and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

Run:

```bash
ansible-playbook roles/windows_software.yml -u owen.local\\owen.kelly-adm --ask-pass
```

---

# 9️⃣ Verify Windows Package Installation

On Windows:

```powershell
choco list --installed
```

Expected packages:

- firefox
- 7zip
- notepadplusplus

---

# Key Automation Concepts Demonstrated

- Idempotent configuration management
- SSH-based Windows automation
- Role-based deployments
- Cross-platform automation
- Inventory grouping
- Privilege escalation
- Package management via Chocolatey
- Secure key-based authentication
- Host key checking configuration
- Modular playbook design

---

# Summary

This lab demonstrated:

- Installation and configuration of Ansible
- Secure Linux and Windows host preparation
- Automated Webmin deployment
- Apache deployment using Galaxy roles
- Windows software automation via Chocolatey
- Structured inventory grouping
- Reusable, idempotent playbooks

The automation framework successfully managed both Linux and Windows systems from a single controller.

---

**End of Lab Documentation**