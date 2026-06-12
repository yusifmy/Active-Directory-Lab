# Active Directory Home Lab
### Windows Server 2022 Domain Controller & Windows 11 Client

---

## Project Overview

This project demonstrates the deployment and administration of an Active Directory environment using Windows Server 2022 and Windows 11 in Oracle VirtualBox.

The lab simulates a small business network where Windows Server 2022 functions as the Domain Controller and DNS Server, while a Windows 11 workstation is joined to the domain as a client device.

This project was completed to gain hands-on experience with Active Directory, DNS, Group Policy, user management, and enterprise Windows administration.

---

# Lab Environment

## Virtual Machines

| System | Purpose |
|----------|----------|
| Windows Server 2022 | Domain Controller |
| Windows 11 | Domain-Joined Workstation |

## Virtualization Platform

- Oracle VirtualBox

## Domain Information

- Domain Name: MARVEL.local
- Domain Controller IP: 192.168.10.10
- DNS Server: 192.168.10.10

---

# Lab Objectives

- Deploy Windows Server 2022 Domain Controller
- Configure DNS Services
- Create Organizational Units (OUs)
- Create Users and Security Groups
- Configure Group Policy Objects (GPOs)
- Join Windows 11 Workstation to the Domain
- Verify Active Directory Functionality

---

# Network Topology

```text
AD-Lab-Server
192.168.10.10
(DNS + Domain Controller)
        |
        |
-------------------
        |
        |
      PC01
   Windows 11
 Domain Joined
```

---

# Step 1: Windows Server 2022 Installation

Windows Server 2022 was installed and configured to serve as the Domain Controller for the Active Directory environment.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/f2ed6651-e40a-4343-8f1a-13a6e56aa86b" />

```markdown
![Windows Server Installation]
```

### Skills Demonstrated

- Virtualization
- Windows Server Deployment
- VirtualBox Administration
- Infrastructure Setup

---

# Step 2: Server Identification

The server name and system information were verified before Active Directory deployment.

Proper server identification helps maintain consistency in enterprise environments.
<img width="975" height="453" alt="image" src="https://github.com/user-attachments/assets/0f51221c-ccd7-40f8-bea1-c6927aa42cbe" />

![Server Identification]

### Skills Demonstrated

- Windows Server Administration
- Enterprise Infrastructure
- System Configuration


# Step 3: Static IP Configuration

A static IP address was configured on the Domain Controller to ensure reliable communication for Active Directory and DNS services.

## Configuration

| Setting | Value |
|----------|----------|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.10.10 |

<img width="975" height="731" alt="image" src="https://github.com/user-attachments/assets/87749a5b-ee4c-444a-bc6c-24f3214cfde2" />

![Static IP Configuration]

### Skills Demonstrated

- TCP/IP Networking
- DNS Configuration
- Windows Networking

# Step 4: Active Directory Verification

The Active Directory Users and Computers (ADUC) console was opened successfully and the MARVEL.local domain was verified.
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/ba270b92-6872-4d78-bb8b-ad37665c2f08" />


![Active Directory Verification]

### Skills Demonstrated

- Active Directory Administration
- Identity and Access Management (IAM)
- Domain Administration

---

## Step 5: Active Directory Verification Using PowerShell

PowerShell was used to verify the Active Directory domain configuration.

### Command Used

`Get-ADDomain`
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/01a51d6c-5b32-4003-be71-68b8a2f8f078" />


![PowerShell Domain Verification]

### Skills Demonstrated

- PowerShell
- Active Directory Administration
- Domain Verification
- Identity and Access Management (IAM)

---

## Step 6: Organizational Units (OUs)

Organizational Units were created to logically organize users, computers, and resources within the MARVEL.local domain.

### OUs Created

- IT
- HR
- Sales
- Workstations
- Servers
- Disabled Users

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/d680c0a5-3ba6-49c7-86c6-dc97b0733b09" />


![Organizational Units]

### Skills Demonstrated

- Active Directory
- Organizational Unit Design
- Identity Management
- Enterprise Administration

---

## Step 7: User Account Creation

User accounts were created within departmental Organizational Units to simulate a real-world enterprise environment.

### Departments Configured

- IT
- HR
- Sales

### Total Users Created

- 6 Users

### IT Users
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/8a00891a-87f7-4c02-a0d5-e2dc56c2aa67" />


![IT Users]

### HR Users
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/f0ff661f-8323-4b2c-8c74-52972cb5d345" />


![HR Users]

### Sales Users
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/28643bce-4db7-44fa-b378-e6d9e1699184" />


![Sales Users]

### Skills Demonstrated

- User Account Management
- Identity and Access Management (IAM)
- Active Directory Administration
- Enterprise User Provisioning

---

## Step 8: Security Group Management

Security groups were created to simplify permission management within the Active Directory environment.

### Groups Created

- IT-Admins
- HelpDesk
- HR-Users
- Sales-Users

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/532c0bbe-8e22-4c07-a217-daaefeb1ac53" />


![Security Groups]

### Skills Demonstrated

- Active Directory Security Groups
- Role-Based Access Control (RBAC)
- Identity and Access Management
- Windows Server Administration

---

## Step 9: Create and Apply a Group Policy (GPO)

A Group Policy Object (GPO) was created and linked to the Sales Organizational Unit.

The policy was configured to prohibit access to Control Panel and PC Settings, demonstrating centralized administrative control through Active Directory Group Policy.

<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/c5302ea4-2d77-4458-b018-6ea60b3ef861" />


![Group Policy Object]

### Skills Demonstrated

- Group Policy Management
- Windows Server Administration
- Active Directory
- Security Policy Enforcement
- Enterprise IT Administration

---

## Step 10: Joining the Workstation to the Domain

### DNS Validation

Verified that the workstation could communicate with the Domain Controller's DNS service using the `nslookup` command.

<img width="975" height="453" alt="image" src="https://github.com/user-attachments/assets/7311e2a5-7942-43a8-a546-9a48ff62fa41" />


![DNS Validation]

---

### Domain Controller Network Configuration

The Domain Controller was configured with a static IP address and DNS settings.

| Setting | Value |
|----------|----------|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Preferred DNS Server | 192.168.10.10 |

<img width="975" height="731" alt="image" src="https://github.com/user-attachments/assets/a7f9e076-8162-4c3e-b0f6-51844fa308e9" />


![Domain Controller Configuration]

---

### Authentication Verification

The `whoami` command was used to verify that the current session was authenticated using a MARVEL domain account.

<img width="975" height="732" alt="image" src="https://github.com/user-attachments/assets/00c42b49-05ff-4fcd-8642-1fd09d762983" />


![Authentication Verification]

### Validation Performed

- Verified DNS resolution using `nslookup MARVEL.local`
- Verified domain membership through System Properties
- Verified authentication using `whoami`
- Verified workstation object creation in Active Directory Users and Computers (ADUC)

### Skills Demonstrated

- DNS Troubleshooting
- Active Directory Administration
- Windows Domain Management
- Authentication Verification
- Enterprise Network Troubleshooting

---

# Conclusion

This lab successfully demonstrated the deployment and administration of an Active Directory environment using Windows Server 2022 and a Windows 11 workstation.

The Domain Controller was configured with Active Directory Domain Services (AD DS) and DNS. Organizational Units, users, security groups, and Group Policy Objects were created and managed. The Windows 11 workstation was successfully joined to the MARVEL.local domain and validated through DNS resolution, authentication testing, and Active Directory verification.

## Technologies Used

- Windows Server 2022
- Windows 11
- Active Directory Domain Services (AD DS)
- DNS
- PowerShell
- Group Policy Management
- Oracle VirtualBox

## Skills Gained

- Active Directory Administration
- DNS Administration
- Group Policy Management
- User Provisioning
- Security Group Administration
- Role-Based Access Control (RBAC)
- Windows Networking
- Authentication & Authorization
- Enterprise Infrastructure Management
