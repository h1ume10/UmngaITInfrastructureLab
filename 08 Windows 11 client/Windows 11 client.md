# Umnga Windows 11 Client

Umnga Local Municipality, ICT. Built and tested on 4 December 2026 in the lab domain umnga.local. Every statement below was read from the lab and is shown in the evidence screenshots listed in the [project README](README.md). All names are invented.

## Summary

1. UMNGA-PC1 is a Windows 11 Pro virtual machine on UmngaNet. It takes its address from the DHCP server on UMNGA-SVR1 (192.168.20.101), with DNS 192.168.20.10, and it is joined to umnga.local.
2. Its computer account sits in a new OU, Workstations, under OU Umnga. The default Computers container cannot hold a Group Policy link, so the account was moved there after the join.
3. A script created user (khumalos, Finance) signed in from the PC, changed his password and opened the Finance share. A second one (sitholet, Technical Services) was refused by the Finance share and could open his own share. This closes the first real client test of the Section 3 services.
4. A local account, a domain account and an Entra ID account are three different things. On this PC the local account has a machine SID, the domain accounts have a domain SID and a profile each, and dsregcmd reports DomainJoined YES and AzureAdJoined NO.
5. Share names are visible to every signed in user. sitholet saw all seven department shares, because the share level permission is Everyone. The NTFS permissions are what stopped him.

## The machine

| Item | Value | Source |
|---|---|---|
| Name | UMNGA-PC1 | Step 4 |
| Hypervisor | VirtualBox, internal network UmngaNet | Step 2 |
| Memory | 4096 MB | Step 2 |
| Processors | 2 | Step 3 |
| Disk | 80 GB, dynamically allocated | Steps 2 and 3 |
| Firmware | UEFI, Secure Boot on (True), virtual TPM 2.0 (present and ready) | Steps 2 and 3 |
| Edition | Windows 11 Pro, version 26H2, build 26300.9457, unactivated, no key entered | Step 3 |
| Address | 192.168.20.101 by DHCP from 192.168.20.11, DNS 192.168.20.10, suffix umnga.local, no gateway | Steps 3 and 4 |
| Domain | umnga.local, computer account in OU Workstations | Step 4 |
| Local account | labadmin (invented), made at setup | Step 3 |
| Domain users that have signed in | khumalos, sitholet | Steps 5 and 6 |
| Snapshots | Stage 8 start, Stage 8 joined | Steps 3 and 7 |

## Build recipe

1. Create the VM in VirtualBox with 4096 MB, 2 processors, an 80 GB dynamically allocated disk, EFI with Secure Boot, TPM version 2.0, and one adapter on the internal network UmngaNet. Attach the Windows 11 ISO and tick Skip Unattended Installation.
2. Start UMNGA-DC1 and UMNGA-SVR1 first so the PC can find DHCP and DNS.
3. Install Windows 11 Pro with Custom install onto the 80 GB disk.
4. At the network screen, if Next is greyed out, press Shift+F10 and run the two registry changes below, then restart. An "I don't have internet" link appears. Choose limited setup and make a local account.
5. Check the hardware with Get-ComputerInfo, Confirm-SecureBootUEFI and Get-Tpm, and take a snapshot, Stage 8 start.
6. On UMNGA-DC1 create the OU Workstations under Umnga.
7. On the PC open sysdm.cpl, rename the PC to UMNGA-PC1 and join umnga.local in one step with the domain Administrator. Restart.
8. On UMNGA-DC1 move the computer account from Computers to Workstations.
9. Sign in as a domain user, test, and take a snapshot, Stage 8 joined.

The two registry values for step 4, under HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE, are BypassNRO and HideOnlineAccountScreens, both set to 1. I set both before the restart, so I do not know which one made the difference. It is not an official feature and may stop working on later builds.

## Test results

