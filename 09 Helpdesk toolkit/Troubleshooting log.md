# Troubleshooting log: 09 Helpdesk toolkit

Nothing in this project broke. The entries below are things that went wrong in my own advice or evidence, and things that did not match what I expected. After them are the observations I made and the things I did not record.

## 1. A command was refused because the window was not elevated

1. Symptom: `w32tm /query /source` printed "Access is denied. (0x80070005)".
2. Cause: the window was not running as administrator. I had assumed that a prompt that ended in `C:\WINDOWS\system32` meant an administrator window. That is wrong. The folder in the prompt shows where the shell started and says nothing about rights. Only the title of the terminal tab ("Administrator:"), or a check of the token, shows elevation. I have not run the token check, `whoami /groups | Select-String "High Mandatory"`, on UMNGA-PC1.
3. Fix: I ran the command again in an administrator window. It printed UMNGA-DC1.umnga.local. `Get-TimeZone` printed South Africa Standard Time in both windows.
4. Takeaway: look at the title bar before you decide that a command has failed. The toolkit now has a rule about it.

## 2. The first Control Panel picture was a Start search

1. Symptom: the picture named control_panel showed the Start search result for "control panel" and not the Control Panel window.
2. Cause: I had asked for the Control Panel in Small icons view, and the first capture was taken one step too early.
3. Fix: I accepted the Start search picture under its own name and asked for a second one. The new picture, control_panel_window, shows the window in Category view. I did not get the Small icons view that I asked for, and I accepted Category view.
4. Takeaway: ask for the window and the view that the toolkit will describe, and check the picture before moving on.

## 3. The Quick Settings picture is the second page

1. Symptom: the panel shows Airplane mode, Accessibility, Energy saver, Live captions, Night light, Nearby sharing, volume and battery, and no network tile.
2. Cause: the panel had been scrolled to its second page. The network tile is on the first page.
3. Fix: I did not ask for a new capture. I accepted the picture with a caption, and I used Settings, Home, which reads "Ethernet, No internet", for the network state.
4. Takeaway: the panel remembers which page was last open. Capture the first page for a network question.

## 4. My prediction about Copilot was wrong

1. Symptom: I told you that the Microsoft 365 Copilot app would offer a sign in. It opened a page that reads "Sorry, we ran into a problem loading this app", with Error code 13 and the line "On Navigation Failed with status:13".
2. Cause: not investigated. The app needs an internet connection and an account, and UmngaNet has neither. I do not know that the error is caused by the missing internet, because I did not look up the code.
3. Fix: I recorded what the screen shows and wrote the sign in feature as not tested.
4. Takeaway: without internet an app can fail before it reaches a sign in. Do not predict what a cloud app will show.

## 5. The Edge cache clear cannot be shown to work

1. Symptom: the window before the clear and the window after the clear both read Less than 1 MB for Cached images and files, and the two pictures look the same.
2. Cause: not investigated. The cache was probably tiny because Edge had loaded only one small page. I clicked Clear now, and the dialog stayed open with its close button highlighted.
3. Fix: I kept both pictures, labelled them before and after, and wrote the limit in the README: the picture shows the window and the settings, and not the effect.
4. Takeaway: to show that a clear worked, first load enough pages to give the cache a size.

## 6. The Snipping Tool picture is the capture toolbar only

1. Symptom: the picture shows the dimmed screen and the small toolbar with the screenshot, video and shape buttons, and no captured image.
2. Cause: Win+Shift+S opens the toolbar and waits for a selection. I did not make one.
3. Fix: I accepted it and labelled it as the toolbar. I did not open the Snipping Tool editing window.
4. Takeaway: if the point is the finished capture, make a selection and capture that.

## 7. Task Manager and PowerShell gave different memory numbers

1. Symptom: Task Manager showed 156,0 MB for Antimalware Service Executable and `Get-Process` showed 304 MB for MsMpEng, which is the same program. The order of the top five also differs between the two lists.
2. Cause: the two tools report different counts. `Get-Process` reports `WorkingSet64`, and Task Manager's Memory column shows a smaller figure. I did not measure the difference between the two figures, so my explanation is general knowledge and not something I proved on this PC.
3. Fix: the toolkit tells the helpdesk to name the tool with the number.
4. Takeaway: two correct tools can disagree. Quote the one you used.

## 8. The credentials prompt was not an access error

1. Symptom: opening a share on UMNGA-SVR1 as the local account labadmin showed "Enter network credentials" with Domain: UMNGA, and not an "access denied" message.
2. Cause: a local account is not an account in the domain, and the server asked for credentials. This is the behaviour I expected. I did not type any credentials, and I did not repeat the test with a domain account.
3. Fix: I cancelled the window. The toolkit lists it under tickets about shares.
4. Takeaway: a credentials window is a different symptom from an access denied message, and the helpdesk should know which one the user saw.

## 9. The Windows Security warning was left unread

1. Symptom: the Windows Security icon in the tray carries a yellow warning mark. You told me it was "needing actions".
2. Cause: not investigated. I did not open Windows Security and I do not know what it asks for. It may be a setting such as protection that is switched off or a missing sign in.
3. Fix: none. It is listed as an open item in the toolkit and as a follow up for Stage 11.
4. Takeaway: a lab PC can sit with an open warning for a whole project. Record it, and do not guess.

## 10. Two tray icons were not identified

1. Symptom: the first icon in the hidden icons flyout, and a cloud icon with a slash in the tray, were not named.
2. Cause: I did not hover over them or open them. The cloud icon is probably OneDrive, because OneDrive is enabled at startup, and the first icon looks like the VirtualBox icon, but both are guesses.
3. Fix: none. They are listed as unidentified.
4. Takeaway: hover over an icon to read its tooltip before you describe it.

## 11. The VirtualBox Guest Additions are inferred

1. Symptom: VBoxTray.exe is a startup app and the display adapter is the VirtualBox Graphics Adapter (WDDM).
2. Cause: both come from the VirtualBox Guest Additions, so I infer that they are installed. I did not check Installed apps and I have no record of installing them.
3. Fix: the README says "look to be installed". The toolkit does not make a claim about them.
4. Takeaway: a startup item can tell you what is installed, but it is not a proof.

## 12. Windows Update reads Up to date with no internet

1. Symptom: Settings, Home shows Windows Update as Up to date, and the Windows Update service (wuauserv) is Stopped with a Manual startup type.
2. Cause: not investigated. The PC cannot reach Microsoft, so it cannot have checked for updates just now, and the status may be the last known one.
3. Fix: I made no claim about updates.
4. Takeaway: Up to date means "the last check found nothing", and it needs a working connection to be current.

## Observations

1. The tray shows the no internet icon and Settings reads "Ethernet, No internet" while the PC reaches the domain controller (ping 2 of 2), resolves the intranet name and opens the intranet page. The icon reports internet reachability only.
2. DHCP gave no default gateway, so the PC has no route out of 192.168.20.0/24. This is by design on UmngaNet.
3. `Resolve-DnsName intranet` returned a CNAME (intranet.umnga.local to UMNGA-SVR1.umnga.local, TTL 3600) and then the A record 192.168.20.11 (TTL 1200).
4. The domain controller answered the ping with TTL=128.
5. The System log held 808 events at 15:03. The Error events visible were three DistributedCOM 10001 entries at 13:33:52 and 13:33:53. I did not read them.
6. Memory sat at 67% to 71% of 4 GB while the PC was idle, and the Defender engine was the largest process.
7. In the Services list, Startup Type is cut off by the column width for some rows, for example Manual (Trig...).
8. The snapshot list screenshot shows the other lab VMs and a CentOS 9 Stream machine from another project.

## Not recorded

1. What the Windows Security warning says.
2. What DistributedCOM 10001 says on this PC.
3. The meaning of Copilot's Error code 13.
4. What changed in the Performance tab when Notepad was ended.
5. The output of `nslookup umnga.local`, which I ran and which returned 192.168.20.10, but which is not in a picture.
6. The Quick Settings first page, and the top of the Device Manager list.
7. Whether VirtualBox Guest Additions are installed, and who installed them.
8. Free disk space on the PC, and whether Windows is activated.
9. Whether the leftover test file E:\Finance\pc1_test.txt from project 08 was deleted from UMNGA-SVR1.
10. Whether the stray files from project 08 (a duplicate network check picture and two files named "Screenshot From 2026-12-04" followed by a time) were deleted from the repo folder.
