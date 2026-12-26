# Winjit Daily TI Digest — 2026-12-26

_Auto-generated. Window: last ~24h. Fetched at 2026-12-26T09:35:50.771050+00:00Z_

**At a glance:** 0 new KEV · 69 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-159640 | 9.9 | 3.1% | Dokploy 0.28.0 before 0.31.0 contains an OS command injection and path traversal vulnerability in generateApplyPatchesCommand() that allows authenticated users to inject shell commands via an unsaniti |
| CVE-2026-160131 | 9.8 | n/a | @smenikdov/libreoffice-convert before 1.0.6 contains an OS command injection vulnerability in convertWordFiles() that allows attackers to execute commands via unquoted outputDir and weakly validated e |
| CVE-2026-159629 | 9.1 | 0.7% | The ccsds CFDP module 0.4.0 through 1.0.8 contains a path traversal vulnerability in FilesystemBasedFilestore.constructTarget() that allows unauthenticated remote CFDP entities to escape the filestore |
| CVE-2026-160086 | 9.1 | n/a | authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in the proxy outpost's nginx forward-auth handler that lets requests skip session checks. Unauthe |
| CVE-2026-160090 | 9.1 | n/a | OCO-Server before 1.3.0 contains an incorrect authorization vulnerability in CoreLogic::createDeploymentRule() and editDeploymentRule() that checks only group write permission, not per-computer deploy |
| CVE-2026-160093 | 9.1 | n/a | OpenSign before 3.3.1 contains a missing authorization vulnerability in the Parse class defaultdata_Otp that allows unauthenticated attackers to forge email login codes for any account. Attackers hold |
| CVE-2026-159635 | 8.8 | 2.8% | PGYER CodeFever before commit 2c86ec4 contains an OS command injection vulnerability in GitCommand::showTagCommit() that allows authenticated users with push permission to execute commands via unquote |
| CVE-2026-159697 | 8.8 | n/a | NocoBase @nocobase/plugin-file-manager before 2.2.65 contains an incorrect authorization vulnerability in the attachments:create action that allows authenticated users to modify storage configuration  |
| CVE-2026-159702 | 8.8 | n/a | TastyIgniter ti-ext-user 4.0.0 before 4.4.3 and core 4.0.0 before 4.6.5 contain a mass assignment privilege escalation vulnerability in the staff account form. Any authenticated staff member can post  |
| CVE-2026-160023 | 8.8 | n/a | Magnitude CLI before 0.1.4 contains a permissive cross-domain policy vulnerability in isAllowedCorsOrigin() of the ACN local service that accepts null and file:// origins. Malicious web pages can send |
| CVE-2026-160024 | 8.8 | n/a | Websoft9 before 2.4.7 contains a missing authentication vulnerability in the apphub control-plane API that skips API key checks for /integrations/, /apps/, /settings/ and /host-access/terminal/ws rout |
| CVE-2026-160025 | 8.8 | n/a | Websoft9 before 2.4.7 contains a hard-coded credential vulnerability that allows attackers to authenticate to the apphub control-plane API using a publicly known x-api-key shipped in config.ini. Attac |
| CVE-2026-160117 | 8.8 | n/a | Cloud Commander 19.20.2 before 19.23.2 contains a path traversal vulnerability in onPUT() of server/rest/index.js because the names array is not validated for parent segments. Authenticated attackers  |
| CVE-2026-160127 | 8.8 | n/a | wvp-GB28181-pro through v2.7.4-20260107 contains a missing authorization vulnerability in UserApiKeyController that allows authenticated non-administrators to mint or read API keys. Attackers can call |
| CVE-2026-159700 | 8.7 | n/a | TastyIgniter core 4.0.0 before 4.6.5 contains a stored cross-site scripting vulnerability in the admin Table widget that renders unescaped cell values as HTML. Authenticated customers can set their na |
| CVE-2026-160087 | 8.7 | n/a | authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in OAuth2 federated JWT handling that matches users only by username. Attackers who get a federat |
| CVE-2026-159334 | 8.3 | 0.6% | A security vulnerability has been detected in HarnessRouter up to 0.44.4. This issue affects some unknown processing of the file ui/src/lib/selfhost-auth.ts of the component Console. The manipulation  |
| CVE-2026-160021 | 8.3 | n/a | Taskosaur before 0.1.4 contains an authorization bypass vulnerability in JiraSyncService that allows authenticated users to take over other tenants' tasks by matching jiraIssueId values globally. Atta |
| CVE-2026-160085 | 8.3 | n/a | Portainer 2.18.4 before 2.45.5 and 3.0.0 before 3.2.0 contains a missing authorization vulnerability in the container recreate handler that skips container resource control checks. Authenticated non-a |
| CVE-2026-159625 | 8.2 | 0.7% | Kamailio through 6.1.6 contains a stack-based buffer overflow vulnerability in imc_inv_callback() of the imc module that copies room URIs into 256-byte buffers without length checks. Remote attackers  |
| CVE-2026-159626 | 8.2 | 0.7% | HAProxy 3.5.0 before 3.5.2 contains a heap-based buffer overflow in ssl_ocsp_create_request_details() that serializes OCSP requests into a fixed-size buffer without length checks. Remote attackers can |
| CVE-2026-160020 | 8.2 | n/a | ai-jail 3.8.0 before 3.10.2 contains a protection mechanism failure in --protect-git-metadata that allows sandboxed processes to redirect git metadata by modifying unprotected .git paths. Attackers ca |
| CVE-2026-159691 | 8.1 | 0.4% | Pages CMS through 2.1.8 contains an incorrect authorization vulnerability in the files route settings branch that only checks for a linked GitHub username via assertGithubIdentity(). Invited collabora |
| CVE-2026-159701 | 8.1 | n/a | TastyIgniter ti-ext-api 4.0.0 before 4.6.6 contains a missing authorization vulnerability in AbstractRepository::setModelAttributes() that allows authenticated staff to modify related records via nest |
| CVE-2026-160088 | 8.1 | n/a | Teable before 2026-11-26T23-38-15Z.4093 contains an improper authentication vulnerability in AppleStrategy.readProfile() that trusts the unsigned user email field in the Apple callback. Unauthenticate |
| CVE-2026-160098 | 8.1 | n/a | FastSchema before 0.15.2 contains an incorrect authorization vulnerability in AuthService.GetPermission() that returns the first matching role permission in database order instead of the most specific |
| CVE-2026-160101 | 8.1 | n/a | Komodo before 2.4.0 contains a path traversal vulnerability in write_sync_file_contents_on_host() that allows authenticated users to write files outside the sync directory. Users with Write permission |
| CVE-2026-160105 | 8.1 | n/a | Waline @waline/vercel before 1.43.7 contains a host header poisoning vulnerability in requestPasswordReset() that allows unauthenticated attackers to redirect password reset links by supplying a malic |
| CVE-2026-159645 | 8.0 | 0.5% | Huginn before 2026.12.25 contains an improper removal of sensitive information vulnerability in WebhookAgent#receive_web_request that copies Cookie and Authorization headers into event payloads. Authe |
| CVE-2026-159631 | 7.8 | 0.4% | Robbyant lingbot-map from commit f9b3ae4 through commit 238d9d7 contains an insecure deserialization vulnerability that allows attackers to execute code via crafted checkpoint files. demo.py, demo_ren |
| CVE-2026-160106 | 7.7 | n/a | OpenStatus before commit d847ea6 contains a server-side request forgery vulnerability in the HTTP monitor checker because assertSafeUrl() never resolves DNS or checks redirect targets. Authenticated u |
| CVE-2026-160022 | 7.6 | n/a | Taskosaur before 0.1.4 contains an incorrect authorization vulnerability in RolesGuard that allows authenticated users to access other tenants' Jira and Trello integrations by supplying their own orga |
| CVE-2026-159296 | 7.5 | 0.8% | A vulnerability was detected in Linksys MR7350 1.1.7.216943. This affects an unknown part of the file /etc/init.d/service_httpd/lighttpd-rainier-conf.lua of the component Web Server. The manipulation  |
| CVE-2026-159624 | 7.5 | 0.9% | Kamailio 6.1.0 through 6.1.6 contains a stack-based buffer overflow in the auth module that allows unauthenticated remote attackers to corrupt stack memory via SHA-512 digest responses. Attackers can  |
| CVE-2026-159630 | 7.5 | 0.7% | @libp2p/kad-dht before 16.4.16 contains an allocation of resources without limits vulnerability that allows unauthenticated remote peers to exhaust memory by sending unbounded repeated protobuf fields |
| CVE-2026-159363 | 7.5 | 0.8% | A weakness has been identified in OpenAirInterface oai-cn5g-amf up to 2.2.2. This affects the function n1_n2_message_transfer of the file src/sbi/impl/N1N2MessageCollectionDocumentApiImpl.cpp of the c |
| CVE-2026-159364 | 7.5 | 0.9% | A security vulnerability has been detected in OpenAirInterface oai-cn5g-amf up to 2.2.1. This impacts the function n1_n2_message_transfer of the file src/sbi/impl/N1N2MessageCollectionDocumentApiImpl. |
| CVE-2026-159543 | 7.5 | 1.4% | A vulnerability was determined in D-Link DIR-1260 4.0.1. Affected by this issue is some unknown functionality of the component anweb. This manipulation causes uncontrolled recursion. The attack may be |
| CVE-2026-159545 | 7.5 | 1.4% | A security flaw has been discovered in D-Link DIR-X3000Z 1.0.3.250716. This vulnerability affects the function urldecode of the file /cgi-bin/backup of the component BusyBox. Performing a manipulation |
| CVE-2026-159657 | 7.5 | n/a | A vulnerability was identified in OpenAirInterface oai-cn5g-smf up to 2.2.2. Affected is an unknown function of the file src/api-server/smf-http2-server.cpp of the component Nsmf_EventExposure Subscri |
| CVE-2022-51037 | 7.5 | n/a | node-fetch 3.0.0 through 3.3.2 and 4.0.0-beta.1 through 4.0.0-beta.4 contains an uncaught exception vulnerability in the fetch() redirect response listener in src/index.js. Attackers controlling a ser |
| CVE-2023-54429 | 7.5 | n/a | http-proxy 0.5.10 through 1.18.1 contains an uncaught exception vulnerability in setupOutgoing() in lib/http-proxy/common.js that copies the Trailer header into non-chunked outgoing requests. Remote u |
| CVE-2026-159698 | 7.5 | n/a | TastyIgniter ti-theme-orange 4.1.5 before 4.6.2 contains an improper workflow enforcement vulnerability in Checkout::onChoosePayment() that lets unauthenticated guests desynchronize order totals from  |
| CVE-2026-160083 | 7.5 | n/a | Moyasar Payments before 8.4.4 contains a payment verification bypass in handle_callback() that marks WooCommerce orders as paid without checking payment amount, currency, or reuse. Unauthenticated sho |
| CVE-2026-160089 | 7.5 | n/a | CharLS 1.0 before 2.4.6 contains a heap buffer over-read in jls_codec_factory::create_codec() that selects a single-component codec for sample-interleaved scans with non-default RESET values. Remote a |
| CVE-2026-160094 | 7.5 | n/a | Node-Media-Server before 4.4.8 contains a null pointer dereference vulnerability in WebSocket-FLV handling that allows unauthenticated remote attackers to crash the server by requesting an invalid str |
| CVE-2026-160095 | 7.5 | n/a | Node-Media-Server before 4.4.8 contains an uncaught exception vulnerability in RTMP command parsing that allows unauthenticated attackers to crash the server process. Attackers can complete the RTMP h |
| CVE-2026-160121 | 7.5 | n/a | Mockoon @mockoon/commons-server 5.1.0 before 9.12.0 contains a file descriptor leak vulnerability in MockoonServer file serving that allows unauthenticated attackers to exhaust descriptors via Range h |
| CVE-2026-160125 | 7.5 | n/a | @inverz/shield 0.2.0 before 0.4.1 contains an inefficient regular expression complexity vulnerability in the CRLF header injection signature in src/detectors/payload.js. Remote unauthenticated attacke |
| CVE-2026-160126 | 7.5 | n/a | @inverz/shield 0.2.0 before 0.4.1 contains an inefficient regular expression complexity vulnerability in the ENTITY check of the libxmljs hook in src/hooks/xml.js. Remote unauthenticated attackers can |
| CVE-2026-160128 | 7.5 | n/a | llm-d-router 0.4.0 through 1.1.0 contains an allocation of resources without limits vulnerability in pd-sidecar that allows unauthenticated attackers to exhaust memory via unbounded prefill response b |
| CVE-2026-160132 | 7.5 | n/a | css-select through 7.0.0 contains an inefficient algorithmic complexity vulnerability in the sibling() matcher in src/general.ts that re-evaluates preceding siblings without caching results. Attackers |
| CVE-2026-159632 | 7.4 | 0.5% | @yawlabs/fetch-mcp 0.3.0 before 0.7.1 contains a server-side request forgery vulnerability in httpRequest() and sendHop() that skips validation for literal-IP redirect hops. Attackers using prompt inj |
| CVE-2026-160082 | 7.4 | n/a | jackc pgx 5.0.0 before 5.14.0 contains an improper certificate host validation vulnerability in configTLS() in pgconn/config.go when sslmode=verify-ca is used without a root certificate. Network attac |
| CVE-2026-159295 | 7.3 | 1.0% | A security vulnerability has been detected in D-Link DIR-1260 up to 4.5.2. Affected by this issue is the function cpe_end_point of the file anweb. The manipulation of the argument Password leads to mi |
| CVE-2026-159331 | 7.3 | 0.8% | A vulnerability was identified in Securo-Finance Securo up to 0.19.0. Affected by this issue is some unknown functionality of the file backend/app/core/config.py of the component JWT Authentication. S |
| CVE-2026-159336 | 7.3 | 0.7% | A flaw has been found in itsourcecode Stock Management System 1.0. The affected element is an unknown function of the file php_action/core.php. This manipulation causes missing authentication. Remote  |
| CVE-2026-159341 | 7.3 | 0.4% | A security flaw has been discovered in PENTAMIS MIS-Final-Project up to 700fdefad283a7778efce8ee5d40ada43cf7543a. Affected by this vulnerability is an unknown functionality of the file project_file.ph |
| CVE-2026-159342 | 7.3 | 0.5% | A weakness has been identified in PENTAMIS MIS-Final-Project up to 700fdefad283a7778efce8ee5d40ada43cf7543a. Affected by this issue is some unknown functionality of the file project_file_upload.php. T |
| CVE-2026-159345 | 7.3 | 0.4% | A flaw has been found in PENTAMIS MIS-Final-Project up to 700fdefad283a7778efce8ee5d40ada43cf7543a. This issue affects the function addEvent of the file calender_functions.php. Executing a manipulatio |
| CVE-2026-159350 | 7.3 | 0.7% | A vulnerability was identified in ImageCMS up to 4.12.1. This affects an unknown function of the file application/third_party/filemanager/config/config.php of the component Bundled Responsive FileMana |
| CVE-2026-159353 | 7.3 | 0.4% | A security vulnerability has been detected in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this vulnerability is an unknown functionalit |
| CVE-2026-159358 | 7.3 | 0.6% | A vulnerability was determined in ExpressLRS ExpressLRS-Configurator up to 1.8.3. Impacted is an unknown function of the file src/api/src/library/AmazonS3/index.ts of the component AmazonS3 Handler. E |
| CVE-2026-159359 | 7.3 | 0.5% | A vulnerability was identified in GuMengYu music-you up to 3.0.1. The affected element is an unknown function of the file /api of the component Local API Server. The manipulation leads to server-side  |
| CVE-2026-159660 | 7.3 | n/a | A security vulnerability has been detected in COROS APEX 2 Pro up to 3.1808.0. This affects an unknown part of the component Bluetooth Low Energy File-Transfer Protocol Handler. Such manipulation lead |
| CVE-2026-159661 | 7.3 | n/a | A vulnerability was detected in COROS APEX 2 Pro up to 3.1808.0. This vulnerability affects unknown code of the component Bluetooth Command Processing. Performing a manipulation results in stack-based |
| CVE-2026-160120 | 7.3 | n/a | Xiu before 0.15.0 contains a missing authentication vulnerability that allows remote unauthenticated attackers to access the HTTP management API bound to all interfaces on port 8000 by default. Attack |
| CVE-2026-159646 | 7.1 | 0.4% | Huginn before 2026.12.25 contains an authorization bypass vulnerability in LiquidInterpolatable#valid? that treats Agents as valid when a Liquid error interrupts ownership validation. Authenticated us |
| CVE-2026-159689 | 7.1 | 0.4% | Pages CMS through 2.1.8 contains an incorrect authorization vulnerability in the actions route POST handler that allows authenticated editors to dispatch arbitrary GitHub Actions workflows. Attackers  |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-c7mj-rhjc-vgmq | CVE-2026-159023 | high | Cross-Site Request Forgery (CSRF) vulnerability in Xfinitysoft Order Limit for WooCommerce wc... |
| GHSA-gjp3-2gw4-6qh3 | CVE-2026-159680 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-2fm8-4jx2-v4vw | CVE-2026-159737 | medium | Missing Authorization vulnerability in Designinvento DirectoryPress directorypress allows... |
| GHSA-j866-9wjv-gxw5 | CVE-2026-159741 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-3r7f-v7jf-9x7x | CVE-2026-159732 | medium | Improper Control of Filename for Include/Require Statement in PHP Program ('PHP Remote File... |
| GHSA-77h7-q94q-3jf9 | CVE-2026-159740 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-vcc3-992j-9gg4 | CVE-2026-159685 | medium | Missing Authorization vulnerability in Aguila Technologies WP Customer Area customer-area allows... |
| GHSA-mjh5-f977-f9gc | CVE-2026-159404 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-2r9p-r4g6-9fc7 | CVE-2026-159401 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-vwpr-8vrr-cmgj | CVE-2026-158771 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-5f39-3x53-wqxp | CVE-2026-158770 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-w22m-ch6g-7fp2 | CVE-2026-158763 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-5vjq-5933-j42v | CVE-2026-158477 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-8p4r-j64v-83wr | CVE-2026-152544 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-6m49-838h-22gc | CVE-2026-158764 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-chmg-j2m8-h6qf | CVE-2026-158759 | high | Cross-Site Request Forgery (CSRF) vulnerability in e4jvikwp VikBooking Hotel Booking Engine & PMS... |
| GHSA-rgjx-2fg7-3383 | CVE-2026-159736 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-753v-9vvr-h4jq | CVE-2026-159738 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-6vqf-jhpp-q324 | CVE-2026-159731 | medium | Missing Authorization vulnerability in Designinvento DirectoryPress directorypress allows... |
| GHSA-jw9h-whv9-65jj | CVE-2026-71197 | high | In OpenStack Glance before 32.0.1, the web-download URI validator does not resolve hostnames... |
| GHSA-c9hm-3f89-mpq8 | CVE-2026-90664 | medium | An "exposure of sensitive information to an unauthorized actor" issue in the Stellar Cyber Agent... |
| GHSA-p2v8-vg56-jfq9 | CVE-2026-90663 | medium | A protection mechanism failure in the local management and control channel of the Stellar Cyber... |
| GHSA-j6cw-pc68-6hrr | CVE-2026-90665 | high | OS command injection in the Stellar Cyber Agent Sensor for Windows before 6.6.0 allows a local... |
| GHSA-vw97-h6xw-p8hg | CVE-2026-105084 | critical | translate5 before 7.40.6 enables an obsolete worker API endpoint for background processing. |
| GHSA-w9rx-qhqw-qfx7 | CVE-2026-90661 | low | An "Insertion of sensitive information into a log file" issue in the Stellar Cyber Agent Sensor... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Hamilton Insurance Group | everest | US | 2026-12-26T01:34:28.642047+00:00 |
| Krypton Chemists | rhysida |  | 2026-12-25T18:32:39.330407+00:00 |
| V&A Inc. | incransom | US | 2026-12-25T18:28:32.437706+00:00 |
| Ventec Life Systems | rhysida | US | 2026-12-25T15:51:06.234429+00:00 |
| Greenfield Industries, Inc. | incransom | US | 2026-12-25T14:48:28.648441+00:00 |
| L** T**** L************** | Doommageddon |  | 2026-12-25T08:21:55.394067+00:00 |
| DOMAR Construction & Development Ltd and Inbar Hotel, Yehud and Arad | rhysida | IL | 2026-12-25T08:13:43.694633+00:00 |
| Mantina Quarries and Mantina Concrete | incransom | AU | 2026-12-25T08:10:05.929163+00:00 |
| Instacart | emperador | US | 2026-12-25T07:22:10.174301+00:00 |
| CSX Group | Whitearmor | US | 2026-12-25T04:29:26.445410+00:00 |
| ESMT (https://www.esmt.com.tw/en) | qilin | TW | 2026-12-25T21:08:02.943816+00:00 |
| PSALM Corporation | qilin | PH | 2026-12-25T15:49:51.139842+00:00 |
| Centrum Usług Logistycznych | qilin | PL | 2026-12-25T14:11:53.212570+00:00 |
| Aluminum Blanking Company | qilin | US | 2026-12-25T14:11:04.618523+00:00 |
| Avantia Labs, Inc. | qilin | US | 2026-12-25T14:10:14.727580+00:00 |
| GSK InTek Co., Ltd | qilin | TW | 2026-12-25T14:09:19.020147+00:00 |
| Comcast | TheCabal | US | 2026-12-25T08:29:21.532874+00:00 |
| AAR CORP | Falcon | US | 2026-12-24T23:22:42.999081+00:00 |
| Erotikk1.no | Whitearmor | NO | 2026-12-24T21:04:01.485400+00:00 |
| DeQueen Public School | interlock | US | 2026-12-24T18:10:58.272548+00:00 |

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
| 85.217.140.26 | 10 |
| 193.47.62.149 | 10 |
| 193.47.62.153 | 10 |
| 64.62.197.77 | 9 |
| 66.132.172.207 | 9 |
| 85.217.140.36 | 9 |
| 193.32.162.159 | 9 |
| 193.47.62.152 | 9 |
| 2.26.145.136 | 8 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 2.57.122.164 | 8 |
| 3.130.168.2 | 8 |
| 35.210.89.32 | 8 |
| 35.210.125.55 | 8 |
| 35.210.152.25 | 8 |
| 35.210.222.67 | 8 |
| 46.151.178.14 | 8 |
| 62.60.130.235 | 8 |
| 64.62.197.32 | 8 |

### OpenPhish (live phishing URLs)
- http://kelmari-zovkelo-ravzani.pages.dev/
- http://instagramfeed.pages.dev/
- https://7716dsboards-91123sttingsdvice.74-163-88-173.cpanel.site/?microcok
- https://7716dsboards-91123sttingsdvice.74-163-88-173.cpanel.site/dash/microcoklogin.php?c_ds_na=FepdDMMLwLG9QFTeNyD27M6y5cqRS1XkzHuUpdtGGT&c_ds_no=%2A%2F%2A
- http://574839129.amplify.app/
- https://netflix.ativapp.us/login.php
- https://netflix.ativapp.us/
- https://www.activar-124-198-132-135.sslip.io/wps.portal
- https://www.activar-124-198-132-135.sslip.io/
- https://www.facebookloginapp.blogspot.com/
- https://melrox-sinter-biz-darvik-gelvon-sp7ct12.pages.dev/rtyu-iopj-qewr-thjm/
- https://www.roblox.com.ss/users/2270432306/profile
- https://hedoesnotcareaboutyou.com/login-check.html
- https://billing.verify-netflix.com/billing
- http://esl-org-msg-claim-verify.cfd/
- https://webapps-suitestrezer.systeme.io/eng-start
- https://www.roblox.com.pt/users/736829475892/profile
- http://rfp-docs.amplify.app/
- https://chat-whatsapp-verif.vercel.app/
- https://lty47-owx-wc9s-u03k1-29-09-2026-hh.pages.dev/appeal_form

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 8.6 | https://fdxtkonline.autos/ |
| 8.6 | https://fdctiokoonline.sbs/ |
| 7 | https://sunnyinspaco.com/ |
| 8 | https://fdctiokogroup.click/ |
| 8.6 | https://fdxtkonline.icu/ |
| 8 | https://fdctiokoonline.click/ |
| 8 | https://fdxtkgroup.sbs/ |
| 8.6 | https://fdxtkonline.top/ |
| 8 | https://fdxtkonline.hair/ |
| 8 | https://fdxtkgroup.top/ |
| 6.8 | https://fdctiokogroup.help/ |
| 6.8 | https://fdxtkgroup.hair/ |
| 6.7 | https://fdctiokogroup.wiki/ |
| 6.8 | http://junipercrank.com/ |
| 6.8 | http://empresariialklarmx.com/ |
| 7 | https://btcchange24.sbs/ |
| 7.3 | https://moneta365.sbs/ |
| 6.7 | https://needle.483rm5yr.cyou/zpcFfKue/ |
| 6.1 | https://ded6220.inmotionhosting.com/~mueblesparabanov/- |
| 3.9 | https://vh482.timeweb.ru/parking/?ref=cv672725.tw1.ru |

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
- 1.10.185.91
- 1.116.144.211
- 1.117.221.10
- 1.12.55.42
- 1.146.85.26
- 1.162.235.56
- 1.179.247.18
- 1.187.172.52
- 1.2.252.192
- 1.20.101.33
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.234.2.108
- 1.234.2.45
- 1.234.53.65

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.14.3.170
- 1.15.14.29
- 1.183.225.6
- 1.192.129.106
- 1.192.216.192
- 1.193.63.233
- 1.20.151.114
- 1.208.108.242
- 1.215.188.142
- 1.220.119.115
- 1.221.65.174
- 1.223.11.69
- 1.24.16.112
- 1.24.16.127
- 1.24.16.130
- 1.24.16.132
- 1.24.16.136
- 1.24.16.139
- 1.24.16.14

## News (last ~36h, across outlets)
### The Hacker News
- [WebRTC Skimmer May Have Stolen 32,000+ Supré Customers’ Credit Card Data](https://thehackernews.com/2026/12/webrtc-skimmer-may-have-stolen-32000.html)
- [INTERPOL-Led Cyber Fraud Operation Seizes $142 Million, Identifies 5,760 Suspects](https://thehackernews.com/2026/12/interpol-led-cyber-fraud-operation.html)
- [Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html)
- [Hackers Exploit Coinbase Deposit Processing Bug to Steal Corporate Funds](https://thehackernews.com/2026/12/hackers-exploit-coinbase-deposit.html)
- [Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)
- [Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords](https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html)
- [Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track](https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html)
- [iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap](https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html)
- [Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)
- [Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html)

### BleepingComputer
- [Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
- [In Other News: RSA Quantum Research, Polish Energy Firms Hacked, Unpatched Windows SMB Flaw](https://www.securityweek.com/in-other-news-rsa-quantum-research-polish-energy-firms-hacked-unpatched-windows-smb-flaw/)

### The Record
_No new items / feed unavailable this run._

### Infosecurity Magazine
_No new items / feed unavailable this run._

### CyberScoop
_No new items / feed unavailable this run._

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [Wireshark's Distribution Feature, (Fri, Dec 25th)](https://isc.sans.edu/diary/rss/33654)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

### CrowdStrike Blog
- [ARTEX Has Called In Your Access Debt](https://www.crowdstrike.com/en-us/blog/artex-has-called-in-your-access-debt/)
- [Investigate AI Threats with Falcon Guardian and CrowdStrike MCP](https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/)
- [CrowdStrike Capabilities Aligned to the CISA Logging Reference Architecture](https://www.crowdstrike.com/en-us/blog/crowdstrike-cisa-logging-reference-architecture/)
- [How the Falcon Platform Defends Against CVE-2026-142748 (NemesIIS)](https://www.crowdstrike.com/en-us/blog/crowdstrike-falcon-platform-defends-against-nemesiis/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal