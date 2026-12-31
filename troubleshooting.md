Troubleshooting and Technical Support

1. Overview

This document records troubleshooting activities performed during the implementation of the Xmoveis network infrastructure.

The objective is to demonstrate practical problem-solving involving VPN connectivity, Windows file sharing, authentication, permissions, and printer access.

2. Tailscale Connectivity

Issue: Initial connectivity between the main workstation and remote computer needed verification.

Diagnostic steps:

* Checked Tailscale installation on both computers.
* Verified that both devices appeared in the same private network.
* Tested connectivity using ping.

Resolution:

Network communication was successfully established and verified.

Status: Resolved.

3. SMB Authentication and File Access

Issue: Remote access to the original shared folder required Windows credentials.

Diagnostic steps:

* Verified network connectivity.
* Checked Windows shared-folder configuration.
* Reviewed local Windows user credentials.
* Tested authenticated access.

Resolution:

Authenticated access using a dedicated local Windows account was successfully established.

Status: Resolved for the original shared folder.

4. Additional Folder Permission Troubleshooting

Issue: A newly added folder on the D: drive presented an access-denied and credential-related problem.

The authorized Windows user was also not initially available in the folder’s Security permissions interface.

Diagnostic considerations:

* Windows share permissions.
* NTFS security permissions.
* Local user account configuration.
* Folder ownership.
* Effective access permissions.

Status: Further investigation required.

The issue was kept separate from the original working shared-folder configuration.

5. Printer Connectivity

Issue: Remote employees required access to a USB-connected printer.

Diagnostic steps:

* Verified USB printer connection.
* Installed the printer driver.
* Performed a local test print.
* Enabled Windows printer sharing.
* Configured authorized printing permissions.
* Tested remote printing.

Resolution:

The Epson EcoTank L395 was successfully shared and remote printing was verified.

Status: Resolved.

6. Troubleshooting Methodology

The following approach was used throughout the project:

1. Identify the reported problem.
2. Verify physical and network connectivity.
3. Check system and service configuration.
4. Review authentication and permissions.
5. Perform controlled connectivity tests.
6. Validate the solution.
7. Document the outcome and remaining issues.

7. Lessons Learned

The implementation provided practical experience in:

* Windows network troubleshooting.
* VPN connectivity diagnostics.
* SMB authentication.
* NTFS permission management.
* Printer sharing.
* Remote technical support.
* Technical documentation.

8. Conclusion

The project successfully established private connectivity, authenticated remote file access, and remote printing.

Additional troubleshooting activities identified opportunities to improve folder permission management and access control.

Documenting both successful resolutions and outstanding issues provides a foundation for continued infrastructure improvement.

⸻

Project: Xmoveis Network Infrastructure
Document: Troubleshooting and Technical Support
Status: Initial troubleshooting documentation completed.