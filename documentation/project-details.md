# Windows Server Active Directory Home Lab

## 1. Project Overview

This project is a personal Home Lab created to practice Windows Server administration and fundamental IT Support tasks.

The lab simulates a small company network environment with a Windows Server domain controller and a Windows 11 client computer.

The main goal was to gain practical experience with Active Directory, DNS, Group Policy, user management, network shares and access permissions.

## 2. Lab Environment

The environment was built using Oracle VirtualBox.

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2022 Standard Evaluation |
| Client OS | Windows 11 |
| Domain Controller | SRV-DC01 |
| Client Computer | CLIENT-01 |
| Active Directory Domain | homelab.local |

## 3. Active Directory Configuration

Active Directory Domain Services (AD DS) was installed and configured on the server.

The server was promoted to a Domain Controller for the homelab.local domain.

The following Organizational Units were created:

- Employees
- IT
- Groups
- Service Accounts

Security groups were created to organize access rights:

- GG_IT
- GG_HR
- GG_Sales

Domain user accounts were created and assigned to the appropriate security groups.

## 4. DNS Configuration

The server was configured to provide DNS services for the domain.

The Windows 11 client uses the domain controller as its DNS server.

DNS resolution was tested using PowerShell and command-line tools, including Resolve-DnsName and nslookup.

## 5. Network Shares and Permissions

Three network shares were created on the server:

| Share | Security Group |
|---|---|
| IT | GG_IT |
| HR | GG_HR |
| Sales | GG_Sales |

Share permissions and NTFS permissions were configured to control access to the folders.

Domain users were tested to verify that access was granted or denied according to their group membership.

## 6. Windows 11 Domain Joining

The Windows 11 client computer was connected to the homelab.local domain.

A domain user account was used to sign in to the client.

The domain membership and logged-in user were verified using PowerShell commands.

## 7. Group Policy Configuration

A Group Policy Object named GPO-Employees-ScreenLock was created and linked to the Employees Organizational Unit.

The policy was configured with the following settings:

- Enable screen saver
- Set screen saver timeout to 600 seconds
- Require a password when resuming
- Specify the Windows screen saver

The policy was tested on the Windows 11 client using gpupdate and gpresult.

## 8. Testing and Verification

The following tests were performed:

| Test | Result |
|---|---|
| Active Directory domain setup | Successful |
| Windows 11 domain joining | Successful |
| Domain user login | Successful |
| DNS resolution | Successful |
| IT network share access | Allowed |
| HR network share access for IT user | Denied |
| Sales network share access for IT user | Denied |
| Group Policy application | Verified |

## 9. Skills Practiced

- Windows Server 2022 administration
- Active Directory Domain Services
- DNS configuration and troubleshooting
- Organizational Unit and user management
- Security group management
- Network share configuration
- NTFS and share permissions
- Group Policy Management
- Windows 11 domain joining
- PowerShell administration
- Basic network troubleshooting

## 10. Project Disclaimer

This project was created for educational purposes in a virtualized Home Lab environment.

It does not represent a production business infrastructure.