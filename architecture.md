Network Architecture

1. Infrastructure Overview

The Xmoveis network infrastructure uses a Windows 10 Pro workstation as the central host for shared company resources.

Remote workstations connect to the host through a private Tailscale network, enabling authenticated access to shared files and printer resources.

2. Network Topology

flowchart TB
    A["Remote Employee Workstation"]
    B["Main Workstation<br/>Desktop-MainXMoveis<br/>Windows 10 Pro"]
    C["Tailscale VPN<br/>Private Network"]
    D["Shared Folder<br/>X_Moveis"]
    E["Epson EcoTank L395<br/>USB Printer"]
    A <-->|"Secure VPN Connectivity"| C
    C <-->|"VPN Connection"| B
    B -->|"SMB File Sharing"| D
    B -->|"USB Connection"| E
    A -->|"Remote Printing<br/>Windows Printer Sharing"| B

3. Main Workstation

Device: Desktop-MainXMoveis
Operating System: Windows 10 Pro

Responsibilities:

* Hosts the shared company folder.
* Provides authenticated SMB file access.
* Hosts the shared Epson printer.
* Acts as the central connection point for remote workstations.

4. Remote Connectivity

Technology: Tailscale VPN

Tailscale provides private connectivity between the main workstation and remote computers.

Key characteristics:

* Encrypted network communication.
* Private device connectivity.
* No requirement to expose SMB ports directly to the public internet.
* Remote access without a traditional VPN server.

Current configuration: Both test computers are connected using the same Tailscale account. Individual employee accounts are planned as a future security improvement.

5. File Sharing Architecture

Protocol: Server Message Block (SMB)
File System: NTFS

The main workstation hosts the X_Moveis folder.

Remote users access the shared folder through the private Tailscale network using Windows authentication.

Access is controlled through Windows user accounts and folder permissions.

6. Printer Infrastructure

Printer: Epson EcoTank L395
Connection: USB to Desktop-MainXMoveis

The printer is shared through Windows printer sharing.

Remote workstations can access the printer through the main workstation over the private network.

7. Network Security

The infrastructure uses multiple security layers:

* Tailscale encrypted connectivity.
* Windows user authentication.
* NTFS folder permissions.
* Restricted access to shared resources.
* No direct public exposure of SMB services.

8. Future Improvements

* Individual Tailscale accounts for employees.
* More granular access permissions.
* Automated backup implementation.
* Network monitoring.

⸻

Documentation: Network Architecture
Project: Xmoveis Small Business Network Infrastructure
Status: Initial implementation documented.