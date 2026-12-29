Windows File Sharing and Access Configuration

1. Overview

Windows file sharing was configured on the main workstation to provide centralized access to company documents for authorized remote employees.

The implementation uses the SMB protocol over the private Tailscale network.

2. File Server Configuration

Component	Configuration
Hostname	Desktop-MainXMoveis
Operating System	Windows 10 Pro
Shared Folder	X_Moveis
Local Path	D:\X_Moveis\Servidor
Sharing Protocol	SMB
Authentication	Windows Local User Accounts
Remote Connectivity	Tailscale VPN

3. User Account Management

A dedicated local Windows user account was created on the main workstation:

* Username: funcionario01
* Account Type: Local Windows User
* Purpose: Authenticated access to shared company resources.

The account is separate from the primary Microsoft account used on the workstation.

4. Shared Folder Configuration

The folder X_Moveis was configured using Windows Advanced Sharing.

Configuration tasks included:

1. Creating the company folder.
2. Enabling network sharing.
3. Configuring share permissions.
4. Configuring NTFS permissions through the Windows Security tab.
5. Adding the authorized local Windows user.
6. Configuring the appropriate file access permissions.

5. Authentication and Remote Access

Remote access is established through the private Tailscale network.

The shared folder can be accessed using the following UNC path:

\\TAILSCALE-IP\X_Moveis

Windows authentication uses the following credential format:

Desktop-MainXMoveis\funcionario01

The actual Tailscale IP address is intentionally omitted from this documentation.

6. Testing and Validation

The following tests were successfully completed:

* Tailscale connectivity between workstations.
* Network communication using ping.
* Remote SMB folder access.
* Successful Windows username and password authentication.
* Access to shared company resources.

7. Security Considerations

The implementation combines:

* Private VPN connectivity.
* Windows local user authentication.
* SMB folder sharing permissions.
* NTFS file system permissions.

Access to shared resources is managed through Windows account credentials and folder permissions.

8. Future Improvements

* Create individual Windows accounts for each employee.
* Implement role-based folder permissions.
* Review access permissions regularly.
* Evaluate centralized user management.
* Implement automated data backups.
* Document access restrictions and authorization testing.

⸻

Project: Xmoveis Network Infrastructure
Component: Windows File Sharing and Access Management
Status: Initial SMB configuration and authenticated remote access successfully tested.