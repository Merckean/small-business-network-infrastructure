Small Business Network Infrastructure

Project Overview

This project documents the design and implementation of a remote network infrastructure for a small business, providing secure connectivity between geographically separated computers, centralized file sharing, and remote printing capabilities.

The solution was designed to support employees working remotely while maintaining controlled access to company resources.

Business Requirements

The infrastructure was developed to address the following requirements:

* Secure connectivity between the main office and remote workstations.
* Centralized file storage and sharing.
* Individual Windows user authentication for shared resources.
* Remote access to shared files.
* Network printer sharing.
* A cost-effective solution without requiring dedicated server hardware or a traditional site-to-site VPN appliance.

Infrastructure and Technologies

Component	Technology
Main workstation / File host	Windows 10 Pro
Remote connectivity	Tailscale VPN
Network communication	WireGuard-based mesh VPN
File sharing	Windows SMB
File system	NTFS
Printer	Epson EcoTank L395
Printer connection	USB
Remote printing	Windows Printer Sharing

Implemented Features

* Configured Tailscale connectivity between the main workstation and remote computer.
* Established private network communication.
* Configured Windows shared folders and NTFS permissions.
* Created dedicated Windows user accounts for resource authentication.
* Configured shared printer access.
* Successfully tested remote file access and printing.

Network Architecture

The main workstation acts as the central file host and printer-sharing computer.

Remote workstations connect through Tailscale, allowing authorized users to access shared resources without exposing SMB services directly to the public internet.

Testing and Validation

The following functionality was tested:

* Tailscale device connectivity.
* Network communication using ping.
* Authenticated access to shared folders.
* Remote printer connectivity.
* Successful test printing.

Security Considerations

The implementation uses private network connectivity and Windows authentication to control access to shared resources.

Future improvements include:

* Individual Tailscale accounts for each authorized employee.
* More granular access control.
* Automated backups.
* Improved monitoring and documentation.

Project Scope

This is a practical small-business IT infrastructure project developed to demonstrate hands-on experience in networking, remote connectivity, Windows administration, file sharing, and technical troubleshooting.

Skills Demonstrated

* Network Administration
* VPN Configuration
* Windows Administration
* SMB File Sharing
* NTFS Permissions
* Printer Sharing
* Remote IT Support
* Infrastructure Documentation
* Technical Troubleshooting

⸻

Project Type: Practical IT Infrastructure Implementation
Status: Initial implementation completed; security and infrastructure improvements planned.