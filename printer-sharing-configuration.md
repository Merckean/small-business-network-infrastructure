Printer Sharing and Remote Printing Configuration

1. Overview

This project includes the configuration of a shared network printer to enable remote employees to print documents through the private Tailscale network.

The printer is physically connected to the main workstation using USB and shared through Windows Printer Sharing.

2. Printer Infrastructure

Component	Configuration
Printer Model	Epson EcoTank L395
Connection Type	USB
Host Workstation	Desktop-Fabiana
Operating System	Windows 10 Pro
Sharing Method	Windows Printer Sharing
Remote Connectivity	Tailscale VPN

3. Implementation

The following tasks were completed:

1. Connected the Epson L395 printer to the main workstation using USB.
2. Installed the appropriate Epson printer driver.
3. Verified local printer functionality.
4. Successfully performed a local test print.
5. Enabled Windows Printer Sharing.
6. Configured printer-sharing permissions for an authorized employee.
7. Established remote access through the Tailscale network.

4. Remote Printing Architecture

The main workstation acts as the printer host.

Remote computers connect through Tailscale and access the shared printer through Windows Printer Sharing.

Remote Employee Computer
          |
          |
     Tailscale VPN
          |
          |
   Desktop-XMoveis
    Windows 10 Pro
          |
          |
  Windows Printer Sharing
          |
          |
   Epson EcoTank L395
        USB

5. Testing and Validation

The following functionality was verified:

* Local printer detection.
* Successful driver installation.
* Successful local test printing.
* Windows printer sharing enabled.
* Authorized user printing permissions configured.
* Remote printer functionality tested successfully.

6. Security Considerations

Printer access is provided through the private network rather than exposing the printer directly to the public internet.

Windows printer-sharing permissions are configured to restrict access to authorized users.

7. Future Improvements

* Document printer access for individual employee accounts.
* Review printer-sharing permissions.
* Evaluate centralized print management.
* Monitor printer availability and connectivity.
* Document remote printing troubleshooting procedures.

⸻

Project: Xmoveis Network Infrastructure
Component: Printer Sharing and Remote Printing
Status: Initial implementation and remote printing successfully tested.