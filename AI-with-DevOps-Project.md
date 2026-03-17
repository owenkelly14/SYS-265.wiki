# Ansible Lab Documentation

## Overview
This lab used Ansible from a Linux controller to manage Windows and Rocky Linux systems.

Systems:
- AD01-owen (Domain Controller)
- MGMT01-owen (Management Server)
- WKS01-owen (Client)
- Controller-owen (Ansible)
- Ansible01-owen (Rocky)
- Ansible02-owen(Rocky)

---

## Setup

mkdir -p ~/ansible-lab
cd ~/ansible-lab

nano ansible.cfg

[defaults]
inventory = ./inventory.ini
host_key_checking = False
interpreter_python = auto_silent
timeout = 30

nano inventory.ini

[windows]
ad01-owen
mgmt01-owen
wks01-owen

[rocky]
ansible01-owen
ansible02-owen

[windows:vars]
ansible_connection=winrm
ansible_port=5985
ansible_winrm_scheme=http
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=ignore
ansible_user=OWEN\owen.kelly-adm
ansible_password=(Make this your own pass)

[rocky:vars]
ansible_user=deployer
ansible_become=True

ansible-galaxy collection install ansible.windows
ansible-galaxy collection install community.windows

ansible windows -m ansible.windows.win_ping
ansible rocky -m ping -u deployer -k

---

## Deliverable 1

nano admin_task1.yml

---
- name: Create evidence folder Windows
  hosts: windows
  gather_facts: false
  tasks:
    - ansible.windows.win_file:
        path: C:\LabEvidence
        state: directory

- name: Create evidence folder Rocky
  hosts: rocky
  become: true
  tasks:
    - ansible.builtin.file:
        path: /opt/lab_evidence
        state: directory

ansible-playbook admin_task1.yml --syntax-check
ansible-playbook admin_task1.yml --check --diff
ansible-playbook admin_task1.yml

Description: Creates a folder on all systems and verifies it exists.

---

## Deliverable 2

nano admin_task2.yml

---
- name: Windows services
  hosts: windows
  tasks:
    - ansible.windows.win_service:
        name: W32Time
        state: started
    - ansible.windows.win_service:
        name: EventLog
        state: started

- name: Rocky services
  hosts: rocky
  become: true
  tasks:
    - ansible.builtin.package:
        name:
          - chrony
          - rsyslog
        state: present
    - ansible.builtin.service:
        name: chronyd
        state: started
    - ansible.builtin.service:
        name: rsyslog
        state: started

ansible-playbook admin_task2.yml --syntax-check
ansible-playbook admin_task2.yml --check --diff
ansible-playbook admin_task2.yml

Description: Ensures important services are running.

---

## Deliverable 3

nano hardening_task1.yml

---
- name: Check SMBv1
  hosts: windows
  tasks:
    - ansible.windows.win_shell: Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol

- name: Disable root SSH
  hosts: rocky
  become: true
  tasks:
    - ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PermitRootLogin'
        line: 'PermitRootLogin no'

ansible-playbook hardening_task1.yml --syntax-check
ansible-playbook hardening_task1.yml --check --diff
ansible-playbook hardening_task1.yml

Description: Checks SMBv1 and disables root SSH login.

---

## Deliverable 4

nano hardening_task2.yml

---
- name: Windows firewall
  hosts: windows
  tasks:
    - ansible.windows.win_shell: Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True

- name: Rocky firewall
  hosts: rocky
  become: true
  tasks:
    - ansible.builtin.package:
        name: firewalld
        state: present
    - ansible.builtin.service:
        name: firewalld
        state: started

ansible-playbook hardening_task2.yml --syntax-check
ansible-playbook hardening_task2.yml --check --diff
ansible-playbook hardening_task2.yml

Description: Enables firewalls on all systems.

---

## Deliverable 5

nano gpo_task1.yml

---
- name: Password policy
  hosts: ad01-owen
  tasks:
    - ansible.windows.win_shell: net accounts /minpwlen:12
    - ansible.windows.win_shell: net accounts /maxpwage:60
    - ansible.windows.win_shell: net accounts /minpwage:1
    - ansible.windows.win_shell: net accounts /uniquepw:5

ansible-playbook gpo_task1.yml --syntax-check
ansible-playbook gpo_task1.yml --check --diff
ansible-playbook gpo_task1.yml

Description: Sets domain password rules.

---

## Deliverable 6

nano gpo_task2.yml

---
- name: Lockout policy
  hosts: ad01-owen
  tasks:
    - ansible.windows.win_shell: net accounts /lockoutthreshold:5
    - ansible.windows.win_shell: net accounts /lockoutduration:15
    - ansible.windows.win_shell: net accounts /lockoutwindow:15

ansible-playbook gpo_task2.yml --syntax-check
ansible-playbook gpo_task2.yml --check --diff
ansible-playbook gpo_task2.yml

Description: Sets account lockout rules.

---

## Final Check

ls

Expected files:
- ansible.cfg
- inventory.ini
- admin_task1.yml
- admin_task2.yml
- hardening_task1.yml
- hardening_task2.yml
- gpo_task1.yml
- gpo_task2.yml