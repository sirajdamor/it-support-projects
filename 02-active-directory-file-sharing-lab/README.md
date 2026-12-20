# Windows Server Core & Active Directory Lab

I deployed **Windows Server Core** in VirtualBox and built a working **Active Directory Domain Services (AD DS)** and RBAC file-sharing environment purely through PowerShell (no GUI).

## What I Built
- Configured `DC01` with static IP `192.168.50.10` and promoted it to a Domain Controller for **`office.local`** (`OFFICE`).
- Built the OU hierarchy under `Company`: `IT`, `Sales`, `HR`, `Groups`, and `Disabled Users`.
- Created department security groups (`GG-IT`, `GG-Sales`, `GG-HR`) and provisioned employee accounts (`rpatel`, `vrana`).
- Shared `C:\Shares\Company` over SMB and locked down department subfolders (`IT`, `Sales`, `HR`, `Public`) using **`icacls`** — disabled inheritance, removed `BUILTIN\Users`, and granted Modify access only to the matching security group.

## Errors I Hit & Fixed
- **`icacls` SID mapping error:** Fixed *"No mapping between account names and security IDs"* by using built-in `Authenticated Users` without the `OFFICE\` prefix, keeping `OFFICE\` only for custom domain groups (`OFFICE\GG-IT`, etc.).
- **Missing folder & typos:** Verified directory contents with `Get-ChildItem`, created the missing `IT` subfolder, and fixed `/inheritance:d` spelling before re-applying permissions.

## Tools Used
VirtualBox • Windows Server Core • Active Directory (AD DS) • PowerShell • SMB & NTFS (`icacls`)
