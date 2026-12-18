# Advanced Group Policy Management

**Centralized Windows Administration with Active Directory Group Policy**  
Microsoft Software & Systems Academy (MSSA) | Server and Cloud Administration

![Illustrated cover for Advanced Group Policy Management](images/group-policy-cover.jpg)

## Overview

I used Active Directory Group Policy to manage Microsoft Office settings, network drive mappings, administrative access, and user folders in a simulated Contoso domain.

### Lab scenario

Contoso has employees across departments and branch offices. Configuring each workstation by hand makes it harder to keep Office settings consistent, maintain drive-mapping scripts, and give the right resources to the right people. The company also wants user files stored centrally rather than tied to one computer.

I used **Group Policy Objects (GPOs)**, **Group Policy Preferences (GPP)**, and **item-level targeting** to manage these tasks from the domain while limiting settings to the intended users and computers.

Client checks covered Excel, File Explorer, local group membership, and folder properties. The results below distinguish settings that were saved from those verified on a client.

**Technologies:** Windows Server, Active Directory Domain Services, Group Policy Management, Group Policy Preferences, Office ADMX templates, and Folder Redirection.

---

## Lab Environment

| Component | Role |
|---|---|
| `Contoso.com` | Active Directory domain |
| `LON-DC1` | Domain controller and Group Policy administration |
| `LON-CL1` | Client workstation used for testing |
| Branch Office 1 | Organizational unit for targeted configurations |

![Conceptual diagram of Contoso Group Policy and different deployment targets](images/group-policy-diagram.jpg)

*The diagram shows the policy targets. Configuration and client screenshots follow.*

---

## 1. Standardize Microsoft Office Settings

Contoso wanted the Excel Developer tab enabled and a consistent default save location without configuring individual installations.

I imported the Office administrative templates into `C:\Windows\PolicyDefinitions`, then created a domain-linked GPO named **Office settings**.

The ADMX templates made Excel-specific settings available in the policy editor. I configured these under **User Configuration** because the changes were intended to follow the targeted domain user.

| Excel policy | Configuration |
|---|---|
| Display Developer tab in the Ribbon | Enabled |
| Default file location | `%userprofile%\Desktop` |

![Group Policy default file location configured for Excel](images/01-excel-policy-settings.png)

### Verification

After running `gpupdate /force` on `LON-CL1`, I opened Excel and checked both changes:

![Excel Developer tab visible after policy refresh](images/02-excel-developer-tab.png)

![Excel Save As dialog opening on the Desktop](images/03-excel-save-location.png)

**Result:** The Developer tab appeared, and the Save As dialog opened at the configured Desktop location. Both settings worked on the test workstation.

Opening Excel after the refresh confirmed that the policy had reached the user's session.

## 2. Apply Targeted Group Policy Preferences

Contoso needed different configurations for different groups and locations. I created a **Preferences** GPO to handle these settings without relying on separate scripts or applying everything to all users.

GPP offers built-in interfaces for drive mappings, shortcuts, and local groups. Item-level targeting allows different preference items to apply only when the intended conditions are met.

### IT Department: Notepad Shortcut

I configured a shortcut to `C:\Windows\System32\Notepad.exe` on the All Users Desktop and set **item-level targeting to the IT security group**.

![Notepad desktop shortcut targeted to IT group membership](images/04-notepad-it-group-targeting.png)

I saved the shortcut with the IT security group as its target. Group membership determines who receives the preference, so administrators can manage eligibility without maintaining a GPO for each person. I did not capture a separate desktop check for an IT user.

### Branch Office 1: Mapped Network Drive

I replaced the branch's script-based drive mapping with a GPP Drive Maps entry:

| Setting | Value |
|---|---|
| Drive | `S:` |
| Share | `\\LON-DC1\Branch1` |
| Label | Drive for Branch Office 1 |
| Reconnect | Enabled |
| Targeting | Branch Office 1 OU |

![Branch Office 1 OU selected for drive mapping targeting](images/05-branch-office-drive-targeting.png)

OU targeting fit this requirement because the mapped drive was intended for Branch Office 1. GPP also makes the drive letter, share path, and reconnect setting easier to review than a custom logon script.

I signed in on `LON-CL1` as `Contoso\Tonnie` and checked File Explorer.

![Drive for Branch Office 1 mapped successfully as S drive](images/06-mapped-drive-verification.png)

**Result:** **Drive for Branch Office 1 (`S:`)** appeared under Network Locations. This confirmed that the mapping applied to the branch user.

### Server Administration: Local Group Targeting

I created the domain group **Computer Administrators** and configured a preference to add it to the local Administrators group only when the computer matched **Windows Server 2025 Family**.

![Local Administrators preference targeted to Windows Server 2025](images/07-server-admin-targeting.png)

On `LON-CL1`, the designated group was absent from local Administrators, consistent with the server-only targeting rule. This checked the exclusion on a workstation. Membership on a target server still needed a separate check.

## 3. Redirect User Documents to Network Storage

Contoso wanted to reduce dependence on files stored only on individual workstations. I created a shared directory on `LON-DC1` and linked a **Folder Redirection** GPO to Branch Office 1.

For Documents, I selected **Basic — Redirect everyone's folder to the same location**, with a separate folder for each user under:

`\\LON-DC1\Branch1Redirect`

I also configured Music and Pictures to follow Documents.

Creating a folder for each user under the shared root keeps the redirected content organized. The GPO was linked to Branch Office 1 so that this storage configuration targeted the intended users.

![Documents Folder Redirection configured with centralized root path](images/08-folder-redirection-settings.png)

### Verification

I refreshed policy, signed out and back in to `LON-CL1` as `Contoso\Tonnie`, and checked the Documents folder properties.

![Documents folder properties showing network redirection location](images/09-documents-redirection-verification.png)

The location resolved to `\\LON-DC1\Branch1Redirect\Tonnie`. I also opened Documents and found the expected Music and Pictures folders.

![Music and Pictures folders present in redirected Documents](images/10-redirected-folder-contents.png)

**Result:** Documents was redirected to the specified network location for the tested user.

After refreshing policy and signing back in, I checked the resolved folder location and its contents.

*Production consideration:* The lab used **Everyone Read/Write** share permissions as instructed. A production setup would also need properly scoped NTFS permissions, access controls, and tested backups.

---

## Results

| Area | Observed result |
|---|---|
| Excel configuration | Developer tab visible; Save As location set to Desktop |
| Network drive | `S:` drive mapped on the branch user's workstation |
| Administrative access targeting | Server-only admin group absent from the tested client |
| Folder Redirection | Documents pointed to the user's network folder; Music and Pictures present |

The GPOs provided a central place to review Office settings, drive mappings, and folder paths. Client checks verified the Office settings, branch drive mapping, and redirected folder. IT shortcut deployment and administrator membership on a target server were not separately verified.

## Policy targeting and validation

Each setting used a target that matched its purpose: security group membership for IT, an OU for branch users, and an operating-system condition for servers. This kept eligibility tied to an existing administrative boundary and avoided a separate policy for each person or computer.

Validation covered both application behavior and Windows configuration. Excel showed whether the Office settings reached the session, File Explorer showed the mapped drive, and folder properties showed where Documents was stored. The local-group check also tested whether the server preference stayed off a workstation. These checks distinguish a saved policy from an applied result.

**Technical scope:** Active Directory, GPOs, ADMX, Group Policy Preferences, item-level targeting, drive mapping, local group administration, Group Policy refresh, and Folder Redirection.
