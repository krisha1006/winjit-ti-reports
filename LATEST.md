# Winjit Daily TI Digest — 2026-12-15

_Auto-generated. Window: last ~24h. Fetched at 2026-12-15T22:49:42.980064+00:00Z_

**At a glance:** 2 new KEV · 194 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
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
| CVE-2026-151104 | 10.0 | 2.5% | A security vulnerability has been detected in Fanvil i16S up to 2.12.19. This affects an unknown part of the file /customer/bin/I10V of the component Diagnostic Endpoint. Such manipulation leads to os |
| CVE-2026-151156 | 10.0 | 2.2% | A security vulnerability has been detected in Ruijie ReyeeOS 2.248. Impacted is an unknown function of the component Easydisc SON EasyDiscovery Discovery Daemon. Such manipulation of the argument netw |
| CVE-2026-151302 | 10.0 | 3.2% | A vulnerability was identified in Tenda W18E 16.01.0.23(5258). This issue affects some unknown processing of the component httpd. The manipulation of the argument logoUrl leads to os command injection |
| CVE-2026-151571 | 10.0 | 1.3% | A vulnerability was determined in D-Link DIR-651 1.10NA B02. This vulnerability affects unknown code of the file /mp_mode.ccp. This manipulation of the argument resetLed causes missing authorization.  |
| CVE-2026-151621 | 10.0 | 1.3% | A weakness has been identified in Belkin F7D4301 1.00.30. This issue affects some unknown processing of the component HTTP Web Management Server. This manipulation causes missing authentication. The a |
| CVE-2026-151622 | 10.0 | n/a | A security vulnerability has been detected in Linksys WRT54GL 4.30.18. Impacted is an unknown function of the component httpd. Such manipulation leads to missing authentication. The attack may be laun |
| CVE-2026-151623 | 10.0 | n/a | A vulnerability was detected in Linksys E2500 2.0.00.001. The affected element is an unknown function of the component httpd. Performing a manipulation of the argument http_passwd results in missing a |
| CVE-2026-152160 | 10.0 | n/a | A vulnerability has been found in Netis NC63 3.0.0.3327. Affected by this issue is some unknown functionality of the component Wake-on-LAN/WPS-PIN. Such manipulation of the argument wakeup_mac/pin_hos |
| CVE-2026-152161 | 10.0 | n/a | A vulnerability was found in Netis NC63 3.0.0.3327. This affects the function tools_set of the file /bin/netis.cgi of the component Ping Traceroute Diagnostic Tool. Performing a manipulation of the ar |
| CVE-2026-152163 | 10.0 | n/a | A vulnerability was identified in D-Link DIR-629 1.03.B01. This issue affects the function ssdpcgi_main of the file /htdocs/cgibin of the component UPnP SSDP Service. The manipulation of the argument  |
| CVE-2026-152164 | 10.0 | n/a | A security flaw has been discovered in D-Link AQUILA PRO AI M60 1.20.B02/1.87.01. Impacted is an unknown function of the file /usr/bin/httpd of the component flupl Module Upload Handler. The manipulat |
| CVE-2026-152979 | 10.0 | n/a | mcp-atlassian from 0.22.0 before 0.23.1 contains an authentication bypass vulnerability that allows unauthenticated attackers to execute tools because UserTokenMiddleware never matches the /sse and /m |
| CVE-2026-151115 | 9.9 | 0.7% | A vulnerability was detected in TRENDnet TEW-635BRM 1.00.1C. Affected is the function vi_save of the file setup.cgi. Performing a manipulation of the argument savetopath/outlog_Display results in file |
| CVE-2026-151616 | 9.9 | 0.7% | A vulnerability has been found in D-Link DIR-651 1.10NA B02. Affected is the function callback_ccp_get_set of the file /get_set.ccp of the component ncc. Such manipulation of the argument loginInfo_Pa |
| CVE-2026-152603 | 9.9 | n/a | A vulnerability was detected in D-Link DIR-629 1.03.B01_CN. This issue affects the function pigwidgeoncgi_main of the file /htdocs/webinc/wand.php of the component WAND Protocol Handler. The manipulat |
| CVE-2026-152697 | 9.9 | n/a | A privilege escalation flaw was found in the Compliance Operator. A user with permission to create or modify certain Compliance Operator custom resources in a namespace watched by the operator can cau |
| CVE-2026-127430 | 9.9 | n/a | Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127470 | 9.9 | n/a | Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127506 | 9.9 | n/a | Vulnerability in the Oracle Text component of Oracle Database Server.  Supported versions that are affected are 19.3-19.33,   21.3-21.24 and   23.4.0-23.26.4. Easily exploitable vulnerability allows l |
| CVE-2026-127583 | 9.9 | n/a | Vulnerability in the Oracle Hyperion Calculation Manager product of Oracle Hyperion (component: Rules).   The supported version that is affected is 11.2.26. Easily exploitable vulnerability allows low |
| CVE-2026-151883 | 9.8 | 0.4% | BaaRai ARTEX before 0.7.2 contains a time-of-check time-of-use race condition in the workspace file API that allows untrusted agents to reach denied platform-internal directories by swapping a file fo |
| CVE-2026-151973 | 9.8 | 1.2% | Net-SNMP snmpd 5.10.pre2 before 5.10.rc2 contains a missing authorization vulnerability where Linux builds lacking netlink/route/addr.h silently drop the mibII VACM access control modules. Unauthentic |
| CVE-2026-151994 | 9.8 | n/a | A vulnerability was detected in D-Link AQUILA PRO AI M32 1.03.01/1.10B02. This issue affects some unknown processing of the file /usr/bin/httpd of the component flupl Upload Handler. Performing a mani |
| CVE-2026-112349 | 9.8 | n/a | Imperial College London WACC Reference Compiler, as deployed prior to the December 2026 sandboxing of emulated programs, runs user-submitted programs in the Emulate output mode of its /compile/plain H |
| CVE-2026-143980 | 9.8 | n/a | MistServer before 3.13.1 contains a server-side request forgery vulnerability in the RTMP output handler that allows unauthenticated viewers to make the server issue HEAD and GET requests to attacker- |
| CVE-2023-54427 | 9.8 | n/a | One-api through 0.6.11-preview.7 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to log in as root because CreateRootAccountIfNeed() sets the fixed pas |
| CVE-2026-127438 | 9.8 | n/a | Vulnerability in the Oracle Managed File Transfer product of Oracle Fusion Middleware (component: MFT Runtime Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily expl |
| CVE-2026-127448 | 9.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127451 | 9.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127454 | 9.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127463 | 9.8 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127468 | 9.8 | n/a | Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127507 | 9.8 | n/a | Vulnerability in the XML Database component of Oracle Database Server.  Supported versions that are affected are 19.3-19.32,   21.3-21.24 and   23.4.0-23.26.3. Easily exploitable vulnerability allows  |
| CVE-2026-127434 | 9.6 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Eas |
| CVE-2026-152952 | 9.6 | n/a | mcp-atlassian before 0.24.1 contains a path injection and SSRF vulnerability that allows tool callers to make authenticated requests by supplying an unvalidated attachment_id to confluence_download_at |
| CVE-2026-152638 | 9.1 | n/a | EDM115 unzip-bot before 7.4.1 contains a path traversal vulnerability in the thumbrename rename callback that lets Telegram users move files outside their download directory. Attackers can reply with  |
| CVE-2026-127457 | 9.1 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID Replication Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exp |
| CVE-2026-127505 | 9.1 | n/a | Vulnerability in the Oracle Autonomous Database Serverless product of Oracle Autonomous Database Serverless  (component: ADBS Docker Image).  Supported versions that are affected are 26.9.4.1-26ai and |
| CVE-2026-127566 | 9.1 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security).  Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and  |
| CVE-2026-127436 | 9.0 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easil |
| CVE-2026-127581 | 9.0 | n/a | Vulnerability in the Oracle Hospitality OPERA 5 Property Services product of Oracle Hospitality Applications (component: Opera Servlet).  Supported versions that are affected are 5.6.27.0-5.6.27.9 and |
| CVE-2026-151108 | 8.8 | 0.2% | A vulnerability was found in MSI Gaming App 6.2.0.98. The affected element is an unknown function in the library WinRing0x64.sys of the component WinRing0 Kernel Driver. The manipulation results in in |
| CVE-2026-151770 | 8.8 | 0.7% | Dolibarr ERP CRM before 24.0.3 contains an incorrect authorization vulnerability in the updatecss action of htdocs/website/index.php allowing users without writephp permission to rewrite .htaccess. At |
| CVE-2026-151771 | 8.8 | 3.2% | D-Link DIR-816L firmware through 2.06b09_beta contains an OS command injection vulnerability in the UPnP GENA subscription handler gena.cgi that allows unauthenticated LAN attackers to run commands. A |
| CVE-2026-151918 | 8.8 | 0.5% | BaaRai ARTEX before 0.7.1 contains a guard bypass vulnerability that allows authenticated attackers to execute shell commands and Python scripts without intercept rules by calling the /api/tools/custo |
| CVE-2026-151919 | 8.8 | 0.5% | BaaRai ARTEX before 0.7.1 contains a shell injection vulnerability in the renderTemplate function of server/customtool.go that allows authenticated attackers to execute shell commands. Attackers can s |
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
| CVE-2026-127520 | 8.7 | n/a | Vulnerability in the Document Management and Collaboration product of Oracle E-Business Suite (component: Attachments).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vul |
| CVE-2026-127432 | 8.6 | n/a | Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127435 | 8.6 | n/a | Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerabil |
| CVE-2026-127521 | 8.6 | n/a | Vulnerability in the Oracle Customer Support product of Oracle E-Business Suite (component: Update Service Request).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulner |
| CVE-2026-152628 | 8.5 | n/a | Pangolin before 1.27.2 contains a server-side request forgery vulnerability that allows organization administrators to expose internal listeners through Traefik by creating local sites. Attackers can  |
| CVE-2026-127443 | 8.5 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow (11g+)).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0 |
| CVE-2026-127458 | 8.5 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Difficult to expl |
| CVE-2026-127536 | 8.5 | n/a | Vulnerability in the Oracle CRM Technical Foundation product of Oracle E-Business Suite (component: Application Framework).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable |
| CVE-2026-151570 | 8.3 | 1.2% | A vulnerability was found in Linksys WRT320N 1.0.05.002. This affects an unknown part of the file /tmUnblock.cgi of the component httpd. The manipulation results in missing authorization. It is possib |
| CVE-2026-151497 | 8.2 | 0.5% | WWBN AVideo before 29.10.0 contains an improper authentication vulnerability in plugin/Live/verifyToken.json.php that accepts any publicly rendered getToken() value without binding users_id or purpose |
| CVE-2026-127449 | 8.2 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127459 | 8.2 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: ODSM Web Console).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitab |
| CVE-2026-127482 | 8.2 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: BPM Composer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easil |
| CVE-2026-127529 | 8.2 | n/a | Vulnerability in the Oracle Customer Care product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerabilit |
| CVE-2026-127573 | 8.2 | n/a | Vulnerability in the Oracle VM VirtualBox product of Oracle Virtualization (component: Core).   The supported version that is affected is 7.2.22. Easily exploitable vulnerability allows high privilege |
| CVE-2026-151155 | 8.1 | 0.7% | NASA SBN-Client through v1.0_cfe_6.7 contains a stack-based buffer overflow vulnerability in recv_msg() and ingest_app_message() caused by an unchecked MsgSz header field. Attackers controlling or inj |
| CVE-2026-150223 | 8.1 | 0.5% | Invoice Ninja 5.12.52 through 5.14.1 contains a password reset poisoning vulnerability that allows unauthenticated attackers to take over user and client portal accounts by manipulating the Host heade |
| CVE-2026-152637 | 8.1 | n/a | GoDoxy 0.35.2 before 0.35.3 contains an authentication bypass by spoofing vulnerability in the ForwardAuth middleware that allows attackers to pass forged identity headers upstream. Attackers can send |
| CVE-2026-136597 | 8.1 | n/a | SuiteCRM 7.15.2 contains a broken access control vulnerability in the SecurityGroups module where the MassAssign action handler (modules/SecurityGroups/MassAssign.php) fails to enforce server-side aut |
| CVE-2026-139850 | 8.1 | n/a | A flaw was found in Flight Control (flightctl), where bearer and refresh tokens are parsed without restricting the accepted JWT serialization to compact JWS. By presenting a token as a JWS JSON object |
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
| CVE-2026-151772 | 8.0 | 0.6% | RomM before 5.5.0-beta.2 contains an improper authentication vulnerability in get_current_active_user_from_openid_token() that links unlinked OIDC identities to existing password accounts by matching  |
| CVE-2026-3127 | 8.0 | n/a | A flaw was found in realmd. A network attacker can exploit this vulnerability by impersonating an Active Directory (AD) Domain Controller during the realm discovery and domain join process of Linux ma |
| CVE-2026-151909 | 7.9 | 0.3% | BaaRai ARTEX before 0.7.1 contains an unchecked error handling vulnerability in the Docker sandbox runner where Kill and Delete report success without verifying container removal. When Docker transpor |
| CVE-2026-127433 | 7.9 | n/a | Vulnerability in the Service Delivery Platform product of Oracle Fusion Middleware (component: Messaging Enabler).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Difficult to ex |
| CVE-2026-151647 | 7.8 | 0.2% | Game Music Emu (libgme) before 0.6.6 contains a heap-based buffer overflow vulnerability because Vgm_Emu::load_mem_() accepts VGM header PSG clock values without a lower bound. Attackers can supply a  |
| CVE-2026-151933 | 7.8 | 0.2% | pycel through 1.0b30 contains a code injection vulnerability in OperandNode.emit() in excelformula.py that allows attackers to execute Python code via backslash-terminated TEXT operands. Attackers can |
| CVE-2026-151964 | 7.8 | 0.4% | NegMAS before 0.19.0 contains an unsafe deserialization vulnerability in negmas.serialization.deserialize() that allows attackers to execute code by supplying a crafted negotiation scenario. Attackers |
| CVE-2026-151718 | 7.8 | n/a | A flaw was found in Evince. The DVI backend’s TFM/OFM, GF, VF, and PK font parsers mishandle attacker-controlled lengths from font files, causing out-of-bounds writes. Opening a crafted DVI document t |
| CVE-2026-152869 | 7.8 | n/a | Logseq through 2.0.4 contains an OS command injection vulnerability in its CLI on Windows that allows attackers to execute commands by supplying a malicious ./logseq/cli.edn. Attackers can place an oa |
| CVE-2026-115045 | 7.8 | n/a | Vulnerability in the Enterprise Manager for Miscellaneous Plug-ins product of Oracle Enterprise Manager (component: Apache Tomcat Plug-in).   The supported version that is affected is 24.1.1.0.0. Easi |
| CVE-2026-127495 | 7.8 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: BI Platform Security).  Supported versions that are affected are 8.2.0.0.0 and  26.01.0.0.0 |
| CVE-2026-127501 | 7.8 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Actions).  Supported versions that are affected are 8.2.0.0.0 and  26.01.0.0.0. E |
| CVE-2026-127515 | 7.8 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Easily exploitable vulnerabili |
| CVE-2026-127516 | 7.8 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: OpenScript).   The supported version that is affected is 13.3.0.1. Easily exploitable vulnerabili |
| CVE-2026-71516 | 7.8 | n/a | minizip-ng 4.2.2 contains a heap-based buffer overflow in mz_path_is_symlink_target_safe() in mz_os.c that allows an attacker who supplies a crafted ZIP archive to write attacker-controlled data past  |
| CVE-2026-152213 | 7.7 | n/a | Source review identified potential event interception in Kogito Serverless Operator. Tenant-supplied Knative broker namespace references can cause the controller to create Triggers in another namespac |
| CVE-2026-152760 | 7.7 | n/a | A flaw was found in org.jgroups:jgroups. The X509Token authentication protocol uses a shared Cipher instance without synchronization, which can produce incorrect decryption results when multiple membe |
| CVE-2026-127532 | 7.7 | n/a | Vulnerability in the Oracle Email Center product of Oracle E-Business Suite (component: Message Component).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability a |
| CVE-2026-127539 | 7.7 | n/a | Vulnerability in the Oracle Application Object Library product of Oracle E-Business Suite (component: Core).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vulnerability  |
| CVE-2026-142554 | 7.7 | n/a | A flaw was found in pulpcore. Azure Domain storage settings for sas_token, connection_string, and token_credential are not marked write-only in the Domain API serializer. A user with permission to vie |
| CVE-2026-151424 | 7.6 | 0.4% | ProcessWire before 3.0.260 contains a stored cross-site scripting vulnerability in ProcessPageAdd::executeNavJSON() that builds Add New bookmark labels from unencoded page titles. Authenticated users  |
| CVE-2026-151910 | 7.6 | 0.3% | BaaRai ARTEX before 0.7.1 contains an incorrect authorization vulnerability that allows agents to widen sandbox egress by expanding operator-approved company scope into mutable inventory. Agents can c |
| CVE-2026-151151 | 7.5 | 0.5% | Dropbear 2026.90 before 2026.95 contains an incorrect permission assignment vulnerability in the scp client sink() function that allows malicious SCP servers to create setuid or setgid files on client |
| CVE-2026-151176 | 7.5 | 0.6% | fontkit through 3.0.0 contains an uncontrolled recursion vulnerability in CFFGlyph._getPath() that allows attackers to hang the process by supplying crafted CFF or CFF2 fonts. Attackers can make subro |
| CVE-2026-151180 | 7.5 | 0.7% | YurunHttp before 5.1.1 contains a server-side request forgery vulnerability that allows remote attackers to reach non-HTTP targets because parseRedirectLocation() in THandler.php follows redirect Loca |
| CVE-2021-48029 | 7.5 | 0.5% | libcddb through 1.3.2 contains a stack-based buffer overflow in cddb_write_data() where the CDDB_WRITE_APPEND macro advances past a 4096-byte stack buffer without bounds checking. Attackers controllin |
| CVE-2026-151522 | 7.5 | 0.6% | Axios 0.20.0 before 0.35.0 and 1.0.0 before 1.21.0 contains an uncontrolled recursion vulnerability in utils.merge(), which deep-copies plain-object params during config merging without a depth limit. |
| CVE-2026-151527 | 7.5 | 1.4% | AzuraCast through 0.24.1 contains a command injection vulnerability that allows users with only Manage Station Media permission to inject Liquidsoap playlist entries by renaming media files to paths c |
| CVE-2026-151531 | 7.5 | 0.4% | pnpm from 11.5.3 before 11.28.5 contains a verification bypass that lets attackers evade tarball URL binding by wrapping attacker tarballs in variations resolutions within pnpm-lock.yaml. Attackers ca |
| CVE-2026-151643 | 7.5 | 0.5% | ToolJet before 4.0.11-lts contains an information disclosure vulnerability that allows unauthenticated attackers to retrieve LDAP bind passwords via the public login-configs endpoint. Attackers can qu |
| CVE-2026-150226 | 7.5 | 0.6% | image-size prior to 2.1.0 contains a denial of service vulnerability in the PNM parser, where the header handlers decode the entire input as a string, split it into lines, and consume them with repeat |
| CVE-2026-151767 | 7.5 | 0.8% | ImageMagick before 6.9.13-63 and 7.1.2-38 contains an uncontrolled resource consumption vulnerability in the MVG decoder that allows attackers to hang decoding threads. Attackers can supply a crafted  |
| CVE-2026-151898 | 7.5 | 0.5% | BaaRai ARTEX before 0.7.2 contains a sandbox escape vulnerability that allows remote attackers to run shell commands in the panel container by steering worker models to call the unsandboxed Norma Moni |
| CVE-2026-151927 | 7.5 | 0.5% | BaaRai ARTEX before 0.7.1 runs the agent command executor as root in the server's container and PID namespace, allowing agent shell code to read server secrets and signing keys. Attackers achieving sh |
| CVE-2026-151902 | 7.5 | 0.4% | CountBot through 1.1.0 contains an authentication bypass vulnerability in RemoteAuthMiddleware.dispatch() that allows remote attackers to act as local administrator by exploiting loopback trust withou |
| CVE-2026-151905 | 7.5 | 0.3% | frago before 1.5.151 contains an authentication bypass vulnerability in AccessZoneMiddleware that admits loopback requests without proxy headers into the owner zone without validating Host or Origin h |
| CVE-2026-151968 | 7.5 | 0.8% | ION-DTN through 4.2.1-a.2 contains a reachable assertion vulnerability in BPv7 bundle acquisition that allows unauthenticated remote attackers to terminate convergence-layer input daemons such as udpc |
| CVE-2026-151972 | 7.5 | 0.8% | ION-DTN through 4.2.1-a.2 contains a memory leak in ltpei_parse_extension() that allows unauthenticated remote attackers to exhaust ION working memory via malformed LTP header extensions. Attackers ca |
| CVE-2026-152633 | 7.5 | n/a | aioquic before 1.8.0 contains an uncontrolled resource allocation vulnerability in H3Connection._decode_headers() that allows unauthenticated remote peers to exhaust process memory by sending amplifie |
| CVE-2026-147410 | 7.5 | n/a | The kqueue transport in Netty fails to handle a TCP connection that the client resets before the server accepts it. On macOS, `setsockopt` on an already-reset socket fails with `EINVAL`. The `KQueueSo |
| CVE-2026-147424 | 7.5 | n/a | `UnpooledDirectByteBuf` and `UnpooledHeapByteBuf` in `netty-buffer` override the typed numeric accessors `setShort`, `setMedium`, `setInt` and `setLong`, their little-endian variants, and the matching |
| CVE-2026-152863 | 7.5 | n/a | pdfminer.six through 20260107 contains an inefficient regular expression vulnerability in ascii85decode that allows remote attackers to exhaust CPU by supplying crafted ASCII85 streams. Attackers can  |
| CVE-2026-152867 | 7.5 | n/a | Dompdf through 3.1.6 contains a path traversal vulnerability in Dompdf::loadHtmlFile() that allows attackers to bypass chroot and file extension checks by supplying a file:// URI. When the instance ha |
| CVE-2026-152868 | 7.5 | n/a | MJML through 5.4.1 contains a regular expression denial of service vulnerability in buildFontsTags() that interpolates unescaped mj-font name attributes into regular expressions. Attackers supplying M |
| CVE-2026-152877 | 7.5 | n/a | lighttpd through 1.4.85 contains an infinite loop vulnerability in mod_webdav_lock() that allows unauthenticated attackers to hang the server via a malformed Timeout header. Attackers can send a LOCK  |
| CVE-2026-115121 | 7.5 | n/a | Vulnerability in the Helidon product of Oracle Fusion Middleware (component: helidon-webserver-static-content).  Supported versions that are affected are 3.0.0-3.2.23, 4.0.0-4.5.7 and 27.0.0-27.0.2. E |
| CVE-2026-127467 | 7.5 | n/a | Vulnerability in the Oracle Forms product of Oracle Fusion Middleware (component: Forms Services, C/S, Charmode).  Supported versions that are affected are 12.2.1.19.0 and  14.1.2.0.0. Easily exploita |
| CVE-2026-127489 | 7.5 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Server).   The supported version that is affected is 26.01.0.0.0. Easily exploita |
| CVE-2026-127510 | 7.5 | n/a | Vulnerability in the Oracle Financial Services Enterprise Case Management product of Oracle Financial Services Applications (component: Web UI).   The supported version that is affected is 8.1.2.10. E |
| CVE-2026-127511 | 7.5 | n/a | Vulnerability in the Oracle Business Intelligence Enterprise Edition product of Oracle Analytics (component: Analytics Server).  Supported versions that are affected are 8.2.0.0.0, 12.2.1.4.0 and  26. |
| CVE-2026-127517 | 7.5 | n/a | Vulnerability in the Oracle Commerce Guided Search / Oracle Commerce Experience Manager product of Oracle Commerce (component: Experience Manager).   The supported version that is affected is 11.4.0.  |
| CVE-2026-127527 | 7.5 | n/a | Vulnerability in the Oracle Partner Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to exploit vulne |
| CVE-2026-127530 | 7.5 | n/a | Vulnerability in the Oracle SDP Number Portability product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to exploit v |
| CVE-2026-127572 | 7.5 | n/a | Vulnerability in the Oracle VM VirtualBox product of Oracle Virtualization (component: Core).   The supported version that is affected is 7.2.22. Easily exploitable vulnerability allows unauthenticate |
| CVE-2026-152944 | 7.5 | n/a | mcp-atlassian before 0.24.5 contains a denial of service vulnerability that allows users with write access to stall the server by storing crafted Jira or Confluence content. Attackers can trigger supe |
| CVE-2026-152945 | 7.5 | n/a | mcp-atlassian before 0.24.5 contains a denial of service vulnerability that allows remote callers to stall HTTP transport servers by triggering blocking Jira and Confluence calls on the event loop. At |
| CVE-2026-152946 | 7.5 | n/a | mcp-atlassian before 0.24.5 contains a DNS rebinding vulnerability that allows malicious web pages to use the operator's Atlassian credentials because HTTP transports skip Host and Origin header check |
| CVE-2026-152949 | 7.5 | n/a | mcp-atlassian before 0.24.5 contains a path traversal vulnerability because several tools insert caller-supplied IDs into Atlassian API request paths without restricting them to one path segment, bypa |
| CVE-2026-152962 | 7.5 | n/a | mcp-atlassian before 0.24.1 contains a credential disclosure vulnerability in its Jira and Confluence attachment download functions, which reuse the authenticated Atlassian session for absolute off-or |
| CVE-2026-152967 | 7.5 | n/a | mcp-atlassian from 0.22.0 before 0.24.0 contains an information disclosure vulnerability in jira_add_comment that silently posts Jira Service Management internal notes as customer-visible comments. Co |
| CVE-2026-152968 | 7.5 | n/a | mcp-atlassian from 0.22.0 before 0.24.1 contains a missing path restriction in the ConfluenceFetcher download_attachment() and download_content_attachments() methods, which rely only on validate_safe_ |
| CVE-2026-151184 | 7.4 | 0.3% | YurunHttp before 5.1.1 contains an improper certificate validation vulnerability in the Swoole handler that skips TLS verification for HTTP/2 requests even when isVerifyCA is enabled. SwooleHttp2Conne |
| CVE-2026-147407 | 7.4 | n/a | Netty's PEM certificate loading does not honor the trust settings in OpenSSL `TRUSTED CERTIFICATE` blocks. `PemReader` accepts any block whose label contains `CERTIFICATE` and Base64-decodes it into o |
| CVE-2026-152871 | 7.4 | n/a | python3-saml through 1.16.0 contains a metadata signature wrapping vulnerability in OneLogin_Saml2_Utils.validate_metadata_sign() that fails to verify the signature Reference URI targets the trusted r |
| CVE-2026-127512 | 7.4 | n/a | Vulnerability in the Application Testing Suite product of Oracle Application Testing Suite (component: Load Testing for Web Apps).   The supported version that is affected is 13.3.0.1. Difficult to ex |
| CVE-2026-150773 | 7.3 | 0.7% | A vulnerability was detected in oomol-lab open-connector up to 1.9.9. This impacts the function hasValidToken of the file src/server/api/auth.ts of the component Local auth middleware. Performing a ma |
| CVE-2026-150786 | 7.3 | 0.6% | A vulnerability was found in LyricTian gin-admin 10.0.0/10.0.1/10.0.2. Affected is an unknown function of the file configs/dev/middleware.toml of the component JWT Authentication. Performing a manipul |
| CVE-2026-150807 | 7.3 | 0.4% | A flaw has been found in lxf746 any-auto-register up to a6e481eb554b56a9aae6519d10d367c2ae7f9c9a. This affects an unknown part of the file customer_portal_api/app/config.py. Executing a manipulation o |
| CVE-2026-150811 | 7.3 | 0.5% | A security flaw has been discovered in piupuer gin-web 1.2.0/1.2.1/1.2.2/1.2.2-simple/1.2.3. The impacted element is an unknown function of the file conf/config.dev.yml of the component JWT Authentica |
| CVE-2026-151161 | 7.3 | 0.5% | A vulnerability was determined in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. Affected is the function download_file of the file application/modules/filemanager/controllers/f |
| CVE-2026-151163 | 7.3 | 0.4% | A security flaw has been discovered in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. Affected by this issue is some unknown functionality of the file admin/login_q |
| CVE-2026-151165 | 7.3 | 0.4% | A security vulnerability has been detected in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. This vulnerability affects unknown code of the file admin/update_user.p |
| CVE-2026-151166 | 7.3 | 0.4% | A vulnerability was detected in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. This issue affects some unknown processing of the file admin/add_logs.php. The manipu |
| CVE-2026-151168 | 7.3 | 0.4% | A vulnerability has been found in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. The affected element is the function mysqli_query of the file admin/file_delete.php |
| CVE-2026-151457 | 7.3 | 0.5% | A security vulnerability has been detected in Venipa ytmdesktop2 up to 1.9.1. Affected is the function startApiServer of the file apps/ytmdesktop2/src/main/api/server.ts of the component Local API Ser |
| CVE-2026-151557 | 7.3 | 2.6% | A vulnerability was detected in AllskyTeam Allsky up to 2026.10.01_01. Affected by this issue is the function DisplayAllskyConfig of the file html/includes/allskySettings.php of the component WebUI. T |
| CVE-2026-151558 | 7.3 | 2.6% | A flaw has been found in AllskyTeam Allsky up to 2026.10.01_01. This affects the function initialize_variables of the file html/includes/functions.php of the component WebUI. This manipulation of the  |
| CVE-2026-152635 | 7.3 | n/a | Schmitech ORBIT before 2.23.2 contains a missing authentication vulnerability in the /ws/voice/{adapter_name} WebSocket endpoint that allows unauthenticated attackers to open voice sessions without an |
| CVE-2026-152636 | 7.2 | n/a | Schmitech ORBIT through 2.23.2 contains a privilege escalation vulnerability that allows authenticated non-admin operator users to execute commands on the server host. Operators can register a stdio M |
| CVE-2026-127461 | 7.2 | n/a | Vulnerability in the Oracle Internet Directory product of Oracle Fusion Middleware (component: OID LDAP Server).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.1.0. Easily exploitabl |
| CVE-2026-127524 | 7.2 | n/a | Vulnerability in the Oracle Manufacturing Operations Center product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploi |
| CVE-2026-127528 | 7.2 | n/a | Vulnerability in the Oracle Lease and Finance Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitab |
| CVE-2026-127531 | 7.2 | n/a | Vulnerability in the Oracle SDP Number Portability product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitable vul |
| CVE-2026-127541 | 7.2 | n/a | Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploita |
| CVE-2026-127542 | 7.2 | n/a | Vulnerability in the Oracle Web Applications Desktop Integrator product of Oracle E-Business Suite (component: File download).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploita |
| CVE-2026-127544 | 7.2 | n/a | Vulnerability in the Oracle Lease and Finance Management product of Oracle E-Business Suite (component: Internal Operations).  Supported versions that are affected are 12.2.3-12.2.15. Easily exploitab |
| CVE-2026-152966 | 7.2 | n/a | mcp-atlassian from 0.22.0 before 0.24.1, when run with the streamable-http or sse transport, contains a server-side request forgery and authentication bypass because UserTokenMiddleware treats any non |
| CVE-2026-151566 | 7.1 | 1.5% | A weakness has been identified in e-m-b-a emba up to 2.0.5-ice-edt. This affects the function radare_decompilation of the file modules/S15_radare_decompile_checks.sh of the component S15 Radare2 Decom |
| CVE-2026-152644 | 7.1 | n/a | Contao 4.0.0 before 5.3.56, 5.4.0 before 5.7.19, and 6.0.0 before 6.0.9 contains an incorrect authorization vulnerability in the contao/core-bundle file source editor that allows back end users to acc |
| CVE-2026-119380 | 7.1 | n/a | A flaw was found in pulpcore. GroupUserViewSet.create() expands the full request body into User.objects.get(), allowing arbitrary Django ORM lookups. An authenticated user with group-management privil |
| CVE-2026-127441 | 7.1 | n/a | Vulnerability in the Oracle SOA Suite product of Oracle Fusion Middleware (component: Fabric Layer).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Easily exploitable vulnerabil |
| CVE-2026-127444 | 7.1 | n/a | Vulnerability in the Oracle Business Process Management Suite product of Oracle Fusion Middleware (component: Human Workflow).  Supported versions that are affected are 12.2.1.4.0 and  14.1.2.0.0. Eas |
| CVE-2026-127508 | 7.1 | n/a | Vulnerability in the XML Database component of Oracle Database Server.  Supported versions that are affected are 23.4.0-23.26.4. Easily exploitable vulnerability allows low privileged attacker having  |
| CVE-2026-127537 | 7.1 | n/a | Vulnerability in the Oracle Common Applications Calendar product of Oracle E-Business Suite (component: Applications Calendar).  Supported versions that are affected are 12.2.3-12.2.15. Difficult to e |
| CVE-2026-127551 | 7.1 | n/a | Vulnerability in the PeopleSoft Enterprise PeopleTools product of Oracle PeopleSoft (component: Ren Server).  Supported versions that are affected are 8.61-8.63. Easily exploitable vulnerability allow |
| CVE-2026-152963 | 7.1 | n/a | mcp-atlassian from 0.22.1 before 0.24.1 contains a server-side request forgery vulnerability in SsrfPinningAdapter that trusts caller-supplied hostnames from X-Atlassian-Jira-Url or X-Atlassian-Conflu |
| CVE-2026-151648 | 7.0 | 0.2% | Game Music Emu (libgme) before 0.6.6 contains an out-of-bounds write vulnerability because Ay_Emu::apu_addr is never initialized before AY data port writes. Attackers can supply a crafted AY file that |
| CVE-2026-150231 | 7.0 | n/a | context-mode before 2.0.0 contains an untrusted search path vulnerability in its code execution runtime that allows a malicious repository to supply the interpreter used by the ctx_execute family of M |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-6jjj-57g2-ph6c |  | medium | go.qbee.io/transport: Symlink-chain path traversal in TAR extraction |
| GHSA-c7vx-62g5-vqq6 | CVE-2026-152882 | medium | Redash through 26.9.0 contains an authorization bypass vulnerability that allows authenticated... |
| GHSA-wxxp-r9hp-4rhm | CVE-2026-152885 | medium | Tracecat through 1.5.3 contains a server-side request forgery vulnerability that allows... |
| GHSA-m7jg-2xw6-4xjx | CVE-2026-152884 | medium | ownCloud Infinite Scale (ocis) through 8.2.4 contains a policy bypass vulnerability in the proxy... |
| GHSA-v64x-r55w-cwg4 | CVE-2026-152879 | medium | Kite through 0.21.0 contains a missing authorization vulnerability in the GetResourceUsageHistory... |
| GHSA-j8m4-p87h-qwxg | CVE-2026-152876 | medium | FreeSWITCH through 1.11.5 contains an XML injection vulnerability in mod_sofia that allows... |
| GHSA-3g5x-v2g8-6jm4 | CVE-2026-152880 | low | nono through 0.83.0 contains a revocation enforcement bypass vulnerability in... |
| GHSA-ppv8-hc43-7mjj | CVE-2026-152874 | medium | OpenZiti through 2.0.9 contains a filter injection vulnerability in SessionManager... |
| GHSA-2v2x-mc58-hxmg | CVE-2026-152883 | medium | Syncthing relay pool server (strelaypoolsrv) through 2.2.0 contains a server-side request forgery... |
| GHSA-cprc-xr88-qf8c | CVE-2026-152878 | medium | Syslog-ng through 4.13.1 contains a path traversal vulnerability in the s3() destination that... |
| GHSA-j83x-g55v-wv2r | CVE-2026-152875 | low | JSZip 3.8.0 through 3.10.2 contains a path traversal vulnerability in loadAsync because utils... |
| GHSA-6ggc-xqfj-9wpf | CVE-2026-152881 | medium | css_parser through 3.6.0 contains a denial of service vulnerability in RuleSet#parse_declarations... |
| GHSA-q6m4-mc63-6534 | CVE-2026-152877 | high | lighttpd through 1.4.85 contains an infinite loop vulnerability in mod_webdav_lock() that allows... |
| GHSA-m94p-2j32-62w7 | CVE-2026-152872 | medium | Unstructured through 0.27.39 contains a stored cross-site scripting vulnerability that allows... |
| GHSA-8rf4-653w-xgqg | CVE-2026-152871 | critical | python3-saml through 1.16.0 contains a metadata signature wrapping vulnerability in... |
| GHSA-j4wv-5hv4-3554 | CVE-2026-152870 | high | gosaml2 through 0.12.0 contains padding oracle and Bleichenbacher oracle vulnerabilities in... |
| GHSA-vw5m-qfxj-f462 | CVE-2026-152873 | low | OpenZiti through 2.0.9 contains a missing rate limiting vulnerability in the AuthRouter.authMfa... |
| GHSA-hxm5-939v-c8cq | CVE-2026-152868 | high | MJML through 5.4.1 contains a regular expression denial of service vulnerability in... |
| GHSA-55cw-55g5-98r9 | CVE-2026-152866 | high | basic-ftp through 6.2.6 contains an FTP command injection vulnerability in FTPContext.send() that... |
| GHSA-92fw-5x7q-93gm | CVE-2026-152864 | high | pdfminer.six through 20260107 contains a denial of service vulnerability in LZWDecoder.run that... |
| GHSA-m68c-6mq2-c876 | CVE-2026-152861 | medium | Meilisearch through 1.60.1 contains an authorization bypass vulnerability that allows tenant... |
| GHSA-vm9j-rg47-hq76 | CVE-2026-152863 | high | pdfminer.six through 20260107 contains an inefficient regular expression vulnerability in... |
| GHSA-mjwp-h3r7-gr32 | CVE-2026-152865 | medium | py7zr through 1.1.4 contains a path traversal vulnerability that allows attackers to write files... |
| GHSA-cp42-g2wp-4wf9 | CVE-2026-152862 | medium | Unleash through 8.4.0 contains an authorization bypass vulnerability in the RBAC middleware that... |
| GHSA-phfm-vmh8-7r8w | CVE-2026-152867 | high | Dompdf through 3.1.6 contains a path traversal vulnerability in Dompdf::loadHtmlFile() that... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| atlashp.com | BrainCipher | BR | 2026-12-15T18:26:18.814545+00:00 |
| cantexcc.com | BrainCipher | MX | 2026-12-15T18:25:45.358684+00:00 |
| careoptionsforkids.com | BrainCipher | US | 2026-12-15T18:25:11.494445+00:00 |
| ccsmed.com | BrainCipher | US | 2026-12-15T18:24:28.084272+00:00 |
| ceenta.com | BrainCipher | US | 2026-12-15T18:23:54.661929+00:00 |
| ecintl.com | BrainCipher | US | 2026-12-15T18:23:19.415683+00:00 |
| flastergreenberg.com | BrainCipher | US | 2026-12-15T18:22:43.224414+00:00 |
| gocitywide.com | BrainCipher | US | 2026-12-15T18:22:08.377165+00:00 |
| harrisonllp.com | BrainCipher | US | 2026-12-15T18:21:35.018888+00:00 |
| hhfamily.com | BrainCipher |  | 2026-12-15T18:21:01.325989+00:00 |
| aventon.com | lockbit5 | US | 2026-12-15T17:11:12.016716+00:00 |
| Town of East Greenwich | incransom | US | 2026-12-15T17:09:42.697253+00:00 |
| Bickery | payload |  | 2026-12-15T16:07:51.118059+00:00 |
| ABB interieurs | rhysida | FR | 2026-12-15T15:10:15.678863+00:00 |
| State of Alberta [UPDATE] | azur | CA | 2026-12-15T13:28:13.134480+00:00 |
| Mineracao Santa Edwiges Extracao E Britamento Ltda | medusalocker | BR | 2026-12-15T12:09:25.516171+00:00 |
| Fives Group | takahashi | FR | 2026-12-15T09:45:48.582903+00:00 |
| Brillio | takahashi | US | 2026-12-15T09:45:11.238713+00:00 |
| fijisportclub.ru | Gorgona | RU | 2026-12-15T09:23:43.676450+00:00 |
| ConnorGP | Handsome Boy Hacking Club |  | 2026-12-15T05:57:19.587509+00:00 |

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
| 167.94.146.58 | 10 |
| 193.47.62.152 | 10 |
| 93.123.109.181 | 9 |
| 193.47.62.149 | 9 |
| 193.47.62.153 | 9 |
| 35.210.29.250 | 8 |
| 35.210.148.173 | 8 |
| 35.210.178.114 | 8 |
| 35.210.208.132 | 8 |
| 36.64.68.99 | 8 |
| 36.66.16.233 | 8 |
| 50.6.203.107 | 8 |
| 64.62.197.32 | 8 |
| 66.132.172.188 | 8 |
| 66.132.195.121 | 8 |
| 69.5.169.182 | 8 |
| 85.217.140.27 | 8 |
| 85.217.140.29 | 8 |
| 85.217.149.61 | 8 |
| 93.174.95.106 | 8 |

### OpenPhish (live phishing URLs)
- http://ew-uniswap.vercel.app/sell
- https://velzari-kavmari-dazvori.pages.dev/
- https://velzani-dorkumo-kavmari.pages.dev/
- https://super-duper-garbanzo.amarachiedom001.workers.dev/
- https://sp5ct12-kormelo-biz-1pv.pages.dev/
- https://www.amazon02222.blogspot.com/
- https://aramex.track-qp.com/
- https://aramex.track-qu.com/
- https://aramex.track-qo.com/
- https://aramex.track-qf.com/
- https://garena-free-fire-k7f-roblox.en.programy.net.pl/
- https://alternatives-ideas-27dc.s2726.workers.dev/Social_Advertising_Appeals/
- https://rulzani-kervdelo-mavvori.pages.dev/
- https://rulmuko-mavzelo-dazkari.pages.dev/
- https://cdpsx.eventzones.de/
- https://42.kk.iupouihb.icu/h5/
- https://www.roblox.com.ss/users/7527030507/profile
- https://www.roblox.com.ss/games/2753915549/Blox-Fruits?privateServerLinkCode=63379931244861459180892054754644
- https://shopee1184.blogspot.com/?m=1
- http://id51.business-partner-page.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.8 | https://verifier-bellsouth-att-sign-in.webflow.io/ |
| 9.3 | https://support-konto-netflix.com/antibot/captcha.php |
| 8.5 | https://magaluu.com/ |
| 8 | http://allegrolokalnie.aimwj4sw5.sbs/ |
| 8.6 | https://allegro.zimowa98201.sbs/ |
| 8.7 | https://espace-fr04.com/5tynbei |
| 8 | http://allegrolokalnie.aimwj4sw5.sbs/t2e29hv3i6 |
| 7.8 | https://gnb-promociones.vercel.app/ |
| 5.5 | https://francelio.cloud/ |
| 3.6 | https://autodiscover.dilex.be/owa/auth/logon.aspx?url=https%3A%2F%2Fautodiscover.dilex.be%2Fowa%2F&reason=0 |
| 9.7 | https://www.regularize-agora.casa/login/index.html |
| 7.8 | https://fundacionegp.pages.dev/go/PURwqHz |
| 8.2 | https://support-konto-netflix.com/ |
| 4 | https://autodiscover.lexocloud.ch/owa/auth/logon.aspx?url=https%3A%2F%2Fautodiscover.lexocloud.ch%2Fowa%2F&reason=0 |
| 7.5 | https://espace-fr04.com//5tynbei |
| 6.8 | https://cadunico.duckdns.org/ |
| 6.4 | https://zinsmehrmorketse.net/ |
| 7.5 | https://espace-fr03.com/5tynbei |
| 7.5 | https://espace-fr05.com/5tynbei |
| 7.8 | https://banbif-front-homebanking.vercel.app/ |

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
- 1.13.152.226
- 1.14.60.125
- 1.179.247.18
- 1.194.219.250
- 1.203.149.250
- 1.209.148.143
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

### CINS Army (poorly-rated IPs)
- 1.119.211.32
- 1.14.3.170
- 1.14.97.198
- 1.193.57.92
- 1.193.63.114
- 1.193.63.125
- 1.193.63.148
- 1.193.63.196
- 1.193.63.233
- 1.199.73.6
- 1.20.151.114
- 1.204.35.143
- 1.213.214.233
- 1.221.38.205
- 1.221.65.174
- 1.233.158.9
- 1.234.70.84
- 1.24.16.102
- 1.24.16.112
- 1.24.16.115

## News (last ~36h, across outlets)
### The Hacker News
- [Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html)
- [Flawed Signatures Let Researchers Recover 678 Bitcoin Taproot Private Keys That Held 103 BTC](https://thehackernews.com/2026/12/flawed-signatures-let-researchers.html)
- [Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses](https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html)
- [2026 Cyber Threat Trends No SOC Can Afford to Ignore in 2027](https://thehackernews.com/2026/12/2026-cyber-threat-trends-no-soc-can.html)
- [Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html)
- [Citizen Developer Security: Why Every Developer Needs Guardrails as the Credential Layer Expands](https://thehackernews.com/2026/12/citizen-developer-security-why-every.html)
- [Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers](https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html)
- [19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes](https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html)
- [Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html)
- [Police Seize Over 300 Servers and Domains, €3 Million in Akira Ransomware Takedown](https://thehackernews.com/2026/12/police-seize-over-300-servers-and.html)
- [⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants, Fake AI Tools and More](https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html)
- [Researchers Identify Kryptos Logic as Supplier of Zero-Days Used in Predator Spyware Attacks](https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html)
- [Official Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS](https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html)
- [Your CI/CD Pipeline Has Production Access. Who Controls It?](https://thehackernews.com/2026/12/your-cicd-pipeline-has-production.html)
- [Malware Found in Official Mailbird Email Client Installers and In-App Updates for Windows](https://thehackernews.com/2026/12/malware-found-in-official-mailbird.html)

### BleepingComputer
- [Hackers breach Redsys payment gateway, 500,000 credit cards exposed](https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed/)
- [AI-powered attack hijacked DEUTZ SerDia updates to push infostealer](https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer/)
- [Phishing kit hijacks 2,800 Microsoft 365 accounts in automated attacks](https://www.bleepingcomputer.com/news/security/hostile-harbor-phishing-kit-hijacks-microsoft-365-accounts-in-seconds/)
- [Trend Micro discloses data breach after NemesIIS attacks](https://www.bleepingcomputer.com/news/security/trend-micro-discloses-data-breach-after-nemesiis-attacks/)
- [Cloud security: Credentials can be rotated, but trust can't](https://www.bleepingcomputer.com/news/security/cloud-security-credentials-can-be-rotated-but-trust-cant/)
- [Woolworths reports $180 million sales loss after cyberattacks](https://www.bleepingcomputer.com/news/security/woolworths-reports-180-million-sales-loss-after-cyberattacks/)
- [Microsoft warns of freezes, performance issues on PCs without TPM](https://www.bleepingcomputer.com/news/microsoft/microsoft-warns-of-performance-issues-after-november-windows-updates/)
- [Hackers automate NemesIIS exploitation with self-spreading malware](https://www.bleepingcomputer.com/news/security/hackers-automate-nemesiis-exploitation-with-self-spreading-malware/)
- [Microsoft pushes emergency hotpatch for Windows startup issues](https://www.bleepingcomputer.com/news/microsoft/microsoft-releases-out-of-band-hotpatch-to-fix-windows-startup-issues/)
- [Barnes & Noble discloses data breach exposing customer info](https://www.bleepingcomputer.com/news/security/barnes-and-noble-discloses-data-breach-exposing-customer-info/)
- [Hackers poison Popup Maker plugin feed to backdoor WordPress websites](https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites/)
- [Official Windows Mailbird installer compromised to push malware](https://www.bleepingcomputer.com/news/security/official-windows-mailbird-installer-compromised-to-push-malware/)
- [Critical Python fastcore flaw unpatched 5 months after disclosure](https://www.bleepingcomputer.com/news/security/critical-python-fastcore-flaw-unpatched-5-months-after-disclosure/)
- [Akira ransomware disrupted in global takedown of 300 servers, domains](https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/)
- [Backup is now a security control: Building the 2027 MSP stack](https://www.bleepingcomputer.com/news/security/backup-is-now-a-security-control-building-the-2027-msp-stack/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Agentic Attack on German Engine Diagnostics Rapidly Infects Supply Chain](https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain)
- ['SoftSeal' Flaw Let Hackers Spoof 100+ Brands via Microsoft 365](https://www.darkreading.com/perimeter/softseal-flaw-hackers-spoof-100-brands-microsoft-365)
- [Self-Spreading NemesIIS Worm Targeting Vulnerable Servers](https://www.darkreading.com/vulnerabilities-threats/self-spreading-nemesiis-worm-vulnerable-servers)
- [US Government Agencies Hit by AI-Driven NemesIIS Attacks](https://www.darkreading.com/cyberattacks-data-breaches/us-government-agencies-hit-nemesiis-attacks)
- [StormBamboo Uses Nepali Disaster to Phish Tibetans](https://www.darkreading.com/cyberattacks-data-breaches/stormbamboo-nepali-disaster-phish-tibetans)
- [Shai-Hulud Returns, This Time Targeting AI Agents](https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)

### SecurityWeek
- [Doppel Hits $1.25 Billion Valuation With $150 Million Series D Round](https://www.securityweek.com/doppel-hits-1-25-billion-valuation-with-150-million-series-d-round/)
- [Aurascape Raises $55 Million in Series B Funding](https://www.securityweek.com/aurascape-raises-55-million-in-series-b-funding/)
- [Cyberattack Leaves Shelves Empty and Halts Online Shopping at Australia’s Woolworths Grocery Stores](https://www.securityweek.com/cyberattack-leaves-shelves-empty-and-halts-online-shopping-at-australias-woolworths-grocery-stores/)
- [EU Sanctions Iranian Hackers Over Supermarket Refrigerator Attacks](https://www.securityweek.com/eu-sanctions-iranian-hackers-over-supermarket-refrigerator-attacks/)
- [Supply Chain Attack on Engine Manufacturer Impacts Hundreds of Organizations](https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations/)
- [Vulnerability Exploited in Chrome Among 347 Fixed by Apple](https://www.securityweek.com/vulnerability-exploited-in-chrome-among-347-fixed-by-apple/)
- [Webinar Today: Testing and Verifying AI Agents](https://www.securityweek.com/webinar-today-testing-and-verifying-ai-agents/)
- [US Security Firm Accused of Arming Predator Spyware Maker With Zero-Days](https://www.securityweek.com/us-security-firm-accused-of-arming-predator-spyware-maker-with-zero-days/)
- [Akira Ransomware Disrupted, Bulletproof Hosting Provider Arrested](https://www.securityweek.com/akira-ransomware-disrupted-bulletproof-hosting-provider-arrested/)
- [Hacker Conversations: Alon Noy – Growing Generations of Hackers for Israel](https://www.securityweek.com/hacker-conversations-alon-noy-growing-generations-of-hackers-for-israel/)

### The Record
- [Chinese national charged for providing internet services to Myanmar scam compounds](https://therecord.media/myanmar-scam-centers-chinese-national-charged-internet-services)
- [MetLife confirms cyberattack that exposed data on employee benefits portals](https://therecord.media/metlife-confirms-cyberattack-that-exposed-data-on-employee-benefits-portals)
- [Healthcare imaging giant RadNet reports multiple AI-backed cyber intrusions](https://therecord.media/radnet-radiology-company-reports-cyberattacks)
- [Ukraine busts call center networks that used deepfakes, dating scams to steal money](https://therecord.media/ukraine-sbu-operation-against-scam-centers)
- [Kazu ransomware suspect arrested in Morocco after US, New Zealand take down infrastructure](https://therecord.media/ransomware-kazu-morocco-arrest)

### Infosecurity Magazine
- [Pendlock Backdoor Waits for Attacker Sign-Off Before Deploying](https://www.infosecurity-magazine.com/news/pendlock-rust-backdoor-attacker/)
- [NemesIIS Attacks Escalate as Worm Hunts Vulnerable IIS Servers](https://www.infosecurity-magazine.com/news/nemesiis-worm-ransomware-iis/)
- [EU Sanctions Iranian Hacking Group Over Fridge Cyber-Attacks in France and Europe](https://www.infosecurity-magazine.com/news/eu-sanctions-iranian-fridge/)
- [Attackers Ramp Up Exploit Attempts of Legacy Vulnerabilities](https://www.infosecurity-magazine.com/news/attackers-exploit-legacy/)
- [G7 Issues New Advice to Boost SME Cybersecurity](https://www.infosecurity-magazine.com/news/g7-new-advice-boost-sme/)
- [Top Cryptographers Call for Loosening of AI Research Restrictions](https://www.infosecurity-magazine.com/news/top-cryptographers-call-loosening/)
- [Vite Flaw Exploited to Steal AI Coding Tool Logins](https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/)
- [Global Law Enforcement Operation Targets Akira Ransomware Gang](https://www.infosecurity-magazine.com/news/law-enforcement-operation-akira/)
- [UK Blames Russia's FSB For June Cyber-Attack on Energy Sector](https://www.infosecurity-magazine.com/news/uk-fsb-centre-16-energy-cyber/)
- [Monash IVF Patient Data Published Online Following Cyber-Attack](https://www.infosecurity-magazine.com/news/monash-ivf-data-published/)
- [International Law Enforcement Dismantles Kazu Ransomware Operation](https://www.infosecurity-magazine.com/news/law-enforcement-dismantles-kazu/)

### CyberScoop
- [Financial regulators confident on bank security, mostly mum on technical details](https://fedscoop.com/ai-agents-banking-system-cybersecurity-risks-occ-fed-fdic/)
- [Justice, Treasury strike out at Southeast Asia scam compound abetters](https://cyberscoop.com/doj-treasury-sanctions-charges-southeast-asia-scam-compounds-laos-mobile/)
- [House Rules tees up full vote on NDAA, FISA renewal](https://cyberscoop.com/house-rules-committee-advances-ndaa-fisa-section-702-reauthorization/)
- [Researchers baited AI agents with retro video games. It worked.](https://cyberscoop.com/tracebit-research-retro-video-games-distract-ai-hacking-agents/)
- [Akira ransomware gang’s infrastructure seized in 12-country crackdown](https://cyberscoop.com/akira-ransomware-gangs-infrastructure-seized-in-12-country-crackdown/)
- [The FCC must secure the nervous system of the AI age](https://cyberscoop.com/fcc-chinese-optical-transceivers-ai-data-center-security-op-ed/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [Blockchain-Powered Malware: How 16 Open VSX Extensions Turned Ethereum into C2](https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/)
- [Booba Project: A New Extortion Group Targeting Healthcare](https://unit42.paloaltonetworks.com/booba-project-extortion/)

### Microsoft Security Blog
- [Microsoft named an Overall Leader in the KuppingerCole Analysts Leadership Compass AI-SPM 2026](https://www.microsoft.com/en-us/security/blog/2026/12/15/microsoft-named-an-overall-leader-in-the-kuppingercole-analysts-leadership-compass-ai-spm-2026/)
- [Agentic offensive framework used in software supply chain attack affecting hundreds](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [Apple Patches December 2026, (Tue, Dec 15th)](https://isc.sans.edu/diary/rss/33626)
- [ISC Stormcast For Tuesday, December 15th, 2026 https://isc.sans.edu/podcastdetail/10218, (Tue, Dec 15th)](https://isc.sans.edu/diary/rss/33624)

### Securelist (Kaspersky)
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