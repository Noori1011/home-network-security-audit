# Home Network Security Audit

## Project Overview

This project documents a hands-on home network security assessment using Nmap and Windows PowerShell.

The goal was to identify devices on a network, examine exposed network services, review Windows SMB configurations, and assess security settings on a home router.

## Objectives

- Identify active devices on the network.
- Discover open ports and associated services using Nmap.
- Examine Windows SMB protocol configurations.
- Review administrative SMB shares and access permissions.
- Inspect Windows file-system permissions.
- Evaluate router security settings.
- Document findings and potential security improvements.

## Tools Used

- Nmap 7.993
- Windows PowerShell
- Windows Command Prompt
- Excel
- GitHub

## Project Structure

The accompanying Excel workbook contains nine assessment worksheets:

| Worksheet | Description |
|---|---|
| Devices | Network device discovery |
| Open Ports and Service Identification | Nmap service identification |
| SMB1 | SMB1 protocol configuration |
| SMB2 | SMB2 protocol configuration |
| Admin SMB Shares | Administrative SMB shares |
| Open port eval | Open port assessment |
| Broad Share-Level perms | SMB share permission review |
| final | Consolidated assessment findings |
| Audit router | Router security assessment |

## Key Findings and Observations

- SMB1 was disabled on the assessed Windows computer.
- SMB2 was enabled.
- TCP ports 135, 139, and 445 were identified during service enumeration.
- Administrative SMB shares were present.
- SMB share permissions required additional review.
- SMB signing was configured as required.
- Windows file-system permissions were examined.
- Router security settings were identified for further assessment.

These observations are not all confirmed vulnerabilities. Findings were classified according to the evidence collected and whether further validation was necessary.

## Methodology

1. Network discovery using Nmap.
2. Service enumeration of an authorized Windows device.
3. SMB configuration inspection using PowerShell.
4. Review of share-level permissions.
5. Review of Windows file-system permissions.
6. Router security configuration review.
7. Documentation and assessment of findings.

## Scope and Authorization

Testing was performed on a personally owned Windows computer and an authorized home network.

No unauthorized systems were intentionally assessed.

## Limitations

This was a basic hands-on assessment, not a comprehensive penetration test or formal vulnerability assessment.

Some configuration observations require additional validation before they can be classified as security vulnerabilities.

## What I Learned

- Network discovery and service enumeration.
- Interpreting Nmap scan results.
- Understanding SMB1 and SMB2.
- Reviewing Windows share permissions.
- Examining NTFS permissions.
- Identifying potential security misconfigurations.
- Documenting technical evidence and assessment findings.

## Disclaimer

This project was conducted for educational purposes on systems I own or am authorized to assess.