| Test | Expected | Result | Source |
|---|---|---|---|
| DHCP lease | An address from the scope .100 to .199, DNS .10 | 192.168.20.101 from 192.168.20.11, DNS 192.168.20.10, lease obtained 10:55 | Step 3 |
| Find the domain | umnga.local resolves to the DC, port 389 open | 192.168.20.10, TcpTestSucceeded True | Step 4 |
| Join the domain | Welcome to the umnga.local domain | Welcome message, computer account created | Step 4 |
| Computer account location | Default Computers container, then OU Workstations after the move | Both seen on UMNGA-DC1 | Step 4 |
| Domain user signs in with a forced change | Sign in works after the password change | khumalos signed in, whoami umnga\khumalos | Step 5 |
| Group in the token | GG_Finance for khumalos | UMNGA\GG_Finance listed | Step 5 |
| Finance share, allowed user | Opens and accepts a file | Opened, pc1_test.txt (0 KB) created | Step 5 |
| Finance share, blocked user | Refused | "You do not have permission to access \\UMNGA-SVR1\Finance" | Step 6 |
| Own share, blocked user | Opens | TechnicalServices opened, empty | Step 6 |
| Server share listing for sitholet | Only his own share (my prediction) | All seven shares listed. My prediction was wrong | Step 6 |
| Join state | Domain joined, not Entra joined | DomainJoined YES, AzureAdJoined NO | Step 7 |
| Intranet page and scoped firewall rule | Opens from the client | Umnga ICT Intranet page opened by name | Step 8 |

## Local, domain and cloud accounts, as seen on UMNGA-PC1

| | Local account | Domain account | Microsoft Entra ID account |
|---|---|---|---|
| Example here | labadmin | khumalos, sitholet | None. Not used |
| Where the account lives | In the PC's own account database | In Active Directory on UMNGA-DC1 | In Microsoft's cloud directory |
| SID seen in the lab | S-1-5-21-213384423... (the PC) | S-1-5-21-1488851187... (the domain) | Not seen |
| Works on another PC | No | Yes, on any PC joined to umnga.local | Yes, on PCs joined or registered to the tenant |
| Who resets the password | Someone on that PC | The helpdesk, in Active Directory | The cloud admin |
| Group Policy and shares | Not from the domain | Yes, groups in the token open the shares | Needs hybrid join for on premises shares |
| Proof in the lab | Get-LocalUser, whoami /user | whoami /groups, C:\Users profile | dsregcmd reports AzureAdJoined NO |

Other facts seen: the local Administrators group on the PC holds UMNGA\Domain Admins, UMNGA-PC1\Administrator and UMNGA-PC1\labadmin. Joining the domain added Domain Admins. A profile folder was made for each account at its first sign in: C:\Users holds khumalos, labadmin, Public and sitholet.

## Entra ID, in one paragraph

Microsoft Entra ID (formerly Azure AD) is Microsoft's cloud directory. A PC can be Entra joined (the work account is the only sign in identity), Entra registered (a personal device that has a work account added) or hybrid joined (joined to Active Directory and registered in Entra ID). UMNGA-PC1 is joined to Active Directory only. I did not create a tenant, because the lab uses no employer tenant, so this part is explanation and Design only. In Settings, Accounts, Access work or school, the Connect box asked for an email address, and the Join this device to Microsoft Entra ID link did not appear on this build. In a cloud managed estate, Intune, Autopilot, LAPS and Conditional Access do the work that Group Policy, domain join and an answer file do in this lab. I did not build any of them.

## Section 3 follow ups closed by this project

1. DHCP lease to a real client: closed in step 3 (192.168.20.101).
2. Department share allowed and blocked from a real client: closed in steps 5 and 6.
3. Sign in of a script created account with a forced password change: closed in step 5 for khumalos. I did not capture the demand screen, only the result.
4. Retest of the scoped intranet firewall rule from a client: closed in step 8. I did not record which account was signed in.

## Findings and recommendations

1. Medium: share names are visible to everyone. The shares list shows every department name to every user. Access based enumeration would hide folders inside a share but not the share names, and changing the share permissions is a design decision. Recommended: decide with the ICT manager whether the share list matters, and if so, publish the shares through DFS or restrict the share permissions to the department groups. Not tested.
2. Medium: no policy applies to client PCs. The OU Workstations is empty of links, so the PC has none of the Section 3 hardening. Stage 11 is where that is built.
3. Low: a local administrator with a hand set password stays on the PC. Recommended: a managed local administrator password (LAPS) in a real network. Not built.
4. Low: the OOBE registry workaround is not supported by Microsoft and may stop working. A real rollout uses Autopilot or an unattended answer file.

## Not covered

1. Entra join, a Microsoft account, Intune, Autopilot and LAPS: explained only.
2. Windows Update, Defender, BitLocker, Group Policy on the client, Remote Desktop and printing: later stages.
3. A physical PC and a real TPM: the lab shows the flow, not the hardware.
4. Activation: no key entered and not checked.
5. The five other department shares: not tested from the client.
