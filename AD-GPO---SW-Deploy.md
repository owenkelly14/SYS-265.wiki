# Active Directory OU Management and Event Log Investigation

## Lab Overview

This lab focused on managing Active Directory objects using PowerShell and verifying Group Policy software deployment through event logs. The tasks included creating and deleting Organizational Units (OUs), moving Active Directory objects into new OUs, and searching Windows Event Logs using PowerShell.

These actions demonstrate how administrators manage domain structure and verify system activity through logs.

---

# Creating an Organizational Unit via PowerShell

Organizational Units (OUs) are used in Active Directory to organize users, computers, and groups. OUs also allow administrators to apply Group Policy Objects (GPOs) to specific groups of systems.

To create an OU using PowerShell, the **Active Directory module** must be available.

### Command Used

```powershell
Import-Module ActiveDirectory
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=owen,DC=local"
```

### Explanation

* **Import-Module ActiveDirectory**
  Loads the Active Directory PowerShell module so AD management commands become available.

* **New-ADOrganizationalUnit**
  Creates a new OU object in Active Directory.

* **-Name "Software Deploy"**
  Specifies the name of the new OU.

* **-Path "DC=owen,DC=local"**
  Defines where the OU will be created in the domain structure.

After running the command, the OU appeared in Active Directory Users and Computers.

---

# Deleting an OU via PowerShell

Deleting an OU can sometimes fail because Active Directory protects new OUs from accidental deletion.

### Issue Encountered

The OU could not initially be deleted because **Accidental Deletion Protection** was enabled.

### Solution

First remove the protection:

```powershell
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=owen,DC=local" -ProtectedFromAccidentalDeletion $false
```

Then delete the OU:

```powershell
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=owen,DC=local"
```

### Explanation

* **Set-ADOrganizationalUnit**
  Modifies OU properties.

* **-ProtectedFromAccidentalDeletion $false**
  Disables the protection that prevents deletion.

* **Remove-ADOrganizationalUnit**
  Deletes the OU from Active Directory.

---

# Moving Items to a New OU

Objects such as users and computers can be moved to a different OU either through the GUI or with PowerShell.

In this lab, PowerShell was used to move a workstation and user account into the new OU.

### Move a Computer Object

```powershell
Get-ADComputer WKS01 | Move-ADObject -TargetPath "OU=Software Deploy,DC=owen,DC=local"
```

### Move a User Object

```powershell
Get-ADUser owen | Move-ADObject -TargetPath "OU=Software Deploy,DC=owen,DC=local"
```

### Explanation

* **Get-ADComputer / Get-ADUser**
  Retrieves the object from Active Directory.

* **Move-ADObject**
  Moves the object to another container or OU.

* **-TargetPath**
  Specifies the destination OU.

After running these commands, both the workstation and user account appeared inside the **Software Deploy** OU.

---

# Searching the Event Log Using PowerShell

After deploying software through Group Policy, the Windows Event Log can be used to verify that the installation occurred successfully.

PowerShell allows administrators to quickly search event logs for specific sources or messages.

### Command Used

```powershell
Get-WinEvent -LogName System | Where {$_.ProviderName -like "*Application Management*"} | Select -First 5
```

### Explanation

* **Get-WinEvent**
  Retrieves events from Windows Event Logs.

* **-LogName System**
  Searches the System log.

* **Where {$_.ProviderName -like "*Application Management*"}**
  Filters events related to Group Policy software deployment.

* **Select -First 5**
  Displays the first five matching results.

This command allowed verification that the PuTTY installation completed successfully through Group Policy.

---

# Conclusion

This lab demonstrated several key Active Directory administrative tasks:

* Creating OUs using PowerShell
* Deleting protected OUs after removing accidental deletion protection
* Moving users and computers into a new OU
* Searching Windows Event Logs using PowerShell to verify system actions

These tasks are commonly performed by system administrators when managing domain environments and troubleshooting Group Policy deployments.
