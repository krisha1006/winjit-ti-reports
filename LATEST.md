# Winjit Daily TI Digest — 2026-12-30

_Auto-generated. Window: last ~24h. Fetched at 2026-12-30T10:26:54.511175+00:00Z_

**At a glance:** 4 new KEV · 61 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-161211 | Validator | Nu.Validator | Validator Nu.Validator Improper Control of Generation of Code Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-52728 | pluginsGLPI | GenericObject | pluginsGLPI GenericObject Improper Control of Generation of Code Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2020-15175 | GLPI Project / Teclib | GLPI | Teclib GLPI Files or Directories Accessible to External Parties Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-149358 | CAREL | boss Supervisors | CAREL boss Supervisors Use of Weak Credentials Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-161531 | 10.0 | n/a | A vulnerability was determined in TRENDnet TEW-673GRU 1.00B40. The affected element is an unknown function of the component httpd HNAP handler. This manipulation causes missing authorization. Remote e |
| CVE-2026-161538 | 10.0 | n/a | A flaw has been found in Star Micronics TSP100 up to 20261202. Affected by this issue is some unknown functionality of the component Telnet Service/Web Management Interface. This manipulation causes h |
| CVE-2026-161581 | 10.0 | n/a | A vulnerability was identified in Mercury B360G 1.0.5 Build 20241220 Rel.16619. Impacted is the function uhttpdSetPassword of the component Dms Web Management Daemon. The manipulation of the argument  |
| CVE-2026-162121 | 10.0 | n/a | A weakness has been identified in Mercury MAC1200R 2.0_150228/2.0_161124. The impacted element is an unknown function of the file /bin/ated. This manipulation causes os command injection. The attack c |
| CVE-2026-162122 | 10.0 | n/a | A security vulnerability has been detected in Universidad de Chile SUCHAI Flight Software up to 3.0.0.rc-2. This affects the function obc_system of the file src/system/cmdOBC.c of the component OBC Co |
| CVE-2026-161499 | 9.9 | n/a | A vulnerability was detected in Netis WF2419E 2.2.40982/3.2.40537. This issue affects the function network_test_sh of the file /bin/cscripts of the component Diagnostic Tools. The manipulation of the  |
| CVE-2026-161356 | 9.8 | 1.1% | DRYTRIX TimeTracker 5.20.0 before 5.23.0 contains an authentication bypass vulnerability in the login() view of app/routes/auth.py when AUTH_METHOD is saml. Unauthenticated attackers can send POST /lo |
| CVE-2026-161571 | 9.8 | n/a | Manage My Damn Life 0.10.5 before 0.11.1 contains a weak password recovery vulnerability in otpIsValid() that validates reset codes against stored submission attempts instead of emailed codes. Unauthe |
| CVE-2026-82515 | 9.8 | n/a | Pulumi MCP Server (@pulumi/mcp-server) from 0.1.6 and prior to 0.3.0 contains a missing authentication vulnerability in its HTTP transport, which binds to all interfaces by default and mints MCP sessi |
| CVE-2026-162000 | 9.8 | n/a | upload-server-1 through 3.0.0 contains a missing authentication vulnerability in backend/application.ts that leaves the /api/command-executor and /api/log-watcher REST and WebSocket endpoints unprotec |
| CVE-2026-162051 | 9.8 | n/a | NocoBase @nocobase/plugin-ai 2.1.0 before 2.2.66 contains a missing authorization vulnerability that allows logged-in users to escalate privileges via the aiWorkflowTasks resource. Attackers with the  |
| CVE-2026-162065 | 9.8 | n/a | jiuwenswarm through 0.2.11 contains a missing authentication vulnerability in the JiuwenBox sandbox server, which listens on all interfaces and skips token checks when JIUWENBOX_API_TOKEN is unset. Un |
| CVE-2026-162078 | 9.8 | n/a | UVdesk core-framework through 1.1.7 contains a path traversal vulnerability in TicketService::saveThreadEmailAttachments() that allows unauthenticated attackers to write files using unsanitized Micros |
| CVE-2026-61522 | 9.8 | n/a | cohere-terrarium through 1.0.1 contains a sandbox escape vulnerability in its Pyodide-based Python sandbox that allows attackers who can submit code for execution to run arbitrary code on the host. Th |
| CVE-2026-89014 | 9.8 | n/a | DrayTek VigorAP 805, 905, and 962C running DrayOS5 firmware before 5.1.2 contain an unauthenticated OS command injection vulnerability in the json_proc handler of the libseeds.so web-management librar |
| CVE-2023-54432 | 9.8 | n/a | PGYER CodeFever before commit 21078db contains an authentication bypass vulnerability that allows unauthenticated attackers to reset account passwords by predicting TOTP-based reset codes derived from |
| CVE-2026-162399 | 9.8 | n/a | A flaw was found in the redis resource agent in resource-agents, which is used to manage Redis or Valkey servers in Pacemaker clusters. The agent processes the managed server's INFO response in an uns |
| CVE-2026-161347 | 9.1 | 0.7% | Unmark before 2026.2 contains an SQL injection vulnerability in Plain_Controller::getUserInfo() that allows unauthenticated attackers to inject SQL through the user_token parameter. Attackers can read |
| CVE-2026-162003 | 9.1 | n/a | HentaiPark 0.14.5 before 0.17.3 contains an authentication bypass vulnerability in the Web build API server because the onRequest hook in session.ts checks the undecoded request URL for the /api/v1/ p |
| CVE-2026-162163 | 9.1 | n/a | Meteor before 3.3.4, 3.4 before 3.4.3, and 3.5 before 3.5.4 contains a prototype pollution vulnerability in the EJSON $escape decoder that bypasses the restricted collection ID selector check. Unauthe |
| CVE-2026-162056 | 8.8 | n/a | PGYER CodeFever before commit 665d40d contains an OS command injection vulnerability in GitCommand::getCommitList() that allows authenticated users to execute commands via unquoted keyword and path pa |
| CVE-2026-160797 | 8.8 | n/a | Simple Client Dashboard (WordPress plugin webmaster-user-role) through 2.1.7.30 contains a privilege escalation vulnerability that allows authenticated users with the restricted webmaster role to re-g |
| CVE-2026-54392 | 8.8 | n/a | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the SMS notification module (lib/Notify/sms.pm) that allows authenticated users with Engineer, Manager, or Administrator p |
| CVE-2026-56108 | 8.8 | n/a | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the fping_loop() function of the nmisd daemon that allows authenticated users with Engineer, Manager, or Administrator pri |
| CVE-2026-56110 | 8.8 | n/a | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in the netsend escalation method of process_escalations() in lib/NMISNG.pm that allows authenticated users with Engineer, Man |
| CVE-2026-58117 | 8.8 | n/a | FirstWave NMIS before 9.7.0 contains an OS command injection vulnerability in port-based service monitoring in lib/NMISNG/Node.pm that allows authenticated users with Engineer, Manager, or Administrat |
| CVE-2026-66726 | 8.8 | n/a | Shuffle through 2.3.0 contains a missing authorization vulnerability in the user registration and password change endpoints that allows an administrator of any organization to take over any account on |
| CVE-2026-162381 | 8.4 | n/a | A flaw was found in libqb's interprocess communication (IPC) implementation. When a client connects, a per-connection directory is created in a world-readable temporary filesystem and its ownership is |
| CVE-2026-162394 | 8.2 | n/a | A flaw was found in the keylime registrar. A re-registration request for an existing agent that omits the TPM identity fields is accepted, allowing the stored contact address and TLS certificate of th |
| CVE-2026-162059 | 8.1 | n/a | Skyvern before 1.0.60 contains an incomplete denylist vulnerability in is_safe_script_code() that allows authenticated users to read and write arbitrary files by omitting the open builtin and attribut |
| CVE-2026-162062 | 8.1 | n/a | Krayin CRM before 2.2.9 contains a password reset poisoning vulnerability that allows unauthenticated attackers to hijack reset tokens by forging the HTTP Host header. Attackers can submit the admin f |
| CVE-2026-162288 | 8.1 | n/a | Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where the lead.create.after and contacts.person.create.after event listeners write an at |
| CVE-2026-162157 | 7.8 | n/a | BentoML 1.4.31 through 1.4.40 contains a Dockerfile instruction injection vulnerability in the base_v2.j2 template that renders build-stage env names without newline normalization. Attackers can distr |
| CVE-2026-161938 | 7.6 | n/a | msgraphfs before 0.5.1 contains an improper encoding vulnerability in _path_to_url(), _touch() and upload session code that inserts item names into Microsoft Graph URLs without percent-encoding. Users |
| CVE-2026-73686 | 7.5 | n/a | Xorcom CompletePBX before 5.4.1 contains an OS command injection vulnerability in the register_license API endpoint that allows an authenticated user to execute arbitrary commands as the web server us |
| CVE-2026-160793 | 7.5 | n/a | NUglify before 1.24.2 contains an uncontrolled recursion vulnerability in the CSS parser that allows attackers who can submit CSS to an application minifying it with NUglify to terminate the host proc |
| CVE-2026-160794 | 7.5 | n/a | NUglify before 1.24.2 contains an uncontrolled recursion vulnerability in the JavaScript parser that allows attackers who can submit JavaScript to an application minifying it with NUglify to terminate |
| CVE-2026-160795 | 7.5 | n/a | SOPE through 5.12.14, the application server framework used by SOGo, contains a path traversal vulnerability in the web server resource handler that allows unauthenticated remote attackers to read arb |
| CVE-2026-162071 | 7.5 | n/a | AstronRPA through 1.1.9 contains a code injection vulnerability in the astronverse-cua computer-use agent that allows attackers to execute Python by injecting unescaped model observation and thought t |
| CVE-2026-34418 | 7.5 | n/a | MikoPBX Core from 2026.1.223 before 2026.6.34 contains a missing authorization vulnerability in the public cdr:playback and cdr:download REST endpoints that allows unauthenticated attackers to downloa |
| CVE-2026-162147 | 7.5 | n/a | Needle before 2.9.2, 3.0.0 before 3.5.3, and 4.0.0 before 4.0.1 contains an uncaught exception in the send_request() response handler in lib/needle.js. Malicious servers can return redirects with inva |
| CVE-2026-162150 | 7.5 | n/a | Vigil 1.26.0 before 1.29.2 contains a path traversal vulnerability in the assets handlers in src/responder/routes.rs that allows unauthenticated attackers to read arbitrary files. Attackers can send p |
| CVE-2026-162047 | 7.5 | n/a | A vulnerability was found in 3cky mbusd up to 0.5.3. Affected is the function conn_loop of the file src/conn.c of the component TTY response parser. The manipulation results in out-of-bounds read. The |
| CVE-2026-161950 | 7.4 | n/a | Twenty before 2.36.0 contains an improper authentication vulnerability in AuthService.checkAccessForSignIn() that grants workspace access to unverified emails matching approved access domains. Unauthe |
| CVE-2026-162050 | 7.4 | n/a | dj-rest-auth 7.2.0 before 7.3.2 contains an authentication bypass by capture-replay vulnerability in TOTP.validate_code() that lets attackers reuse previously used TOTP codes. Attackers knowing the vi |
| CVE-2026-162081 | 7.4 | n/a | CoAI through 4.0.0 contains an improper certificate validation vulnerability in newClient() in utils/net.go that disables TLS verification by setting InsecureSkipVerify to true for all outbound provid |
| CVE-2026-162148 | 7.4 | n/a | Needle 3.1.0 before 3.5.3 and 4.0.0 before 4.0.1 contains an improper certificate validation vulnerability in Needle.prototype.setup() that persists request TLS options onto caller-supplied agents. Ma |
| CVE-2026-161540 | 7.3 | n/a | A vulnerability was found in Xinhu Rainrock RockOA up to 2.7.7. This vulnerability affects the function backAction of the file webmain/task/api/qywxplatAction.php of the component qywxplat WeCom Callb |
| CVE-2026-162301 | 7.3 | n/a | TubeHaus server before 3.1.0 contains an incorrect authorization vulnerability in public_blocked() that allows unauthenticated attackers to reach protected handlers on public-mode instances by avoidin |
| CVE-2026-162035 | 7.3 | n/a | A vulnerability was detected in CatchAdmin 1.2.0/1.2.1. This impacts the function install of the file src/Support/ComposerPackageInstaller.php of the component Plugin Installer. The manipulation of th |
| CVE-2026-162042 | 7.3 | n/a | A weakness has been identified in Mes-Open OpenMes up to 0.30.1. Impacted is an unknown function of the file backend/database/seeders/BakeryDemoSeeder.php of the component Example-Company Demo Seeders |
| CVE-2026-162043 | 7.3 | n/a | A security vulnerability has been detected in Landray OA up to 20200101. The affected element is an unknown function of the file /AddressBook/connector_getdata.aspx. Such manipulation leads to xml ext |
| CVE-2026-162046 | 7.3 | n/a | A vulnerability has been found in cwalter-at freemodbus up to 1.6.0-24-ga9ec789. This impacts the function eMBFuncReadFileRecord/eMBFuncWriteFileRecord of the file modbus/functions/mbfuncfile.c of the |
| CVE-2026-162084 | 7.3 | n/a | A vulnerability was determined in Jeecg JeecgBoot up to 3.9.6. Affected by this vulnerability is an unknown functionality of the file DesignReportController.java of the component JimuReport. This mani |
| CVE-2026-162085 | 7.3 | n/a | A vulnerability was identified in Jeecg JeecgBoot up to 3.9.6. Affected by this issue is some unknown functionality of the component JimuReport. Such manipulation of the argument imageUrl/dbDriver lea |
| CVE-2026-89016 | 7.2 | n/a | DrayTek VigorAP 805, 905, and 962C running DrayOS5 firmware before 5.1.2 contain an OS command injection vulnerability in the TR-069 settings handler that allows attackers with a web-management sessio |
| CVE-2026-161953 | 7.1 | n/a | Nebulynk before 0.8.6 contains a missing authorization vulnerability in the channels service join method that allows authenticated users to join any existing channel without type, invitation, or accou |
| CVE-2026-162057 | 7.1 | n/a | Magpie 0.1.4629 before 0.1.7844 contains a missing authorization vulnerability in the MCP router's run_code tool that lets restricted gateway keys bypass Library skill permission checks. Attackers hol |
| CVE-2026-162083 | 7.1 | n/a | Mapas Culturais 7.6.0 before 7.9.2 contains a missing authorization vulnerability in the OpportunityWorkplan Workplan controller that only checks authentication, not registration ownership. Any authen |
| CVE-2026-162151 | 7.1 | n/a | Streamystats 2.0.0 before 2.23.2 contains a missing authorization vulnerability that allows authenticated non-admin users to invoke server actions in lib/db/locations.ts without identity or role check |
| CVE-2026-162291 | 7.1 | n/a | Krayin CRM (krayin/laravel-crm) by Webkul, before version 2.2.8, contains an authorization bypass vulnerability where the QuoteController's create(), store() and update() methods load leads from the r |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-j744-3cgx-r5mx | CVE-2026-162368 | high | In Mage AI, an authenticated user can read or write files outside the project directory when... |
| GHSA-252p-7cqv-8hq2 | CVE-2026-162363 | medium | A malicious actor with access to the network and low privileges could exploit an authenticated... |
| GHSA-94wv-9hmx-qrc2 | CVE-2026-162381 | high | A flaw was found in libqb's interprocess communication (IPC) implementation. When a client... |
| GHSA-4629-xg8j-5vx2 | CVE-2026-162364 | medium | A malicious actor with access to the network and low privileges could exploit a Missing... |
| GHSA-m4v4-r2m2-mrvc | CVE-2026-162369 | high | In Mage AI, any authenticated user can execute operating system commands through the version... |
| GHSA-r3fw-pfcj-vv9p | CVE-2026-162394 | high | A flaw was found in the keylime registrar. A re-registration request for an existing agent that... |
| GHSA-46wh-8c32-c5qc | CVE-2026-162393 | medium | dpkg-www-installer in the Debian dpkg-www package 2.64 through 2.66 passes the Install-host value... |
| GHSA-2h79-mw48-j8jv | CVE-2026-162382 | medium | A flaw was found in libqb's shared-memory interprocess communication (IPC) implementation. The... |
| GHSA-pfjh-x8w5-f2gp | CVE-2026-162362 | medium | A malicious actor with local access and high privileges could exploit an Incomplete Cleanup... |
| GHSA-f5f7-c8f2-6jfj | CVE-2026-162087 | medium | A weakness has been identified in straitm Nosefart up to b399c5c6806bd0d0d593ee03ff9eda8f27be9943... |
| GHSA-c47c-f99x-xfh6 | CVE-2026-162360 | high | A malicious actor with access to the network and low privileges could exploit a Missing... |
| GHSA-37c8-v9rg-vqqm | CVE-2026-162361 | high | A malicious actor with access to the network and low privileges could exploit a Missing... |
| GHSA-2jgc-gf3g-xjxh | CVE-2026-162359 | high | A malicious actor with access to the network and low privileges could exploit a Missing... |
| GHSA-xh3j-74jm-g4j3 | CVE-2026-162086 | low | A security flaw has been discovered in Jeecg JeecgBoot up to 3.9.1. This affects the function... |
| GHSA-r3jx-hj3f-gxcp | CVE-2026-162358 | high | A malicious actor with local access and low privileges could exploit an Incorrect Ownership... |
| GHSA-jw29-p2pc-qcq8 | CVE-2026-162084 | medium | A vulnerability was determined in Jeecg JeecgBoot up to 3.9.6. Affected by this vulnerability is... |
| GHSA-cf98-m9cr-4j5m | CVE-2026-162357 | critical | A malicious actor with access to the network could, under certain conditions, exploit a Session... |
| GHSA-m6vc-wr97-9926 | CVE-2026-162355 | critical | A malicious actor with access to the network and low privileges could exploit an External Control... |
| GHSA-jqj6-3pc7-7972 | CVE-2026-162356 | critical | A malicious actor with access to the network and low privileges could exploit a Missing... |
| GHSA-w3r3-cm2x-m9xw | CVE-2026-159785 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-v9p9-6p4m-7cxj | CVE-2026-159986 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-28gv-c876-rq3v | CVE-2026-160002 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-pc7v-8mvp-r3q8 | CVE-2026-159981 | medium | Missing Authorization vulnerability in WPMU DEV SmartCrawl smartcrawl-seo allows Exploiting... |
| GHSA-8vhg-3c9g-g4fj | CVE-2026-160003 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-xf45-wvg6-jmp2 | CVE-2026-162085 | medium | A vulnerability was identified in Jeecg JeecgBoot up to 3.9.6. Affected by this issue is some... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Blue Cross and Blue Shield of Illinois | N0n | US | 2026-12-30T03:25:55.301849+00:00 |
| S___ L__ | Sub-Rosa |  | 2026-12-30T02:45:58.942328+00:00 |
| Blue Cross Blue Shield of Arizona | N0n | US | 2026-12-30T00:25:51.131584+00:00 |
| Blue Cross and Blue Shield of Texas | N0n | US | 2026-12-30T00:25:11.722135+00:00 |
| Blue Cross Blue Shield of Oklahoma | N0n | US | 2026-12-30T00:24:36.025944+00:00 |
| Blue Cross and Blue Shield of Montana | N0n | US | 2026-12-30T00:24:00.073717+00:00 |
| mccabes.com | 2027 Dataleaks | US | 2026-12-29T23:20:58.863110+00:00 |
| gpdgroup.com | 2027 Dataleaks | US | 2026-12-29T23:20:22.780303+00:00 |
| studiodechiara.eu | lockbit5 | IT | 2026-12-29T23:52:02.802289+00:00 |
| blendresorts.com | m3rx | EG | 2026-12-29T22:05:54.985540+00:00 |
| Dorsey Trailer | Dark Project | US | 2026-12-29T21:21:37.680531+00:00 |
| Greater Miami Convention & Visitors Bureau | rhysida | US | 2026-12-29T19:56:31.002506+00:00 |
| Company #11 | OBSOFT | US | 2026-12-29T19:23:49.616661+00:00 |
| Quinault Indian Nation | rhysida | US | 2026-12-29T17:27:49.818432+00:00 |
| Dalian BJB Infotech Co | Shiba | CN | 2026-12-29T15:30:49.302070+00:00 |
| Pinewood Inc | Booba Project | US | 2026-12-29T15:51:13.096663+00:00 |
| Howard McCray | Dark Project | US | 2026-12-29T20:22:31.162995+00:00 |
| ELECTRONIC PROCESSING SERVICES LLC | Booba Project | US | 2026-12-29T15:20:57.691107+00:00 |
| Galax Police Dept | Booba Project | US | 2026-12-29T15:21:18.554891+00:00 |
| Southwest Water Authority | Booba Project | US | 2026-12-29T15:21:39.084175+00:00 |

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
| 193.47.62.149 | 11 |
| 85.217.149.35 | 10 |
| 2.57.121.112 | 9 |
| 64.62.197.92 | 9 |
| 66.132.172.129 | 9 |
| 66.132.195.35 | 9 |
| 66.132.195.83 | 9 |
| 66.132.195.105 | 9 |
| 85.217.149.61 | 9 |
| 193.47.62.152 | 9 |
| 193.47.62.153 | 9 |
| 2.57.122.164 | 8 |
| 31.14.32.4 | 8 |
| 35.210.19.110 | 8 |
| 35.210.173.193 | 8 |
| 45.156.128.63 | 8 |
| 46.151.178.14 | 8 |
| 64.62.197.32 | 8 |
| 64.62.197.77 | 8 |
| 65.49.1.172 | 8 |

