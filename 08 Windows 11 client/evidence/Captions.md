# Evidence captions: 08 Windows 11 client

All 27 files are in this folder. Each was checked for passwords, licence keys, tenant names, employer data and MAC addresses. The MAC address is covered with a dark rectangle in 08_step02_vm_network_pc1.png, and the MAC address and DUID are covered in 08_step03_oobe_ipconfig_pc1.png. The SIDs in step 7 belong to the invented lab domain and the lab PC. No password text appears in any image, and the password change picture shows only the sign in screen after the change. The snapshot screenshots also show the other lab VMs and a CentOS VM name from another project. All names and accounts are invented lab data.

The names follow the pattern project, step, subject and machine, so the last part tells you where the picture was taken. The machine is pc1 for UMNGA-PC1 and dc1 for UMNGA-DC1.

Step 2: create the VM

1. 08_step02_vm_system_pc1.png: VirtualBox settings for UMNGA-PC1, System, Motherboard tab. Base Memory 4096 MB, TPM Version 2.0, and the EFI and Secure Boot boxes ticked.
2. 08_step02_vm_network_pc1.png: Network settings, Adapter 1 enabled, Intel PRO/1000 MT Desktop, attached to Internal Network, name UmngaNet. The MAC address field is covered.
3. 08_step02_vm_storage_pc1.png: Storage settings. The SATA controller holds UMNGA-PC1.vdi and the Windows 11 ISO.

Step 3: install Windows 11 Pro

4. 08_step03_edition_choice_pc1.png: Windows setup, Select Image, with Windows 11 Pro chosen from the list.
5. 08_step03_disk_choice_pc1.png: Windows setup, where to install. Drive 0 Unallocated Space, 80.0 GB.
6. 08_step03_oobe_ipconfig_pc1.png: command window opened with Shift+F10 during setup. ipconfig /all shows the Ethernet adapter with DHCP enabled, address 192.168.20.101, DHCP server 192.168.20.11, DNS server 192.168.20.10, connection specific DNS suffix umnga.local and no default gateway, lease obtained 10:55 on 4 December. The MAC address and the DUID are covered.
7. 08_step03_hardware_check_pc1.png: PowerShell on UMNGA-PC1 at 11:20. Get-ComputerInfo shows Microsoft Windows 11 Pro, version 10.0.26300, 4274917376 bytes of memory, 2 logical processors and UEFI. Confirm-SecureBootUEFI prints True. Get-Tpm shows TpmPresent True and TpmReady True.
8. 08_step03_winver_pc1.png: About Windows dialog from winver. Windows 11 Pro, Version 26H2 (OS Build 26300.9457), licensed to labadmin.
9. 08_step03_snapshot_pc1.png: VirtualBox snapshot list. UMNGA-PC1 shows Stage 8 start, taken at 11:22. DC1, SVR1 and CORE1 show Stage 7 verified.

Step 4: join the domain

10. 08_step04_network_check_pc1.png: PowerShell on UMNGA-PC1 at 11:31. Get-NetIPConfiguration shows 192.168.20.101 and DNS server 192.168.20.10. Resolve-DnsName umnga.local returns 192.168.20.10. Test-NetConnection to UMNGA-DC1.umnga.local on port 389 returns TcpTestSucceeded True.
11. 08_step04_ou_workstations_dc1.png: Active Directory Users and Computers on UMNGA-DC1 at 11:34. The new OU Workstations sits beside Departments, Groups and Servers under Umnga, with no objects in it.
12. 08_step04_join_welcome_pc1.png: the Computer Name/Domain Changes message at 11:37, "Welcome to the umnga.local domain", after joining as UMNGA-PC1 in one operation.
13. 08_step04_computer_account_dc1.png: Active Directory Users and Computers at 11:39, container Computers. UMNGA-PC1 is listed as a Computer.
14. 08_step04_computer_moved_dc1.png: the same console at 11:40. OU Workstations holds UMNGA-PC1, and the Computers container is empty.

Step 5: the Finance user

15. 08_step05_password_change_pc1.png: the Windows sign in screen for Other user, "Your password has been changed." This is the result only. The screen that demanded the change was not captured.
16. 08_step05_whoami_khumalos_pc1.png: Terminal at 11:49. whoami prints umnga\khumalos and hostname prints UMNGA-PC1. whoami /groups filtered for GG_ shows UMNGA\GG_Finance.
17. 08_step05_finance_share_allowed_pc1.png: File Explorer at 11:51, Network, UMNGA-SVR1, Finance. The folder holds pc1_test.txt, 0 KB, created from the PC.

Step 6: the user outside Finance

18. 08_step06_whoami_sitholet_pc1.png: Terminal at 12:29. whoami prints umnga\sitholet and hostname prints UMNGA-PC1. The only GG_ group is UMNGA\GG_TechnicalServices.
19. 08_step06_finance_share_blocked_pc1.png: File Explorer at 12:30 opening \\UMNGA-SVR1\Finance. "Windows cannot access \\UMNGA-SVR1\Finance. You do not have permission to access \\UMNGA-SVR1\Finance. Contact your network administrator to request access."
20. 08_step06_own_share_allowed_pc1.png: File Explorer at 12:32, \\UMNGA-SVR1\TechnicalServices opens. The folder is empty.
21. 08_step06_server_listing_pc1.png: File Explorer at 12:39, \\UMNGA-SVR1. Seven shares: CommunityServices, CorporateServices, Finance, ict, MunicipalManagerOffice, PlanningEconomicDev and TechnicalServices.

Step 7: account types and join state

22. 08_step07_account_types_pc1.png: Terminal as administrator at 12:43. whoami /user shows umnga-pc1\labadmin with a SID beginning S-1-5-21-213384423. The picture also lists the local Administrators group: UMNGA\Domain Admins, UMNGA-PC1\Administrator and UMNGA-PC1\labadmin.
23. 08_step07_account_types2_pc1.png: Terminal at 12:45. Get-LocalUser shows Administrator, DefaultAccount, Guest and WDAGUtilityAccount disabled and labadmin enabled. A listing of C:\Users shows khumalos, labadmin, Public and sitholet.
24. 08_step07_dsregcmd_pc1.png: dsregcmd /status at 12:47. AzureAdJoined NO, EnterpriseJoined NO, DomainJoined YES, DomainName UMNGA and Device Name UMNGA-PC1.umnga.local.
25. 08_step07_entra_join_option_pc1.png: Settings, Accounts, Access work or school at 12:49, with the Connect box open: "Set up a work or school account" and an email field. The Join this device to Microsoft Entra ID link is not shown. Nothing was entered.
26. 08_step07_snapshot_pc1.png: VirtualBox snapshot list at 12:50. UMNGA-PC1 now shows Stage 8 start and Stage 8 joined.

Step 8: the intranet page

27. 08_step08_intranet_pc1.png: Edge on UMNGA-PC1 at 12:57 showing http://intranet. The page title reads Umnga ICT Intranet, with the text "Umnga Local Municipality. Internal ICT page. Authorised use only." The address bar shows Not secure because the page uses HTTP.
