# Winjit Daily TI Digest — 2026-12-09

_Auto-generated. Window: last ~24h. Fetched at 2026-12-09T16:11:49.793692+00:00Z_

**At a glance:** 0 new KEV · 297 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-120171 | 10.0 | 0.6% | A configuration issue in affected SAP Commerce Cloud deployments resulted in unintended external access to a component within the environment. An unauthenticated attacker could use this access to perf |
| CVE-2026-146730 | 9.9 | 0.6% | A security vulnerability has been detected in D-Link DCS-931L 1.12.03. Affected by this vulnerability is the function WEPKeyLen of the component alphapd. The manipulation of the argument TxKey leads t |
| CVE-2026-141501 | 9.9 | 1.6% | Adobe Experience Manager is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. A l |
| CVE-2026-147356 | 9.9 | 0.8% | A security flaw has been discovered in Edimax BR-6478AC 1.23. This affects the function setWAN of the file /bin/webs of the component goform. Performing a manipulation of the argument pptpIPAddr/pptpI |
| CVE-2026-147357 | 9.9 | 0.8% | A weakness has been identified in Edimax BR-6478AC 1.23. This vulnerability affects the function formWlbasic of the file /goform/formWlbasic of the component POST Request Handler. Executing a manipula |
| CVE-2026-147358 | 9.9 | 0.8% | A security vulnerability has been detected in Edimax BR-6478AC 1.23. This issue affects the function formiNICbasic of the file /goform/formiNICbasic of the component POST Request Handler. The manipula |
| CVE-2026-147360 | 9.9 | 0.8% | A vulnerability has been found in Edimax BR-6208AC 1.03/1.32. Impacted is the function formDNSProxyrules of the file /goform/formDNSProxyrules of the component POST Request Handler. The manipulation o |
| CVE-2026-146462 | 9.8 | 0.6% | The Electronic Bulletin Board System developed by Excellent Infotek has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete da |
| CVE-2026-137830 | 9.8 | 0.9% | HEOS (AIOS-6) firmware before 3.139.175 exposes a firmware update interface that does not require authentication. An unauthenticated attacker with network access to the device can upload a firmware pa |
| CVE-2026-143944 | 9.8 | 0.6% | HEOS (AIOS-6) firmware before 3.139.175 does not verify the authenticity of the root filesystem contained in firmware update packages. An unauthenticated attacker with network access to the device can |
| CVE-2026-147374 | 9.8 | 0.7% | tgt through 1.0.99 contains a heap buffer overflow in iscsi_rx_handler()/do_recv() in usr/iscsi/iscsid.c that allows logged-in initiators to overwrite heap memory. Attackers can send Logout, Task Mana |
| CVE-2026-76636 | 9.8 | 1.0% | Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.11.0 on later release lines, contain an authentication bypass vulnerability in the API getConnection() function  |
| CVE-2026-118158 | 9.8 | 5.5% | Use after free in Microsoft Exchange Server allows an unauthorized attacker to execute code over a network. |
| CVE-2026-128173 | 9.8 | 4.7% | Heap-based buffer overflow in Microsoft Exchange Online allows an unauthorized attacker to execute code over a network. |
| CVE-2026-145700 | 9.8 | 1.6% | Heap-based buffer overflow in Microsoft Intune allows an unauthorized attacker to execute code over a network. |
| CVE-2026-147579 | 9.8 | 0.9% | AIO Sandbox through 1.11.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to skip API-key checks because the nginx static-file exemption regex matches $re |
| CVE-2026-109470 | 9.6 | 1.7% | Trust boundary violation in Remote Desktop Client allows an unauthorized attacker to execute code over a network. |
| CVE-2026-141165 | 9.6 | 5.2% | Dreamweaver Desktop is affected by an OS Command Injection vulnerability that could result in arbitrary code execution. An attacker could exploit this vulnerability over the network. Exploitation of t |
| CVE-2026-132874 | 9.6 | 1.0% | Adobe Experience Manager Forms JEE is affected by a Server-Side Request Forgery (SSRF) vulnerability that could result in privilege escalation. A low-privileged attacker could exploit this vulnerabili |
| CVE-2026-132573 | 9.3 | 1.0% | Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-141475 | 9.3 | 1.8% | Dreamweaver Desktop is affected by an Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') vulnerability that could result in arbitrary code execution in the cont |
| CVE-2026-120172 | 9.1 | 1.1% | SAP HANA allows an unauthenticated attacker with access to the SQL port(s) to leverage logical errors in memory management to cause a memory corruption. An unauthenticated attacker could exploit a cra |
| CVE-2026-141500 | 9.0 | 1.3% | Adobe Experience Manager is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could result in arbitrary code execution in the context of the current user. |
| CVE-2026-118155 | 8.8 | 0.9% | Incorrect authorization in Microsoft Exchange Server allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-122205 | 8.8 | 1.9% | Heap-based buffer overflow in Microsoft Windows Codecs Library allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122208 | 8.8 | 0.8% | Heap-based buffer overflow in Windows Remote Desktop allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122481 | 8.8 | 0.8% | Heap-based buffer overflow in Microsoft Trace Data Helper allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122505 | 8.8 | 0.8% | Double free in Windows EAP-TTLS allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122539 | 8.8 | 0.3% | Heap-based buffer overflow in Console Window Host allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122597 | 8.8 | 0.8% | Off-by-one error in Internet Explorer allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122599 | 8.8 | 0.8% | Use after free in Microsoft Office Excel allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122600 | 8.8 | 0.8% | Untrusted pointer dereference in Internet Explorer allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122612 | 8.8 | 0.9% | Heap-based buffer overflow in Windows Remote Desktop Licensing Service allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-122613 | 8.8 | 1.1% | Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122618 | 8.8 | 0.8% | Improper privilege management in Microsoft Office Excel allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122630 | 8.8 | 0.7% | Use after free in Windows Remote Assistance allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122709 | 8.8 | 0.4% | Use after free in Windows Media allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122732 | 8.8 | 0.9% | Relative path traversal in Visual Studio allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122744 | 8.8 | 0.8% | Improper access control in Windows AppX Deployment Service allows an unauthorized attacker to bypass a security feature over a network. |
| CVE-2026-122767 | 8.8 | 0.4% | Improper link resolution before file access ('link following') in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122789 | 8.8 | 0.8% | Improper control of generation of code ('code injection') in Visual Studio Code allows an unauthorized attacker to execute code over a network. |
| CVE-2026-124095 | 8.8 | 0.8% | Improper access control in Windows DNS allows an authorized attacker to perform spoofing over a network. |
| CVE-2026-124242 | 8.8 | 0.9% | Missing authentication for critical function in SQL Server allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-130145 | 8.8 | 0.8% | Double free in Microsoft Office Word allows an unauthorized attacker to execute code over a network. |
| CVE-2026-141674 | 8.8 | 0.6% | Improper isolation or compartmentalization in Microsoft PowerShell allows an authorized attacker to bypass a security feature locally. |
| CVE-2026-142657 | 8.8 | 1.4% | Improper control of generation of code ('code injection') in Microsoft PowerShell allows an authorized attacker to bypass a security feature locally. |
| CVE-2026-145706 | 8.8 | 0.7% | Heap-based buffer overflow in Microsoft Office Excel allows an unauthorized attacker to execute code over a network. |
| CVE-2026-147590 | 8.8 | 1.8% | D-Link DIR-816L firmware through 2.06b09_beta contains an OS command injection vulnerability in the SharePort WebAccess GetDirectServer handler of fileaccess.cgi. Authenticated WebAccess users can app |
| CVE-2026-132868 | 8.8 | 1.6% | Adobe Experience Manager Forms JEE is affected by a Deserialization of Untrusted Data vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged a |
| CVE-2026-132869 | 8.8 | 0.7% | Adobe Experience Manager Forms JEE is affected by an Incorrect Authorization vulnerability that could result in a security feature bypass. A low-privileged attacker could exploit this vulnerability to |
| CVE-2026-144223 | 8.6 | 0.3% | An unauthenticated local process, when accessing the embedded WebView debugging interface in the Autodesk Fusion desktop application, can trigger an Improper Access Control vulnerability. A malicious  |
| CVE-2026-141161 | 8.6 | 0.3% | Dreamweaver Desktop is affected by a Path Traversal vulnerability that could result in arbitrary code execution. Exploitation of this issue requires user interaction in that a victim must open a malic |
| CVE-2026-141162 | 8.6 | 0.4% | Dreamweaver Desktop is affected by an Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') vulnerability that could result in arbitrary code execution in the context  |
| CVE-2026-138017 | 8.6 | 0.4% | Acrobat Reader is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attacker c |
| CVE-2026-140209 | 8.6 | 0.7% | Acrobat Reader is affected by an Improperly Controlled Modification of Object Prototype Attributes ('Prototype Pollution') vulnerability that could result in arbitrary code execution in the context of |
| CVE-2026-103566 | 8.2 | 0.4% | Stack-based buffer overflow in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-116711 | 8.2 | 0.4% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-118281 | 8.2 | 0.4% | Improper handling of length parameter inconsistency in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-119973 | 8.2 | 0.4% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122215 | 8.2 | 0.7% | Double free in Windows Cryptographic Services allows an authorized attacker to execute code locally. |
| CVE-2026-122632 | 8.2 | 0.4% | Improper authorization in Console Window Host allows an authorized attacker to elevate privileges locally. |
| CVE-2026-139932 | 8.2 | 1.1% | Incomplete comparison with missing factors in Visual Studio Code allows an unauthorized attacker to bypass a security feature over a network. |
| CVE-2026-89109 | 8.1 | 0.5% | SAP NetWeaver Application Server ABAP and ABAP Platform do not perform sufficient authorization checks within certain internal components. An attacker with low privileges and specific remote-enabled a |
| CVE-2026-135681 | 8.1 | 0.2% | The web server of the affected products does not implement sufficient request-origin verification for previous web pages AWP parameter-write operations. An attacker could exploit this by enticing a lo |
| CVE-2026-144222 | 8.1 | 0.6% | A maliciously crafted script or add-in, when executed in the Autodesk Fusion desktop application, can trigger an Exposed Dangerous Method or Function vulnerability through an exposed text command. A m |
| CVE-2026-76638 | 8.1 | 2.8% | Diamond Key International Omega 5000 versions prior to 10.8.2, and versions prior to 10.11.0 on later release lines, contain an OS command injection vulnerability in the api/session/fa_auth.php two-fa |
| CVE-2026-121666 | 8.1 | 1.2% | Missing authentication for critical function in Azure CycleCloud allows an unauthorized attacker to elevate privileges over a network. |
| CVE-2026-122199 | 8.1 | 0.7% | Remote Code Execution in Windows Routing and Remote Access Service (RRAS) allows attacker to gain an unauthorized access to victim's machine |
| CVE-2026-122206 | 8.1 | 0.7% | Use after free in Windows DNS allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122207 | 8.1 | 0.7% | Use after free in Windows DNS allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122217 | 8.1 | 0.7% | Improper authentication in Windows Hyper-V allows an unauthorized attacker to elevate privileges over a network. |
| CVE-2026-122275 | 8.1 | 0.7% | Heap-based buffer overflow in Windows Hyper-V allows an unauthorized attacker to elevate privileges over a network. |
| CVE-2026-122277 | 8.1 | 0.7% | Use after free in Windows Hyper-V allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122283 | 8.1 | 0.7% | Heap-based buffer overflow in Windows DNS allows an unauthorized attacker to elevate privileges over a network. |
| CVE-2026-122781 | 8.1 | 0.7% | Use after free in Windows DHCP Server allows an unauthorized attacker to execute code over a network. |
| CVE-2026-132584 | 8.1 | 0.7% | Unprotected alternate channel in Skype for Business allows an authorized attacker to perform spoofing over a network. |
| CVE-2026-122376 | 8.1 | 0.9% | Adobe Experience Manager Forms JEE is affected by a Cross-Site Request Forgery (CSRF) vulnerability that could lead to arbitrary file system read. An attacker could exploit this vulnerability to gain  |
| CVE-2026-127033 | 8.1 | 0.9% | Adobe Experience Manager Forms JEE is affected by a Cross-Site Request Forgery (CSRF) vulnerability that could lead to arbitrary file system read. An attacker could exploit this vulnerability to gain  |
| CVE-2026-144308 | 8.0 | 0.4% | A maliciously crafted webpage, when visited by a user with the Autodesk Fusion desktop application running, can trigger an Information Exposure vulnerability in the application's local WebSocket servi |
| CVE-2026-122783 | 8.0 | 1.3% | Incorrect authorization in Microsoft Teams for Android allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-128160 | 8.0 | 0.7% | Incorrect authorization in Windows Remote Assistance allows an authorized attacker to bypass a security feature over a network. |
| CVE-2026-141167 | 7.9 | 0.3% | Dreamweaver Desktop is affected by an Incorrect Authorization vulnerability that could lead to arbitrary file system read. An attacker could exploit this vulnerability to gain unauthorized read access |
| CVE-2026-121005 | 7.8 | 0.3% | A vulnerability has been identified in Tecnomatix Plant Simulation V2504 (All versions < V2504.0021), Tecnomatix Plant Simulation V2606 (All versions < V2606.0008). The affected application does not p |
| CVE-2026-147288 | 7.8 | 0.2% | RT-Thread through 5.3.0 contains a type confusion vulnerability in mqueue.c that allows local RT-Smart user processes to read and write kernel memory by passing non-mqueue descriptors to mq_*() functi |
| CVE-2026-147291 | 7.8 | 0.3% | RT-Thread through 5.3.0 contains a use-after-free vulnerability in the Serial V2 driver where rt_serial_rx_disable() and rt_serial_tx_disable() wake blocked threads then free RX/TX FIFOs. A local RT-S |
| CVE-2026-21377 | 7.8 | 0.3% | Memory corruption while processing video decryption in a trusted app. |
| CVE-2026-66120 | 7.8 | 0.3% | Memory Corruption when processing AXI path data in camera driver due to insufficient validation of path data type leading to negative array index calculation. |
| CVE-2026-66121 | 7.8 | 0.3% | Memory Corruption when destroying FastRPC contexts by client ID due to continued access of freed context entry during iteration. |
| CVE-2026-66125 | 7.8 | 0.3% | Memory Corruption when parsing XML configuration data with an unbounded number of configurations exceeding the maximum allowed limit. |
| CVE-2026-66126 | 7.8 | 0.1% | Memory Corruption when retrieving DSP attributes on a DMA buffer handle due to uninitialized domain file context causing out-of-bounds read. |
| CVE-2026-66127 | 7.8 | 0.1% | Memory Corruption when processing LTM configuration tables from an XML file with invalid table length values exceeding defined array bounds or set to zero. |
| CVE-2026-66131 | 7.8 | 0.3% | Memory Corruption when processing socket connection requests due to use-after-free of DNS resolved address during network connect operation. |
| CVE-2026-66136 | 7.8 | 0.3% | Memory Corruption when processing a block read IOCTL request due to missing validation of user-controlled data size field leading to out-of-bounds memory read in PMIC driver. |
| CVE-2026-66137 | 7.8 | 0.3% | Memory Corruption when processing command line input containing consecutive whitespace characters during display operations. |
| CVE-2026-79998 | 7.8 | 0.3% | Memory Corruption when processing memory mapping requests with zero-size allocation during pool memory operations. |
| CVE-2026-80002 | 7.8 | 0.3% | Memory Corruption when processing GPU memory entries during speculative page faults without holding the memory map lock. |
| CVE-2026-80004 | 7.8 | 0.1% | Memory corruption while processing operations in KGSL driver. |
| CVE-2026-122201 | 7.8 | 0.6% | Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122280 | 7.8 | 0.6% | Double free in Windows Encrypting File System (EFS) allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122284 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Update Stack allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122295 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122511 | 7.8 | 0.3% | Protection mechanism failure in Windows Defender Application Control (WDAC) allows an authorized attacker to bypass a security feature locally. |
| CVE-2026-122514 | 7.8 | 0.3% | Untrusted pointer dereference in Windows Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122517 | 7.8 | 0.3% | Out-of-bounds read in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122530 | 7.8 | 0.3% | Heap-based buffer overflow in Storage Port Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122535 | 7.8 | 0.3% | Use after free in Windows Network Setup Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122541 | 7.8 | 0.3% | Double free in Windows Mobile Device Management allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122553 | 7.8 | 0.3% | Use of uninitialized resource in Microsoft Office allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122560 | 7.8 | 0.3% | Use after free in Windows Host Guardian Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122563 | 7.8 | 0.3% | Use after free in Windows MultiPoint Services allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122566 | 7.8 | 0.3% | Heap-based buffer overflow in Windows exFAT File System allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122573 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Imaging Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122577 | 7.8 | 0.3% | Use after free in Windows Services and Controller App allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122589 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122594 | 7.8 | 0.3% | Stack-based buffer overflow in Windows Event Logging Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122614 | 7.8 | 0.3% | Untrusted pointer dereference in Windows Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122636 | 7.8 | 0.3% | Use of uninitialized resource in Windows DWM Core Library allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122645 | 7.8 | 0.3% | Untrusted pointer dereference in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122677 | 7.8 | 0.3% | Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122682 | 7.8 | 0.3% | Use after free in Windows Web Platform Storage allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122683 | 7.8 | 0.3% | Improper null termination in Windows COM+ Event System Service allows an authorized attacker to disclose information locally. |
| CVE-2026-122688 | 7.8 | 0.3% | Stack-based buffer overflow in Windows NTFS allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122690 | 7.8 | 0.3% | Heap-based buffer overflow in Windows PKU2U allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122696 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Audio Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122705 | 7.8 | 0.3% | Integer overflow or wraparound in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122706 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122711 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Win32K allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122714 | 7.8 | 0.3% | Untrusted pointer dereference in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122722 | 7.8 | 0.3% | Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122738 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Fast FAT Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122742 | 7.8 | 0.3% | Heap-based buffer overflow in Windows CoreShell allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122754 | 7.8 | 0.3% | Out-of-bounds read in Windows Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122769 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122786 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122791 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122798 | 7.8 | 0.3% | No cwe for this issue in Windows Biometric Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122801 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Win32K allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122804 | 7.8 | 0.5% | Stack-based buffer overflow in Microsoft Office Visio allows an unauthorized attacker to execute code locally. |
| CVE-2026-122805 | 7.8 | 0.3% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122819 | 7.8 | 0.4% | Improper link resolution before file access ('link following') in Servicing Stack Updates allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122821 | 7.8 | 0.3% | Integer underflow (wrap or wraparound) in Windows NTFS allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122829 | 7.8 | 0.3% | Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122837 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Biometric Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122842 | 7.8 | 0.3% | Untrusted pointer dereference in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122843 | 7.8 | 0.3% | Heap-based buffer overflow in Windows Remote Procedure Call allows an authorized attacker to elevate privileges locally. |
| CVE-2026-128171 | 7.8 | 0.3% | Use after free in Windows Cloud Files Mini Filter Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-145703 | 7.8 | 0.4% | Improper link resolution before file access ('link following') in Content Delivery Manager allows an authorized attacker to elevate privileges locally. |
| CVE-2026-145704 | 7.8 | 0.4% | Improper link resolution before file access ('link following') in Winlogon allows an authorized attacker to elevate privileges locally. |
| CVE-2026-141160 | 7.8 | 0.4% | Dreamweaver Desktop is affected by an Improper Control of Generation of Code ('Code Injection') vulnerability that could result in arbitrary code execution in the context of the current user. An attac |
| CVE-2026-141166 | 7.8 | 1.1% | Dreamweaver Desktop is affected by an OS Command Injection vulnerability that could result in arbitrary code execution in the context of the current user. An attacker could exploit this vulnerability  |
| CVE-2026-141169 | 7.8 | 0.3% | Dreamweaver Desktop is affected by a Stack-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires use |
| CVE-2026-138022 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140061 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds read vulnerability when parsing a crafted file, which could result in a read past the end of an allocated memory structure. An attacker could leverage th |
| CVE-2026-140140 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140143 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140158 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140167 | 7.8 | 0.4% | Acrobat Reader is affected by a Use After Free vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in t |
| CVE-2026-140169 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140172 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140185 | 7.8 | 0.4% | Acrobat Reader is affected by a Use After Free vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interaction in t |
| CVE-2026-140195 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140198 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140200 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140203 | 7.8 | 0.4% | Acrobat Reader is affected by a Stack-based Buffer Overflow vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user int |
| CVE-2026-140208 | 7.8 | 0.3% | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary code execution in the context of the current user. Exploitation of this issue requires user interactio |
| CVE-2026-140215 | 7.8 | 0.3% | Acrobat Reader is affected by an Uncontrolled Search Path Element vulnerability that could result in arbitrary code execution in the context of the current user. A low-privileged attacker could exploi |
| CVE-2026-125727 | 7.7 | 0.7% | Adobe Experience Manager Forms JEE is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could lead to arbitrary file system read. A low-privileged attacke |
| CVE-2026-125728 | 7.7 | 0.7% | Adobe Experience Manager Forms JEE is affected by an Improper Restriction of XML External Entity Reference ('XXE') vulnerability that could lead to arbitrary file system read. A low-privileged attacke |
| CVE-2026-147277 | 7.6 | 0.5% | ProcessWire before 3.0.260 contains a stored cross-site scripting vulnerability in AdminThemeUikit main.js that lets authenticated page editors inject script via page titles. Labels longer than 30 cha |
| CVE-2026-132875 | 7.6 | 0.8% | Adobe Experience Manager Forms JEE is affected by a stored Cross-Site Scripting (XSS) vulnerability that could result in a security feature bypass. A low-privileged attacker could exploit this vulnera |
| CVE-2026-66769 | 7.5 | 0.8% | SAP CommonCryptoLib does not properly validate specially crafted input during the handling of certain cryptographic handshake requests. An unauthenticated attacker could send such input to trigger an  |
| CVE-2026-89123 | 7.5 | 0.5% | SAP NetWeaver Application Server for ABAP does not sufficiently validate certain input processed by an underlying cryptographic library. An unauthenticated attacker could send a specially crafted requ |
| CVE-2026-136162 | 7.5 | 1.0% | The BRCV SFB of the affected products does not properly validate incoming data. This could allow a remote unauthenticated attacker to disrupt device communication and cause a denial-of-service conditi |
| CVE-2026-33859 | 7.5 | 0.5% | A vulnerability has been identified in Polarion V2506 (All versions < V2506.2512). Affected application is vulnerable to denial of service attack. An unauthenticated attacker could cause the ZooKeeper |
| CVE-2026-147268 | 7.5 | 1.0% | InternLM LMDeploy 0.12.3 through 0.18.0 contains an uncontrolled resource consumption vulnerability that allows remote attackers to remove the video frame-sampling limit by supplying media_io_kwargs.v |
| CVE-2026-147270 | 7.5 | 1.0% | InternLM LMDeploy through 0.18.0 contains an uncontrolled resource consumption vulnerability in _load_http_url() that allows unauthenticated remote attackers to exhaust server memory by supplying a me |
| CVE-2026-66123 | 7.5 | 0.6% | Transient DOS when processing malformed transmit power envelope information elements in WiFi beacon frames due to insufficient bounds checking on power level count leading to heap out-of-bounds write. |
| CVE-2026-66124 | 7.5 | 0.6% | Transient DOS when processing a malformed UHR Operation information element with an undersized payload in a crafted management frame from a proximate AP. |
| CVE-2026-66128 | 7.5 | 0.6% | Transient DOS when unencrypted spoofed management messages are accepted from a man-in-the-middle over powerline network causing station to leave the network or corrupting bridge tables. |
| CVE-2026-66129 | 7.5 | 0.6% | Transient DOS when processing a malformed sub-IE with an invalid content length inside a Non-Transmitting BSSID Profile of an MBSSID Information Element in a crafted management frame. |
| CVE-2026-66130 | 7.5 | 0.6% | Transient DOS when processing a malformed Transmit Power Envelope Information Element in beacon or probe response messages due to out-of-bounds read/write. |
| CVE-2026-116709 | 7.5 | 0.3% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-118121 | 7.5 | 0.6% | Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-118284 | 7.5 | 0.6% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122200 | 7.5 | 0.3% | Heap-based buffer overflow in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122202 | 7.5 | 1.5% | Use after free in Windows Local Security Authority (LSA) allows an authorized attacker to execute code over a network. |
| CVE-2026-122203 | 7.5 | 0.3% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122209 | 7.5 | 0.6% | Release of invalid pointer or reference in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122212 | 7.5 | 0.3% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122213 | 7.5 | 1.4% | Use after free in Windows Remote Desktop allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122214 | 7.5 | 0.3% | Heap-based buffer overflow in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122216 | 7.5 | 0.2% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122218 | 7.5 | 0.6% | Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122219 | 7.5 | 0.6% | Heap-based buffer overflow in Windows GDI+ allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122273 | 7.5 | 0.6% | Use after free in Windows Remote Desktop allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122278 | 7.5 | 0.3% | Stack-based buffer overflow in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122492 | 7.5 | 0.5% | Use after free in Microsoft Graphics Component allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122519 | 7.5 | 1.0% | Untrusted pointer dereference in Windows DNS allows an unauthorized attacker to disclose information over a network. |
| CVE-2026-122622 | 7.5 | 0.7% | Use after free in Windows Cred SSProvider Protocol allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-122687 | 7.5 | 0.5% | Time-of-check time-of-use (toctou) race condition in Windows PowerShell allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-122772 | 7.5 | 0.6% | Heap-based buffer overflow in Telnet Client allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122793 | 7.5 | 0.6% | Access of resource using incompatible type ('type confusion') in Windows DNS allows an unauthorized attacker to execute code over a network. |
| CVE-2026-122825 | 7.5 | 1.2% | Allocation of resources without limits or throttling in Windows HTTP Protocol Stack allows an unauthorized attacker to deny service over a network. |
| CVE-2026-128183 | 7.5 | 0.7% | Improper authorization in Windows IIS allows an authorized attacker to perform tampering over a network. |
| CVE-2026-129191 | 7.5 | 1.1% | Use after free in Microsoft Office Word allows an unauthorized attacker to execute code over a network. |
| CVE-2026-129197 | 7.5 | 0.3% | No cwe for this issue in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-130218 | 7.5 | 1.0% | Out-of-bounds read in Microsoft Office Visio allows an unauthorized attacker to disclose information over a network. |
| CVE-2026-134114 | 7.5 | 1.2% | Improper neutralization of special elements used in an sql command ('sql injection') in SQL Server allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-145705 | 7.5 | 1.3% | Out-of-bounds read in Windows HTTP.sys allows an unauthorized attacker to disclose information over a network. |
| CVE-2026-145709 | 7.5 | 0.4% | Heap-based buffer overflow in Windows Fax and Scan Service allows an unauthorized attacker to execute code over an adjacent network. |
| CVE-2026-147585 | 7.5 | 0.7% | JaVers javers-persistence-redis 7.8.0 contains a deserialization of untrusted data vulnerability in JaversRedisRepository.getHeadId() that passes the raw jv_head_id Redis key value to SerializationUti |
| CVE-2026-121275 | 7.5 | 0.8% | Adobe Experience Manager Forms JEE is affected by a Missing Authentication for Critical Function vulnerability that could result in a security feature bypass. An attacker could exploit this vulnerabil |
| CVE-2026-147279 | 7.4 | 0.7% | Atom through 7.0 contains an authorization bypass vulnerability in the Custom Components API that allows attackers to access other users' private components by supplying a victim's ID in the user_id q |
| CVE-2026-122185 | 7.4 | 0.7% | Improper validation of certificate with host mismatch in Microsoft QUIC allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-122187 | 7.4 | 0.7% | Improper certificate validation in Microsoft QUIC allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-132578 | 7.4 | 0.9% | Improper certificate validation in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-132587 | 7.4 | 0.4% | Improper verification of cryptographic signature in Skype for Business allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-133284 | 7.4 | 0.5% | Improper check for certificate revocation in .NET allows an unauthorized attacker to bypass a security feature over a network. |
| CVE-2026-121274 | 7.4 | 1.4% | Adobe Experience Manager Forms JEE is affected by a Cross-Site Request Forgery (CSRF) vulnerability that could result in privilege escalation. An attacker could leverage this vulnerability to gain ele |
| CVE-2026-25296 | 7.3 | 0.3% | Transient DOS while processing multiple concurrent client registration attempts in the trustzone. |
| CVE-2026-122642 | 7.3 | 0.4% | Heap-based buffer overflow in Windows AppX Deployment Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-130141 | 7.3 | 0.7% | Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Office SharePoint allows an authorized attacker to perform spoofing over a network. |
| CVE-2026-130191 | 7.3 | 0.7% | Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Office SharePoint allows an authorized attacker to perform spoofing over a network. |
| CVE-2026-130201 | 7.3 | 0.7% | Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Office SharePoint allows an authorized attacker to perform spoofing over a network. |
| CVE-2026-147354 | 7.3 | 0.7% | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.3. Affected by this vulnerability is the function get_user_from_headers of the file packages/dbgpt-serve/src/dbgpt_serve/utils/auth.py o |
| CVE-2026-140210 | 7.3 | 0.2% | Acrobat Reader is affected by an Incorrect Authorization vulnerability that could result in privilege escalation. A low-privileged attacker could exploit this vulnerability to gain limited read access |
| CVE-2026-116713 | 7.2 | 0.4% | Null pointer dereference in Windows Hyper-V allows an authorized attacker to elevate privileges locally. |
| CVE-2026-147571 | 7.2 | 0.5% | llm-d-router 0.4.0 through 1.1.0 contains a server-side request forgery vulnerability in the P/D routing sidecar because --enable-ssrf-protection defaults to false. Unauthenticated attackers reaching  |
| CVE-2026-147588 | 7.2 | 1.4% | Erugo before 0.4.0 contains a server-side template injection vulnerability in EmailTemplatesController::updateTemplate that allows authenticated administrators to inject Twig code into email template  |
| CVE-2026-122777 | 7.1 | 0.3% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows DHCP Server allows an unauthorized attacker to execute code over an adjacent network. |
| CVE-2026-128164 | 7.1 | 0.5% | Incorrect authorization in Windows Remote Assistance allows an authorized attacker to bypass a security feature over a network. |
| CVE-2026-132585 | 7.1 | 0.9% | Authentication bypass by spoofing in Skype for Business allows an authorized attacker to perform spoofing over a network. |
| CVE-2026-79997 | 7.0 | 0.2% | Memory Corruption when processing FastRPC requests due to incorrect handle type being passed during buffer address updates. |
| CVE-2026-105555 | 7.0 | 0.3% | Integer underflow (wrap or wraparound) in Windows Maps allows an authorized attacker to elevate privileges locally. |
| CVE-2026-105730 | 7.0 | 0.3% | Use after free in Windows Subsystem for Linux allows an authorized attacker to elevate privileges locally. |
| CVE-2026-109458 | 7.0 | 0.3% | Out-of-bounds read in Windows Parental Controls allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122272 | 7.0 | 0.2% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Hyper-V allows an authorized attacker to execute code locally. |
| CVE-2026-122294 | 7.0 | 0.3% | Double free in Windows Encrypting File System (EFS) allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122478 | 7.0 | 0.3% | Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122479 | 7.0 | 0.2% | Use after free in Windows Push Notification Core allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122487 | 7.0 | 0.2% | Use after free in Windows CD-ROM Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122490 | 7.0 | 0.2% | Use after free in Windows Filtering Platform (WFP) allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122497 | 7.0 | 0.3% | Untrusted pointer dereference in Microsoft Bluetooth Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122499 | 7.0 | 0.3% | Use after free in Windows Bluetooth Port Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122506 | 7.0 | 0.3% | Use after free in Windows Mobile Device Management allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122510 | 7.0 | 0.2% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Graphics Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122516 | 7.0 | 0.3% | Stack-based buffer overflow in Windows DNS allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122520 | 7.0 | 0.3% | Use after free in Windows Mobile Device Management allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122528 | 7.0 | 0.2% | Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122537 | 7.0 | 0.2% | Use after free in Windows NTFS allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122538 | 7.0 | 0.3% | Use after free in Windows LUAFV allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122547 | 7.0 | 0.3% | Use after free in Windows Management Instrumentation allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122549 | 7.0 | 0.3% | Integer overflow or wraparound in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122555 | 7.0 | 0.3% | Null pointer dereference in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122572 | 7.0 | 0.2% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows GDI allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122580 | 7.0 | 0.3% | Heap-based buffer overflow in Windows GDI allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122585 | 7.0 | 0.3% | Use after free in Windows MIDI Service Module allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122588 | 7.0 | 0.3% | Use after free in Windows MIDI Service Module allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122590 | 7.0 | 0.3% | Use after free in Winlogon allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122591 | 7.0 | 0.3% | Use after free in Windows exFAT File System allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122615 | 7.0 | 0.3% | Use after free in Windows Portable Device File System Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122616 | 7.0 | 0.3% | Heap-based buffer overflow in Windows USB Driver allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122626 | 7.0 | 0.2% | Use after free in Windows Wireless Networking allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122638 | 7.0 | 0.3% | Use after free in Windows PushToInstall Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122643 | 7.0 | 0.3% | Improper link resolution before file access ('link following') in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122649 | 7.0 | 0.3% | Heap-based buffer overflow in Windows Wired AutoConfig Service allows an authorized attacker to execute code locally. |
| CVE-2026-122694 | 7.0 | 0.2% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122704 | 7.0 | 0.3% | Use after free in Windows Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122713 | 7.0 | 1.7% | Improper authorization in Microsoft ActiveX Installer Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122716 | 7.0 | 0.2% | Use after free in Microsoft Windows Search Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122717 | 7.0 | 0.3% | Heap-based buffer overflow in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122725 | 7.0 | 0.2% | Use after free in Windows Installer allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122737 | 7.0 | 0.2% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows User Manager Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122739 | 7.0 | 0.3% | Heap-based buffer overflow in Windows Win32K allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122743 | 7.0 | 0.3% | Use after free in Windows Group Policy allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122745 | 7.0 | 0.2% | Improper input validation in Windows Shell allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122756 | 7.0 | 0.3% | Integer underflow (wrap or wraparound) in Windows Kernel allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122762 | 7.0 | 0.3% | Use after free in Windows Registry allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122770 | 7.0 | 0.3% | Use after free in Windows Connected User Experiences and Telemetry allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122771 | 7.0 | 0.3% | Untrusted pointer dereference in Windows DHCP Client allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122779 | 7.0 | 0.3% | Use after free in Windows Assigned Access allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122780 | 7.0 | 0.3% | Use after free in Windows Compatibility Inventory Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122787 | 7.0 | 0.3% | Integer overflow or wraparound in Windows Biometric Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122802 | 7.0 | 0.3% | Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122810 | 7.0 | 0.3% | Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122813 | 7.0 | 0.2% | Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122820 | 7.0 | 0.3% | Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122823 | 7.0 | 0.3% | Use after free in Windows Autopilot allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122839 | 7.0 | 0.3% | Heap-based buffer overflow in Microsoft Graphics Component allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122840 | 7.0 | 0.2% | Use after free in Windows Win32K allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122845 | 7.0 | 0.2% | Time-of-check time-of-use (toctou) race condition in Servicing Stack Updates allows an authorized attacker to elevate privileges locally. |
| CVE-2026-122846 | 7.0 | 0.2% | Concurrent execution using shared resource with improper synchronization ('race condition') in Windows User Manager Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-139930 | 7.0 | 0.6% | Incorrect authorization in Visual Studio Code allows an unauthorized attacker to bypass a security feature locally. |
| CVE-2026-145698 | 7.0 | 0.3% | Use after free in Windows Update Stack allows an authorized attacker to elevate privileges locally. |
| CVE-2026-145701 | 7.0 | 0.3% | Double free in Windows Network Connectivity Assistant Service allows an authorized attacker to elevate privileges locally. |
| CVE-2026-145702 | 7.0 | 0.2% | Time-of-check time-of-use (toctou) race condition in Windows Storage allows an authorized attacker to elevate privileges locally. |
| CVE-2026-145707 | 7.0 | 0.2% | Use after free in Windows Push Notifications allows an authorized attacker to elevate privileges locally. |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-vwcw-r26r-22cc |  | high | Delegated django CMS administrators can take over superuser accounts |
| GHSA-8rrx-5c4m-whxc |  | medium | django-cms missing authorization exposes non-PageContent plugin content |
| GHSA-cx9c-3cc5-gg94 |  | medium | django-cms privilege escalation via global page permissions |
| GHSA-g52p-phr3-hvx9 |  | medium | Django-cms page-add authorization bypass |
| GHSA-79vf-xh44-8cpm |  | high | django CMS allows staff users to disclose restricted plugin content via an unscoped parent lookup |
| GHSA-h8g9-q836-qprc | CVE-2026-147376 | low | A vulnerability has been found in dmellok tesserae up to 0.513.0. This affects the function... |
| GHSA-wrc8-c6cp-79mq | CVE-2026-147377 | low | A vulnerability was found in dmellok tesserae up to 0.512.0. This vulnerability affects the... |
| GHSA-6wm3-wxxq-v744 | CVE-2026-147375 | low | A flaw has been found in oblien OpenShip up to 0.9.12. Affected by this issue is the function... |
| GHSA-7879-97c9-p3qx | CVE-2026-147378 | medium | A vulnerability was determined in PHPGurukul Online Library Management System 1.0. This issue... |
| GHSA-rhjf-8fv9-8x68 | CVE-2026-146838 | high | MB_CUR_MAX is incorrectly set to 1 for the CP1255 character set, due to which calling wcrtomb or... |
| GHSA-7594-c249-6hf2 | CVE-2026-71359 | medium | Adobe Experience Manager Forms JEE is affected by a stored Cross-Site Scripting (XSS)... |
| GHSA-w26g-cr27-8v54 | CVE-2026-48400 | medium | Adobe Experience Manager Forms JEE is affected by an Information Exposure vulnerability that... |
| GHSA-f575-592v-325f | CVE-2026-140214 | medium | Acrobat Reader is affected by a Heap-based Buffer Overflow vulnerability that could lead to... |
| GHSA-rqx2-v35v-62p5 | CVE-2026-140215 | high | Acrobat Reader is affected by an Uncontrolled Search Path Element vulnerability that could result... |
| GHSA-jrmm-q6mr-wggg | CVE-2026-140212 | medium | Acrobat Reader is affected by a NULL Pointer Dereference vulnerability that could result in an... |
| GHSA-ch6w-f5pq-4fgm | CVE-2026-140210 | high | Acrobat Reader is affected by an Incorrect Authorization vulnerability that could result in... |
| GHSA-3f9q-wgvg-fgw6 | CVE-2026-140213 | medium | Acrobat Reader is affected by an out-of-bounds read vulnerability that could result in an... |
| GHSA-ggpm-xxcp-v48m | CVE-2026-140188 | medium | Acrobat Reader is affected by a Use After Free vulnerability that could lead to disclosure of... |
| GHSA-5qr9-pw6c-w23r | CVE-2026-140203 | high | Acrobat Reader is affected by a Stack-based Buffer Overflow vulnerability that could result in... |
| GHSA-8cvf-qjc4-93ch | CVE-2026-140208 | high | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary... |
| GHSA-cqc8-pf55-2p73 | CVE-2026-140209 | high | Acrobat Reader is affected by an Improperly Controlled Modification of Object Prototype... |
| GHSA-9qg9-g6v4-6665 | CVE-2026-140195 | high | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary... |
| GHSA-6ppm-9p83-3c67 | CVE-2026-140206 | medium | Acrobat Reader is affected by an Improper Verification of Cryptographic Signature vulnerability... |
| GHSA-ffcg-43pg-rm8f | CVE-2026-140200 | high | Acrobat Reader is affected by an out-of-bounds write vulnerability that could result in arbitrary... |
| GHSA-mgr3-wq6j-mf3m | CVE-2026-140192 | medium | Acrobat Reader is affected by a Use After Free vulnerability that could lead to disclosure of... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Eugen-Reintjes-Schule | Booba Project | DE | 2026-12-09T11:50:40.413157+00:00 |
| Ecclesiastical Province of Miami | Booba Project | US | 2026-12-09T11:51:01.312050+00:00 |
| Group | Booba Project | DE | 2026-12-09T11:51:22.646581+00:00 |
| ASTRIDE | rhysida |  | 2026-12-09T10:41:28.169122+00:00 |
| Zonin | qilin | IT | 2026-12-09T11:46:57.596892+00:00 |
| AVI-SPL, Inc. | aurora | US | 2026-12-09T11:31:12.020509+00:00 |
| Murray Construction | aurora |  | 2026-12-09T08:58:52.214374+00:00 |
| Radiologie et Imagerie médicale de la Capitale | incransom | CA | 2026-12-09T02:42:05.091418+00:00 |
| BLS Enterprises | play | US | 2026-12-08T21:42:01.873356+00:00 |
| Sck Contractors | play | GB | 2026-12-08T21:41:27.919562+00:00 |
| AAMIL Group | play |  | 2026-12-08T21:40:52.514399+00:00 |
| Tolmar Pharmaceuticals | Vortex | US | 2026-12-08T19:59:15.460023+00:00 |
| K... C... | SilentRansomGroup |  | 2026-12-08T19:58:26.187208+00:00 |
| Y... C... | SilentRansomGroup |  | 2026-12-08T19:57:10.247928+00:00 |
| allenandallen.com | BrainCipher | US | 2026-12-08T19:51:45.805692+00:00 |
| wcb.ns.ca | BrainCipher | CA | 2026-12-08T19:51:08.267989+00:00 |
| Arcomurray | Vortex |  | 2026-12-08T19:01:55.589800+00:00 |
| Freudenberg Medical | Vortex | DE | 2026-12-08T19:01:19.328771+00:00 |
| grandviewkids.ca | BrainCipher | CA | 2026-12-08T18:55:29.229219+00:00 |
| cgmh.on.ca | BrainCipher | CA | 2026-12-08T18:54:50.728353+00:00 |

## IOCs
### ThreatFox (recent, abuse.ch)
_No data returned this run._

### URLhaus (recent malicious URLs, abuse.ch)
_No data returned this run._

### MalwareBazaar (recent samples, abuse.ch)
_No data returned this run._

### Feodo Tracker (active botnet C2 IPs, abuse.ch)
| IP | Malware |
|---|---|
| 162.243.103.246 | Emotet |
| 50.16.16.211 | QakBot |
| 34.204.119.63 | QakBot |
| 178.62.3.223 | QakBot |
| 27.133.154.218 | QakBot |

### IPsum (IPs flagged by 5+ independent blocklists)
| IP | Lists flagging it |
|---|---|
| 193.47.62.152 | 10 |
| 2.57.122.165 | 9 |
| 45.194.92.46 | 9 |
| 66.132.172.220 | 9 |
| 103.48.192.48 | 9 |
| 167.71.8.90 | 9 |
| 193.47.62.148 | 9 |
| 193.47.62.149 | 9 |
| 193.47.62.153 | 9 |
| 206.42.56.228 | 9 |
| 2.57.122.164 | 8 |
| 31.131.30.2 | 8 |
| 34.142.110.144 | 8 |
| 35.237.94.18 | 8 |
| 36.64.131.68 | 8 |
| 42.1.65.123 | 8 |
| 45.232.73.84 | 8 |
| 50.6.193.84 | 8 |
| 50.6.206.232 | 8 |
| 50.84.211.204 | 8 |

### OpenPhish (live phishing URLs)
- https://www.roblox.com.pt/communities/704052000468/Adopt_meFAMILY
- http://abc-13.zitalaisha6y7709ing9.workers.dev/
- http://sign-verify-bbc5b7d7f152112a.ahrahman.workers.dev/
- https://facebook-trk.blogspot.com/
- https://facebook-benjamin.blogspot.com/
- https://facebooklogin99999.blogspot.com/
- https://iz7lz-mi3-2an3-nfcbq-12-10-2026-aa.pages.dev/
- http://ifps62-20vaerx9m-arcadawebapps2.vercel.app/
- http://whatssep-grp-vip.vercel.app/
- http://approximation-parity-28ae.s3421.workers.dev/
- https://chat-whatsapp-phi.vercel.app/
- http://staticfile-f2413.wasmer.app/
- http://icicicobrand.anchoredgetechno.com/
- https://www.pay-swisspost.com/
- https://bx1413.craftum.io/
- https://mydpd.tcpea.help/track-ch
- https://site-sq34arzh8.godaddysites.com/
- https://updatearubaspidopt2.beer/
- http://142cee2.xelasiz.at/referal/zipo1hs.php
- https://bitmrrtlogivr.gitbook.io/us

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 5.3 | https://www.brt-nru.eu.cc/it/ |
| 6.9 | https://ee-leeconic.cfd/review/covKGRqF |
| 4.2 | https://membershiplive.justns.ru/fer/amens/ |
| 6.1 | https://www.brt-nrx.eu.cc/it/ |
| 7.6 | https://prime-facture-traitement.com/blog/ |
| 5.8 | https://www.brt-nra.eu.cc/it/ |
| 5 | https://www.brt-nrs.eu.cc/it/ |
| 8 | https://allegro-lokalnie.g02.click/ |
| 7.3 | https://du.gyneksudh.com/584syhed |
| 8.3 | http://allegro.firekingdom.cfd/ |
| 4.1 | https://www.brt-nrt.eu.cc/it/ |
| 6 | https://www.brt-nrz.eu.cc/it/ |
| 5.8 | https://www.brt-nrr.eu.cc/it/ |
| 5.6 | https://www.brt-nro.eu.cc/it/ |
| 6.8 | http://allegrolokalnie.dspirit.cfd/p6am8y84 |
| 7 | https://engagerockets.com/main.html |
| 3.8 | https://themedro.com/arze/amens/details.php |
| 7.5 | https://eroasvn.bond/home.html/?__eat=92db0ed45d335cd0#/index |
| 6.8 | http://allegro-lokalnie.g02.click/ |
| 6 | https://76543n.com |

### SSL Blacklist (abuse.ch — certs tied to malware/botnet C2)
| SHA1 | Info |
|---|---|
| 50651a66977ae38a8f2c99440d2d80d11f691eb4 | PureRAT C&C |
| 91ad53a1fa3f5f3674d227a2382ed24520a45d77 | OffLoader C&C |
| b69639ec4943d897868ffb54de86160c1fa377b7 | OffLoader C&C |
| dc03397fd94a8b619a3297c24d09e36a61c9a266 | OffLoader C&C |
| 6a4421d713c58ee439166ae243844b7ab5c62009 | Vidar C&C |
| 0ca3ce2e131ac00c51fa2c6baa1ec7d39f261fca | ACRStealer C&C |
| 369bad3530d39a8d4d29c247b283c715c74f9880 | Malware C&C |
| 7d920fe9a838b8a685fce3387e07c06e9b7a984f | OffLoader C&C |
| 2776fd3d3761874ff8c940ba30cd7b8edf5c21ec | Vidar C&C |
| afb39225c7c0666a2b1664b5932fc51928be94a1 | PureRAT C&C |
| c3bd92fdc79a5737a9731ab6a22cfaa8cfa73f44 | PureLogsStealer C&C |
| 72d41920b5287185eb91130e7eaad5e221195bee | Vidar C&C |
| 9762eaa3eedae997f754154b0ae24fd582d7905a | PureLogsStealer C&C |
| 3ddd99102c1aa0081caf976ce2aa4bbfdab22ae8 | XoriumStealer C&C |
| 022cb66ceb0defb1ec512772a91c0edf13dbc86e | Vidar C&C |
| 9e864ca319012abb77cf84fb2cb184311751d1fa | Vidar C&C |
| 080010c727ab794204a109fee8271e2c28603d07 | Vidar C&C |
| 4a8b95cc5144c38487a37d4b2ffda383f827319c | FunStealer C&C |
| 7f90abd1eda829989c3ac509306166079bbdb275 | FunStealer C&C |
| f221acb084cec20c94119bf8b7b972bad941e810 | Vidar C&C |

### Spamhaus DROP (hijacked/leased malicious netblocks)
- 1.10.16.0/20
- 1.19.0.0/16
- 1.32.128.0/18
- 2.26.75.0/24
- 2.27.5.0/24
- 2.27.62.0/24
- 2.56.192.0/22
- 2.57.122.0/24
- 2.57.232.0/23
- 2.57.234.0/23
- 2.58.56.0/24
- 2.59.152.0/24
- 2.59.153.0/24
- 5.42.92.0/24
- 5.101.86.0/24
- 5.105.220.0/24
- 5.175.169.0/24
- 5.175.182.0/24
- 5.175.189.0/24
- 5.175.253.0/24

### blocklist.de (recent SSH/mail/web attack sources)
- 1.1.220.166
- 1.10.227.225
- 1.116.125.33
- 1.12.207.124
- 1.12.55.80
- 1.13.156.111
- 1.13.9.242
- 1.14.174.234
- 1.14.48.102
- 1.14.60.125
- 1.141.32.230
- 1.15.111.11
- 1.15.179.115
- 1.15.231.179
- 1.179.247.18
- 1.2.185.158
- 1.209.148.143
- 1.212.225.99
- 1.214.214.114
- 1.214.43.138

### CINS Army (poorly-rated IPs)
- 1.14.3.170
- 1.14.97.198
- 1.145.6.181
- 1.157.8.248
- 1.160.195.76
- 1.189.41.213
- 1.192.129.106
- 1.192.216.192
- 1.193.63.196
- 1.193.63.233
- 1.20.104.18
- 1.20.93.148
- 1.205.48.23
- 1.214.29.155
- 1.24.16.110
- 1.24.16.111
- 1.24.16.116
- 1.24.16.130
- 1.24.16.136
- 1.24.16.14

## News (last ~36h, across outlets)
### The Hacker News
- [Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html)
- [The Top 5 Predictions for AI Penetration Testing in 2027](https://thehackernews.com/2026/12/the-top-5-predictions-for-ai.html)
- [Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)
- [Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)
- [IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html)
- [Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html)
- [Microsoft Patches Record 1,329 Security Flaws as Hackers Actively Exploit Two of Them](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html)
- [Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)
- [Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html)
- [531 Websites Try to Trick AI Coding Agents Into Handing Over Entire Git Repositories](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)
- [Fortra Revokes All Current Cobalt Strike License Keys After Reported AI-Driven Cyberattack](https://thehackernews.com/2026/12/fortra-revokes-all-current-cobalt.html)
- [Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident](https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html)
- [5 AI Attacks of 2026: What to Test on Your Website Now](https://thehackernews.com/2026/12/5-ai-attacks-of-2026-what-to-test-on.html)
- [Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw](https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html)
- [Google Releases Android 18 Beta 1 With NFC Relay Attack Protections and Rust PNG Codec](https://thehackernews.com/2026/12/google-releases-android-18-beta-1-with.html)

### BleepingComputer
- [Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)
- [What Social Engineering Attacks in 2026 Taught Us About Identity Security](https://www.bleepingcomputer.com/news/security/what-social-engineering-attacks-in-2026-taught-us-about-identity-security/)
- [Microsoft resolves SQL Server issues caused by Windows updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-resolves-sql-server-issues-caused-by-windows-updates/)
- [Emperador ransomware uses new SystemKiller tool to disable security](https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/)
- [Ivanti warns of max-severity ITSM remote code execution flaw](https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/)
- [Microsoft fixes boot issues caused by recent Windows updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-boot-issues-caused-by-recent-windows-updates/)
- [NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks](https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/)
- [SAP patches max severity flaws in Commerce Cloud, API Gateway](https://www.bleepingcomputer.com/news/security/sap-patches-max-severity-flaws-in-commerce-cloud-api-gateway/)
- [Anthropic blocks AI-assisted cryptanalysis amid fears of ECC weakness](https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/)
- [AI-assisted hackers stole auth secrets in Apereo CAS attacks](https://www.bleepingcomputer.com/news/security/ai-assisted-hackers-stole-auth-secrets-in-apereo-cas-attacks/)
- [AGCO cyberattack disrupts manufacturing, delays customer orders](https://www.bleepingcomputer.com/news/security/agco-cyberattack-disrupts-manufacturing-delays-customer-orders/)
- [ExtendThemes supply chain attack creates rogue WordPress admins](https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/)
- [Microsoft releases Windows 10 KB5134642 extended security update](https://www.bleepingcomputer.com/news/microsoft/microsoft-releases-windows-10-kb5134642-extended-security-update/)
- [Texas Workforce Commission down for days amid account hijack reports](https://www.bleepingcomputer.com/news/security/texas-workforce-commission-down-for-days-amid-account-hijack-reports/)
- [Microsoft December 2026 Patch Tuesday fixes 1,541 flaws, four zero days](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/)

### Krebs on Security
- [Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/)

### Dark Reading
- [Linux Bug Enables Sandbox Escape in Claude Cowork](https://www.darkreading.com/vulnerabilities-threats/linux-bug-sandbox-escape-claude-cowork)
- [South Korea, Singapore, Hong Kong Scramble Following Financial Breaches](https://www.darkreading.com/cyberattacks-data-breaches/south-korea-singapore-hong-kong-scramble-financial-breaches)
- [Microsoft Closes 2026 With 1,300+ Patch Tuesday Fixes](https://www.darkreading.com/vulnerabilities-threats/microsoft-2026-1300-patch-tuesday-fixes)
- [Insecure, Vibe-Coded MCP Servers Are Jeopardizing the AI Ecosystem](https://www.darkreading.com/vulnerabilities-threats/insecure-vibe-coded-mcp-servers-jeopardizing-ai-ecosystem)
- [Massive GitHub Infostealer Campaign Faked Legitimacy for Months](https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months)
- [Ready, Set, Remediate! Lessons From the Outlook Outage &amp; Beyond](https://www.darkreading.com/cybersecurity-operations/lessons-outlook-outage-remediate-fast)
- [Mirai's IoT/OT Threat Dominance Exposes Persistent Security Gaps](https://www.darkreading.com/ics-ot-security/mirais-iot-ot-threat-dominance-security-gaps)

### SecurityWeek
- [Hackers Target Ivanti ITSM a Day After Max-Severity Flaw Comes to Light](https://www.securityweek.com/hackers-target-ivanti-itsm-a-day-after-max-severity-flaw-comes-to-light/)
- [Australia Post Data Breach Impacts 5.3 Million People](https://www.securityweek.com/australia-post-data-breach-impacts-5-3-million-people/)
- [ICS Patch Tuesday: Siemens, Schneider Close Out the Year](https://www.securityweek.com/ics-patch-tuesday-siemens-schneider-close-out-the-year/)
- [Cobalt Strike Licenses Revoked After Mysterious Fortra Security Incident](https://www.securityweek.com/cobalt-strike-licenses-revoked-after-mysterious-fortra-security-incident/)
- [Microsoft ‘NemesIIS’ Vulnerability Exploited Within Hours of Disclosure](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/)
- [Chrome, Firefox Updates Patch 387 Vulnerabilities](https://www.securityweek.com/chrome-firefox-updates-patch-387-vulnerabilities/)
- [Cyberattacks Hit Several Munich Re Group Companies](https://www.securityweek.com/cyberattacks-hit-several-munich-re-group-companies/)
- [Enterprise Patch Tuesday: Adobe, Fortra, Ivanti, Nvidia Fix Vulnerabilities](https://www.securityweek.com/enterprise-patch-tuesday-adobe-fortra-ivanti-nvidia-fix-vulnerabilities/)
- [Microsoft’s December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/)
- [Kora Security Emerges From Stealth Mode With $20 Million in Funding](https://www.securityweek.com/kora-security-emerges-from-stealth-mode-with-20-million-in-funding/)

### The Record
- [Japanese opposition party discloses data breach affecting hundreds of members](https://therecord.media/japan-cyberattack-political-party)
- [Chinese open-weight AI model matches Anthropic’s Mythos at hacking, UK tests find](https://therecord.media/china-anthropic-mythos-kimi)
- [UK launches long-delayed National Cyber Action Plan](https://therecord.media/uk-national-cyber-action-plan)
- [UK unveils rules to ban children under 16 from social media starting in May](https://therecord.media/uk-unveils-rules-to-ban-children-under-16-from-social-media)
- [Major cyber info-sharing law would get a brief reprieve under House spending bill](https://therecord.media/cisa-2015-info-sharing-renewal-house-cr)

### Infosecurity Magazine
- [Kong MCP Flaw Let Attackers Steal Secrets via AI Coding Tools](https://www.infosecurity-magazine.com/news/kong-mcp-flaw-ai-coding-secrets/)
- [Cobalt Strike Returns Online After AI-Driven Cyber Incident](https://www.infosecurity-magazine.com/news/cobalt-strike-returns-online-ai/)
- [StormStealer Infostealer Hides Payload Inside Playable MP4 Video](https://www.infosecurity-magazine.com/news/stormstealer-malware-mp4/)
- [UK Government Unveils National Cyber Action Plan with Urgent Call to Action](https://www.infosecurity-magazine.com/news/government-unveils-national-cyber/)
- [Microsoft Ends Year with Patches for 1541 CVEs Including Four Zero Days](https://www.infosecurity-magazine.com/news/microsoft-ends-year-patches-1541/)
- [LawfulRAT macOS Malware Runs Hidden Browser to Hijack Sessions](https://www.infosecurity-magazine.com/news/lawfulrat-mac-malware-hidden/)
- [Australia Post Breach Hits Five Million Customers and Staff](https://www.infosecurity-magazine.com/news/australia-post-breach/)
- [Attacker Uses AI to Target Three Companies via Open-Source Single Sign-On Tool](https://www.infosecurity-magazine.com/news/attacker-ai-target-companies-via/)
- [Woolworths Australia Website Offline Following Suspected Cyber Incident](https://www.infosecurity-magazine.com/news/woolworths-australia-website/)
- [LG Energy Recovers After Cyber-Attack Forced Global Shutdown](https://www.infosecurity-magazine.com/news/lg-energy-recovers-cyberattack/)
- [South African Port Giant Transnet Reboots After Malware Incident](https://www.infosecurity-magazine.com/news/south-african-port-transnet-force/)

### CyberScoop
- [Emerging ransomware gang uses custom tool to take out security software](https://cyberscoop.com/systemkiller-byovd-tool-emperador-ransomware-symantec/)
- [Post-quantum cryptography is not the finish line](https://cyberscoop.com/post-quantum-cryptography-crypto-agility-virtru-op-ed/)
- [Microsoft December Patch Tuesday covers 1,329 vulnerabilities, including two under active exploitation](https://cyberscoop.com/microsoft-december-2026-patch-tuesday-1329-vulnerabilities/)
- [EU votes Wednesday on sanctions against Iran over French fridge hacks](https://cyberscoop.com/eu-cyber-sanctions-iran-irgc-french-supermarket-refrigeration-hacks/)
- [Former cyber chiefs and CISOs rally behind Kirsten Davies ahead of confirmation vote](https://cyberscoop.com/kirsten-davies-national-cyber-director-nomination-endorsement/)
- [HashiCorp restricts new software releases after credential theft in its build systems](https://cyberscoop.com/hashicorp-restricts-software-releases-ci-cd-credential-theft/)
- [Meta debuts WhatsApp scam alerts, powered by machine learning](https://cyberscoop.com/meta-whatsapp-scam-alert-on-device-machine-learning/)

### Cisco Talos
- [Microsoft Patch Tuesday for December 2026 — Snort rules and prominent vulnerabilities](https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026/)

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
- [ClickFix campaign targets crypto users with AI coding agent](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)](https://isc.sans.edu/diary/rss/33592)
- [ISC Stormcast For Wednesday, December 9th, 2026 https://isc.sans.edu/podcastdetail/10210, (Wed, Dec 9th)](https://isc.sans.edu/diary/rss/33590)
- [Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)](https://isc.sans.edu/diary/rss/33588)

### Securelist (Kaspersky)
- [Kaspersky Security Bulletin 2026. Statistics](https://securelist.com/kaspersky-security-bulletin-2026-statistics/122209/)

### CrowdStrike Blog
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)
- [CrowdStrike Advances Open Standards for AI Agent Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-advances-open-standards-ai-agent-security/)
- [December 2026 Patch Tuesday: 1,314 CVEs Include Four Zero-Days, 105 Critical Vulnerabilities](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/)
- [LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)
- [CrowdStrike Integrates SGNL into Falcon to Advance Continuous Identity](https://www.crowdstrike.com/en-us/blog/crowdstrike-integrates-sgnl-into-falcon/)
- [Falcon Exposure Management Introduces Compensating Control Awareness](https://www.crowdstrike.com/en-us/blog/falcon-exposure-management-compensating-control-awareness/)
- [Preparing for Post-Quantum Cryptography: What Enterprises Can Do Today](https://www.crowdstrike.com/en-us/blog/preparing-for-post-quantum-cryptography/)
- [CrowdStrike Named a Leader in the 2026 Frost Radar&trade; for Endpoint Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-leader-in-2026-frost-radar-endpoint-security/)
- [Beyond the Container: Securing Kubernetes from Audit Logs to Runtime](https://www.crowdstrike.com/en-us/blog/securing-kubernetes-falcon-runtime-protection/)

### FortiGuard Threat Signal
- [NSA Post-Quantum Cryptography Advisory](https://fortiguard.fortinet.com/threat-signal-report/6690)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal