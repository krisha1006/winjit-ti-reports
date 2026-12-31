# Winjit Daily TI Digest — 2026-12-31

_Auto-generated. Window: last ~24h. Fetched at 2026-12-31T10:25:42.217059+00:00Z_

**At a glance:** 8 new KEV · 90 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-107105 | Trellix | Trellix HX Console | Trellix HX Console Authentication Bypass Using an Alternate Path or Channel Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-149566 | Broadcom | VMware vCenter | Broadcom VMware vCenter OS Command Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-13403 | Trellix | Trellix HX Console | Trellix HX Console Server-Side Request Forgery Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-107101 | Trellix | Trellix HX Console | Trellix HX Console Authentication Bypass by Spoofing Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-94182 | PaperCut | PaperCut NG/MF | PaperCut NG/MF Weak Authentication Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-160616 | PaperCut | PaperCut NG/MF | PaperCut NG/MF Insufficient Granularity of Access Control Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-160618 | PaperCut | NG/MF | PaperCut MF External Control of File Name or Path Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-160619 | PaperCut | MF | PaperCut MF Deserialization of Untrusted Data Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-161538 | 10.0 | 0.9% | A flaw has been found in Star Micronics TSP100 up to 20261202. Affected by this issue is some unknown functionality of the component Telnet Service/Web Management Interface. This manipulation causes h |
| CVE-2026-161581 | 10.0 | 1.0% | A vulnerability was identified in Mercury B360G 1.0.5 Build 20241220 Rel.16619. Impacted is the function uhttpdSetPassword of the component Dms Web Management Daemon. The manipulation of the argument  |
| CVE-2026-162122 | 10.0 | 2.8% | A security vulnerability has been detected in Universidad de Chile SUCHAI Flight Software up to 3.0.0.rc-2. This affects the function obc_system of the file src/system/cmdOBC.c of the component OBC Co |
| CVE-2026-162635 | 10.0 | n/a | A weakness has been identified in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f96e1b. Impacted is the function power_control_api of the file platform/adcs/power_ |
| CVE-2026-162739 | 10.0 | n/a | A vulnerability was found in ICP DAS UA-2200 1.5.6.5/1.5.9.2. Affected by this vulnerability is the function Lan1_SetIpv4StaticIp/Lan2_SetIpv4StaticIp of the file /app/Web/Server/ArmAngstromInstructio |
| CVE-2026-162740 | 10.0 | n/a | A vulnerability was determined in ICP DAS UA-5200 1.5.6.5/1.5.8.7. Affected by this issue is the function _GetWebAllLink_ of the file /app/Web/Server/ArmAngstromInstructionSet.js of the component Web  |
| CVE-2026-162178 | 9.9 | n/a | A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. This issue affects the function getVpnAccountCfg of the file /www/cgi-bin/cstecgi.cgi of the component VPN Lease Parser. This manipulatio |
| CVE-2026-162566 | 9.8 | n/a | openDCIM 20.01 before 26.02 contains an authentication bypass vulnerability in login_ldap.php that accepts the default LDAP_Debug_Password emergency credential regardless of configured authentication  |
| CVE-2026-162574 | 9.8 | n/a | Craftplan before 0.6.2 contains an incorrect privilege assignment vulnerability that allows unauthenticated attackers to create administrator accounts by supplying an unconstrained role argument durin |
| CVE-2026-162577 | 9.8 | n/a | Youtube-dl-REST through commit 77078080f2f8cfdcc046f172b6c5e40329b6d773 contains an OS command injection vulnerability in the POST /y2b/subtitle handler because locale validation is commented out. Una |
| CVE-2026-71999 | 9.8 | n/a | Robustel M1200 firmware before 5.3.7 contains an OS command injection vulnerability in the /weblogin endpoint that allows unauthenticated remote attackers to execute arbitrary commands as root. When u |
| CVE-2022-51038 | 9.8 | n/a | Virto Commerce Platform 3.0.0 before 3.216.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge JWT access tokens using a hard-coded signing key. Attackers  |
| CVE-2026-162879 | 9.8 | n/a | Magic before 23.5.19 contains a path traversal vulnerability in the unauthenticated download-pdf and download-txt endpoints that allows attackers to read any file under the files/ root via ../ sequenc |
| CVE-2026-162911 | 9.8 | n/a | MikoPBX 2021.1.54 before 2026.12.32 contains a dialplan injection vulnerability that allows unauthenticated attackers to inject Asterisk applications by embedding unfiltered SIP call data in ExecIf()  |
| CVE-2026-162819 | 9.3 | n/a | BaaRai ARTEX 0.7.2 contains a sandbox escape vulnerability that allows remote attackers to execute server-side JavaScript in the panel process by abusing unfiltered shared-browser Playwright MCP tools |
| CVE-2026-162826 | 9.3 | n/a | BaaRai ARTEX 0.7.2 contains a remote code execution vulnerability because sandboxCheckBrowserInput inspects only URL arguments and ignores the filename argument of shared-browser MCP tools. A maliciou |
| CVE-2026-162192 | 9.1 | n/a | A weakness has been identified in Tenda AC6 15.03.05.19/15.03.05.20. This affects the function GetUrlValue in the library /lib/libCfm.so. Executing a manipulation can lead to stack-based buffer overfl |
| CVE-2026-162891 | 9.1 | n/a | LibreChat before 0.9.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to sign in as other users by supplying unverified provider emails during Discord or OpenID  |
| CVE-2026-162896 | 9.1 | n/a | OAuth2 Proxy 7.5.1 before 7.15.5 contains an authentication bypass vulnerability that allows unauthenticated attackers to reach protected resources by exploiting inconsistent skip-auth path interpreta |
| CVE-2026-162910 | 9.0 | n/a | MikoPBX 2026.1.223 before 2026.12.32 contains a stored cross-site scripting vulnerability that allows attackers with SIP extension credentials to inject scripts via the device User-Agent header. When  |
| CVE-2026-162131 | 8.8 | n/a | A security vulnerability has been detected in Achal Dhir Open DHCP Server 2.01. The affected element is the function openSection of the file OpenDHCPServer.cpp. The manipulation leads to out-of-bounds |
| CVE-2026-162437 | 8.8 | n/a | xsdata before 26.11.1 contains a code injection vulnerability in its code generator that fails to escape QName namespace text and WSDL service constants in generated Python string literals. Attackers  |
| CVE-2026-162530 | 8.8 | n/a | FeatBit 5.3.1 before 6.1.6 contains an improper privilege management vulnerability that allows authenticated Developer users to mint over-privileged service tokens through CreateAccessTokenHandler and |
| CVE-2026-162586 | 8.8 | n/a | Pika before 0.3.1 contains an OS command injection vulnerability in GetInstallScript() that allows unauthenticated attackers to inject shell commands through the unescaped token query parameter. Attac |
| CVE-2026-162669 | 8.8 | n/a | LibVNCServer through 0.9.15 contains a heap-based buffer overflow in server-side scaling because rfbNewFramebuffer() does not invalidate cached scaled screens reused by rfbScalingFind(). Clients reque |
| CVE-2026-162899 | 8.8 | n/a | Streama 1.6.0 before 1.11.5 contains an authorization bypass vulnerability in ProfileController that allows authenticated users to modify other users' profiles by supplying arbitrary profile ids. Atta |
| CVE-2027-21409 | 8.8 | n/a | CyberPanel before 3.0.9 contains an OS command injection vulnerability in submitDomainCreation() that allows authenticated website owners to execute commands by injecting shell metacharacters. Attacke |
| CVE-2027-21410 | 8.8 | n/a | CyberPanel before 3.0.9 contains an OS command injection vulnerability in submitWebsiteCreation() that allows authenticated users to execute commands as root via unquoted mailDomain and openBasedir va |
| CVE-2026-162643 | 8.8 | n/a | A flaw has been found in DVDFab Passkey 8.0.3.10. The affected element is an unknown function in the library DVDFAB.SYS. This manipulation causes exposed ioctl with insufficient access control. The at |
| CVE-2026-162547 | 8.7 | n/a | Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an unrestricted file exposure vulnerability that allows unauthenticated remote attackers to access imported CRM data by direct |
| CVE-2026-162381 | 8.4 | 0.3% | A flaw was found in libqb's interprocess communication (IPC) implementation. When a client connects, a per-connection directory is created in a world-readable temporary filesystem and its ownership is |
| CVE-2026-162590 | 8.3 | n/a | Portr before 2.2.2 contains an authorization bypass vulnerability in the SSH server's forwardedTCPHandler that allows authenticated users to close other users' tunnels by sending cancel-tcpip-forward  |
| CVE-2026-162880 | 8.2 | n/a | pullfrog before 0.1.206 contains an improper privilege management vulnerability in the codex harness sandbox that leaves .codex/config.toml writable because it is omitted from read-only binds built by |
| CVE-2026-162887 | 8.2 | n/a | Asterisk through 24.0.0 contains an out-of-bounds write vulnerability in iax_parse_ies() of the chan_iax2 driver that allows unauthenticated remote attackers to corrupt memory by sending oversized IAX |
| CVE-2026-162434 | 8.1 | n/a | Budibase before 4.4.0 contains a missing authorization vulnerability in the public API table write endpoints that allows BASIC app users to modify tables by using an API key. Attackers holding a key m |
| CVE-2026-160789 | 8.1 | n/a | dibi from 2.3.0 before 4.2.9 and 5.x before 5.1.3 contains an SQL injection vulnerability in Translator::cb() that allows attackers to execute arbitrary SQL by supplying crafted values for the %lmt or |
| CVE-2026-162589 | 8.1 | n/a | SOGo before 5.12.15 contains a cross-site scripting vulnerability that allows unauthenticated remote attackers to execute script by bypassing the incomplete event handler filter in stringWithoutHTMLIn |
| CVE-2026-162808 | 8.1 | n/a | BaaRai ARTEX from 0.5.1 before 0.7.3 contains a rate limit bypass vulnerability that allows remote attackers to brute force the admin password by rotating IPv6 addresses. The loginLimiter.allow functi |
| CVE-2026-162897 | 8.1 | n/a | haproxy-auth-request from commit d1c9239 before commit a6dada1 contains an authentication bypass vulnerability in the auth-intercept action that retains client-supplied headers the authentication back |
| CVE-2026-162900 | 8.1 | n/a | Gately 0.3.0 before 0.8.3 contains an authentication bypass vulnerability in GitHub sign-in that allows attackers to spoof allowed identities by matching numeric IDs. Attackers can register a GitHub a |
| CVE-2026-162901 | 8.1 | n/a | Dolibarr ERP CRM 18.0.0 through 24.0.4 contains an authentication bypass vulnerability in google_oauthcallback.php that reads the id_token email claim without checking it exists. Unauthenticated attac |
| CVE-2026-162443 | 8.0 | n/a | GL.iNet glkvm-cloud 2.0.0 before 3.3.0 sets the sid session cookie without the HttpOnly flag via setCookieToken(), allowing low-privileged users to steal administrator sessions through proxied pages.  |
| CVE-2026-162575 | 8.0 | n/a | BlueKitchen BTstack before 1.8.3 contains an out-of-bounds write vulnerability in Bluetooth Mesh segmented PDU reassembly caused by inconsistent segment length handling. Attackers holding the subnet N |
| CVE-2026-162839 | 8.0 | n/a | BaaRai ARTEX from 0.7.1 before 0.7.3 contains a time-of-check time-of-use race condition in the workspace write, upload, delete and chat upload handlers that allows symlinked parent directories to rea |
| CVE-2026-162455 | 7.8 | n/a | Passenger 0.4.0 before 0.5.11 contains a workspace trust bypass vulnerability in UntrustedGit.Overrides() and UntrustedGit.DriversAsync() caused by decoding git config key names as UTF-8. Attackers ca |
| CVE-2026-162885 | 7.8 | n/a | QuickView 6.24.0.0 before 6.59.2.1 contains a heap out-of-bounds write vulnerability in the MiniTiff decoder caused by tile buffer sizes omitting bytes per sample. Attackers can convince users to open |
| CVE-2026-162539 | 7.6 | n/a | Formbricks before 4.7.0 contains an authorization bypass vulnerability that allows authenticated users to overwrite other tenants' integrations by supplying a victim environment id in the OAuth state  |
| CVE-2026-162568 | 7.6 | n/a | ContiNew Admin through 4.2.0 contains an authorization bypass vulnerability that allows authenticated users to access users outside their data scope by supplying arbitrary user IDs. Attackers with sys |
| CVE-2026-162659 | 7.6 | n/a | FeatBit before 6.1.6 contains an authorization bypass vulnerability that allows users with ManageRelayProxies in any organization to access other organizations' relay proxies by supplying their id. At |
| CVE-2026-162431 | 7.5 | n/a | Checkeasy 1.0.1 before 1.2.2 contains a regular expression denial of service vulnerability in the email() validator in src/index.ts due to ambiguous backslash matching in the address-literal pattern.  |
| CVE-2026-162175 | 7.5 | n/a | A weakness has been identified in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f96e1b. Affected by this issue is the function su_goto_script_seq of the file core/ |
| CVE-2026-162179 | 7.5 | n/a | A vulnerability has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Impacted is an unknown function of the file /usr/sbin/cwmpd. Such manipulation leads to resource consumption. The attack can be  |
| CVE-2026-162562 | 7.5 | n/a | PHPOffice PhpSpreadsheet through 2.4.10, 3.0.0 before 3.10.10, and 4.0.0 before 5.12.0 contains a denial of service vulnerability in Reader\Html because colspan and rowspan attribute values are used a |
| CVE-2026-162571 | 7.5 | n/a | Seal Report before 10.3.3 contains a missing authorization vulnerability in Report.UpdateViewParameter() that allows report users to set arbitrary view parameters with active HTML content. Attackers c |
| CVE-2026-162584 | 7.5 | n/a | Aralez before 0.96.2 contains an incorrect authorization vulnerability in forward authentication that allows unauthenticated attackers to reach protected upstreams when the auth service returns 301 or |
| CVE-2026-162591 | 7.5 | n/a | python-textile (textile) before version 4.0.7 contains a regular expression denial of service vulnerability in the noteRef() function where an unbounded language attribute pattern causes catastrophic  |
| CVE-2026-162662 | 7.5 | n/a | Ever Gauzy before 111.132.0 contains a missing authorization vulnerability that allows unauthenticated attackers to read cross-tenant data via the public /api/plugins and /api/plugin-categories/:id ro |
| CVE-2026-137675 | 7.5 | n/a | A vulnerability has been identified in RUGGEDCOM RMC8388 V5.X (All versions < V5.11.0), RUGGEDCOM RS416Pv2 V5.X (All versions < V5.11.0), RUGGEDCOM RS416v2 V5.X (All versions < V5.11.0), RUGGEDCOM RS9 |
| CVE-2026-162415 | 7.5 | n/a | A security flaw has been discovered in Tenda AC18 15.03.05.19(6318). This impacts the function formGetDhcpServer of the component httpd. Performing a manipulation of the argument dhcps.start results i |
| CVE-2026-162416 | 7.5 | n/a | A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200_B20190524. This affects the function setWiFiRepeaterConfig in the library lib/cste_modules/wireless.so. Such manipulation of the argument a |
| CVE-2026-162821 | 7.5 | n/a | BaaRai ARTEX from 0.7.1 before 0.7.3 contains an information disclosure vulnerability that allows credentials to bypass SafeText masking in chat bridge approval messages because masking runs on serial |
| CVE-2026-162554 | 7.5 | n/a | A vulnerability has been found in Tenda AC6 15.03.05.16. This vulnerability affects the function formGetDhcpServer of the component httpd. The manipulation of the argument dhcps.start leads to stack-b |
| CVE-2026-162555 | 7.5 | n/a | A vulnerability was found in Tenda AC6 15.03.05.16. This issue affects the function formGetSysToolDDNS of the component httpd. The manipulation of the argument adv.ddns1.pwd results in stack-based buf |
| CVE-2026-162556 | 7.5 | n/a | A vulnerability was determined in Tenda AC6 15.03.05.16. Impacted is the function formGetPortStatus of the component httpd. This manipulation of the argument wan.ipv6.en causes stack-based buffer over |
| CVE-2026-162875 | 7.5 | n/a | OpenSign 2.3.2 through 3.3.3 contains a missing authentication vulnerability in the signPdf Parse cloud function that allows unauthenticated attackers to sign documents as any signer. Attackers knowin |
| CVE-2026-162881 | 7.5 | n/a | Dify-Plus before 1.21.1-plus.2 contains an improper authentication vulnerability in DingTalkService.auto_create_user() that allows DingTalk directory members to log in as existing accounts by matching |
| CVE-2026-162883 | 7.5 | n/a | ireader media-server through 1.0.0 contains a buffer underwrite vulnerability in rtp_av1_unpack_obu_append() that allows remote RTP senders to modify heap memory before obu.arr. Attackers can send a s |
| CVE-2026-162884 | 7.5 | n/a | ireader media-server through 1.0.0 contains an integer underflow in sdt_read() in libmpeg/source/mpeg-sdt.c that allows remote attackers to trigger an out-of-bounds read via a small SDT section_length |
| CVE-2026-154266 | 7.5 | n/a | A flaw was found in the rsyslog imdtls input module. When a DTLS peer closed its session, imdtls could keep the session allocated until timeout. Further datagrams for that session could busy-loop the  |
| CVE-2026-82030 | 7.4 | n/a | Invoice Ninja through 5.14.3 contains a two-factor authentication bypass vulnerability in the OAuth login endpoint POST /api/v1/oauth_login. The password login calls verifyTwoFactor() before returning |
| CVE-2026-68774 | 7.4 | n/a | A vulnerability has been identified in RUGGEDCOM RMC8388 V5.X (All versions < V5.10.0), RUGGEDCOM RS416Pv2 V5.X (All versions < V5.10.0), RUGGEDCOM RS416v2 V5.X (All versions < V5.10.0), RUGGEDCOM RS9 |
| CVE-2026-162806 | 7.4 | n/a | BaaRai ARTEX from 0.7.0 before 0.7.2 contains a symlink-based sandbox escape in ask_operator that allows compromised task workers to read root-owned panel files. Attackers using indirect prompt inject |
| CVE-2026-162809 | 7.4 | n/a | BaaRai ARTEX before 0.7.3 contains an improper certificate validation vulnerability that allows man-in-the-middle attackers to impersonate the configured HTTPS global egress proxy because InsecureSkip |
| CVE-2026-162838 | 7.4 | n/a | BaaRai ARTEX from 0.7.1 before 0.7.3 contains an egress policy bypass in the shared-browser guard that allows prompt-injected agents to reach internal services by using the unblocked browser_evaluate  |
| CVE-2026-162888 | 7.4 | n/a | Semaphore UI before 2.20.23 contains an improper certificate validation vulnerability in tryFindLDAPUser() in api/login.go, which hardcodes InsecureSkipVerify when ldap_needtls is enabled. Man-in-the- |
| CVE-2026-162892 | 7.4 | n/a | Itsaplan through 2.2.0 contains an improper restriction of excessive authentication attempts vulnerability in packages/auth/src/index.ts that keys sign-in rate limits on the client-supplied X-Forwarde |
| CVE-2026-161540 | 7.3 | 0.3% | A vulnerability was found in Xinhu Rainrock RockOA up to 2.7.7. This vulnerability affects the function backAction of the file webmain/task/api/qywxplatAction.php of the component qywxplat WeCom Callb |
| CVE-2026-162042 | 7.3 | 0.3% | A weakness has been identified in Mes-Open OpenMes up to 0.30.1. Impacted is an unknown function of the file backend/database/seeders/BakeryDemoSeeder.php of the component Example-Company Demo Seeders |
| CVE-2026-162084 | 7.3 | 0.5% | A vulnerability was determined in Jeecg JeecgBoot up to 3.9.6. Affected by this vulnerability is an unknown functionality of the file DesignReportController.java of the component JimuReport. This mani |
| CVE-2026-162183 | 7.3 | n/a | A vulnerability was determined in Tencent WeKnora 0.8.2/0.8.3/0.9.0/0.9.1. The impacted element is the function CreateKnowledgeFromFile of the file internal/application/service/knowledge_create.go of  |
| CVE-2026-162187 | 7.3 | n/a | A weakness has been identified in letta-ai letta-code up to 0.34.124. Affected is the function normalizeScopePath of the file src/permissions/read-only-shell.ts of the component Permission Checker. Th |
| CVE-2026-162191 | 7.3 | n/a | A security flaw has been discovered in Angular2Guy AngularAndSpring up to 07a140bf350820164e117b3302763dd771eeb311. The impacted element is an unknown function of the file backend/src/main/resources/a |
| CVE-2026-162560 | 7.3 | n/a | A security vulnerability has been detected in doramart DoraCMS up to 1.1.1. This impacts an unknown function of the file routes/system.js. The manipulation leads to unrestricted upload. The attack may |
| CVE-2026-162639 | 7.3 | n/a | A security flaw has been discovered in kylephillips simple-locator 2.0.2/2.0.3/2.0.4. This affects the function taxonomyJoins of the file app/Services/LocationSearch/LocationSearch.php of the componen |
| CVE-2026-162641 | 7.3 | n/a | A security vulnerability has been detected in lrnselfreliance WROLPi up to 0.40.0-beta. This issue affects the function run_single_file/take_screenshot/extract_readability of the file docker/archive/m |
| CVE-2026-105159 | 7.1 | n/a | LangBot from 4.11.0-beta.5 before 4.12.2 contains a stored cross-site scripting vulnerability in the public /api/v1/files/media endpoint, which serves cached chat media using an attacker-declared MIME |
| CVE-2026-162578 | 7.1 | n/a | Dograh before 1.56.0 contains an authorization bypass vulnerability that allows authenticated users to access other organizations' storage objects by supplying an arbitrary s3_key to process-document. |
| CVE-2026-162673 | 7.1 | n/a | ireader media-server through 1.0.0 contains a heap buffer underwrite vulnerability in libmkv that allows attackers to corrupt memory by supplying EBML unknown-size string or binary elements. Attackers |
| CVE-2026-162674 | 7.1 | n/a | ireader media-server through 1.0.0 contains an integer overflow in libmov's mov_read_stsz(), mov_read_stz2() and mov_read_stsc() that leads to a heap buffer overflow. Attackers can supply a crafted MP |
| CVE-2026-162873 | 7.1 | n/a | DRYTRIX TimeTracker 4.0.0 before 5.25.1 contains a missing authorization vulnerability in /api/v1/inventory endpoints that accept project scopes instead of inventory permissions. Authenticated users l |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-2c6f-j3pc-fh7r | CVE-2026-162745 | low | A flaw has been found in Froala WYSIWYG Editor up to 5.6.0. The impacted element is the function... |
| GHSA-r94c-hmc4-4w6p | CVE-2026-162853 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-765j-vr38-xhv3 | CVE-2026-162743 | medium | A weakness has been identified in activepieces 0.94.0/0.95.0. This issue affects the function... |
| GHSA-3gg4-h3mv-96g7 | CVE-2026-162851 | medium | Missing Authorization vulnerability in WPExperts APIExperts Square for WooCommerce woosquare... |
| GHSA-p398-9q9m-7w2f | CVE-2026-162744 | medium | A security vulnerability has been detected in Documenso 2.13.0/2.21.1/2.22.0/2.23.1. Impacted is... |
| GHSA-5m3j-xc38-8ww6 | CVE-2026-162741 | low | A vulnerability was identified in GridLAB-D 5.0/5.1/5.2/5.3.0/6.0. This affects the function... |
| GHSA-3jm6-j7mq-qjxp | CVE-2026-162742 | low | A security flaw has been discovered in sveltejs svelte up to 5.64.0. This vulnerability affects... |
| GHSA-8c84-86v5-fhxq | CVE-2026-162930 | high | lib/lz4frame.c in LZ4 1.11.x before 1.12.0 can have an LZ4F_compressUpdate out-of-bounds heap... |
| GHSA-mqc6-m4j2-p75h | CVE-2026-162643 | high | A flaw has been found in DVDFab Passkey 8.0.3.10. The affected element is an unknown function in... |
| GHSA-vm2w-3598-x2f9 | CVE-2026-162739 | critical | A vulnerability was found in ICP DAS UA-2200 1.5.6.5/1.5.9.2. Affected by this vulnerability is... |
| GHSA-5mfh-hh8r-7m87 | CVE-2026-162740 | critical | A vulnerability was determined in ICP DAS UA-5200 1.5.6.5/1.5.8.7. Affected by this issue is the... |
| GHSA-fjhq-5p43-cw53 | CVE-2026-159961 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-2757-22fj-9j57 | CVE-2026-162612 | medium | Missing Authorization vulnerability in Kaliforms Kali Forms kali-forms allows Exploiting... |
| GHSA-gqjv-v68w-vph6 | CVE-2026-162617 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-93fh-jxjr-3j77 | CVE-2026-159946 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-4g6p-f656-h69v | CVE-2026-159940 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-567q-9mvg-xr95 | CVE-2026-162849 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-m4vp-5gg4-w3q7 | CVE-2026-160011 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-wf5x-x252-2jx7 | CVE-2026-162611 | medium | Insertion of Sensitive Information into Externally-Accessible File or Directory vulnerability in... |
| GHSA-2g9f-97r5-pmqf | CVE-2026-159949 | medium | Missing Authorization vulnerability in WP Desk Flexible Subscriptions flexible-subscriptions... |
| GHSA-cjpm-3799-qx3f | CVE-2026-159984 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-cx4q-p62w-xhfg | CVE-2026-159948 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-94m7-95j3-pfpw | CVE-2026-159892 | high | Cross-Site Request Forgery (CSRF) vulnerability in MantraBrain Yatra yatra allows Cross Site... |
| GHSA-wmfv-3xh3-pcqr | CVE-2026-159881 | high | Allocation of Resources Without Limits or Throttling vulnerability in WS Form WS Form LITE ws... |
| GHSA-p33q-95p8-65fx | CVE-2026-157190 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Mr.Hi Smart+ | everest |  | 2026-12-31T04:05:46.033836+00:00 |
| health and life AG | everest | CH | 2026-12-31T03:10:59.829424+00:00 |
| Palm Beach County | Wasp | US | 2026-12-31T03:02:18.996866+00:00 |
| Dieckhoff Textilsysteme | payload | DE | 2026-12-30T22:52:19.866179+00:00 |
| Süße Schachtel Manufaktur | payload | DE | 2026-12-30T22:50:38.566530+00:00 |
| Openly | CuckLeaks | US | 2026-12-30T22:31:21.027244+00:00 |
| arnamarketing.com | BrainCipher | BR | 2026-12-30T20:51:20.641543+00:00 |
| US Conec | rhysida | US | 2026-12-30T20:39:46.160241+00:00 |
| Waller County Sheriff Office | rhysida | US | 2026-12-30T15:03:25.426975+00:00 |
| MIBA College | Nothing | MM | 2026-12-30T09:38:03.557411+00:00 |
| Blue Cross and Blue Shield of Illinois | N0n | US | 2026-12-30T03:25:55.301849+00:00 |
| S___ L__ | Sub-Rosa |  | 2026-12-30T02:45:58.942328+00:00 |
| Blue Cross Blue Shield of Arizona | N0n | US | 2026-12-30T00:25:51.131584+00:00 |
| Blue Cross and Blue Shield of Texas | N0n | US | 2026-12-30T00:25:11.722135+00:00 |
| Blue Cross Blue Shield of Oklahoma | N0n | US | 2026-12-30T00:24:36.025944+00:00 |
| Blue Cross and Blue Shield of Montana | N0n | US | 2026-12-30T00:24:00.073717+00:00 |
| Berger Logistik | qilin | DE | 2026-12-30T18:23:43.948822+00:00 |
| Amerilodge Group | qilin | US | 2026-12-30T18:23:06.926892+00:00 |
| National Beverage | qilin | US | 2026-12-30T18:22:27.298594+00:00 |
| Exodus | Red John |  | 2026-12-30T18:07:35.710745+00:00 |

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
| 193.47.62.149 | 10 |
| 46.151.178.14 | 9 |
| 64.62.197.92 | 9 |
| 66.132.159.92 | 9 |
| 66.132.172.129 | 9 |
| 66.132.186.164 | 9 |
| 66.132.195.61 | 9 |
| 66.132.195.105 | 9 |
| 93.174.95.106 | 9 |
| 167.94.146.52 | 9 |
| 167.94.146.58 | 9 |
| 167.94.146.62 | 9 |
| 193.47.62.153 | 9 |
| 2.57.121.112 | 8 |
| 3.129.187.38 | 8 |
| 35.210.173.193 | 8 |
| 45.156.128.119 | 8 |
| 51.158.205.47 | 8 |
| 65.49.1.122 | 8 |
| 65.49.1.172 | 8 |

### OpenPhish (live phishing URLs)
- https://www.whatasapp.team/ws
- https://www.whatsaqq.team/ws
- https://www.whastapp.chat/ws
- https://www.whtsapp.hk/ws/
- https://www.whstasapp.team/ws
- https://www.roblox.com.in/users/480245586/profile
- http://suividossier.eu/
- https://ghuriies.weebly.com/
- https://hasanjamali.ir/invitee/download.html
- http://32confirm2systems.leadforge.lifestyle/
- https://www.roblox.ly/users/5593758639/profile
- https://www.roblox.ly/users/9059095021/profile#!#creations
- https://verified-page-new-2358.netlify.app/
- https://request-label-1356355851.pages.dev/help/contact/337497591186154
- https://blainebrasseur-cubuvia.pages.dev/help/contact/845111029706857appeals/submit-appeal-form/returnappeals/submit-appeal-form/
- https://blainebrasseur-cubuvia.pages.dev/2606%3A4700%3A310c%3A%3Aac42%3A2f05appeals/appeals/submit-appeal-form/appeals/submit-appeal-form/
- https://request-label-1356355851.pages.dev/help/contact/276450662685179
- https://blainebrasseur-cubuvia.pages.dev/2606%253A4700%253A310c%253A%253Aac42%253A2f05appeals/submit-appeal-form/appeals/submit-appeal-form/
- https://blainebrasseur-cubuvia.pages.dev/2606%253A4700%253A310c%253A%253Aac42%253A2f05appeals/appeals/
- https://blainebrasseur-cubuvia.pages.dev/2606%253A4700%253A310c%253A%253Aac42%253A2f05appeals/appeals/submit-appeal-form/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| N/A | https://pdrm.maybarfk.com/ |
| N/A | https://pdrm.baccpdmc.com/ |
| N/A | https://pdrm.baccpdm.com/ |
| N/A | https://maxis.mycunsgc.com/ |
| N/A | https://pdrm.mybayaradb.com/ |
| N/A | https://id.bniback.com/ |
| N/A | https://pdrm.bayarad.com/ |
| N/A | https://pdrm.mybayaradc.com/ |
| N/A | https://atlantianpress.com/?gad_source=1&amp;gad_campaignid=23182792784&amp;gbraid=0AAAABB2801gsBApqSaLr8nxJ2XMVaL7YN&amp;gclid=EAIaIQobChMImbTLuf7nkAMVUk1HAR3rhy1kEAAYASAAEgK06fD_BwE |
| N/A | https://ld.mandiric.com/ |
| N/A | https://maxis.mymancn.com/ |
| N/A | https://my.maypdrm.com/ |
| N/A | https://my.checkshopee.com/ |
| N/A | https://id.mandiribkc.com/ |
| N/A | https://apply21.gacareertalent.com/ |
| N/A | https://pdrm.maychkvn.com/ |
| N/A | https://id.mandirica.com/ |
| N/A | https://maxis.mycnixn.com/ |
| 7.8 | https://bncapp2026.vercel.app/ |
| 7.8 | https://bcnsolctdes2026-ve.vercel.app/ |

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
- 1.13.13.239
- 1.13.79.144
- 1.14.1.5
- 1.14.190.31
- 1.15.156.83
- 1.15.86.179
- 1.162.202.173
- 1.174.8.158
- 1.179.247.18
- 1.179.78.146
- 1.187.171.173
- 1.187.171.36
- 1.187.171.48
- 1.187.218.68
- 1.194.219.250
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.22.229.211

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.14.3.170
- 1.170.212.186
- 1.192.129.106
- 1.192.216.192
- 1.193.63.202
- 1.193.63.32
- 1.20.151.114
- 1.204.35.207
- 1.208.108.242
- 1.221.65.174
- 1.24.16.10
- 1.24.16.101
- 1.24.16.103
- 1.24.16.120
- 1.24.16.127
- 1.24.16.13
- 1.24.16.132
- 1.24.16.136
- 1.24.16.138

## News (last ~36h, across outlets)
### The Hacker News
- [Anthropic Also Faced Cyberattack Similar to One That Led to Google’s Gemini 4 Code Theft](https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html)
- [CISA Flags 8 Actively Exploited Flaws in Trellix HX, VMware vCenter, and PaperCut](https://thehackernews.com/2026/12/cisa-flags-8-actively-exploited-flaws.html)
- [Google Rolls Out Post-Quantum TLS Protection for Supported Android 12 and Newer Devices](https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html)
- [NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries](https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html)
- [Zoho Confirms Hackers Stole Customer Data After Compromising Two Employee Accounts](https://thehackernews.com/2026/12/zoho-confirms-hackers-stole-customer.html)
- [AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure](https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html)
- [Hacker Exploits Critical Citrix NetScaler Flaw to Obtain 94 Unauthorized Sessions in 8 Seconds](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html)
- [Ubiquiti Patches Critical Authentication Bypass Flaw in UniFi Routers, Gateways, and Firewalls](https://thehackernews.com/2026/12/ubiquiti-patches-critical.html)
- [New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions](https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html)
- [Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos](https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html)
- [CISA Flags 4 Actively Exploited Flaws in GLPI, CAREL and Nu.Validator Behind W3C Breach](https://thehackernews.com/2026/12/cisa-flags-4-actively-exploited-flaws.html)
- [Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials](https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html)

### BleepingComputer
- [Vim flaw lets a crafted text file run commands when opened](https://www.bleepingcomputer.com/news/security/vim-flaw-lets-a-crafted-text-file-run-commands-when-opened/)
- [NSA confirms weaknesses in ECC, DSA, and Diffie-Hellman cryptography](https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/)
- [Princess Cruises phishing emails use real customer booking data](https://www.bleepingcomputer.com/news/security/princess-cruises-phishing-emails-use-real-customer-booking-data/)
- [Fake IT support hackers moved 44 GB of data to the cloud in 80 minutes](https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/)
- [Apache Software Foundation discloses breach, resets credentials](https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/)
- [Webinar: Why protecting passwords is no longer enough](https://www.bleepingcomputer.com/news/security/webinar-why-protecting-passwords-is-no-longer-enough/)
- [26-year-old Linux glibc flaw gives hackers root on most distros](https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/)
- [Coinbase says Christmas Day hack didn't affect customer funds](https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/)
- [New BunkerBuster Linux kernel flaw lets attackers bypass firewalls](https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/)

### Krebs on Security
- [Happy 17th Birthday to KrebsOnSecurity.com](https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/)

### Dark Reading
- [Africa, Latin America Face Cyber-Risks as Digital Transformation Accelerates](https://www.darkreading.com/cyber-risk/africa-latin-america-cyber-risks-digital-transformation)
- [Why One-Size-Fits-All AI Governance Fails in APAC](https://www.darkreading.com/cybersecurity-operations/one-size-ai-governance-fails-apac)
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
- [Zoho Customer Data Exfiltrated in Social Engineering Attack](https://www.securityweek.com/zoho-customer-data-exfiltrated-in-social-engineering-attack/)
- [US Government Names Crypto Algorithms at Risk From AI Discoveries](https://www.securityweek.com/us-government-names-crypto-algorithms-at-risk-from-ai-discoveries/)
- [CISA Urges Immediate Patching of Seven Exploited Vulnerabilities](https://www.securityweek.com/cisa-urges-immediate-patching-of-seven-exploited-vulnerabilities/)
- [Oscar Health Data Breaches Impact 8.1 Million People](https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/)
- [Wyoming Becomes Fourth State to Declare Cyber Emergency in December](https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/)
- [Critical ByteDance AI Agent Vulnerability Exploited in Attacks](https://www.securityweek.com/critical-bytedance-ai-agent-vulnerability-exploited-in-attacks/)
- [ezTaxReturn Data Breach Impacts 2.6 Million People](https://www.securityweek.com/eztaxreturn-data-breach-impacts-2-6-million-people/)

### The Record
- [Intelligence and security agencies specify four cryptologic algorithms that need attention now](https://therecord.media/nsa-cisa-dni-nist-specify-four-cryptologic-algorithms-for-upgrades)
- [Snap to pay $350 million and make sweeping changes in deal over child safety harms](https://therecord.media/snapchat-state-attorney-generals-lawsuit-proposed-settlement)
- [Rhode Island cancels New Year court dates after cyberattack](https://therecord.media/rhode-island-cancels-court-dates-after-incident)
- [Singapore grapples with wave of cyberattacks as HIV treatment provider discloses ransom demand](https://therecord.media/singapore-cyberattacks-hiv-ai)
- [Slovakia confirms cyberattack on government systems](https://therecord.media/slovakia-cyberattack-government-office)

### Infosecurity Magazine
_No new items / feed unavailable this run._

### CyberScoop
- [Some encryption algorithms need to be mitigated ‘immediately,’ federal agencies warn](https://cyberscoop.com/federal-agencies-warn-mitigate-encryption-algorithms-post-quantum-immediately/)
- [How AI can help federal cyber defenders outpace adversaries](https://cyberscoop.com/ai-federal-cyber-defenders-outpace-adversaries-crogl-op-ed/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [Clear Rules, Creative Excuses: What Using ARTEX Teaches Us About Guardrails](https://unit42.paloaltonetworks.com/what-using-artex-teaches-us-about-guardrails/)

### Microsoft Security Blog
- [Turning threat intelligence into action: Strengthening defenses against emerging AI-powered attacks](https://www.microsoft.com/en-us/security/blog/2026/12/30/turning-threat-intelligence-into-action-strengthening-defenses-against-emerging-ai-powered-attacks/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [People Remember how you Make them Feel, (Wed, Dec 30th)](https://isc.sans.edu/diary/rss/33662)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

### CrowdStrike Blog
- [Defend Against Agentic Offensive Frameworks with the Falcon Platform](https://www.crowdstrike.com/en-us/blog/stop-agentic-offensive-frameworks-falcon-platform/)
- [CrowdStrike Named a Visionary Leader in Two 2026 Frost Radar&trade; Reports for Exposure Management](https://www.crowdstrike.com/en-us/blog/crowdstrike-leader-frost-radar-exposure-management/)
- [ARTEX Has Called In Your Access Debt](https://www.crowdstrike.com/en-us/blog/artex-has-called-in-your-access-debt/)
- [Investigate AI Threats with Falcon Guardian and CrowdStrike MCP](https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/)
- [CrowdStrike Capabilities Aligned to the CISA Logging Reference Architecture](https://www.crowdstrike.com/en-us/blog/crowdstrike-cisa-logging-reference-architecture/)
- [How the Falcon Platform Defends Against CVE-2026-142748 (NemesIIS)](https://www.crowdstrike.com/en-us/blog/crowdstrike-falcon-platform-defends-against-nemesiis/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal