# Overview
This script was created to provide a easy way to tell if a computer was booted from UEFI and if Secure Boot was enabled. It can be integrated into an SCCM or MDT task sequence to provide an easy check and notification of the UEFI/Secure Boot status before the imaging process has started.



# Parameters
**-SecureBoot**

Runs the Secure Boot check. By default only the UEFI check is performed.

**-Debug**

Displays the debug window with the status of both checks. This is not recommend for use in a task sequence, but can be helpful for diagnostic tasks from the desktop.

# Requirements
The script requires the following packages to be added to Windows PE:
* WinPE-WMI
* WinPE-NetFX
* WinPE-Scripting
* WinPE-PowerShell
* WinPE-HTA

The Secure Boot check requires an additional package to be installed:
* WinPE-SecureBootCmdlets

The following link from to TechNet explains how to install the additional packages to Windows PE - [WinPE: Add packages](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe-add-packages--optional-components-reference)

If running from the Windows Desktop, no additional packages are required.

# SCCM Task Sequence Example