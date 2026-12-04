# Evidence captions: 09 Helpdesk toolkit

All 33 files are in this folder. Each was checked for passwords, licence keys, tenant names, employer data and MAC addresses. No MAC address appears, because `ipconfig` was used and not `ipconfig /all`. The Copilot error picture shows a Microsoft correlation ID and a client request ID, which are not credentials. Several pictures show the IPv6 link-local address of the lab PC (fe80::c883:...). The snapshot picture also shows the other lab VMs and a CentOS 9 Stream machine from another project. The PowerShell outputs that the README quotes were copied from the terminal as text and are not stored in this folder. All names and accounts are invented lab data.

The names follow the pattern project, step, subject and machine, so the last part tells you where the picture was taken. Every picture here is from UMNGA-PC1 (pc1), apart from the snapshot picture, which is the VirtualBox Manager window on the laptop. The file 09_step09_powershell_pc1_b.png is the second part of the PowerShell session.

Step 1: a clean starting point

1. 09_step01_snapshot_pc1.png: VirtualBox Manager. UMNGA-PC1 has the chain Stage 8 start (11:22 AM), Stage 8 joined (12:50 PM), Stage 8 verified (1:26 PM) and Stage 9 start (1:28 PM), and Current State (changed). UMNGA-DC1 and UMNGA-SVR1 are running at Stage 8 verified, UMNGA-CORE1 is powered off at Stage 7 verified.

Step 2: Start menu, Settings, Control Panel and networking

2. 09_step02_power_user_menu_pc1.png: the Win+X menu at 13:34. Entries from Installed apps and Mobility Center down to Desktop, including Device Manager, Network Connections, Disk Management, Terminal (Admin), Task Manager and Run.
3. 09_step02_control_panel_pc1.png: Start search for "control panel" at 13:34. Control Panel is the Best match. This is the search result and not the window.
4. 09_step02_control_panel_window_pc1.png: the Control Panel window at 13:50, View by Category, with System and Security, Network and Internet, Hardware and Sound, Programs, User Accounts, Appearance and Personalization, Clock and Region and Ease of Access.
5. 09_step02_settings_ethernet_pc1.png: Settings, Network & internet, Ethernet at 13:37, scrolled down. IP assignment and DNS server assignment are Automatic (DHCP), link speed 1000/1000 Mbps, IPv4 address 192.168.20.101, IPv4 DNS server 192.168.20.10 (Unencrypted), primary DNS suffix umnga.local, adapter Intel(R) PRO/1000 MT Desktop Adapter, driver 8.4.13.0. The account at the top is labadmin, Local Account.
6. 09_step02_adapter_ipv4_pc1.png: the classic Internet Protocol Version 4 (TCP/IPv4) Properties dialog at 13:38, over the Network Connections window. Obtain an IP address automatically and Obtain DNS server address automatically are selected.
7. 09_step02_about_pc1.png: Settings, System, About at 13:43. Device name UMNGA-PC1, full device name UMNGA-PC1.umnga.local, processor Intel(R) Core(TM) i5-1035G1 CPU @ 1.00GHz (1.19 GHz), installed RAM 3,98 GB.

Step 3: taskbar, system tray and the clock

8. 09_step03_quick_settings_pc1.png: the Quick Settings panel at 13:52, second page. Airplane mode is greyed out. There is no network tile on this page.
9. 09_step03_hidden_icons_pc1.png: the hidden icons flyout at 13:53 with two icons. The second is the Windows Security shield with a yellow warning mark.
10. 09_step03_taskbar_settings_pc1.png: Settings, Personalization, Taskbar at 13:53. Search box, Task view On, Widgets On, Resume On, Emoji and more Never, Pen Menu Off.
11. 09_step03_date_time_pc1.png: Settings, Time & language at 14:00. Friday, 04 December 2026, time zone (UTC+02:00) Harare, Pretoria, region South Africa.

Step 4: File Explorer and productivity tools

12. 09_step04_explorer_view_options_pc1.png: File Explorer at 14:03, View, Show. Navigation pane, File name extensions and Hidden items have a tick. Compact view and Item check boxes do not.
13. 09_step04_share_as_local_pc1.png: the Windows Security window "Enter network credentials" at 14:04. It reads "Enter your credentials to connect to: UMNGA-SVR1", with empty User name and Password fields and Domain: UMNGA. The share name that was typed is not shown.
14. 09_step04_snap_pc1.png: File Explorer on the left and Settings on the right at 14:06. Settings Home shows UMNGA-PC1, Ethernet with No internet, and Windows Update with Up to date. The taskbar tooltip reads Microsoft 365 Copilot.
15. 09_step04_snipping_tool_pc1.png: the capture toolbar at 14:07 after Win+Shift+S, with the screenshot, video and shape buttons and a close button. No capture was made.

Step 5: Edge, the cache and Copilot

16. 09_step05_edge_intranet_pc1.png: Edge at 14:10, tab Umnga ICT Intranet, address intranet/, marked Not secure. The page has the heading "Umnga Local Municipality" and the line "Internal ICT page. Authorised use only."
17. 09_step05_clear_cache_before_pc1.png: edge://settings/clearBrowserData at 14:12. The Delete browsing data window has Time range All time. Cached images and files is ticked, and its size reads Less than 1 MB. Browsing history, Download history and Cookies and other site data are not ticked.
18. 09_step05_clear_cache_after_pc1.png: the same window at 14:13 after Clear now was clicked. The size under Cached images and files still reads Less than 1 MB, and the close button is highlighted. The picture does not show the clear working.
19. 09_step05_edge_signed_out_pc1.png: Edge at 14:14 with the profile panel open. Profile 1, "Sign in to sync your browsing data, history, passwords, and more", a Sign in with Microsoft button, and the options Passwords and autofill, Profile settings, Set up a new profile and Browse as guest.
20. 09_step05_copilot_signed_out_pc1.png: the Microsoft 365 Copilot app at 14:16. "Sorry, we ran into a problem loading this app", Error code 13, with the address https://www.microsoft365.com/hwav2 and a Reload the app button. No sign in was offered.

Step 6: Device Manager and drivers

21. 09_step06_device_manager_pc1.png: Device Manager at 14:20. The list starts at VirtualBox Graphics Adapter (WDDM), and the heading above it is scrolled out of view. Network adapters is open and holds the Intel PRO/1000 MT Desktop Adapter and eight WAN Miniport entries. No device shows a warning mark in the visible part.
22. 09_step06_network_driver_pc1.png: the Driver tab of the Intel(R) PRO/1000 MT Desktop Adapter at 14:21. Driver Provider Microsoft, Driver Date 2010/03/23, Driver Version 8.4.13.0, Digital Signer Microsoft Windows. Roll Back Driver is greyed out.

Step 7: Task Manager and startup items

23. 09_step07_task_manager_processes_pc1.png: Processes at 14:40, sorted by Memory. CPU 5%, Memory 67%, Disk 1%, Network 0%. Antimalware Service Executable 156,0 MB, Windows Explorer 65,3 MB, Service Host: SysMain 51,0 MB, Task Manager 44,2 MB, Windows Widgets (8) 40,6 MB.
24. 09_step07_task_manager_performance_pc1.png: Performance, Memory at 14:41. 2,7/4,0 GB (68%), In use (Compressed) 2,7 GB (143 MB), Available 1,3 GB, Committed 2,4/5,4 GB, Cached 1,3 GB. Disk 0 (C:) is HDD (SATA) at 0% and Ethernet reads S: 0 R: 0 Kbps.
25. 09_step07_startup_apps_pc1.png: Startup apps at 14:42. Last BIOS time 1.4 seconds. Microsoft 365 Copilot (Disabled, None), msedge.exe (Enabled, High), OneDrive.exe (Enabled, High), SecurityHealthSystray.exe (Enabled, Medium), Terminal (Disabled, None), VBoxTray.exe (Enabled, Low).
26. 09_step07_end_task_menu_pc1.png: Processes at 14:43 with the right click menu open on Notepad.exe, listed under Apps (2). The menu has Expand, End task, Resource values, Provide feedback, Efficiency mode, Create memory dump file, Go to details, Open file location, Search online and Properties. Memory reads 71%. End task was chosen after this picture, and the picture does not show the result.

Step 8: services and system utilities

27. 09_step08_services_list_pc1.png: Services (Local) at 14:58. Columns Name, Description, Status, Startup Type and Log On As. Startup Type values are partly cut off by the column width.
28. 09_step08_service_properties_pc1.png: DHCP Client Properties (Local Computer) at 14:58. Service name Dhcp, startup type Automatic, service status Running, path to the executable `C:\WINDOWS\system32\svchost.exe -k LocalServiceNetworkRestricted -p`.
29. 09_step08_msinfo32_pc1.png: System Information at 15:00. Microsoft Windows 11 Pro, Version 10.0.26300 Build 26300, System Name UMNGA-PC1, manufacturer innotek GmbH, model VirtualBox, 2 cores and 2 logical processors, BIOS Mode UEFI, Secure Boot State On, PCR7 Configuration Elevation Required to View.
30. 09_step08_event_viewer_pc1.png: Event Viewer, Windows Logs, System at 15:03, 808 events. The newest are Information events from Kernel-Power (566), GroupPolicy (1500 and 1501) and Kernel-General (16). Three DistributedCOM Error events with ID 10001 are at 13:33:52 and 13:33:53. The open event is Kernel-Power 566, "The system session has transitioned from 13 to 15", Reason InputHid.

Step 9: Command Prompt and PowerShell

31. 09_step09_cmd_pc1.png: Command Prompt at 15:08. `hostname` prints UMNGA-PC1 and `whoami` prints umnga-pc1\labadmin. `ipconfig` shows DNS suffix umnga.local, IPv4 192.168.20.101, mask 255.255.255.0 and an empty default gateway. `ping -n 2 192.168.20.10` gets 2 of 2 replies, TTL=128, 0% loss. The `nslookup` command that followed is not in the picture.
32. 09_step09_powershell_pc1.png: the tab Administrator: Windows PowerShell at 15:10. `Get-Command -Noun Service` lists Get, New, Restart, Resume, Set, Start, Stop and Suspend, version 3.1.0.0. `Get-Service | Where-Object Status -eq 'Stopped' | Measure-Object` prints Count 173. The `Resolve-DnsName intranet` command starts at the bottom, with only its column headings visible.
33. 09_step09_powershell_pc1_b.png: the same tab at 15:11. `Resolve-DnsName intranet` returns the CNAME intranet.umnga.local to UMNGA-SVR1.umnga.local (TTL 3600) and the A record 192.168.20.11 (TTL 1200). `Get-WinEvent -LogName System -MaxEvents 5` lists Kernel-Power 566 at 14:57:17 and 14:51:51, GroupPolicy 1500 at 14:46:29, Kernel-General 16 at 14:42:39 and Kernel-Power 566 at 14:39:53.
