# Git & Linux SSH Script Lab

## Overview

This lab demonstrated the use of Git for distributed version control across multiple systems and the implementation of secure, key-based SSH authentication. The goal was to understand both the mechanics of Git workflows and the security implications of SSH configuration and automation.

---

## Part 1 – Git Across Multiple Systems

### Installing and Configuring Git

Git was installed on:

- **docker01** (Ubuntu 24.04)
- **mgmt01** (Windows Git Bash)
- **web01** (Rocky Linux 9.5)

Each system required configuring:

```
git config --global user.name
git config --global user.email
```

This ensures commits are properly attributed and tracked across systems.

---

### Cloning the Repository

The repository was cloned on each system using HTTPS:

```
git clone https://github.com/owenkelly14/SYS-265.git
```

Cloning creates:

- A full copy of the repository  
- A remote reference called `origin`  
- A local working branch  

Git is a distributed version control system, meaning every cloned copy contains the complete history of the project.

---

### Git Workflow Used

The standard Git workflow followed this process:

```
git add .
git commit -m "message"
git push
```

- `git add` stages changes  
- `git commit` creates a snapshot in the local repository  
- `git push` sends changes to GitHub  

When changes were made on **mgmt01**, **docker01** became out of sync. This was resolve
