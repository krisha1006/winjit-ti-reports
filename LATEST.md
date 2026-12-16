# Winjit Daily TI Digest — 2026-12-16

_Auto-generated. Window: last ~24h. Fetched at 2026-12-16T14:05:25.802458+00:00Z_

**At a glance:** 2 new KEV · 165 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-142119 | ONLYOFFICE | Workspace | ONLYOFFICE Workspace Insufficient Verification of Data Authenticity Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-123903 | Broadcom | VMware vCenter Server | Broadcom VMware vCenter Server Improper Authentication Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-151571 | 10.0 | 1.3% | A vulnerability was determined in D-Link DIR-651 1.10NA B02. This vulnerability affects unknown code of the file /mp_mode.ccp. This manipulation of the argument resetLed causes missing authorization.  |
| CVE-2026-151621 | 10.0 | 1.3% | A weakness has been identified in Belkin F7D4301 1.00.30. This issue affects some unknown processing of the component HTTP Web Management Server. This manipulation causes missing authentication. The a |
| CVE-2026-151622 | 10.0 | n/a | A security vulnerability has been detected in Linksys WRT54GL 4.30.18. Impacted is an unknown function of the component httpd. Such manipulation leads to missing authentication. The attack may be laun |
| CVE-2026-151623 | 10.0 | n/a | A vulnerability was detected in Linksys E2500 2.0.00.001. The affected element is an unknown function of the component httpd. Performing a manipulation of the argument http_passwd results in missing a |
| CVE-2026-152160 | 10.0 | n/a | A vulnerability has been found in Netis NC63 3.0.0.3327. Affected by this issue is some unknown functionality of the component Wake-on-LAN/WPS-PIN. Such manipulation of the argument wakeup_mac/pin_hos |
| CVE-2026-152161 | 10.0 | n/a | A vulnerability was found in Netis NC63 3.0.0.3327. This affects the function tools_set of the file /bin/netis.cgi of the component Ping Traceroute Diagnostic Tool. Performing a manipulation of the ar |
| CVE-2026-152163 | 10.0 | n/a | A vulnerability was identified in D-Link DIR-629 1.03.B01. This issue affects the function ssdpcgi_main of the file /htdocs/cgibin of the component UPnP SSDP Service. The manipulation of the argument  |
| CVE-2026-152164 | 10.0 | n/a | A security flaw has been discovered in D-Link AQUILA PRO AI M60 1.20.B02/1.87.01. Impacted is an unknown function of the file /usr/bin/httpd of the component flupl Module Upload Handler. The manipulat |
| CVE-2026-152979 | 10.0 | n/a | mcp-atlassian from 0.22.0 before 0.23.1 contains an authentication bypass vulnerability that allows unauthenticated attackers to execute tools because UserTokenMiddleware never matches the /sse and /m |
| CVE-2026-153349 | 10.0 | n/a | A security vulnerability has been detected in Tenda AC6 15.03.05.16. Affected by this issue is some unknown functionality of the file /goform/fast_setting_internet_set of the component httpd. Such man |
| CVE-2026-151616 | 9.9 | 0.7% | A vulnerability has been found in D-Link DIR-651 1.10NA B02. Affected is the function callback_ccp_get_set of the file /get_set.ccp of the component ncc. Such manipulation of the argument loginInfo_Pa |
| CVE-2026-152603 | 9.9 | n/a | A vulnerability was detected in D-Link DIR-629 1.03.B01_CN. This issue affects the function pigwidgeoncgi_main of the file /htdocs/webinc/wand.php of the component WAND Protocol Handler. The manipulat |
| CVE-2026-152697 | 9.9 | n/a | A privilege escalation flaw was found in the Compliance Operator. A user with permission to create or modify certain Compliance Operator custom resources in a namespace watched by the operator can cau |
| CVE-2026-127430 | 9.9 | n/a | Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127470 | 9.9 | n/a | Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127506 | 9.9 | n/a | Vulnerability in the Oracle Text component of Oracle Database Server.  Supported versions that are affected are 19.3-19.33,   21.3-21.24 and   23.4.0-23.26.4. Easily exploitable vulnerability allows l |
| CVE-2026-127583 | 9.9 | n/a | Vulnerability in the Oracle Hyperion Calculation Manager product of Oracle Hyperion (component: Rules).   The supported version that is affected is 11.2.26. Easily exploitable vulnerability allows low |
| CVE-2026-151994 | 9.8 | n/a | A vulnerability was detected in D-Link AQUILA PRO AI M32 1.03.01/1.10B02. This issue affects some unknown processing of the file /usr/bin/httpd of the component flupl Upload Handler. Performing a mani |
| CVE-2026-112349 | 9.8 | n/a | Imperial College London WACC Reference Compiler, as deployed prior to the December 2026 sandboxing of emulated programs, runs user-submitted programs in the Emulate output mode of its /compile/plain H |
| CVE-2026-143980 | 9.8 | n/a | MistServer before 3.13.1 contains a server-side request forgery vulnerability in the RTMP output handler that allows unauthenticated viewers to make the server issue HEAD and GET requests to attacker- |
| CVE-2023-54427 | 9.8 | n/a | One-api through 0.6.11-preview.7 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to log in as root because CreateRootAccountIfNeed() sets the fixed pas |
| CVE-2026-135648 | 9.8 | n/a | The User Frontend – Membership, User Registration, User Profile, User Directory & Content Restriction with Frontend Post Submission plugin for WordPress is vulnerable to Privilege Escalation via Accou |
| CVE-2026-145201 | 9.8 | n/a | The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 1.2.24 via the getTemplate function. This is due to miss |
| CVE-2026-141463 | 9.8 | n/a | The LocalFonts plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 2.0.1 via the lgfl_process_google_font function. This is due to substring-only URL vali |
| CVE-2026-125284 | 9.8 | n/a | The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 1.2.23 via the upload function. This is due to missing e |
| CVE-2026-133427 | 9.8 | n/a | The WP Steam Auth plugin for WordPress is vulnerable to Authentication Bypass in all versions up to, and including, 0.6.4. This is due to the plugin's OpenID login callback trusting any OpenID provide |
| CVE-2026-121566 | 9.8 | n/a | The Gravity Forms plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.2.2 via the copy_post_image function. This is due to insufficient authorization an |
| CVE-2026-137554 | 9.8 | n/a | The dynamic-certificate backend does not perform authorization checks on LDAP operations that modify the server's NSS certificate trust store, allowing an unauthenticated network client to insert an u |
| CVE-2026-127434 | 9.6 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Eas |
| CVE-2026-152952 | 9.6 | n/a | mcp-atlassian before 0.24.1 contains a path injection and SSRF vulnerability that allows tool callers to make authenticated requests by supplying an unvalidated attachment_id to confluence_download_at |
| CVE-2026-152638 | 9.1 | n/a | EDM115 unzip-bot before 7.4.1 contains a path traversal vulnerability in the thumbrename rename callback that lets Telegram users move files outside their download directory. Attackers can reply with  |
| CVE-2026-127457 | 9.1 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID Replication Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exp |
| CVE-2026-127505 | 9.1 | n/a | Vulnerability in the Oracle Autonomous Database Serverless product of Oracle Autonomous Database Serverless  (component: ADBS Docker Image).  Supported versions that are affected are 26.9.4.1-26ai and |
| CVE-2026-127436 | 9.0 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easil |
| CVE-2026-127581 | 9.0 | n/a | Vulnerability in the Oracle Hospitality OPERA 5 Property Services product of Oracle Hospitality Applications (component: Opera Servlet).  Supported versions that are affected are 5.6.27.0-5.6.27.9 and |
| CVE-2026-114922 | 8.8 | n/a | Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: WebSphere AS Plug-in).   The supported version that is affected is 24.1.1.0.0. Easil |
| CVE-2026-114936 | 8.8 | n/a | Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: JBoss EAP Plug-in).   The supported version that is affected is 24.1.1.0.0. Easily e |
| CVE-2026-127437 | 8.8 | n/a | Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Enterprise Scheduling System).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploi |
| CVE-2026-127442 | 8.8 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Eas |
| CVE-2026-127445 | 8.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127450 | 8.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127452 | 8.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127453 | 8.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127455 | 8.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127456 | 8.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127460 | 8.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127471 | 8.8 | n/a | Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: Apache Tomcat Plug-in).   The supported version that is affected is 24.1.1.0.0. Easi |
| CVE-2026-127484 | 8.8 | n/a | Vulnerability in the Enterprise Manager for Fusion Middleware product of Oracle Enterprise Manager (component: Weblogic Discovery).  Supported versions that are affected are 13.5 and  24.1. Easily exp |
| CVE-2026-127513 | 8.8 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: Load Testing for Web Apps).   The supported version that is affected is 13.3.0.1. Easily exploita |
| CVE-2026-127525 | 8.8 | n/a | Vulnerability in the Oracle Field Service product of Oracle E-Business Suite (component: HTML Dispatch Center).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerabili |
| CVE-2026-127534 | 8.8 | n/a | Vulnerability in the Oracle Application Object Library product of Oracle E-Business Suite (component: AOL function/data security).  Supported versions that are affected are 12.2.3-12.2.15. Easily expl |
| CVE-2026-127540 | 8.8 | n/a | Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploita |
| CVE-2026-127543 | 8.8 | n/a | Vulnerability in the Oracle Report Manager product of Oracle E-Business Suite (component: Security).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability allows l |
| CVE-2026-127582 | 8.8 | n/a | Vulnerability in the Oracle Hyperion Financial Data Quality Management, Enterprise Edition product of Oracle Hyperion (component: Security).   The supported version that is affected is 11.2.27. Easily |
| CVE-2026-133408 | 8.8 | n/a | The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 2 |
| CVE-2026-153348 | 8.8 | n/a | A weakness has been identified in D-Link DIR-820LW 2.03.B01. Affected by this vulnerability is an unknown functionality of the component HNAP. This manipulation causes stack-based buffer overflow. The |
| CVE-2026-127520 | 8.7 | n/a | Vulnerability in the Document Management and Collaboration product of Oracle E-Business Suite (component: Attachments).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vul |
| CVE-2026-127432 | 8.6 | n/a | Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127435 | 8.6 | n/a | Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerabil |
| CVE-2026-127521 | 8.6 | n/a | Vulnerability in the Oracle Customer Support product of Oracle E-Business Suite (component: Update Service Request).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulner |
| CVE-2026-152628 | 8.5 | n/a | Pangolin before 1.27.2 contains a server-side request forgery vulnerability that allows organization administrators to expose internal listeners through Traefik by creating local sites. Attackers can  |
| CVE-2026-127443 | 8.5 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow (11g+)).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0 |
| CVE-2026-127458 | 8.5 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to expl |
| CVE-2026-127536 | 8.5 | n/a | Vulnerability in the Oracle CRM Technical Foundation product of Oracle E-Business Suite (component: Application Framework).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable |
| CVE-2026-151698 | 8.5 | n/a | Source review identified potential SCC privilege escalation through Tekton Operator's NamespaceSync behavior on legacy configuration. If TektonConfig lacks its OpenShift SCC settings, a tenant-control |
| CVE-2026-151570 | 8.3 | 1.2% | A vulnerability was found in Linksys WRT320N 1.0.05.002. This affects an unknown part of the file /tmUnblock.cgi of the component httpd. The manipulation results in missing authorization. It is possib |
| CVE-2026-127449 | 8.2 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127459 | 8.2 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: ODSM Web Console).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitab |
| CVE-2026-127482 | 8.2 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easil |
| CVE-2026-127529 | 8.2 | n/a | Vulnerability in the Oracle Customer Care product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerabilit |
| CVE-2026-127573 | 8.2 | n/a | Vulnerability in the Oracle VM VirtualBox product of Oracle Virtualization (component: Core).   The supported version that is affected is 7.2.22. Easily exploitable vulnerability allows high privilege |
| CVE-2026-152637 | 8.1 | n/a | GoDoxy 0.35.2 before 0.35.3 contains an authentication bypass by spoofing vulnerability in the ForwardAuth middleware that allows attackers to pass forged identity headers upstream. Attackers can send |
| CVE-2026-127440 | 8.1 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easil |
| CVE-2026-127446 | 8.1 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to expl |
| CVE-2026-127462 | 8.1 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to expl |
| CVE-2026-127469 | 8.1 | n/a | Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127492 | 8.1 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security).  Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and  |
| CVE-2026-127514 | 8.1 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Difficult to exploit vulnerabi |
| CVE-2026-127523 | 8.1 | n/a | Vulnerability in the Oracle Teleservice product of Oracle E-Business Suite (component: Rel Only - Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vul |
| CVE-2026-127533 | 8.1 | n/a | Vulnerability in the Oracle Universal Work Queue product of Oracle E-Business Suite (component: Work Provider Site Level Administration).  Supported versions that are affected are 12.2.3-12.2.15. Easi |
| CVE-2026-127556 | 8.1 | n/a | Vulnerability in the Siebel CRM Deployment product of Oracle Siebel CRM (component: Siebel Management Console).  Supported versions that are affected are 17.0-26.10. Easily exploitable vulnerability a |
| CVE-2026-127580 | 8.1 | n/a | Vulnerability in the Oracle Hospitality OPERA 5 Property Services product of Oracle Hospitality Applications (component: Opera).  Supported versions that are affected are 5.6.27.0-5.6.27.9 and  5.6.28 |
| CVE-2026-152975 | 8.1 | n/a | mcp-atlassian before 0.24.1 contains an authorization bypass vulnerability that allows restricted users to escape JIRA_PROJECTS_FILTER and CONFLUENCE_SPACES_FILTER because only search and Jira get_iss |
| CVE-2026-126719 | 8.1 | n/a | The Quentn WP plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 1.2.16. The `quentn_reset_password()` function, regist |
| CVE-2026-3127 | 8.0 | n/a | A flaw was found in realmd. A network attacker can exploit this vulnerability by impersonating an Active Directory (AD) Domain Controller during the realm discovery and domain join process of Linux ma |
| CVE-2026-127433 | 7.9 | n/a | Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Difficult to ex |
| CVE-2026-151718 | 7.8 | n/a | A flaw was found in Evince. The DVI backend’s TFM/OFM, GF, VF, and PK font parsers mishandle attacker-controlled lengths from font files, causing out-of-bounds writes. Opening a crafted DVI document t |
| CVE-2026-152869 | 7.8 | n/a | Logseq through 2.0.4 contains an OS command injection vulnerability in its CLI on Windows that allows attackers to execute commands by supplying a malicious ./logseq/cli.edn. Attackers can place an oa |
| CVE-2026-115045 | 7.8 | n/a | Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: Apache Tomcat Plug-in).   The supported version that is affected is 24.1.1.0.0. Easi |
| CVE-2026-127495 | 7.8 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security).  Supported versions that are affected are 8.2.0.0.0 and  26.01.0.0.0 |
| CVE-2026-127501 | 7.8 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Actions).  Supported versions that are affected are 8.2.0.0.0 and  26.01.0.0.0. E |
| CVE-2026-127515 | 7.8 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Easily exploitable vulnerabili |
| CVE-2026-127516 | 7.8 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Easily exploitable vulnerabili |
| CVE-2026-71516 | 7.8 | n/a | minizip-ng 4.2.2 contains a heap-based buffer overflow in mz_path_is_symlink_target_safe() in mz_os.c that allows an attacker who supplies a crafted ZIP archive to write attacker-controlled data past  |
| CVE-2026-152213 | 7.7 | n/a | Source review identified potential event interception in Kogito Serverless Operator. Tenant-supplied Knative broker namespace references can cause the controller to create Triggers in another namespac |
| CVE-2026-127532 | 7.7 | n/a | Vulnerability in the Oracle Email Center product of Oracle E-Business Suite (component: Message Component).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability a |
| CVE-2026-127539 | 7.7 | n/a | Vulnerability in the Oracle Application Object Library product of Oracle E-Business Suite (component: Core).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability  |
| CVE-2026-152633 | 7.5 | n/a | aioquic before 1.8.0 contains an uncontrolled resource allocation vulnerability in H3Connection._decode_headers() that allows unauthenticated remote peers to exhaust process memory by sending amplifie |
| CVE-2026-147410 | 7.5 | n/a | The kqueue transport in Netty fails to handle a TCP connection that the client resets before the server accepts it. On macOS, `setsockopt` on an already-reset socket fails with `EINVAL`. The `KQueueSo |
| CVE-2026-152867 | 7.5 | n/a | Dompdf through 3.1.6 contains a path traversal vulnerability in Dompdf::loadHtmlFile() that allows attackers to bypass chroot and file extension checks by supplying a file:// URI. When the instance ha |
| CVE-2026-115121 | 7.5 | n/a | Vulnerability in the Helidon product of Oracle Fusion Middleware (component: helidon-webserver-static-content).  Supported versions that are affected are 3.0.0-3.2.23, 4.0.0-4.5.7 and 27.0.0-27.0.2. E |
| CVE-2026-127467 | 7.5 | n/a | Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127489 | 7.5 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Server).   The supported version that is affected is 26.01.0.0.0. Easily exploita |
| CVE-2026-127510 | 7.5 | n/a | Vulnerability in the Oracle Financial Services Enterprise Case Management product of Oracle Financial Services Applications (component: Web UI).   The supported version that is affected is 8.1.2.10. E |
| CVE-2026-127511 | 7.5 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Server).  Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and  26. |
| CVE-2026-127517 | 7.5 | n/a | Vulnerability in the Oracle Commerce Guided Search / Oracle Commerce Experience Manager product of Oracle Commerce (component: Experience Manager).   The supported version that is affected is 11.4.0.  |
| CVE-2026-127527 | 7.5 | n/a | Vulnerability in the Oracle Partner Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to exploit vulne |
| CVE-2026-127530 | 7.5 | n/a | Vulnerability in the Oracle SDP Number Portability product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to exploit v |
| CVE-2026-127572 | 7.5 | n/a | Vulnerability in the Oracle VM VirtualBox product of Oracle Virtualization (component: Core).   The supported version that is affected is 7.2.22. Easily exploitable vulnerability allows unauthenticate |
| CVE-2026-152945 | 7.5 | n/a | mcp-atlassian before 0.24.5 contains a denial of service vulnerability that allows remote callers to stall HTTP transport servers by triggering blocking Jira and Confluence calls on the event loop. At |
| CVE-2026-152946 | 7.5 | n/a | mcp-atlassian before 0.24.5 contains a DNS rebinding vulnerability that allows malicious web pages to use the operator's Atlassian credentials because HTTP transports skip Host and Origin header check |
| CVE-2026-152949 | 7.5 | n/a | mcp-atlassian before 0.24.5 contains a path traversal vulnerability because several tools insert caller-supplied IDs into Atlassian API request paths without restricting them to one path segment, bypa |
| CVE-2026-152962 | 7.5 | n/a | mcp-atlassian before 0.24.1 contains a credential disclosure vulnerability in its Jira and Confluence attachment download functions, which reuse the authenticated Atlassian session for absolute off-or |
| CVE-2026-152967 | 7.5 | n/a | mcp-atlassian from 0.22.0 before 0.24.0 contains an information disclosure vulnerability in jira_add_comment that silently posts Jira Service Management internal notes as customer-visible comments. Co |
| CVE-2026-152968 | 7.5 | n/a | mcp-atlassian from 0.22.0 before 0.24.1 contains a missing path restriction in the ConfluenceFetcher download_attachment() and download_content_attachments() methods, which rely only on validate_safe_ |
| CVE-2026-151959 | 7.5 | n/a | The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to generic SQL Injection via the 'import_args[id_employee]' parameter in all versions up to, and including, 1.2.24 due  |
| CVE-2026-153402 | 7.5 | n/a | A flaw has been found in TOTOLINK EX200 5.2.3c.7200_B20190524. The impacted element is the function Form_Login of the file /bin/lighttpd of the component Management Service. This manipulation of the a |
| CVE-2026-147407 | 7.4 | n/a | Netty's PEM certificate loading does not honor the trust settings in OpenSSL `TRUSTED CERTIFICATE` blocks. `PemReader` accepts any block whose label contains `CERTIFICATE` and Base64-decodes it into o |
| CVE-2026-152871 | 7.4 | n/a | python3-saml through 1.16.0 contains a metadata signature wrapping vulnerability in OneLogin_Saml2_Utils.validate_metadata_sign() that fails to verify the signature Reference URI targets the trusted r |
| CVE-2026-127512 | 7.4 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: Load Testing for Web Apps).   The supported version that is affected is 13.3.0.1. Difficult to ex |
| CVE-2026-152981 | 7.4 | n/a | libEtPan through 2.0.1 contains an improper certificate validation vulnerability in mailstream_openssl.c that fails to verify server hostnames and skips certificate verification unless mailstream_ssl_ |
| CVE-2026-152982 | 7.4 | n/a | libEtPan through 2.0.1 contains an improper certificate validation vulnerability in the GnuTLS backend that accepts any server certificate because ssl_data_new() performs gnutls_handshake() without ve |
| CVE-2026-151457 | 7.3 | 0.5% | A security vulnerability has been detected in Venipa ytmdesktop2 up to 1.9.1. Affected is the function startApiServer of the file apps/ytmdesktop2/src/main/api/server.ts of the component Local API Ser |
| CVE-2026-151557 | 7.3 | 2.6% | A vulnerability was detected in AllskyTeam Allsky up to 2026.10.01_01. Affected by this issue is the function DisplayAllskyConfig of the file html/includes/allskySettings.php of the component WebUI. T |
| CVE-2026-151558 | 7.3 | 2.6% | A flaw has been found in AllskyTeam Allsky up to 2026.10.01_01. This affects the function initialize_variables of the file html/includes/functions.php of the component WebUI. This manipulation of the  |
| CVE-2026-152635 | 7.3 | n/a | Schmitech ORBIT before 2.23.2 contains a missing authentication vulnerability in the /ws/voice/{adapter_name} WebSocket endpoint that allows unauthenticated attackers to open voice sessions without an |
| CVE-2026-153093 | 7.3 | n/a | A vulnerability was determined in baiwumm vue3-admin up to 1.2.6. This impacts the function validate of the file server/.env of the component Jwt Authentication Module. Executing a manipulation of the |
| CVE-2026-153334 | 7.3 | n/a | A vulnerability has been found in itsourcecode Restaurant Management System 1.0. This affects an unknown function of the file admin/reservation_view.php of the component Admin Panel. The manipulation  |
| CVE-2026-153335 | 7.3 | n/a | A vulnerability was found in itsourcecode Restaurant Management System 1.0. This impacts an unknown function of the file admin/team_member_update.php of the component Admin Panel. The manipulation of  |
| CVE-2026-153337 | 7.3 | n/a | A vulnerability was identified in itsourcecode Laundry Management System 1.0. Affected by this vulnerability is an unknown functionality of the file manage_user.php. Such manipulation of the argument  |
| CVE-2026-153338 | 7.3 | n/a | A security flaw has been discovered in TommyLemon APIAuto up to a61946f6e1121565261c9536fe1c9914b438a225. Affected by this issue is some unknown functionality of the file js/server.js of the component |
| CVE-2026-153344 | 7.3 | n/a | A vulnerability was found in code-projects Hospital Management System 1.0. The impacted element is an unknown function of the file login.php of the component Login Handler. Performing a manipulation r |
| CVE-2026-153347 | 7.3 | n/a | A security flaw has been discovered in TOTOLINK EX200 5.2.3c.7200_B20190524. Affected is an unknown function of the file cstecgi.cgi. The manipulation of the argument topicurl results in server-side r |
| CVE-2026-152636 | 7.2 | n/a | Schmitech ORBIT through 2.23.2 contains a privilege escalation vulnerability that allows authenticated non-admin operator users to execute commands on the server host. Operators can register a stdio M |
| CVE-2026-127461 | 7.2 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127524 | 7.2 | n/a | Vulnerability in the Oracle Manufacturing Operations Center product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploi |
| CVE-2026-127528 | 7.2 | n/a | Vulnerability in the Oracle Lease and Finance Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitab |
| CVE-2026-127531 | 7.2 | n/a | Vulnerability in the Oracle SDP Number Portability product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vul |
| CVE-2026-127541 | 7.2 | n/a | Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploita |
| CVE-2026-127542 | 7.2 | n/a | Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploita |
| CVE-2026-127544 | 7.2 | n/a | Vulnerability in the Oracle Lease and Finance Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitab |
| CVE-2026-152966 | 7.2 | n/a | mcp-atlassian from 0.22.0 before 0.24.1, when run with the streamable-http or sse transport, contains a server-side request forgery and authentication bypass because UserTokenMiddleware treats any non |
| CVE-2026-133331 | 7.2 | n/a | The FunnelKit Payment Gateway for Stripe WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'error[message]' parameter in all versions up to, and including, 1.17.0 d |
| CVE-2026-136595 | 7.2 | n/a | The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'mapped email field (e.g. your-email)' parameter in all ver |
| CVE-2026-142484 | 7.2 | n/a | The GPTranslate – Multilingual AI Translation Agent for WordPress: Translate Your Site with AI plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'translations' parameter in all |
| CVE-2026-145549 | 7.2 | n/a | The Event Tickets Manager for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via event ticket fields (any wps_etmfw_* parameter accepted by wps_etmfw_cart_item_data) in  |
| CVE-2026-146672 | 7.2 | n/a | The WebToffee eCommerce Marketing Automation – Email marketing, Popups, Email customizer plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name' paramete |
| CVE-2026-151961 | 7.2 | n/a | The CodeColorer plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 0.12.1 due to insufficient input sanitization and ou |
| CVE-2026-137055 | 7.2 | n/a | The FundEngine – Donation and Crowdfunding Platform plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'xs_donate_data_submit[additonal][receipt_note] (and any additonal key)' p |
| CVE-2026-144219 | 7.2 | n/a | The Ultimate Gift Cards for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wps_wgm_message' parameter in all versions up to, and including, 3.2.14 due to insuff |
| CVE-2026-151679 | 7.2 | n/a | The CryptX plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (css_class attribute of [cryptx] inside comment body)' parameter in all versions up to, and including, 4.2 |
| CVE-2026-151749 | 7.2 | n/a | The rtMedia for WordPress, BuddyPress and bbPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'context_id' parameter in all versions up to, and including, 4.7.19 due to i |
| CVE-2026-136603 | 7.2 | n/a | The WP First Letter Avatar plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'name' parameter in all versions up to, and including, 2.2.8 due to insufficient input sanitization |
| CVE-2026-145206 | 7.2 | n/a | The VikBooking Hotel Booking Engine & PMS plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'vbf<phone_field_id> (default vbf5)' parameter in all versions up to, and including, |
| CVE-2026-137139 | 7.2 | n/a | The Event Tickets with Ticket Scanner plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'sasoEventtickets_seat_selection' parameter in all versions up to, and including, 3.4.2  |
| CVE-2026-132599 | 7.2 | n/a | The Avada theme for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting in versions up to, and including, 7.17 via the legacy Flickr widget (class-fusion-widget-flickr.php). The widget em |
| CVE-2026-93397 | 7.2 | n/a | The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'gender' parameter in all versions up to, and including, 5.1.17 due  |
| CVE-2026-151566 | 7.1 | 1.5% | A weakness has been identified in e-m-b-a emba up to 2.0.5-ice-edt. This affects the function radare_decompilation of the file modules/S15_radare_decompile_checks.sh of the component S15 Radare2 Decom |
| CVE-2026-152644 | 7.1 | n/a | Contao 4.0.0 before 5.3.56, 5.4.0 before 5.7.19, and 6.0.0 before 6.0.9 contains an incorrect authorization vulnerability in the contao/core-bundle file source editor that allows back end users to acc |
| CVE-2026-127441 | 7.1 | n/a | Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerabil |
| CVE-2026-127444 | 7.1 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Eas |
| CVE-2026-127508 | 7.1 | n/a | Vulnerability in the XML Database component of Oracle Database Server.  Supported versions that are affected are 23.4.0-23.26.4. Easily exploitable vulnerability allows low privileged attacker having  |
| CVE-2026-127537 | 7.1 | n/a | Vulnerability in the Oracle Common Applications Calendar product of Oracle E-Business Suite (component: Applications Calendar).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to e |
| CVE-2026-127551 | 7.1 | n/a | Vulnerability in the PeopleSoft Enterprise PeopleTools product of Oracle PeopleSoft (component: Ren Server).  Supported versions that are affected are 8.61-8.63. Easily exploitable vulnerability allow |
| CVE-2026-152963 | 7.1 | n/a | mcp-atlassian from 0.22.1 before 0.24.1 contains a server-side request forgery vulnerability in SsrfPinningAdapter that trusts caller-supplied hostnames from X-Atlassian-Jira-Url or X-Atlassian-Conflu |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-355c-22x5-9f3m | CVE-2026-93397 | high | The UserPro - Community and User Profile WordPress Plugin plugin for WordPress is vulnerable to... |
| GHSA-xxw7-8828-rj97 | CVE-2026-153402 | high | A flaw has been found in TOTOLINK EX200 5.2.3c.7200_B20190524. The impacted element is the... |
| GHSA-58rf-w25v-8r85 | CVE-2026-153401 | low | A vulnerability was detected in oritera Cairn 0.1.0/0.2.0/0.2.1. The affected element is an... |
| GHSA-38hc-5h4h-m5jg | CVE-2026-147527 | low | Origin validation error in Apache Wicket.

org.apache.wicket.protocol.http... |
| GHSA-mm67-jq8v-wqhh | CVE-2026-138045 | medium | An Improper Certificate Validation vulnerability in the ECS communication client (epagngd) of... |
| GHSA-hjf8-q2qr-45xc | CVE-2026-138044 | medium | A Missing Authorization vulnerability in the auctl audit configuration helper of Bitdefender... |
| GHSA-qmcj-q8v9-x26c | CVE-2026-132606 | low | The Avada | Website Builder For WordPress & WooCommerce theme for WordPress is vulnerable to... |
| GHSA-988p-mrq3-rhq5 | CVE-2026-132599 | high | The Avada theme for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting in versions... |
| GHSA-974v-pmv8-g7jq | CVE-2026-107974 | low | The L3 support web interface tool on the BigFix OSD Bare Metal Server in HCL BigFix OS Deployment... |
| GHSA-jx8h-vw64-fv88 | CVE-2026-124849 | critical | Trusted Firmware-M (TF-M) contains an incorrect Image Signal Processor (ISP) security... |
| GHSA-m686-wr4w-8vjh | CVE-2026-138043 | low | A Race Condition Enabling Link Following vulnerability in the crash submission component ... |
| GHSA-fvjf-hmxr-4fg5 | CVE-2026-107971 | medium | The L3 support web interface tool on the BigFix OSD Bare Metal Server in HCL BigFix OS Deployment... |
| GHSA-jj27-9hhf-pcc9 | CVE-2026-107970 | medium | The L3 support web interface tool on the BigFix OSD Bare Metal Server in HCL BigFix OS Deployment... |
| GHSA-q9c7-v7q2-qm55 | CVE-2026-107972 | medium | The L3 support web interface tool on the BigFix OSD Bare Metal Server in HCL BigFix OS Deployment... |
| GHSA-277x-p8jh-qmpq | CVE-2026-107973 | medium | The L3 support web interface tool on the BigFix OSD Bare Metal Server in HCL BigFix OS Deployment... |
| GHSA-5wjp-x49j-695x | CVE-2026-77712 | high | In Eclipse Grizzly versions before 4.1.0, and 5.x versions before 5.0.3, the HTTP/2... |
| GHSA-m8w5-hvpc-942c | CVE-2026-95505 | critical | Use of Hard-coded Credentials vulnerability in ABB WelcomeIP (China).

This issue affects... |
| GHSA-xg5f-gr7v-g6pv | CVE-2026-67164 | medium | HCL BigFix Remote Control Server, Web Session Manager and Web Controller (versions 10.1.0.0630... |
| GHSA-rxpm-g4rh-w3vg | CVE-2026-95506 | high | Cleartext Storage of Sensitive Information vulnerability in ABB WelcomeIP (China).

This issue... |
| GHSA-28xx-qg39-x9p9 | CVE-2026-67136 | high | HCL BigFix Remote Control Server (versions 10.1.0.0630 and lower) is affected by a Missing... |
| GHSA-r875-rw54-g29h | CVE-2026-56486 | low | HCL BigFix Remote Control Server (versions 10.1.0.0630 and lower) is affected by a Path-Relative... |
| GHSA-2x9x-c4qc-qrj6 | CVE-2026-153347 | medium | A security flaw has been discovered in TOTOLINK EX200 5.2.3c.7200_B20190524. Affected is an... |
| GHSA-f66p-rp9v-h26j | CVE-2026-153349 | critical | A security vulnerability has been detected in Tenda AC6 15.03.05.16. Affected by this issue is... |
| GHSA-v8f6-qp5p-pm3w | CVE-2026-153348 | high | A weakness has been identified in D-Link DIR-820LW 2.03.B01. Affected by this vulnerability is an... |
| GHSA-x639-5x93-7v7g | CVE-2026-152660 | medium | A flaw was found in pki-core. The Key Recovery Authority (KRA) key-recovery retrieval endpoint... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| rt******ie.ru | Gorgona |  | 2026-12-16T08:22:17.723616+00:00 |
| cc*****l.com | everstake |  | 2026-12-16T07:35:27.675094+00:00 |
| Aereo Leste | rhysida | BR | 2026-12-16T07:14:23.747108+00:00 |
| C.R. Laurence Co., Inc. | Vortex | US | 2026-12-16T07:01:24.759967+00:00 |
| Wi____ L__ F___ | Sub-Rosa |  | 2026-12-16T04:26:06.676558+00:00 |
| Vanda Pharmaceuticals | Vortex | US | 2026-12-16T03:01:12.372541+00:00 |
| ClinChoice Inc | Vortex | US | 2026-12-16T03:00:37.718423+00:00 |
| Veracyte, Inc. | Vortex | US | 2026-12-16T03:00:00.675009+00:00 |
| BioMarin | Vortex | US | 2026-12-16T02:59:25.439440+00:00 |
| Lincoln Gustafson & Cercos | Wallstreet | US | 2026-12-16T03:01:35.684066+00:00 |
| Grupo Prilux | Aoqin | ES | 2026-12-16T00:20:41.198099+00:00 |
| Inspiria, Inc. | aurora |  | 2026-12-16T09:37:41.634071+00:00 |
| Hoglund & Mrozik, P.L.L.C. | aurora | US | 2026-12-16T09:37:01.520095+00:00 |
| BirdDog Media | Spirals |  | 2026-12-15T21:25:32.314909+00:00 |
| megapalacehotel.com | Gorgona | MX | 2026-12-15T21:21:42.293135+00:00 |
| Assured Storm Protection | play | US | 2026-12-15T20:54:09.027827+00:00 |
| Nuso | play | CL | 2026-12-15T20:53:35.280910+00:00 |
| Western Water | play | GB | 2026-12-15T20:53:01.434485+00:00 |
| A la mode | play | US | 2026-12-15T20:52:26.946141+00:00 |
| liveops.com | BrainCipher | US | 2026-12-15T19:27:43.245359+00:00 |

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
| 193.47.62.152 | 12 |
| 64.62.197.107 | 10 |
| 85.217.149.43 | 10 |
| 193.47.62.149 | 10 |
| 193.47.62.153 | 10 |
| 85.217.140.36 | 9 |
| 85.217.149.30 | 9 |
| 85.217.149.61 | 9 |
| 85.217.149.72 | 9 |
| 167.94.146.58 | 9 |
| 193.24.211.213 | 9 |
| 193.47.62.148 | 9 |
| 18.218.118.203 | 8 |
| 35.206.163.251 | 8 |
| 35.210.4.255 | 8 |
| 35.210.71.149 | 8 |
| 35.210.93.49 | 8 |
| 35.210.178.114 | 8 |
| 35.210.208.132 | 8 |
| 35.222.117.243 | 8 |

### OpenPhish (live phishing URLs)
- https://neew-recoovery.id-id.net/P4
- https://neew-recoovery.id-id.net/P4/Proses1.php
- https://neew-recoovery.id-id.net/P4/Proses2.php
- https://neew-recoovery.id-id.net/P4/Cadangan.php
- https://neew-recoovery.id-id.net/P4/Done.php
- https://www.roblox.com.ss/users/8826134063/profile
- https://dorkari-velzuko-zermani.pages.dev/
- https://st-remservice.ru/apeasy
- https://dazkelo-velzari-cu12.pages.dev/
- https://mydpd.opzhm.help/track-ch
- http://17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5.atarimworker.dev/stores/page/8065B440-8FF1-4136-9D76-2252F86AE3F4
- https://realloginfacebook.blogspot.com/
- http://www.realloginfacebook.blogspot.com/
- http://api.sxmyvip.com/
- https://f005.backblazeb2.com/file/007473002/index.html
- https://046928845170-4307434-igtpvxu-lw2r1qzmwmm7-npvoyt1x4gn4.pages.dev/
- http://17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5.atarimworker.dev/stores/page/6CB84381-6174-4614-8296-D569DCC03BF8
- http://17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5.atarimworker.dev/Best-Sellers-Health-Household-Personal-Care-Products/zgbs/hpc/3777891/ref=zg_bs_nav_hpc_1_120225718011
- https://security-server-stat-l4xl.bolt.host/
- https://www.shopee1184.blogspot.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 4.7 | https://qrcodeveloper.com/code/kSCqHwCg9KR_6ZeJ?shem=aimgspe,i3ppal, |
| 6.2 | https://allegro.virtual643.sbs/ |
| 8 | http://allegro.towngriffin.sbs/f5k6yjex4on6w7 |
| 6.7 | https://allegrolokalne.sm6102.cc/ |
| 7.3 | https://udheyt.1u2hjhwh.bond/ez3Br |
| 8.2 | http://allegrolokainie.thor-487.sbs/5y4gs9sk7j |
| 8.2 | http://allegrolokainie.thor-487.sbs/ |
| 6.8 | http://allegro.push308.sbs/ |
| 6.8 | http://allegro.push308.sbs/kdp1f69ig |
| 8.3 | http://swatantradisha.com/xxx/xfinity/ |
| 8.2 | http://allegrolokalnie.266541zr.top/oferta/id-onmp8sv-depilator-philips-lumea-9900-bri977-nowy-z-gwarancja |
| 6.3 | https://cotizadorautofinanciado-production.up.railway.app/ |
| 7.3 | https://myverif01.com/5tynbei |
| 7.3 | https://maddyseaproom.com/ |
| 7.3 | https://myverif04.com/5tynbei |
| 4.8 | http://videofx.ru/administrator/fred/patrick// |
| 4.5 | http://videofx.ru/administrator/fred/patrick/ |
| 7.3 | https://lvdgksb.cfd/auth/#/index |
| 8.3 | http://allegro.snappyfalcon454.sbs/ |
| 7.3 | https://myverif03.com/5tynbei |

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
- 1.12.241.98
- 1.14.60.125
- 1.179.247.18
- 1.194.219.250
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.226.84.248
- 1.234.27.159
- 1.235.183.146
- 1.235.192.214
- 1.241.234.39
- 1.247.245.61
- 1.250.67.114
- 1.250.67.190
- 1.26.90.14
- 1.27.251.252
- 1.52.153.196

### CINS Army (poorly-rated IPs)
- 1.12.241.98
- 1.13.79.252
- 1.14.3.170
- 1.14.97.198
- 1.193.57.92
- 1.193.63.125
- 1.193.63.32
- 1.193.63.41
- 1.20.186.221
- 1.204.35.143
- 1.221.38.205
- 1.221.65.174
- 1.233.158.9
- 1.24.16.10
- 1.24.16.100
- 1.24.16.102
- 1.24.16.103
- 1.24.16.107
- 1.24.16.108
- 1.24.16.113

## News (last ~36h, across outlets)
### The Hacker News
- [Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)
- [Rebuild the planet](https://thehackernews.com/2026/12/rebuild-planet.html)
- [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)
- [Hackers Exploit CVSS 10.0 SAP NetWeaver Flaw to Target Privileged Accounts](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html)
- [New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data](https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html)
- [24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html)
- [CISA Flags Critical VMware vCenter and ONLYOFFICE Flaws Exploited in Real-World Attacks](https://thehackernews.com/2026/12/cisa-flags-critical-vmware-vcenter-and.html)
- [Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html)
- [Flawed Signatures Let Researchers Recover 678 Bitcoin Taproot Private Keys That Held 103 BTC](https://thehackernews.com/2026/12/flawed-signatures-let-researchers.html)
- [Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses](https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html)
- [2026 Cyber Threat Trends No SOC Can Afford to Ignore in 2027](https://thehackernews.com/2026/12/2026-cyber-threat-trends-no-soc-can.html)
- [Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html)
- [Citizen Developer Security: Why Every Developer Needs Guardrails as the Credential Layer Expands](https://thehackernews.com/2026/12/citizen-developer-security-why-every.html)
- [Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers](https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html)
- [19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes](https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html)

### BleepingComputer
- [Webinar: How browser-based attacks bypass traditional security defenses](https://www.bleepingcomputer.com/news/security/webinar-how-browser-based-attacks-bypass-traditional-security-defenses/)
- [Microsoft fixes Windows Hello issues caused by December updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-windows-hello-issues-caused-by-december-updates/)
- [Allstate blames service disruptions on AI-driven cyberattacks](https://www.bleepingcomputer.com/news/security/allstate-blames-service-disruptions-on-ai-driven-cyberattacks/)
- [CISA: Ransomware gangs now exploiting VMware auth bypass flaw](https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/)
- [Insurance giant MetLife discloses breach of groups benefits portals](https://www.bleepingcomputer.com/news/security/insurance-giant-metlife-discloses-breach-of-groups-benefits-portals/)
- [Hackers breach Redsys payment gateway, 500,000 credit cards exposed](https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed/)
- [AI-powered attack hijacked DEUTZ SerDia updates to push infostealer](https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/)
- [Phishing kit hijacks 2,800 Microsoft 365 accounts in automated attacks](https://www.bleepingcomputer.com/news/security/phishing-kit-hijacks-2-800-microsoft-365-accounts-in-automated-attacks/)
- [Trend Micro discloses data breach after NemesIIS attacks](https://www.bleepingcomputer.com/news/security/trend-micro-discloses-data-breach-after-nemesiis-attacks/)
- [Cloud security: Credentials can be rotated, but trust can't](https://www.bleepingcomputer.com/news/security/cloud-security-credentials-can-be-rotated-but-trust-cant/)
- [Woolworths reports $180 million sales loss after cyberattacks](https://www.bleepingcomputer.com/news/security/woolworths-reports-180-million-sales-loss-after-cyberattacks/)
- [Microsoft warns of freezes, performance issues on PCs without TPM](https://www.bleepingcomputer.com/news/microsoft/microsoft-warns-of-performance-issues-after-november-windows-updates/)
- [Hackers automate NemesIIS exploitation with self-spreading malware](https://www.bleepingcomputer.com/news/security/hackers-automate-nemesiis-exploitation-with-self-spreading-malware/)
- [Microsoft pushes emergency hotpatch for Windows startup issues](https://www.bleepingcomputer.com/news/microsoft/microsoft-releases-out-of-band-hotpatch-to-fix-windows-startup-issues/)
- [Barnes & Noble discloses data breach exposing customer info](https://www.bleepingcomputer.com/news/security/barnes-and-noble-discloses-data-breach-exposing-customer-info/)

### Krebs on Security
- [AI Attack Tools are Making Margin Calls on Tech Debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/)

### Dark Reading
- [LG Probe Puts South Korea's Industrial Cyber Defenses Under Scrutiny](https://www.darkreading.com/cyberattacks-data-breaches/lg-probe-south-korea-industrial-cyber-defenses)
- [Kryptos Logic's Ties to Intellexa Reveals Scope of Spyware Ecosystem](https://www.darkreading.com/threat-intelligence/kryptos-logics-ties-intellexa-reveals-scope-spyware-ecosystem)
- [IBM Resets PQC Timeline, Moves Trust Roots Up](https://www.darkreading.com/cybersecurity-operations/ibm-resets-pqc-timeline-moves-trust-roots)
- [Agentic Attack on German Engine Diagnostics Rapidly Infects Supply Chain](https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain)
- ['SoftSeal' Flaw Let Hackers Spoof 100+ Brands via Microsoft 365](https://www.darkreading.com/perimeter/softseal-flaw-hackers-spoof-100-brands-microsoft-365)
- [Self-Spreading NemesIIS Worm Targeting Vulnerable Servers](https://www.darkreading.com/vulnerabilities-threats/self-spreading-nemesiis-worm-vulnerable-servers)

### SecurityWeek
- [Oracle Patches 797 Vulnerabilities With December 2026 CSPU](https://www.securityweek.com/oracle-patches-797-vulnerabilities-with-december-2026-cspu/)
- [$1 Billion Funding Round Lifts Cyera Valuation to $20 Billion](https://www.securityweek.com/1-billion-funding-round-lifts-cyera-valuation-to-20-billion/)
- [Trend Micro Hacked via NemesIIS Vulnerability](https://www.securityweek.com/trend-micro-hacked-via-nemesiis-vulnerability/)
- [Cyberattack Wave Hits US Insurers as MetLife, Athene, Allstate Disclose Incidents](https://www.securityweek.com/cyberattack-wave-hits-us-insurers-as-metlife-athene-allstate-come-forward/)
- [Max-Severity SAP NetWeaver Vulnerability Exploited in Attacks](https://www.securityweek.com/max-severity-sap-netweaver-vulnerability-exploited-in-attacks/)
- [Governors of Missouri and Virginia Announce Actions Over Cyberattacks on Unemployment Systems](https://www.securityweek.com/governors-of-missouri-and-virginia-announce-actions-over-cyberattacks-on-unemployment-systems/)
- [CISA Urges Immediate Patching of OnlyOffice Flaw Exploited as Zero-Day](https://www.securityweek.com/cisa-urges-immediate-patching-of-onlyoffice-flaw-exploited-as-zero-day/)
- [Critical VMware vCenter Flaw Exploited in AI-Assisted Attack](https://www.securityweek.com/critical-vmware-vcenter-flaw-exploited-in-ai-assisted-attack/)
- [Doppel Hits $1.25 Billion Valuation With $150 Million Series D Round](https://www.securityweek.com/doppel-hits-1-25-billion-valuation-with-150-million-series-d-round/)
- [Aurascape Raises $55 Million in Series B Funding](https://www.securityweek.com/aurascape-raises-55-million-in-series-b-funding/)

### The Record
- [Scottish health board warned twice before hackers stole two decades of patient data](https://therecord.media/nhs-cyberattack-scotland-ransomware)
- [Hackers target Israeli company with military ties in destructive cyberattack](https://therecord.media/hackers-target-israeli-company-with-military-ties-iran)
- [Microsoft confirms self-spreading worm is exploiting NemesIIS flaw](https://therecord.media/nemesiis-autohunt)
- [Japanese cybersecurity giant Trend Micro breached through Microsoft vulnerability](https://therecord.media/trend-micro-nemesiis-breach)
- [Chinese national charged for providing internet services to Myanmar scam compounds](https://therecord.media/myanmar-scam-centers-chinese-national-charged-internet-services)

### Infosecurity Magazine
- [UK Retailers Hit by Wave of Cyber Incidents Ahead of Christmas](https://www.infosecurity-magazine.com/news/retailers-cyber-incidents-christmas/)
- [Trend Micro Confirms Hack Via NemesIIS Exploit, Customer Data Leaked](https://www.infosecurity-magazine.com/news/trend-micro-hack-nemesiis/)
- [Nine in 10 Companies Report a Printer Compromise](https://www.infosecurity-magazine.com/news/nine-10-companies-report-printer/)
- [Crypto Attacks Triple to Hit $9bn in Losses](https://www.infosecurity-magazine.com/news/crypto-attacks-triple-to-hit-9bn/)
- [Pendlock Backdoor Waits for Attacker Sign-Off Before Deploying](https://www.infosecurity-magazine.com/news/pendlock-rust-backdoor-attacker/)
- [NemesIIS Attacks Escalate as Worm Hunts Vulnerable IIS Servers](https://www.infosecurity-magazine.com/news/nemesiis-worm-ransomware-iis/)
- [EU Sanctions Iranian Hacking Group Over Fridge Cyber-Attacks in France and Europe](https://www.infosecurity-magazine.com/news/eu-sanctions-iranian-fridge/)
- [Attackers Ramp Up Exploit Attempts of Legacy Vulnerabilities](https://www.infosecurity-magazine.com/news/attackers-exploit-legacy/)
- [G7 Issues New Advice to Boost SME Cybersecurity](https://www.infosecurity-magazine.com/news/g7-new-advice-boost-sme/)
- [Top Cryptographers Call for Loosening of AI Research Restrictions](https://www.infosecurity-magazine.com/news/top-cryptographers-call-loosening/)

### CyberScoop
- [An acquisition is an attack surface you paid for](https://cyberscoop.com/mergers-acquisitions-cybersecurity-due-diligence-inherited-risk-opinion/)
- [Financial regulators confident on bank security, mostly mum on technical details](https://fedscoop.com/ai-agents-banking-system-cybersecurity-risks-occ-fed-fdic/)
- [Justice, Treasury strike out at Southeast Asia scam compound abetters](https://cyberscoop.com/doj-treasury-sanctions-charges-southeast-asia-scam-compounds-laos-mobile/)

### Cisco Talos
- [Bridging PR and cyber research with Blake Thompson Heuer](https://blog.talosintelligence.com/bridging-pr-and-cyber-research-with-blake-thompson-heuer/)

### Unit 42 (Palo Alto)
- [Blockchain-Powered Malware: How 16 Open VSX Extensions Turned Ethereum into C2](https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/)

### Microsoft Security Blog
- [Microsoft named an Overall Leader in the KuppingerCole Analysts Leadership Compass AI-SPM 2026](https://www.microsoft.com/en-us/security/blog/2026/12/15/microsoft-named-an-overall-leader-in-the-kuppingercole-analysts-leadership-compass-ai-spm-2026/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Wednesday, December 16th, 2026 https://isc.sans.edu/podcastdetail/10220, (Wed, Dec 16th)](https://isc.sans.edu/diary/rss/33630)
- [Who Can Pull the Plug on December 24&#x3f;, (Wed, Dec 16th)](https://isc.sans.edu/diary/rss/33628)
- [Apple Patches December 2026, (Tue, Dec 15th)](https://isc.sans.edu/diary/rss/33626)

### Securelist (Kaspersky)
- [Pickle attacks: how threat actors use AI models and PyInstaller for stealthy code execution](https://securelist.com/python-pickle-exploitation/122317/)
- [Tracking Silver Fox in Belarus: from messenger phishing to ValleyRAT](https://securelist.com/tr/valleyrat-targets-belarus/122281/)

### CrowdStrike Blog
- [CrowdStrike Capabilities Aligned to the CISA Logging Reference Architecture](https://www.crowdstrike.com/en-us/blog/crowdstrike-cisa-logging-reference-architecture/)
- [How the Falcon Platform Defends Against CVE-2026-142748 (NemesIIS)](https://www.crowdstrike.com/en-us/blog/crowdstrike-falcon-platform-defends-against-nemesiis/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)
- [CrowdStrike Advances Open Standards for AI Agent Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-advances-open-standards-ai-agent-security/)
- [December 2026 Patch Tuesday: 1,314 CVEs Include Four Zero-Days, 105 Critical Vulnerabilities](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal