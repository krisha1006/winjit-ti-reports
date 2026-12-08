# Winjit Daily TI Digest — 2026-12-08

_Auto-generated. Window: last ~24h. Fetched at 2026-12-08T14:04:21.367107+00:00Z_

**At a glance:** 1 new KEV · 63 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-145693 | Microsoft | Exchange Server | Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-145767 | 10.0 | 2.1% | A vulnerability has been found in Edimax BR-6288ACL 1.12. Impacted is the function formAccept of the file /goform/formAccept. Such manipulation of the argument submit-url leads to command injection. T |
| CVE-2026-145769 | 10.0 | 2.6% | A vulnerability was determined in Edimax BR-6288ACL up to 1.12. The impacted element is an unknown function of the file /goform/formWlanMP. Executing a manipulation of the argument e2pTxFreqOffset can |
| CVE-2026-145771 | 10.0 | 2.6% | A security flaw has been discovered in Edimax BR-6288ACL up to 1.12. This impacts the function wlgetHiddenSSIDinfo5g of the file /goform/formWlbasic5G. The manipulation of the argument repeaterSSID re |
| CVE-2026-145858 | 10.0 | 2.1% | A flaw has been found in Edimax BR-6288ACL 1.12. Affected by this issue is the function mp of the file /goform/mp. Executing a manipulation of the argument command can lead to os command injection. It |
| CVE-2026-145892 | 10.0 | n/a | A security vulnerability has been detected in D-Link DCS-6501LH 3.03.02. This affects the function ValidateAuthorizationHeader of the component RTSP Server. Such manipulation of the argument Username  |
| CVE-2026-145893 | 10.0 | n/a | A vulnerability was detected in D-Link DCS-6501LH 3.03.02. This vulnerability affects the function ExecuteOneAccept of the file aoni_ipc of the component mydlink StreamProxy. Performing a manipulation |
| CVE-2026-120171 | 10.0 | n/a | A configuration issue in affected SAP Commerce Cloud deployments resulted in unintended external access to a component within the environment. An unauthenticated attacker could use this access to perf |
| CVE-2026-120164 | 10.0 | n/a | SAP Kyma API Gateway does not correctly enforce authorization rules when certain routing configurations overlap. An unauthenticated attacker could send specially crafted requests to reach protected fu |
| CVE-2026-144940 | 9.9 | n/a | A vulnerability was determined in Tenda AC5 03.03.14.11_multi_TDE01. Affected by this issue is the function app_set_ucloud_info_sn of the component Cloud Info Setter. Executing a manipulation of the a |
| CVE-2026-145883 | 9.9 | n/a | A security vulnerability has been detected in Tenda AC8 02.03.01.90_multi. This issue affects some unknown processing of the file /goform/setWifi. The manipulation of the argument wifiPwd leads to sta |
| CVE-2026-146728 | 9.9 | n/a | A security flaw has been discovered in D-Link DCS-931L 1.12.02/1.12.03. This impacts the function setSystemNetwork of the component alphapd. Performing a manipulation of the argument BonjourName resul |
| CVE-2026-146729 | 9.9 | n/a | A weakness has been identified in D-Link DCS931L and DCS932L 1.12.03/1.12.02. Affected is the function setSystemWireless of the component Wireless Configuration. Executing a manipulation of the argume |
| CVE-2026-146730 | 9.9 | n/a | A security vulnerability has been detected in D-Link DCS-931L 1.12.03. Affected by this vulnerability is the function WEPKeyLen of the component alphapd. The manipulation of the argument TxKey leads t |
| CVE-2026-146732 | 9.9 | n/a | A flaw has been found in D-Link DCS-931L up to 1.13.0. This affects the function setSystemCIFS of the file alphapd of the component CIFS Handler. This manipulation of the argument CifsServerFolder cau |
| CVE-2026-133354 | 9.9 | n/a | A privilege escalation flaw was found in OpenShift Operator Lifecycle Manager (OLMv0). When a ClusterServiceVersion lists a custom resource definition under customresourcedefinitions.owned, OLM genera |
| CVE-2026-146462 | 9.8 | n/a | The Electronic Bulletin Board System developed by Excellent Infotek has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete da |
| CVE-2026-137830 | 9.8 | n/a | HEOS (AIOS-6) firmware before 3.139.175 exposes a firmware update interface that does not require authentication. An unauthenticated attacker with network access to the device can upload a firmware pa |
| CVE-2026-143944 | 9.8 | n/a | HEOS (AIOS-6) firmware before 3.139.175 does not verify the authenticity of the root filesystem contained in firmware update packages. An unauthenticated attacker with network access to the device can |
| CVE-2026-121879 | 9.8 | n/a | A vulnerability has been identified in SICAM FCM Configurator (All versions). Directory Path Traversal that allows an attacker to overwrite local files, which subsequently can lead to arbitrary code e |
| CVE-2026-120166 | 9.6 | n/a | The SAP Cloud SDK for JavaScript OpenAPI Generator contains a code injection vulnerability when processing specially crafted OpenAPI specifications. The operation.pathPattern value is interpolated dir |
| CVE-2026-145860 | 9.1 | 0.7% | A vulnerability was found in Edimax BR-6288ACL 1.12. This vulnerability affects the function formWlSiteSurvey of the file /goform/formWlSiteSurvey. The manipulation of the argument ifname results in b |
| CVE-2026-120172 | 9.1 | n/a | SAP HANA allows an unauthenticated attacker with access to the SQL port(s) to leverage logical errors in memory management to cause a memory corruption. An unauthenticated attacker could exploit a cra |
| CVE-2026-146733 | 9.1 | n/a | A vulnerability has been found in D-Link DCS-931L up to 1.13.0. This vulnerability affects the function setSystemUserModify of the component alphapd. Such manipulation of the argument AdminID leads to |
| CVE-2026-146608 | 8.8 | n/a | DooTask 0.4.0 through 1.11.0 contains a path traversal vulnerability in FileController::content__office that allows authenticated users to write files outside the upload directory via an unnormalized  |
| CVE-2026-103862 | 8.8 | n/a | A vulnerability has been identified in Polarion V2506 (All versions < V2506.2610). Affected application contains a path traversal vulnerability due to insufficient restriction of server-side destinati |
| CVE-2026-133110 | 8.5 | n/a | Affected products do not properly restrict file system access in the filebrowser of the previous web pages. This could allow an authenticated attacker with file access permissions to "Read files" and  |
| CVE-2026-146603 | 8.2 | n/a | CRMEB 4.4.2 through 6.0.0 contains an authentication bypass in the customer service login that only verifies passwords when the submitted value is truthy. Attackers can submit the password string 0 wi |
| CVE-2026-146634 | 8.1 | n/a | supertokens-node before 22.1.2, 23.1.1, and 24.0.4 contains an open redirect vulnerability in appleRedirectHandlerPOST that allows unauthenticated attackers to steal OAuth credentials via an unsigned  |
| CVE-2026-146635 | 8.1 | n/a | supertokens-python before 0.29.3, 0.30.4, and 0.31.4 contains an open redirect vulnerability in apple_redirect_handler_post that leaks OAuth codes via unsigned state. Attackers can send crafted Apple  |
| CVE-2026-146751 | 8.1 | n/a | GuppY before 6.00.23 contains an authentication bypass vulnerability in isAdmin() in inc/func_boxes.php that compares visitor pseudos to configured administrator names using loose comparison. When dat |
| CVE-2026-146756 | 8.1 | n/a | ser2net from 4.2.1 before 4.6.10 contains a format string vulnerability that allows admin port clients to control controller_outputf() format arguments by sending YAML commands. Attackers can embed %p |
| CVE-2026-89109 | 8.1 | n/a | SAP NetWeaver Application Server ABAP and ABAP Platform do not perform sufficient authorization checks within certain internal components. An attacker with low privileges and specific remote-enabled a |
| CVE-2026-135681 | 8.1 | n/a | The web server of the affected products does not implement sufficient request-origin verification for previous web pages AWP parameter-write operations. An attacker could exploit this by enticing a lo |
| CVE-2026-146757 | 8.0 | n/a | BlueKitchen BTstack through 1.8.3 contains a heap-based buffer overflow in the AVRCP controller parser in src/classic/avrcp_controller.c because avrcp_parser_reset() does not clear attribute_value_off |
| CVE-2026-33860 | 8.0 | n/a | A vulnerability has been identified in Polarion V2506 (All versions < V2506.2610). Affected application is vulnerable to server side request forgery attack. This could allow an authenticated attacker  |
| CVE-2026-146660 | 7.8 | n/a | cogent3 before 2026.12.6 contains a code injection vulnerability that allows attackers to execute code by placing Python expressions in delimited table file cells evaluated with eval() in load_table.  |
| CVE-2026-146705 | 7.8 | n/a | Tavotsu basesec before 0.2.1 contains a code execution vulnerability that allows attackers to run JavaScript by placing rule files in a scanned project's ./rules directory. Attackers controlling a rep |
| CVE-2026-139947 | 7.8 | n/a | 7-Zip before 21.02, p7zip 16.02, and p7zip-project p7zip through 17.06 contain a heap-based buffer overflow in CHandler::Read of QcowHandler.cpp caused by an integer underflow in compressed cluster ca |
| CVE-2026-146836 | 7.8 | n/a | GitKraken Desktop before 12.7.1 contains a code execution vulnerability that allows attackers to run commands by setting core.fsmonitor in a repository's .git/config. Attackers can deliver a crafted r |
| CVE-2026-121004 | 7.8 | n/a | A vulnerability has been identified in Tecnomatix Plant Simulation V2504 (All versions < V2504.0021), Tecnomatix Plant Simulation V2606 (All versions < V2606.0008). The affected application is vulnera |
| CVE-2026-121005 | 7.8 | n/a | A vulnerability has been identified in Tecnomatix Plant Simulation V2504 (All versions < V2504.0021), Tecnomatix Plant Simulation V2606 (All versions < V2606.0008). The affected application does not p |
| CVE-2026-146604 | 7.5 | n/a | CRMEB 4.4.2 through 6.0.0 contains an unauthenticated sql injection vulnerability in the GET /api/store_list endpoint via the latitude parameter interpolated by SystemStoreDao::distance(). Attackers c |
| CVE-2026-146752 | 7.5 | n/a | Sleede Fab-manager 5.5.0 before 6.6.0 contains an sql injection vulnerability that allows unauthenticated attackers to inject ORDER BY expressions via the sort parameter of GET /api/products. Attacker |
| CVE-2026-146754 | 7.5 | n/a | tgt through 1.0.99 contains an uninitialized memory disclosure vulnerability that allows logged-in iSCSI initiators to read heap memory because iscsi_tcp_alloc_data_buf() does not clear read buffers.  |
| CVE-2026-146755 | 7.5 | n/a | tgt through 1.0.99 contains an integer overflow in iscsi_scsi_cmd_rx_start() that stores Expected Data Transfer Length in a signed int, preventing buffer allocation. Attackers logged into a target wit |
| CVE-2026-109792 | 7.5 | n/a | SAP NetWeaver Application Server for ABAP does not sufficiently validate certain input processed by an underlying cryptographic library. An unauthenticated attacker could send a specially crafted requ |
| CVE-2026-120162 | 7.5 | n/a | SAP Gateway does not properly initialize memory before including it in certain responses. An unauthenticated attacker could send a specially crafted request to receive a response containing sensitive  |
| CVE-2026-120174 | 7.5 | n/a | The SAP Extended Passport library did not properly validate certain incoming requests. An unauthenticated attacker could send specially crafted requests to crash the affected process. Repeated exploit |
| CVE-2026-120179 | 7.5 | n/a | SAP NetWeaver (Message Server) does not perform authentication checks for certain functionality. An unauthenticated attacker could invoke the affected functionality to retrieve sensitive information.  |
| CVE-2026-66769 | 7.5 | n/a | SAP CommonCryptoLib does not properly validate specially crafted input during the handling of certain cryptographic handshake requests. An unauthenticated attacker could send such input to trigger an  |
| CVE-2026-89123 | 7.5 | n/a | SAP NetWeaver Application Server for ABAP does not sufficiently validate certain input processed by an underlying cryptographic library. An unauthenticated attacker could send a specially crafted requ |
| CVE-2026-89132 | 7.5 | n/a | SAP SNC does not sufficiently validate incoming requests. An unauthenticated attacker could send a specially crafted request to the affected component, triggering an error condition that causes the co |
| CVE-2026-136161 | 7.5 | n/a | The PUT/GET service of the affected products does not properly validate incoming requests.  This could allow an attacker with network access to the PUT/GET service to trigger an out-of-bounds read fro |
| CVE-2026-136162 | 7.5 | n/a | The BRCV SFB of the affected products does not properly validate incoming data. This could allow a remote unauthenticated attacker to disrupt device communication and cause a denial-of-service conditi |
| CVE-2026-138155 | 7.5 | n/a | chiaki-ng 1.7.1 before 1.10.1 contains a stack buffer overflow vulnerability in get_stun_servers() in lib/src/remote/holepunch.c that copies downloaded STUN host lines with strcpy() without length che |
| CVE-2026-138156 | 7.5 | n/a | chiaki-ng 1.7.2 before 1.10.1 contains a stack buffer overflow vulnerability in get_stun_servers() in lib/src/remote/holepunch.c that allows whoever controls the downloaded IPv6 STUN host list to over |
| CVE-2026-138157 | 7.5 | n/a | chiaki-ng 1.7.1 before 1.10.1 contains a stack buffer overflow vulnerability in http_ps4_session_wakeup() that allows a party controlling the PlayStation Network user profile base URL response to over |
| CVE-2026-33859 | 7.5 | n/a | A vulnerability has been identified in Polarion V2506 (All versions < V2506.2512). Affected application is vulnerable to denial of service attack. An unauthenticated attacker could cause the ZooKeeper |
| CVE-2026-146607 | 7.4 | n/a | iFlytek SkillHub 0.2.4 through 0.2.30 lacks brute-force protection on 6-digit password reset codes, allowing unauthenticated attackers to take over accounts. Attackers can rotate Forwarded, X-Forwarde |
| CVE-2026-135833 | 7.4 | n/a | SAP NetWeaver Application Server ABAP (CCMS Monitoring) does not perform sufficient authorization checks in certain monitoring functions, allowing a low-privileged user to send specially crafted reque |
| CVE-2026-145878 | 7.3 | n/a | A vulnerability was found in jprocms up to 1.7.7. Affected is the function FileServiceImpl.createFile of the file /app-api/infra/file/upload of the component File Upload. The manipulation of the argum |
| CVE-2026-146578 | 7.1 | n/a | Buggregator Trap before 1.26.0 contains a cross-site WebSocket hijacking vulnerability that allows remote attackers to access the trap --ui WebSocket server because it accepts handshakes from any orig |
| CVE-2026-101197 | 7.1 | n/a | A vulnerability has been identified in SCALANCE LPE9403 (6GK5998-3GS00-2AC2) (All versions), SCALANCE LPE9423 (6GK5998-3GS10-2AC2) (All versions). The affected application is vulnerable to an out-of-b |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-xwph-c7rh-whqh | CVE-2026-92833 | unknown | An unprivileged process can write beyond the intended memory bounds through GPU operations in the... |
| GHSA-8rpx-6xp6-w9x4 | CVE-2027-1066 | unknown | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| GHSA-6cfx-5gqh-x37v | CVE-2026-144155 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-qp2h-3mcq-xg82 | CVE-2026-144153 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-rm34-4cwg-pf3m | CVE-2026-19095 | unknown | An unprivileged local process can access freed memory through GPU memory operations in the... |
| GHSA-8m6c-35h8-pj28 | CVE-2026-144116 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-22x6-xcwm-83m7 | CVE-2026-19096 | unknown | An unprivileged local process can access freed memory through GPU memory operations in the... |
| GHSA-x4cp-2w2c-2r99 | CVE-2026-144138 | medium | Missing Authorization vulnerability in Planet studio PlanetStudio Payment Gateway planetstudio... |
| GHSA-2mw4-rh9j-f7wf | CVE-2026-144146 | medium | Missing Authorization vulnerability in Welcart Welcart e-Commerce usc-e-shop allows Exploiting... |
| GHSA-rw6m-vfgg-978j | CVE-2026-7478 | unknown | An unprivileged local process can access freed memory through GPU memory operations in the... |
| GHSA-87jv-35fq-h737 | CVE-2026-144068 | medium | Missing Authorization vulnerability in POSIMYTH Innovations The Plus Addons for Elementor Page... |
| GHSA-6c57-cj75-p69g | CVE-2026-144152 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-v4v2-pchj-vqvm | CVE-2026-144073 | medium | Missing Authorization vulnerability in POSIMYTH Innovations The Plus Addons for Elementor Page... |
| GHSA-rmgx-4xp2-576j | CVE-2026-144074 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-xj79-hgg9-7r65 | CVE-2026-144115 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-mvq9-crw2-hvgc | CVE-2026-144064 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-rwxp-9chv-xcmh | CVE-2026-144066 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-f6r6-gfq8-3cpw | CVE-2026-144069 | medium | Missing Authorization vulnerability in POSIMYTH Innovations The Plus Addons for Elementor Page... |
| GHSA-qgxr-2qq8-4pff | CVE-2026-144013 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-fm32-326p-x46v | CVE-2026-144001 | medium | Insertion of Sensitive Information into Externally-Accessible File or Directory vulnerability in... |
| GHSA-4rxf-x8j3-c84f | CVE-2026-144025 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-35q8-rqgj-cvf9 | CVE-2026-144027 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-927v-7j25-r4rf | CVE-2026-144047 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-mg25-rmm6-f5xc | CVE-2026-144028 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-ghfc-2q75-jj5j | CVE-2026-144020 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Benigar Corporación | Wallstreet | ES | 2026-12-08T08:58:32.281676+00:00 |
| SAVANT CARE / OAK VIEW LAW GROUP / GRMTECH GROUP | morpheus | US | 2026-12-08T07:39:22.069654+00:00 |
| SAATI Deutschland GmbH | payload | DE | 2026-12-08T06:45:06.267372+00:00 |
| CeCon Computer Systems GmbH | payload | DE | 2026-12-08T06:44:08.693559+00:00 |
| Häcker Planungsbüro für Aufzugs- und Fördertechnik GmbH & Co. KG | payload | DE | 2026-12-08T06:43:11.772285+00:00 |
| SkyNet Italia | emperador | IT | 2026-12-08T01:54:24.782728+00:00 |
| ExxonMobil | Whitearmor | US | 2026-12-08T02:00:14.228833+00:00 |
| familywall.com | Kotik | GB | 2026-12-08T05:52:53.950624+00:00 |
| Meridian Bioscience | Vortex | US | 2026-12-07T22:58:18.819965+00:00 |
| Certara, Inc. | Vortex | US | 2026-12-07T22:03:52.984448+00:00 |
| Cabrini Health Australia | 2027 Dataleaks | AU | 2026-12-07T21:53:34.220015+00:00 |
| Mind Australia | 2027 Dataleaks | AU | 2026-12-07T21:53:00.591171+00:00 |
| Regis Healthcare | 2027 Dataleaks | AU | 2026-12-07T21:52:26.978104+00:00 |
| 4Cyte Pathology | 2027 Dataleaks | AU | 2026-12-07T21:51:52.447076+00:00 |
| Albury Wodonga Health | 2027 Dataleaks | AU | 2026-12-07T21:51:29.868076+00:00 |
| Latrobe Community Health Service | 2027 Dataleaks | AU | 2026-12-07T21:50:56.014119+00:00 |
| Everlight Radiology | 2027 Dataleaks |  | 2026-12-07T21:50:10.766840+00:00 |
| CompuGroup Medical | Vortex | DE | 2026-12-07T20:57:00.054325+00:00 |
| Halozyme | Vortex | US | 2026-12-07T20:56:23.828118+00:00 |
| Climate Pros | Vortex | US | 2026-12-07T20:55:48.076906+00:00 |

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
| 45.194.92.46 | 10 |
| 193.47.62.152 | 10 |
| 2.57.122.164 | 9 |
| 2.57.122.165 | 9 |
| 3.129.187.38 | 9 |
| 34.142.110.144 | 9 |
| 35.237.94.18 | 9 |
| 45.144.52.239 | 9 |
| 45.172.152.74 | 9 |
| 50.84.211.204 | 9 |
| 64.62.197.32 | 9 |
| 74.225.156.91 | 9 |
| 103.48.192.48 | 9 |
| 103.75.54.27 | 9 |
| 103.159.199.43 | 9 |
| 182.93.50.90 | 9 |
| 193.47.62.149 | 9 |
| 193.47.62.153 | 9 |
| 206.42.56.228 | 9 |
| 211.253.9.49 | 9 |

### OpenPhish (live phishing URLs)
- https://computadorasbuenas.com.mx/img/p/1/linkedinEN.html
- http://www.data-synchronization.vercel.app/
- http://id1063.media-agency-manage.com/
- http://netflix-azerbaycan.vercel.app/
- http://todo--facebook.blogspot.com/
- http://www.todo--facebook.blogspot.com/
- http://www.netflix-clone-rho-three-49.vercel.app/
- http://invite.greenseedcare.com/Iphone/
- https://clone01.netlify.app/
- http://nepropertymanagement.d2gu61dwu7u5ix.amplifyapp.com/
- https://www.messenger-clone-xi.vercel.app/
- http://messenger-clone-xi.vercel.app/
- https://messenger-clone-kappa.vercel.app/
- http://www.messenger-clone-kappa.vercel.app/
- https://znjmbwv.pages.dev/
- https://www.roblox.et/users/3836786822/profile
- https://metamask-docs-fbv47wj26-consensys-ddffed67.vercel.app/embedded-wallets/sdk/android
- https://metamask-docs-fbv47wj26-consensys-ddffed67.vercel.app/embedded-wallets/sdk/react-native
- https://metamask-docs-fbv47wj26-consensys-ddffed67.vercel.app/agent-wallet/reference/commands
- https://metamask-docs-fbv47wj26-consensys-ddffed67.vercel.app/agent-wallet

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| N/A | https://allegro.allegrolokalnie.xyz/bosch-tronic-comfort-compact-tr1/jntfgsw2yci8 |
| N/A | https://mail.paypay-card.610gm-kaiyun.cyou/W5GO3p |
| N/A | http://app.rewinate.com/ |
| N/A | https://niltglobal.com/klama/multi/ |
| N/A | http://allegro-lokalnie.juzone.cfd/ |
| N/A | https://scanned.page/vHe9Pi |
| N/A | http://stark-ertragstein.online/ |
| N/A | https://igaporevista.pages.dev |
| N/A | http://allegrolokainie.bondeb.cfd/bt8ko51to74p |
| N/A | https://olx.allegrolokalnie.xyz/bosch-tronic-comfort-compact-tr1/jntfgsw2yci8 |
| N/A | http://allegro-lokalnie.juzone.cfd/ma0ubxqf3k |
| N/A | http://allegro-lokalnie.267-65.top/ |
| N/A | https://bailletance.sbs/ |
| N/A | https://bncrdigital-op.bolt.host/ |
| N/A | https://mesventesvinted.com/captcha.php |
| N/A | https://mesventesvinted.com/ |
| N/A | https://cloudbedshotels.org/ |
| N/A | http://aletheianoesis.blogspot.com/ |
| N/A | https://icloud.delacion.com/ |
| N/A | https://support-utilisateurabonnementfamily.com/login.php |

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
- 1.12.207.124
- 1.12.55.80
- 1.13.156.111
- 1.13.17.89
- 1.13.9.242
- 1.14.174.234
- 1.141.32.230
- 1.15.24.14
- 1.168.26.175
- 1.179.247.18
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.220.198.126
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.234.27.159
- 1.234.53.65

### CINS Army (poorly-rated IPs)
- 1.117.232.51
- 1.14.3.170
- 1.15.14.29
- 1.157.41.29
- 1.157.96.129
- 1.170.196.184
- 1.183.226.174
- 1.189.41.213
- 1.192.129.106
- 1.193.63.125
- 1.198.30.247
- 1.20.163.165
- 1.20.173.200
- 1.205.48.23
- 1.223.11.69
- 1.24.16.102
- 1.24.16.106
- 1.24.16.11
- 1.24.16.110
- 1.24.16.131

## News (last ~36h, across outlets)
### The Hacker News
- [5 AI Attacks of 2026: What to Test on Your Website Now](https://thehackernews.com/2026/12/5-ai-attacks-of-2026-what-to-test-on.html)
- [Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw](https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html)
- [Google Releases Android 18 Beta 1 With NFC Relay Attack Protections and Rust PNG Codec](https://thehackernews.com/2026/12/google-releases-android-18-beta-1-with.html)
- [HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)
- [WhatsApp Rolls Out On-Device Scam Detection With End-to-End Encryption Preserved](https://thehackernews.com/2026/12/whatsapp-rolls-out-on-device-scam.html)
- [CISA Warns of Critical Microsoft Exchange Flaw Hackers Are Exploiting to Target Email Accounts](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)
- [AI-Assisted Hacker Breaches Apereo CAS Servers, Steals About 9,000 MFA Secrets](https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html)
- [⚡ Recap: Exchange 0-Day, iPhone Exploit Kits, AI-Powered Attacks, Fake MCP Servers and More](https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html)
- [The Detection Gap AI-driven Attackers Are Exploiting—And How to Close It](https://thehackernews.com/2026/12/the-detection-gap-ai-driven-attackers.html)
- [TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow Remote Code Execution](https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html)
- [Poland’s PM Says NSO Group Had Full Access to Data Gathered Through Pegasus Spyware](https://thehackernews.com/2026/12/polands-pm-says-nso-group-had-full.html)
- [Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html)
- [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html)
- [Apache Warns of Critical 9.8-Rated Submarine Vulnerability With No Patch Planned](https://thehackernews.com/2026/12/apache-warns-of-critical-98-rated.html)

### BleepingComputer
- [CISA orders feds to mitigate exploited Exchange flaw by Thursday](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/)
- [Australia Post discloses data breach affecting 5 million customers](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/)
- [Woolworths shuts down website, online shopping after new breach](https://www.bleepingcomputer.com/news/security/woolworths-shuts-down-website-online-shopping-after-new-breach/)
- [Fortra revokes all Cobalt Strike license keys after cyberattack](https://www.bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack/)
- [AARP takes systems offline over AI-related security concerns](https://www.bleepingcomputer.com/news/security/aarp-takes-systems-offline-over-ai-related-security-concerns/)
- [Hackers flood GitHub with fake Windows apps to spread infostealers](https://www.bleepingcomputer.com/news/security/hackers-flood-github-with-fake-windows-apps-in-clickfix-attacks/)
- [Hackers exploit NVIDIA driver flaws in NHN Cloud hypervisor breach](https://www.bleepingcomputer.com/news/security/hackers-exploit-nvidia-driver-flaws-in-nhn-cloud-hypervisor-breach/)
- [LG Energy Solution cyberattack disrupts global production](https://www.bleepingcomputer.com/news/security/lg-energy-solution-cyberattack-disrupts-global-production/)
- [HashiCorp GitHub breach exposes keys used to publish software](https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/)
- [Grand Theft Access: How GTA VI Became a Lure in a Cybercrime Ecosystem](https://www.bleepingcomputer.com/news/security/grand-theft-access-how-gta-vi-became-a-lure-in-a-cybercrime-ecosystem/)
- [DoorDash hack allegedly exposed 274 million email addresses](https://www.bleepingcomputer.com/news/security/doordash-hack-allegedly-exposed-274-million-email-addresses/)
- [TeamViewer urges customers to patch max severity RCE chain](https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/)
- [NRG Energy discloses data breach exposing customer information](https://www.bleepingcomputer.com/news/security/nrg-energy-discloses-data-breach-exposing-customer-information/)
- [CISA warns of Microsoft Azure vulnerability exploited in attacks](https://www.bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks/)
- [Microsoft warns of Exchange Server zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [CISA Adds Critical Azure API Flaw to KEV Catalog](https://www.darkreading.com/vulnerabilities-threats/cisa-adds-critical-azure-api-flaw-kev-catalog)
- [FBI: Artex Won't Wait for Human-Speed Containment Measures](https://www.darkreading.com/identity-access-management-security/fbi-artex-human-speed-containment-measures)
- [Access Reviews Are Compliance Theater; Here's What Actually Reduces Risk](https://www.darkreading.com/cybersecurity-operations/access-reviews-are-compliance-theater-what-reduces-risk)
- [Attackers Exploit Critical Microsoft Exchange Zero-Day Flaw](https://www.darkreading.com/vulnerabilities-threats/attackers-critical-microsoft-exchange-zero-day)

### SecurityWeek
- [HashiCorp Restricts Software Releases Following Cyberattack](https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/)
- [Cybersecurity M&A Roundup: 31 Deals Announced in November 2026](https://www.securityweek.com/cybersecurity-ma-roundup-31-deals-announced-in-november-2026/)
- [South Korean Battery Maker LG Energy Solution Resumes Production Following Cyberattack](https://www.securityweek.com/south-korean-battery-maker-lg-energy-solution-resumes-production-following-cyberattack/)
- [Researcher Earns $75,000 for Google.com Vulnerability](https://www.securityweek.com/researcher-earns-75000-for-google-com-vulnerability/)
- [Nestle Investigating Potential Cyberattack as Hackers Claim Data Theft](https://www.securityweek.com/nestle-investigating-potential-cyberattack-as-hackers-claim-data-theft/)
- [274 Million Emails Potentially Impacted by DoorDash Data Breach](https://www.securityweek.com/274-million-emails-potentially-impacted-by-doordash-data-breach/)
- [Method Security Hits $1.4 Billion Valuation With $140 Million Series B](https://www.securityweek.com/method-security-hits-1-4-billion-valuation-with-140-million-series-b/)
- [DOJ Outlines How Prosecutors Will Assess Corporate AI Safeguards](https://www.securityweek.com/doj-outlines-how-prosecutors-will-assess-corporate-ai-safeguards/)
- [US Power Giant NRG Reveals Customer Data Theft](https://www.securityweek.com/us-power-giant-nrg-reveals-customer-data-theft/)
- [Mixpanel Resets Credentials in Response to Cyberattack](https://www.securityweek.com/mixpanel-resets-credentials-in-response-to-cyberattack/)

### The Record
- [State Department confirms cyberattack on diplomat payment system](https://therecord.media/state-department-confirms-cyberattack-on-diplomat-payment-system)
- [Under pressure from Australia, Meta says it has removed 1.5 million under-16 accounts](https://therecord.media/australia-under-16-social-media-ban-meta)
- [UN Refugee Agency says 660,000 impacted by data breach](https://therecord.media/unhcr-says-660000-impacted-data-breach-refugees)
- [Greece takes tax portal offline amid investigation into cyberattack](https://therecord.media/greece-tax-portal-myaade-disruption)
- [Reddit agrees to nearly $19 million fine over alleged UK online child safety violations](https://therecord.media/reddit-online-safety-uk-fine)

### Infosecurity Magazine
- [Attacker Uses AI to Target Three Companies via Open-Source Single Sign-On Tool](https://www.infosecurity-magazine.com/news/attacker-ai-target-companies-via/)
- [Woolworths Australia Website Offline Following Suspected Cyber Incident](https://www.infosecurity-magazine.com/news/woolworths-australia-website/)
- [LG Energy Recovers After Cyber-Attack Forced Global Shutdown](https://www.infosecurity-magazine.com/news/lg-energy-recovers-cyberattack/)
- [South African Port Giant Transnet Reboots After Malware Incident](https://www.infosecurity-magazine.com/news/south-african-port-transnet-force/)
- [HashiCorp CI Breach Exposes Signing Keys for Terraform and Vault](https://www.infosecurity-magazine.com/news/hashicorp-ci-breach-signing-keys/)
- [OpenAI and Anthropic Find Weaknesses in Internet Cryptography](https://www.infosecurity-magazine.com/news/openai-anthropic-crypto-weaknesses/)
- [Reddit Withdraws Appeal Over £14.5m Data Privacy Fine](https://www.infosecurity-magazine.com/news/reddit-withdraws-appeal-145m-data/)
- [Microsoft Urges Exchange Server Vulnerability Mitigation Amid Exploitation Evidence](https://www.infosecurity-magazine.com/news/microsoft-exchange-server/)
- [MI6 Boss Warns of “Complex Cyber Disruption Ahead”](https://www.infosecurity-magazine.com/news/mi6-boss-warns-complex-cyber/)

### CyberScoop
- [Meta debuts WhatsApp scam alerts, powered by machine learning](https://cyberscoop.com/meta-whatsapp-scam-alert-on-device-machine-learning/)
- [Coordinated scam center compound crackdown in Asia nets arrests, IP address disconnections](https://cyberscoop.com/fbi-silent-push-operation-blackout-scam-centers-bangkok/)
- [Apereo hacks show how hard an experienced hacker can go with open-source AI tools](https://cyberscoop.com/crowdstrike-apereo-hacks-open-source-ai-tools/)
- [The FBI wants machine-speed defense. Can you trust the machine?](https://cyberscoop.com/ai-cyber-defense-machine-speed-trust-fbi-countershift/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [Palo Alto Networks AI Security Research Accepted to the NeurIPS 2026 Main Conference](https://unit42.paloaltonetworks.com/neurips-conference-ai-security-research/)

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Tuesday, December 8th, 2026 https://isc.sans.edu/podcastdetail/10208, (Tue, Dec 8th)](https://isc.sans.edu/diary/rss/33586)
- [Shoulders I Have Stood Upon, (Mon, Dec 7th)](https://isc.sans.edu/diary/rss/33584)
- [One Does Not Simply Panic About Agentic AI, (Mon, Dec 7th)](https://isc.sans.edu/diary/rss/33582)
- [ISC Stormcast For Monday, December 7th, 2026 https://isc.sans.edu/podcastdetail/10206, (Mon, Dec 7th)](https://isc.sans.edu/diary/rss/33580)

### Securelist (Kaspersky)
- [Kaspersky Security Bulletin 2026. Statistics](https://securelist.com/kaspersky-security-bulletin-2026-statistics/122209/)

### CrowdStrike Blog
- [LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)
- [CrowdStrike Integrates SGNL into Falcon to Advance Continuous Identity](https://www.crowdstrike.com/en-us/blog/crowdstrike-integrates-sgnl-into-falcon/)
- [Falcon Exposure Management Introduces Compensating Control Awareness](https://www.crowdstrike.com/en-us/blog/falcon-exposure-management-compensating-control-awareness/)
- [Preparing for Post-Quantum Cryptography: What Enterprises Can Do Today](https://www.crowdstrike.com/en-us/blog/preparing-for-post-quantum-cryptography/)
- [CrowdStrike Named a Leader in the 2026 Frost Radar&trade; for Endpoint Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-leader-in-2026-frost-radar-endpoint-security/)
- [Beyond the Container: Securing Kubernetes from Audit Logs to Runtime](https://www.crowdstrike.com/en-us/blog/securing-kubernetes-falcon-runtime-protection/)
- [How CrowdStrike SafeMind Decision Models Catch Malicious Prompts at Scale](https://www.crowdstrike.com/en-us/blog/crowdstrike-safemind-decision-models-catch-malicious-prompts/)
- [CrowdStrike Secures AI Agents and the AWS Workloads Behind Them](https://www.crowdstrike.com/en-us/blog/crowdstrike-secures-ai-agents-and-aws-workloads/)
- [Inside the Agents of Chaos Challenge: Winners, Insights, and Lessons Learned](https://www.crowdstrike.com/en-us/blog/crowdstrike-agents-of-chaos-challenge-winners-and-findings/)
- [How Session Token Theft Works and How CrowdStrike Stops It](https://www.crowdstrike.com/en-us/blog/how-session-token-theft-works-how-crowdstrike-stops-it/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal