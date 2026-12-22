Northside Active Directory & IAM Modernization Lab (northside.local)


Overview

This project documents the design, deployment, and administration of an enterprise Active Directory Identity and Access Management (IAM) environment built from the ground up for Northside (northside.local). Replacing an unorganized legacy Managed Service Provider (MSP) setup, this implementation establishes a scalable Organizational Unit (OU) hierarchy, Role-Based Access Control (RBAC) security groups, standardized account provisioning, and documented incident response workflows using PowerShell and Active Directory Users and Computers (ADUC).

Business Problem

Northside previously operated under an ad-hoc MSP configuration that lacked directory structure, standardized naming conventions, or formal access controls. User accounts and permissions were provisioned manually on a case-by-case basis, leading to inconsistent group memberships, misplaced user objects, and privilege creep. Without clear separation between departments such as Finance, HR, IT, and Operations, sensitive employee, payroll, and healthcare-related records faced heightened exposure to unauthorized access and HIPAA compliance gaps. Remediating this environment required replacing manual guesswork with repeatable, auditable identity governance.

What I Built

I deployed and configured the northside.local Windows Server Active Directory domain with a clean, department-aligned Organizational Unit (OU) structure spanning Finance, HR, IT, and Operations. To enforce least-privilege access, I established dedicated Role-Based Access Control (RBAC) security groups (Finance-Users, HR-Users, IT-Users, and Operations-Users) that separate Group Policy targeting from resource Access Control Lists (ACLs). I also implemented a standardized user provisioning baseline covering SamAccountName formatting (firstinitiallastname), UserPrincipalName alignment (@northside.local), and core metadata attributes such as Title and Department. Finally, I built PowerShell auditing and remediation workflows to validate group counts, detect misconfigurations, and standardize incident documentation.

Incident: NS-0047

Resolved an "Access Denied" escalation for Payroll Coordinator Dana Whitaker (dwhitaker@northside.local) caused by her account being misprovisioned into OU=Operations and Operations-Users with a username typo (dwhitaken). Reassigned her account to OU=Finance and Finance-Users, corrected her SamAccountName, UPN, and Department attributes via PowerShell, and verified full access restoration—see the full breakdown in NS-0047-Resolution.txt.

Evidence

• Incident-Reports/ — Formal root-cause analysis and remediation documentation for identity and access tickets, including NS-0047-Resolution.txt.
• Scripts/ — PowerShell scripts and one-liners used for bulk user auditing, security group membership counts, attribute updates, and OU migrations.
• Screenshots/ — Verification captures from Active Directory Users and Computers (ADUC) and PowerShell consoles confirming OU hierarchy, group memberships, and post-remediation states.
• Documentation/ — Domain architecture notes, OU design diagrams, naming convention standards, and RBAC permission matrices.

Tools

• Windows Server & Active Directory Domain Services (AD DS) — Core directory infrastructure (northside.local).
• Active Directory Users and Computers (ADUC / dsa.msc) — Visual administration of OUs, security groups, and object attributes via Attribute Editor.
• Windows PowerShell (ActiveDirectory Module) — Automated directory querying, bulk auditing, attribute remediation (Set-ADUser), group management (Add-ADGroupMember / Remove-ADGroupMember), and object moves (Move-ADObject).
• Group Policy Management Console (GPMC) — OU-linked policy scoping and drive mapping alignment.

Timeline

• Day 1 — Assessment & Domain Foundation: Audited legacy MSP gaps and HIPAA/least-privilege risks, stood up the northside.local domain controller, and mapped out department boundaries.
• Day 2 — OU Hierarchy & RBAC Design: Created the core department OUs (Finance, HR, IT, Operations) and corresponding security groups (Finance-Users, HR-Users, IT-Users, Operations-Users).
• Day 3 — User Provisioning & Standardization: Provisioned department user accounts with standardized SamAccountName, UPN, Title, and Department attributes.
• Day 4 — Auditing & Incident Resolution (NS-0047): Executed PowerShell group and attribute audits, diagnosed and resolved Ticket NS-0047 for Dana Whitaker, and documented the full root-cause analysis.
• Day 5 — Verification, Documentation & Walkthrough: Validated post-remediation group counts and policy alignment, organized repository evidence, and finalized project documentation.

Video Walkthrough

Video walkthrough coming soon — link will be added tomorrow.

What I Learned

• Separating OU Scope from Security Group Permissions: Placing a user in the right OU controls which Group Policy Objects (GPOs) and drive mappings apply to their session, while security group membership governs actual resource permissions (ACLs)—both must align for seamless onboarding.
• Attribute Hygiene Prevents Silent Failures: Small inconsistencies in SamAccountName, UserPrincipalName, or Department attributes break automated queries, skew compliance reporting, and cause access errors that are much faster to catch with PowerShell wildcard filters than manual GUI clicks.
• Documentation Is Part of Remediation: Translating technical PowerShell fixes into plain-language incident reports ensures stakeholders, auditors, and future administrators understand not just what changed, but why the issue occurred and how the fix was verified.
