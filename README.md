# Basic Employee Onboarding (AD)(RBAC)

**Created by:** N Stephenson

A hands-on home lab based on a fictional company, Northstar Medical Group. I completed it as part of the TotalThreat 7-Day Challenge.

## Problem Statement
Northstar Medical Group's IT environment had been poorly managed by an outside provider (MSP). There was no clear structure for users, departments, or access. Accounts were handled manually, which led to mistakes and inconsistent access. For a healthcare company, not controlling who can reach sensitive data is also a HIPAA risk.

## Solution Overview
I built a new Active Directory domain, NMG.com, on a Windows Server 2019 virtual machine. I created an Organizational Unit for Finance, HR, IT, and Operations to keep accounts organized. Each department has its own security group, so access can be managed by role instead of person by person. I then created 15 user accounts with a consistent naming convention and added each one to the correct group. Finally, I resolved a support ticket for a user who was in the wrong OU and the wrong security group.

## Video Walkthrough
Coming soon.

## Tools Used
- Windows Server 2019
- Active Directory Domain Services
- VirtualBox
- GitHub

## Project Timeline
- Day 1: Domain creation and domain controller promotion
- Day 2: Organizational unit and security group design
- Day 3: User provisioning and RBAC implementation
- Day 4: Incident response and resolution (NMG-0047)
- Day 5: Documentation and case study packaging

## Key Accomplishments
- Built the NMG.com domain from scratch
- Designed a department-based OU structure (Finance, HR, IT, Operations)
- Implemented RBAC with a security group for each department
- Provisioned 15 user accounts with consistent naming and attributes
- Diagnosed and resolved an access issue with two causes (wrong OU and wrong group)
- Documented the incident with root cause analysis

## What I Learned
This was my first virtual machine and my first Active Directory domain. The idea that clicked for me was the difference between OUs and security groups: the OU is where an account sits, and the group is what keys it has. I also learned a lot from the problems along the way, like a VM that froze at startup and a firewall that blocked my pings.

## Repository Structure
- **Documentation:** domain settings, OUs and groups, user list, and RBAC structure
- **Screenshots:** proof of work for each day
- **Incident-Reports:** resolution for ticket NMG-0047
