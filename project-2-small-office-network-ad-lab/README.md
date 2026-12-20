# Small Office Network & Windows Server Active Directory Lab

I built this lab to get real, hands-on practice with the day-to-day work of an IT Support / IT Executive role: segmenting a small office network in **Cisco Packet Tracer** and running **Active Directory** on **Windows Server Core** purely from PowerShell (no GUI).

---

## What I Built

### Part A — Small Office Network (Cisco Packet Tracer)
- Set up a **Cisco 2960 switch** and **Router R1** for a small multi-department office.
- Split the network into **VLAN 10, VLAN 20, and VLAN 30** using **Router-on-a-Stick** (`dot1Q` sub-interfaces) so each department is isolated but can still route properly.
- Configured **DHCP pools** per VLAN, local **DNS records**, and an internal **HTTP server**, then tested IP leases and browser access from client PCs.

### Part B — Active Directory & File Sharing (Windows Server Core on VirtualBox)
- Installed **Windows Server Core** in VirtualBox as `DC01` with a static IP (`192.168.50.10`) and promoted it to a Domain Controller for **`office.local`** (`OFFICE`).
- Built the OU structure via PowerShell: `Company` with sub-OUs for `IT`, `Sales`, `HR`, `Groups`, and `Disabled Users`.
- Created department security groups (`GG-IT`, `GG-Sales`, `GG-HR`) and employee accounts (`rpatel`, `vrana`).
- Shared `C:\Shares\Company` over SMB and locked down the department subfolders (`IT`, `Sales`, `HR`, `Public`) using `icacls` — turned off inheritance, removed `BUILTIN\Users`, and gave Modify access only to the matching security group.

### Part C — Help Desk Tasks (PowerShell)
1. **Password Reset:** Reset `rpatel` (Riya Patel) with a temporary password and forced a password change at next logon (`PasswordLastSet` cleared).
2. **Account Lockout Policy:** Configured `office.local` to lock accounts for **15 minutes** after **3 failed login attempts**.
3. **User Offboarding:** Disabled `vrana` (Vikas Rana), removed him from `GG-HR`, and moved the account into `OU=Disabled Users,OU=Company,DC=office,DC=local`.

---

## Errors I Hit & How I Fixed Them

Since I did the entire Windows Server Core side via CLI without copy-paste or a GUI, I ran into real syntax and permissions errors and worked through them:

- **`icacls` SID mapping error (`OFFICE\Authenticated Users`):** Initially prefixed `Authenticated Users` with the domain name (`OFFICE\`), which failed with *"No mapping between account names and security IDs."* Fixed it by using the built-in Windows principal name (`Authenticated Users`) without the domain prefix, while keeping `OFFICE\` only for my custom domain groups (`OFFICE\GG-IT`, etc.).
- **Missing folder & typos in `icacls`:** `icacls` returned *"cannot find the file specified"* on `IT`, so I checked `Get-ChildItem C:\Shares\Company`, saw `IT` hadn't been created yet, created it, and re-applied permissions (also fixing an `/inheritence:d` spelling error).
- **AD cmdlet syntax errors:** Hit `-ChangePasswordAtLogin` instead of `-ChangePasswordAtLogon`, a `-Path` bad syntax error (resolved by storing the OU path in `$it` and `$hr` variables first), and a missing pipe (`|`) before `Select` in `Get-ADUser`.

---

## Proof / Screenshots

- **Help Desk Tasks Verification** (Password Reset, Lockout Policy `3 / 00:15:00`, User Offboarding):
  ![Help Desk Verification](08-helpdesk-tasks.png)

*(Other lab screenshots — Packet Tracer topology, VLAN/DHCP checks, AD OUs, and `icacls` permissions — will be added here as I upload them.)*

---

## Tools Used
Cisco Packet Tracer • VirtualBox • Windows Server Core • Active Directory (AD DS) • PowerShell • SMB & NTFS (`icacls`) • VLANs / Router-on-a-Stick • DHCP / DNS
