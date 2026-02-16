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

When changes were made on **mgmt01**, **docker01** became out of sync. This was resolved using:

```
git pull
```

This demonstrated how distributed systems synchronize changes and how local and remote branches interact.

---

## Part 2 – SSH Key Authentication and Hardening

### RSA Keypair Creation

On **web01**, an RSA keypair was generated:

```
ssh-keygen -t rsa -b 2048
```

This created:

- Private key: `id_rsa`  
- Public key: `id_rsa.pub`  

Only the public key was committed to GitHub.

The private key was never shared or uploaded, reinforcing secure key handling practices.

---

### Manual Passwordless SSH Configuration

A user was manually created on **docker01** and configured for key-based authentication:

- User created with `useradd`  
- `.ssh` directory created with 700 permissions  
- `authorized_keys` file created with 600 permissions  
- Ownership set correctly  

Correct permissions were critical because SSH ignores keys if:

- `.ssh` is not 700  
- `authorized_keys` is not 600  
- File ownership is incorrect  

After configuration, SSH login from **web01** to **docker01** succeeded without requiring a password.

---

### Automating SSH User Creation

A script named `secure-ssh.sh` was created to automate:

- Creating a new user  
- Installing the public key  
- Setting correct permissions  
- Disabling root SSH login  
- Restarting the SSH service  

The script accepts a username parameter:

```
./secure-ssh.sh testuser
```

This allows rapid and consistent creation of secure SSH-enabled users.

---

## Security Considerations

Several important security principles were reinforced during this lab:

1. Private keys must never be committed to version control.  
2. Public key authentication is more secure than password authentication.  
3. Root SSH login should be disabled to reduce attack surface.  
4. File permissions directly affect SSH authentication behavior.  
5. Version control systems can accidentally expose secrets if not used carefully.  

---

## Final Repository Structure

```
docker01/
mgmt01/
linux/
  ├── centos7/secure-ssh.sh
  └── public-keys/id_rsa.pub
```

---

## Conclusion

This lab integrated version control, Linux user management, SSH security, and scripting automation. It demonstrated how distributed Git workflows function across multiple systems and how secure SSH authentication can be implemented and automated.

Understanding these tools together reflects real-world infrastructure and DevOps practices, where security, automation, and version control are tightly connected.
