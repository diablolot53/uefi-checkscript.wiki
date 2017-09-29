# Overview
This script was created to provide a easy way to tell if a computer was booted from UEFI and if Secure Boot was enabled. It can be integrated into an SCCM or MDT task sequence to provide an easy check and notification of the UEFI/Secure Boot status before the imaging process has started.

# Parameters
**-SecureBoot**
Runs the Secure Boot check along with the one for UEFI. 

# Requirements

# Running The Script
Running the script without any parameters will cause it to only check for the status of UEFI.

# SCCM Task Sequence Example