### OpenPhish (live phishing URLs)
- https://sigininverifying.webflow.io/
- https://ngovanquytruong-bot.github.io/gh-wq8m2xk7p
- https://www.whatsapp-clone-pathik.vercel.app/
- https://ngovanquytruong-bot.github.io/gh-n4r9vj3hm
- https://ngovanquytruong-bot.github.io/gh-k7t2ps8wn
- https://1nstagram.vercel.app/
- https://bank-of-americaac.vercel.app/login?callbackUrl=%2F
- http://bank-of-americaac.vercel.app/
- https://ebay-phone-number.blogspot.com/
- http://www.ebay-phone-number.blogspot.com/
- http://amazon-us-1k.netlify.app/
- https://facebook-pt.blogspot.com/
- https://www.facebook-pt.blogspot.com/
- https://face-book-1.blogspot.com/
- http://ceratops.help/
- https://netflix-clone-website-iota.vercel.app/
- http://www.daftloginauth.com/signin/f75e5a0b08d53e9218d3908c490e3085?KITU1GPaejVlMZE8Oz40x6XcyGz6bWT5zEWZPs1AqfOZOT70wa
- http://www.facebooklinksk.blogspot.com/
- https://www.binancelivetrade.blogspot.com/
- https://facebookloginsignub.blogspot.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.8 | https://bci-cl.vercel.app/ |
| 7 | https://kyokai.ccwu.cc/P1.html |
| 7.7 | https://allegrolokalnie.oferta753853.cfd/ |
| 8.2 | https://prime-assistance.com/?campaign=mes-recus-prime.com |
| 6.8 | https://allegrolokalnie.pl2726.cfd/ |
| 7.8 | https://ojig.eu.cc/palma.php |
| 7.8 | https://ojig.eu.cc/ |
| 6 | https://193jq6xx.cn/?k=3d36b8aa737c |
| 7.7 | https://ojig.eu.cc/H0w81YA72iDLV2fe |
| 6 | https://allegro.totsamiy.top/ |
| 7 | http://allegro.order908912.shop/ |
| 9.2 | http://www.daftloginauth.com/signin/f75e5a0b08d53e9218d3908c490e3085/index.php |
| 6.3 | https://wjchobbys.com/order/SbtZp4zp |
| 6.4 | https://rychlebskehoryhlas.pro/e641237f464aa56d992376749d41c5e8?8ada2a4d2b39f542=d45f22b6fbba46fe83ca8842df190e67&dcff8b12a87203dc=120254970326120019&24f779707e17d939=120254970326150019&c70e387a6bef8615=120254970326070019&a9593a5048ba7bb9=3&de22e55ee218329a=02.11&04c9919a38226e96=28.12.26+1-PL+-+DEBATI+2-1-3+%D1%80%D1%83%D1%87%D0%BA%D0%B0+110+%D0%B0%D0%B1%D0%BE+allit&01f7b32998b0ce68=eJlejubdxBfl2lwKSLgVLmBpdHyF18J4JbgM3iWZr3MW3zWnhKoyYJd4Pj2YutOC&7b065f192f011431=ePlSORU2IFNm+e5cr5hjThGIfyDxDUyx5zioldhgrIR6z+kRF/EeGdqLd+eZ8XU7QvcefMlKHFcuLJcnhH4q60cAP0xG3brqE2UBcjlvFJGoEC5m51xnarcPkaDp/ALXzn8CFZ7oQoUrbq/40hxmW5LcqCpPHlDJe5iYPZ7MLZrUNuPUHlGj6p/CKPXkfFLCprZvjlKzxr/uan31pG0XKAX/Sdbp9+YS5azHtAX0WiwF6m445IQwePnri2P604MfNN3PVe0/Nb5s6BBYE4F1agQbjC/pKYgqcaGawF39k94%3D&16a6d03b39fb90ec=Facebook_Mobile_Feed&utm_medium=paid&utm_source=fb&utm_id=120254970326070019&utm_content=120254970326120019&utm_term=120254970326150019&utm_campaign=120254970326070019&media_type=image |
| 6.7 | https://maxis-points.shop/max |
| 8.1 | http://pl-zamowienie.shop/ |
| 9.2 | https://hotlink-claim.vercel.app/online-banking.html |
| 6.2 | https://url3645.adminfiel.com/ls/click?upn=u001.Eg3izqkhRDO5pr7oPCwCaGOWzTam7DlSwjKFnw6fX4VY-2BiCKgd-2BgfRWtr95jjxGEUXhLH3t6-2BbNd3JzOdyQam8jcCshrApnsl-2F6aWKsRGUU-3DLkKo_0M8xLnvlBEC4hEXUAuJ9k0-2BejhuPrF97-2BmSrh-2BKRGCeNXkxB35rz03TUlWrNvkVeNg5JJsZ8MZszGcx2DbRj2uwS-2F14BeaTTdzwYQcURCn-2FRT28CqSl-2FCRL9pwyS8eyFyme4N5uNyemWGLErhdOzo2657rk4dqO1-2ByQycUJMmEzkzxLjP9IjDkJn4bBYZE6s6J1swH3iBNDmvJ2esHbtxLl6-2F4huMzAAAqH7-2Bil2JE6AcXJ-2B7Ki9lmRPDe-2FgFAK2iTZiR3X5iKT3fbjfnVQCO9QR4jUchpjCT3nyUy7-2Bre0-3D |
| 8.2 | https://www.ejibaby.cmk.ata.temporary.site/ |
| 7.8 | https://etherscan-hash.webflow.io/ |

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
- 1.178.141.40
- 1.179.247.18
- 1.179.78.146
- 1.187.171.173
- 1.187.171.36
- 1.187.171.48
- 1.187.222.52
- 1.187.222.68
- 1.194.219.250
- 1.2.252.192
- 1.212.225.99
- 1.214.214.114

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.14.3.170
- 1.15.14.29
- 1.168.173.248
- 1.183.225.6
- 1.192.216.192
- 1.193.63.129
- 1.193.63.202
- 1.193.63.244
- 1.194.210.46
- 1.208.108.242
- 1.221.65.174
- 1.223.11.69
- 1.24.16.10
- 1.24.16.103
- 1.24.16.117
- 1.24.16.120
- 1.24.16.125
- 1.24.16.127
- 1.24.16.130

## News (last ~36h, across outlets)
### The Hacker News
- [Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos](https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html)
- [CISA Flags 4 Actively Exploited Flaws in GLPI, CAREL and Nu.Validator Behind W3C Breach](https://thehackernews.com/2026/12/cisa-flags-4-actively-exploited-flaws.html)
- [Apache Software Foundation Breached via Public Syncope Demo, Exposing Backups and Credentials](https://thehackernews.com/2026/12/apache-software-foundation-breached-via.html)
- [Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)
- [Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code](https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html)
- [QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough](https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html)
- [New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)
- [Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)
- [A Defensive Framework to Mitigate Agentic Attacks](https://thehackernews.com/2026/12/a-defensive-framework-to-mitigate.html)
- [CISA Warns of Active Attacks Exploiting SonicWall, Movable Type, and Rocket Software Flaws](https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html)
- [Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)
- [Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html)
- [Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One](https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html)
- [Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation](https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html)
- [PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution](https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html)

### BleepingComputer
- [Coinbase says Christmas Day hack didn't affect customer funds](https://www.bleepingcomputer.com/news/security/coinbase-says-december-crypto-theft-didnt-affect-customers/)
- [New BunkerBuster Linux kernel flaw lets attackers bypass firewalls](https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/)
- [PaperCut patches seven flaws exploited in zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/)
- [Hackers exploit critical RCE flaw in ByteDance AI agent](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/)
- [Wyoming declares state of emergency after flood of cyberattacks](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/)
- [Google confirms hackers stole Gemini 4 AI model code in breach](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/)
- [Hidden Claude Code data collector used on less than 10% of users](https://www.bleepingcomputer.com/news/security/anthropic-says-hidden-claude-code-data-collector-impacts-10-percent-of-users/)
- [Red Hat takes Ansible Galaxy offline following security breach](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/)
- [Microsoft Defender fails to block malicious sites on iPhones](https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/)
- [CISA confirms SonicWall auth bypass now exploited in attacks](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/)
- [Citrix discloses breach, urges customers to rotate credentials](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)
- [Japan suspends some online services after My Number Portal breach](https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/)

### Krebs on Security
- [Happy 17th Birthday to KrebsOnSecurity.com](https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/)

### Dark Reading
- [Why One-Size-Fits-All AI Governance Fails in APAC](https://www.darkreading.com/cybersecurity-operations/one-size-ai-governance-fails-apac)
- [3 AI Adoption Risks That Can Be Corrected — If You Act Now](https://www.darkreading.com/cybersecurity-operations/ai-adoption-risks-corrected-act-now)
- [Panic, Prepare &amp; Nothing Happens: The Paradox of Crisis Prevention](https://www.darkreading.com/cyber-risk/panic-prepare-nothing-paradox-crisis-prevention)
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
- [Oscar Health Data Breaches Impact 8.1 Million People](https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/)
- [Wyoming Becomes Fourth State to Declare Cyber Emergency in December](https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/)
- [Critical ByteDance AI Agent Vulnerability Exploited in Attacks](https://www.securityweek.com/critical-bytedance-ai-agent-vulnerability-exploited-in-attacks/)
- [ezTaxReturn Data Breach Impacts 2.6 Million People](https://www.securityweek.com/eztaxreturn-data-breach-impacts-2-6-million-people/)
- [Google Working to Identify Hacker Who Stole Gemini AI Code](https://www.securityweek.com/google-working-to-identify-hacker-who-stole-gemini-ai-code/)
- [CISO Conversations: James Blake, CISO of CISOs](https://www.securityweek.com/ciso-conversations-james-blake-ciso-of-cisos/)
- [Red Hat Investigating Ansible Galaxy Hack](https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/)
- [Citrix Cloud Service Hacked via Known Apache Vulnerability](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/)
- [HaloPSA Zero-Day Halo2Shell Exploited One Day After Disclosure](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/)
- [PaperCut Rolls Out Patches for Exploited Zero-Days](https://www.securityweek.com/papercut-rolls-out-patches-for-exploited-zero-days/)

### The Record
- [Wyoming latest state to declare state of emergency after series of cyber intrusions](https://therecord.media/wyoming-state-government-cyberattacks)
- [Sony notifies players their data may be used for AI training, months after changing privacy policy](https://therecord.media/playstation-privacy-policy-ai)
- [Two Vienna students hacked a Starlink dish, netting $100,000 SpaceX bounty](https://therecord.media/starlink-hack-vienna-students)
- [Testing environment for two AI models penetrated by attacker, Google says](https://therecord.media/google-gemini-cyberattack-ai)
- [Citrix says breach exposed customers’ device management credentials](https://therecord.media/citrix-cyberattack-breach-cloud)

### Infosecurity Magazine
_No new items / feed unavailable this run._

### CyberScoop
- [Hackers made off with Google’s AI code, company says in SEC disclosure](https://cyberscoop.com/google-sec-disclosure-gemini-4-carbon-hydrogen-code-theft-breach/)
- [Following outcry, Anthropic removes encrypted ‘fingerprinting’ feature for user devices](https://cyberscoop.com/anthropic-removes-system-fingerprinting-check-claude-apps-apology/)
- [Hackers breached Citrix’s cloud service for managing work devices](https://cyberscoop.com/citrix-endpoint-management-cloud-breach-cve-2026-90436-apache-axis/)
- [In 2027, the hardest part of remediation will be the fix itself](https://cyberscoop.com/2027-software-vulnerability-remediation-ai-supply-chain-sonatype-op-ed/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Tuesday, December 29th, 2026 https://isc.sans.edu/podcastdetail/10232, (Tue, Dec 29th)](https://isc.sans.edu/diary/rss/33660)
- [Scan or Attack&#x3f; 51 ToolShell Requests Hit My Honeypot &#x5b;Guest Diary&#x5d;, (Tue, Dec 29th)](https://isc.sans.edu/diary/rss/33658)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

### CrowdStrike Blog
- [CrowdStrike Named a Visionary Leader in Two 2026 Frost Radar&trade; Reports for Exposure Management](https://www.crowdstrike.com/en-us/blog/crowdstrike-leader-frost-radar-exposure-management/)
- [ARTEX Has Called In Your Access Debt](https://www.crowdstrike.com/en-us/blog/artex-has-called-in-your-access-debt/)
- [Investigate AI Threats with Falcon Guardian and CrowdStrike MCP](https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/)
- [CrowdStrike Capabilities Aligned to the CISA Logging Reference Architecture](https://www.crowdstrike.com/en-us/blog/crowdstrike-cisa-logging-reference-architecture/)
- [How the Falcon Platform Defends Against CVE-2026-142748 (NemesIIS)](https://www.crowdstrike.com/en-us/blog/crowdstrike-falcon-platform-defends-against-nemesiis/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal