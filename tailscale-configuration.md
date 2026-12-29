Tailscale VPN Configuration

1. Overview

Tailscale was implemented to establish secure private network connectivity between the main workstation and remote employee computers.

The solution provides remote access to company resources without requiring a traditional VPN server or publicly exposed SMB ports.

2. Network Components

Component	Description
VPN Solution	Tailscale
Network Technology	WireGuard
Main Device	Desktop-XMoveis
Operating System	Windows 10 Pro
Remote Devices	Windows-based workstations
Network Type	Private mesh VPN

3. Implementation

The following configuration tasks were completed:

1. Installed Tailscale on the main workstation.
2. Installed Tailscale on the remote workstation.
3. Authenticated both devices using the same Tailscale account during initial testing.
4. Verified that both devices appeared in the Tailscale network.
5. Tested private network connectivity using ping.
6. Verified authenticated access to Windows shared folders.

4. Connectivity Validation

The following tests were successfully completed:

* Both workstations appeared as connected devices.
* Network communication between devices was verified using ping.
* Remote access to shared resources was successfully established.
* Windows user authentication was validated.

5. Security Considerations

Tailscale provides encrypted connectivity between authorized devices.

The implementation avoids exposing Windows SMB services directly to the public internet.

Future security improvements include:

* Individual Tailscale accounts for each employee.
* Device authorization and access restrictions.
* More granular network access policies.
* Periodic review of authorized devices.

6. Future Improvements

The next development phase will focus on transitioning from a shared Tailscale login to individual employee identities.

This will improve accountability and access management.

⸻

Project: Xmoveis Network Infrastructure
Component: Remote VPN Connectivity
Status: Initial implementation tested successfully.