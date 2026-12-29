# Winjit Daily TI Digest — 2026-12-29

_Auto-generated. Window: last ~24h. Fetched at 2026-12-29T10:38:01.519990+00:00Z_

**At a glance:** 3 new KEV · 33 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-152654 | SonicWall | SMA1000 Appliances | SonicWall SMA1000 Appliances Authentication Bypass Using an Alternate Path or Channel Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-139968 | Six Apart | Movable Type | Six Apart Movable Type Code Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-155261 | Rocket Software | Rocket Terminal Emulator | Rocket Software Rocket Terminal Emulator Missing Authentication for Critical Function Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-160954 | 9.8 | n/a | SOGo 2.0.0 before 5.12.13 contains an sql injection vulnerability in recordForEntryWithID: in GCSSessionsFolder.m that allows unauthenticated attackers to inject SQL through an unescaped session key.  |
| CVE-2026-160777 | 9.8 | n/a | HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains an authentication bypass vulnerability in the /api/Tickets endpoint, where setting the Slack import flags _isimport and _importty |
| CVE-2026-161356 | 9.8 | n/a | DRYTRIX TimeTracker 5.20.0 before 5.23.0 contains an authentication bypass vulnerability in the login() view of app/routes/auth.py when AUTH_METHOD is saml. Unauthenticated attackers can send POST /lo |
| CVE-2026-161469 | 9.8 | n/a | The MeetingHub developed by HAMASTAR Technology has a Use of Hard-coded Cryptographic Key vulnerability. Unauthenticated remote attackers can use this hard-coded key to encrypt the username they inten |
| CVE-2026-160960 | 9.1 | n/a | TranslateBooksWithLLMs before 1.8.2 contains a path traversal vulnerability in CheckpointManager.delete_checkpoint() that allows remote attackers to delete directories via the translation_id URL segme |
| CVE-2026-161347 | 9.1 | n/a | Unmark before 2026.2 contains an SQL injection vulnerability in Plain_Controller::getUserInfo() that allows unauthenticated attackers to inject SQL through the user_token parameter. Attackers can read |
| CVE-2026-161331 | 8.8 | n/a | Slidev through 53.5.2 contains a cross-site request forgery vulnerability that allows remote attackers to overwrite slide files by submitting POST requests to /__slidev/slides/<n>.json without Origin  |
| CVE-2026-161340 | 8.8 | n/a | Twenty before 2.38.0 contains a privilege escalation vulnerability in ApiKeyResolver that allows workspace members to bind arbitrary roles to API keys via createApiKey and assignRoleToApiKey mutations |
| CVE-2026-161349 | 8.8 | n/a | Cua before 0.36.3 contains a command injection vulnerability in rootfs::build_ext4() that allows attackers to inject debugfs commands through newline characters in OCI tar entry paths. Attackers can p |
| CVE-2026-161355 | 8.6 | n/a | Tunarr before 2026.12.1 contains an insufficiently protected credentials vulnerability that allows unauthenticated attackers to change a media source uri without supplying a new accessToken. Attackers |
| CVE-2026-161353 | 8.5 | n/a | langchain4j-aideepin before 3.34.0 contains a server-side request forgery vulnerability in HttpRequestNode.onProcess() that allows authenticated users to reach internal hosts via unvalidated node URLs |
| CVE-2026-160778 | 8.1 | n/a | HaloPSA prior to 2.250.115, and beta builds prior to 2.264.9, contains a missing authorization vulnerability in the anonymous /api/kbarticle/vote endpoint, where the ticket created from negative knowl |
| CVE-2026-161360 | 8.1 | n/a | 2FAuth 9.0.1 before 9.0.2 contains an incorrect authorization vulnerability that allows holders of refused personal access tokens to bypass SSO-only lockout via the POST /oauth/token/refresh route. At |
| CVE-2026-161362 | 8.1 | n/a | Langroid 0.65.7 before 0.70.6 contains an incorrect authorization vulnerability in TaskTool._set_up_task() that enables requested tools in sub-agents while ignoring the parent's per-tool use and handl |
| CVE-2026-161350 | 7.9 | n/a | Cua before 0.36.5 contains a path traversal vulnerability in Vfs::rename() of the cua-volume crate that allows guest principals to move host files by supplying unvalidated source names. Attackers can  |
| CVE-2026-160660 | 7.5 | 1.2% | Etherpad before 3.3.22 on Windows contains a path traversal vulnerability in sanitizeRoot() that allows unauthenticated attackers to read files by supplying drive-relative pathnames that bypass absolu |
| CVE-2026-160669 | 7.5 | 0.9% | Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the [html2lambda] and [html2markdown] slots that allows unauthenticated attackers to exhaust CPU by submitting deep |
| CVE-2026-160678 | 7.5 | 1.0% | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in the [or] and [and] slots that allows unauthenticated attackers to crash the server by bypassing execution depth limits. Attacke |
| CVE-2026-160681 | 7.5 | 0.6% | Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the ** and ! expression iterators, where AllDescendants() in Iterator.cs returns duplicate descendants. Unauthentic |
| CVE-2026-160684 | 7.5 | 0.6% | Magic before 24.5.19 contains an infinite loop vulnerability in the [yield] slot that allows unauthenticated attackers to exhaust resources by supplying self-referencing expressions. Attackers can ret |
| CVE-2026-160839 | 7.5 | n/a | madong-admin through 5.1.6 contains a missing authorization vulnerability in ConfigController::getByGroup() that allows unauthenticated attackers to read stored sys_config entries by supplying arbitra |
| CVE-2026-160881 | 7.5 | n/a | NanoClaw 2.0.0 before 2.0.15 contains a path traversal vulnerability in extractAttachmentFiles() in src/session-manager.ts that allows remote senders to write files outside the session inbox. Attacker |
| CVE-2026-160785 | 7.5 | n/a | DStarRepeater prior to commit 0a6760d contains an infinite loop vulnerability in the repeater threads' network frame processing and in CSplitController::processAMBE(), where CRepeaterProtocolHandler:: |
| CVE-2026-160790 | 7.5 | n/a | MikoPBX through 2026.11.1 contains an unauthenticated path traversal vulnerability in the /pbxcore/api/cdr/v2/playback endpoint, where the nginx location validates the view parameter and then removes  |
| CVE-2026-161333 | 7.5 | n/a | MCPHub Desktop through 26.11.25 contains a hard-coded cryptographic key vulnerability because the Tauri updater private key src-tauri/updater/mcphub.key is committed publicly with an empty password. A |
| CVE-2026-161346 | 7.5 | n/a | Namingo Registrar before 1.2.12 contains a missing release of resource vulnerability in whois/start_whois.php that allows unauthenticated attackers to leak pooled PDO connections when queries are refu |
| CVE-2026-161354 | 7.5 | n/a | NewsBlur before commit d11247aad9bdb1c5cf07ce0ddf1ed76863e66537 contains an authorization bypass vulnerability in starred_stories_rss_feed_tag() and folder_rss_feed() that never validates secret_token |
| CVE-2026-161359 | 7.5 | n/a | Papercut SMTP 8.0.0 before 8.1.2 contains an information disclosure vulnerability that allows unauthenticated attackers to read stored SMTP passwords by querying the unauthenticated /api/logs endpoint |
| CVE-2026-161361 | 7.5 | n/a | getID3 before 1.9.29 contains an allocation of resources without limits vulnerability in its ASF parser and FLV AMFReader::readArray() that trusts file-supplied entry counts as loop bounds. Attackers  |
| CVE-2026-161467 | 7.5 | n/a | The MeetingHub developed by HAMASTAR Technology has a Sensitive Data Exposure vulnerability. Unauthenticated remote attackers can directly access a system configuration file and obtain plaintext admin |
| CVE-2026-161468 | 7.5 | n/a | The MeetingHub developed by HAMASTAR Technology has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read database contents. |
| CVE-2026-160494 | 7.3 | 0.5% | A security flaw has been discovered in EricLBuehler mistral.rs up to 0.8.17. Affected by this issue is the function parse_image_url of the file mistralrs-server-core/src/util.rs of the component Media |
| CVE-2026-161348 | 7.1 | n/a | Unmark 2020.1 before 2026.2 contains an authorization bypass vulnerability in Marks::edit() that allows authenticated users to access other users' bookmarks by supplying their mark_id. Attackers can c |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-7786-x2xc-c8mh | CVE-2026-161469 | critical | The MeetingHub developed by HAMASTAR Technology has a Use of Hard-coded Cryptographic Key... |
| GHSA-jcrj-9p57-m455 | CVE-2026-161472 | unknown | A flaw was found in the UserPolicyProvider component of Keycloak. The issue occurs because the... |
| GHSA-9mph-qvg3-wwqg | CVE-2026-161471 | medium | A flaw was found in the identity provider FORCE sync mode of the keycloak-services library, which... |
| GHSA-2jpv-pgrh-qhpv | CVE-2026-161468 | high | The MeetingHub developed by HAMASTAR Technology has a SQL Injection vulnerability.... |
| GHSA-rjcx-r8pf-9rx8 | CVE-2026-161467 | high | The MeetingHub developed by HAMASTAR Technology has a Sensitive Data Exposure vulnerability.... |
| GHSA-8gcp-q286-877j | CVE-2026-159918 | medium | Missing Authorization vulnerability in weDevs weDocs wedocs allows Exploiting Incorrectly... |
| GHSA-qf64-prfw-mc7m | CVE-2026-159872 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-8524-cpfq-rf2p | CVE-2026-159914 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-rqjf-2h97-9mxj | CVE-2026-159884 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-5vrx-3v3f-gj5x | CVE-2026-159827 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-m46q-2hh4-34hm | CVE-2026-159822 | medium | Missing Authorization vulnerability in StylemixThemes MasterStudy LMS masterstudy-lms-learning... |
| GHSA-fvpc-g7wx-hjf9 | CVE-2026-159411 | high | Cross-Site Request Forgery (CSRF) vulnerability in WP User Manager WP User Manager wp-user... |
| GHSA-7cxc-r2r3-wcfv | CVE-2026-159777 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-rgg5-4gww-rx5f | CVE-2026-159862 | medium | Missing Authorization vulnerability in Aguila Technologies WP Customer Area customer-area allows... |
| GHSA-6vfg-wgxq-q9cv | CVE-2026-159860 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-r755-pg8c-x76r | CVE-2026-159863 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-7455-6gp6-m6c9 | CVE-2026-159406 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-cphp-p9x5-44qg | CVE-2026-158640 | high | Heap off-by-one overflow in hexadecimal bytea decoding psycopg2 2.9.12, commit 3a6d9d6d, contains... |
| GHSA-xgqj-83c3-q9r2 | CVE-2026-141946 | medium | Out-of-bounds write vulnerability in the Qt QImage::createAlphaMask() with the Qt:... |
| GHSA-29x3-ggr5-w48h | CVE-2026-134929 | low | Use-after-free vulnerability in the Qt Brotli decompression of HTTP responses of the... |
| GHSA-fwg4-wq2x-x376 | CVE-2026-161444 | medium | A flaw was found in Keycloak's authentication flow handling. The Admin REST API fails to properly... |
| GHSA-gpg7-jc68-2hq5 | CVE-2026-161452 | medium | A flaw was found in the Keycloak Authorization Services component. When a resource owner shares a... |
| GHSA-36c9-gmgp-jm6p | CVE-2026-161447 | unknown | A flaw was found in the Fine-Grained Admin Permissions (FGAP v2) component of Keycloak, an open... |
| GHSA-fxv4-x2mf-9rrx | CVE-2026-161381 | medium | ZTE Z80 Ultra has a command injection vulnerability in its NFC-related services, successfully... |
| GHSA-7739-x3pm-v3pj | CVE-2026-159899 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Company #432 | N0n | US | 2026-12-29T05:54:57.203299+00:00 |
| Company #431 | N0n | US | 2026-12-29T04:58:33.777773+00:00 |
| Company #430 | N0n | CA | 2026-12-29T04:57:55.001586+00:00 |
| Company #429 | N0n | US | 2026-12-29T04:57:21.284787+00:00 |
| Company #428 | N0n | CL | 2026-12-29T04:56:47.654932+00:00 |
| Company #427 | N0n | US | 2026-12-29T04:56:13.879637+00:00 |
| Company #426 | N0n | ZA | 2026-12-29T04:55:36.252556+00:00 |
| Company #425 | N0n | US | 2026-12-29T04:54:57.997482+00:00 |
| KKR | Paradox | US | 2026-12-29T00:25:33.003582+00:00 |
| CCDRC | Wasp | PT | 2026-12-29T06:05:06.957714+00:00 |
| TriHealth | Wasp | US | 2026-12-29T06:04:36.063705+00:00 |
| Standard Insurance | Wasp | US | 2026-12-29T01:02:34.582101+00:00 |
| Viewit | play | CA | 2026-12-28T22:11:19.648490+00:00 |
| Televere Systems | play | US | 2026-12-28T22:10:45.820025+00:00 |
| Law Offices EJS | play | US | 2026-12-28T22:10:12.467408+00:00 |
| Backer Landscaping | play | US | 2026-12-28T22:09:38.082217+00:00 |
| Advision Development | play | CR | 2026-12-28T22:09:04.380526+00:00 |
| Publications | Ivy Glimmer |  | 2026-12-28T21:24:34.537021+00:00 |
| stoneridgeinsurance.ca | BrainCipher | CA | 2026-12-28T21:21:12.522274+00:00 |
| REMASA | payload | ES | 2026-12-28T12:59:27.284552+00:00 |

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
| 66.132.195.83 | 11 |
| 193.47.62.152 | 11 |
| 167.94.146.55 | 10 |
| 193.47.62.153 | 10 |
| 46.151.178.14 | 9 |
| 66.132.172.96 | 9 |
| 66.132.172.100 | 9 |
| 66.132.172.105 | 9 |
| 66.132.172.129 | 9 |
| 66.132.195.53 | 9 |
| 66.132.195.72 | 9 |
| 66.132.195.87 | 9 |
| 66.132.195.93 | 9 |
| 66.132.195.99 | 9 |
| 66.132.195.102 | 9 |
| 85.217.140.36 | 9 |
| 103.26.136.3 | 9 |
| 150.107.36.236 | 9 |
| 151.243.11.34 | 9 |
| 151.243.11.35 | 9 |

### OpenPhish (live phishing URLs)
- http://landmark-ledger-app-demo.pages.dev/
- https://www.barnestruck-portal.vercel.app/
- http://www.greenval-portal.vercel.app/
- https://eliteelectric-shared-document-v23-sign-l03690.e-documents-mslive3650481.workers.dev/
- https://fg03182-fluency-group-secdocs-review.profile-expolredoc-sec840360m.workers.dev/
- https://vd03597634-shared-live-document-review-sign.quotation-document-038947.workers.dev/
- https://greenval-portal.vercel.app/
- https://m3901083-labtend-shared-v23-c3850.profile-expolredoc-sec840360m.workers.dev/
- http://barnestruck-portal.vercel.app/
- https://oz6311.craftum.io/#torynz@37a35f3295d992f871918819400e187c1d5f.com
- https://security-server-stat-h5n0.bolt.host/
- http://static-page-for-nsdo-4xe4.bolt.host/
- https://docusign-share-page-0b4j.bolt.host/
- http://nsdocusign-share-sta-z7xk.bolt.host/
- http://sharepoint-server-st-q5en.bolt.host/
- http://security-server-stat-3g25.bolt.host/
- http://docusign-static-page-nj1v.bolt.host/
- https://docusign-server-stat-pzaw.bolt.host/#salonhub@1716a7ceda0dc149289631f8fdb80c0adb17.org
- https://docusign-server-stat-pzaw.bolt.host/#maral@a96b3cd66fff631fdd42ff971766a2d74276.org
- https://mobiletornado.399202.com/67b0AxNzRkYTZmMwAQAKYozreYuPqM1HuI8wne95484mMwAQAKYozreYuPqM1ZmMwAQAKYozrereYuPqM1ZmM

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.7 | https://customerarea-aruba-it-start.foofilm.hu/loginpel/aruba/web/index.php?ref=46fdb32f&t=1798538451&src=redirect&country=US |
| 8.2 | http://didinew6.com/dl/agent-1.10.8.exe |
| 7 | https://sss.didinew6.com/ |
| 7.8 | https://login-connectips.netlify.app/ |
| 8.4 | https://allegrolokalnie.aukcja-75421579965.icu/oferta/1988r-mz-etz-250-zarej/97226 |
| 5.7 | https://connectw.com.au/Adobe/MyChart/ |
| 6.8 | https://okta-tenant.com/sso/ |
| 6 | http://66.63.167.7/ |
| 6.1 | https://www.brt-uaa.eu.cc/it/ |
| 8.1 | https://otscoman.com/cgi-sys/suspendedpage.cgi#uggcf(,,vaqrk-qc7gw7e6zkl1$rqtrbar$qri |
| 6 | https://backgrounddownload.com/ |
| 7.2 | https://fortunalogistix.com/cgi-sys/suspendedpage.cgi |
| 7.7 | https://portalservico1496.z43.web.core.windows.net/ |
| 2.2 | https://www.nomadglobal.com/conteudos/minhas-importacoes-correio |
| 7 | https://lunapainel4903.z15.web.core.windows.net/ |
| 7.5 | https://portalservico4310.z47.web.core.windows.net/ |
| 3.2 | https://www.pittur.pitimbu.pb.gov.br/ |
| 6.2 | https://atendimentozj4919.z50.web.core.windows.net/ |
| 2.3 | https://blog.edenredmobilidade.com.br/gestao-de-frete/pedagio-digital/ |
| 6.3 | https://allegro.daspiko.click/ |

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
- 1.13.79.144
- 1.14.1.5
- 1.15.135.116
- 1.15.156.83
- 1.15.86.179
- 1.162.202.173
- 1.178.141.40
- 1.179.247.18
- 1.179.78.146
- 1.187.222.52
- 1.187.222.68
- 1.194.219.250
- 1.2.252.192
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248

### CINS Army (poorly-rated IPs)
- 1.14.3.170
- 1.15.14.29
- 1.168.173.248
- 1.183.225.6
- 1.192.129.106
- 1.193.63.196
- 1.193.63.233
- 1.193.63.234
- 1.197.253.101
- 1.204.32.226
- 1.220.119.115
- 1.233.158.9
- 1.24.16.102
- 1.24.16.11
- 1.24.16.110
- 1.24.16.112
- 1.24.16.114
- 1.24.16.117
- 1.24.16.119
- 1.24.16.12

## News (last ~36h, across outlets)
### The Hacker News
- [Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)
- [Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html)
- [Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One](https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html)
- [Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation](https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html)
- [PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution](https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html)
- [What Happens When Security Teams Give AI a Goal Instead of a Task](https://thehackernews.com/2026/12/what-happens-when-security-teams-give.html)
- [Hackers Breached Ansible Galaxy and Planted Code Targeting Users’ GitHub OAuth Tokens](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html)
- [mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html)
- [⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Exploit, and More](https://thehackernews.com/2026/12/recap-iphone-0-day-halo2shell.html)
- [React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget](https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html)
- [Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html)
- [CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo](https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html)
- [Google Bans Use of Gemini to Crack Encryption Following OpenAI and Anthropic](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html)
- [Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html)
- [Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html)

### BleepingComputer
- [CISA confirms SonicWall auth bypass now exploited in attacks](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/)
- [Citrix discloses breach, urges customers to rotate credentials](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)
- [Japan suspends some online services after My Number Portal breach](https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/)
- [Blackboard confirms security breach behind global LMS outage](https://www.bleepingcomputer.com/news/security/blackboard-confirms-security-breach-behind-global-lms-outage/)
- [HaloPSA urges self-hosted users to go offline amid zero-day attacks](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/)
- [Mistral AI discloses breach, asks users to rotate credentials](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/)
- [Anthropic removes Claude app system scanner after privacy backlash](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/)
- [Microsoft to disable Exchange Online basic auth by default in January](https://www.bleepingcomputer.com/news/microsoft/microsoft-will-disable-exchange-online-basic-auth-in-january/)
- [Microsoft Teams now lets admins block custom file extensions](https://www.bleepingcomputer.com/news/microsoft/microsoft-teams-now-lets-admins-block-custom-file-extensions/)
- [Academic publishing giant Springer Nature hit by cyberattack](https://www.bleepingcomputer.com/news/security/academic-publishing-giant-springer-nature-hit-by-cyberattack/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [A Tour of Hacktivism in the United States](https://www.darkreading.com/cyber-risk/tour-of-hacktivism-united-states)
- [Re-Evaluating the Cyber Crystal Ball: Did 2026 Live Up to Expectations?](https://www.darkreading.com/threat-intelligence/cyber-crystal-ball-2026-expectation)
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
- [HaloPSA Zero-Day Halo2Shell Exploited One Day After Disclosure](https://www.securityweek.com/halopsa-zero-day-halo2shell-exploited-one-day-after-disclosure/)
- [PaperCut Rolls Out Patches for Exploited Zero-Days](https://www.securityweek.com/papercut-rolls-out-patches-for-exploited-zero-days/)
- [Industrial Automation Giant Phoenix Contact Hit by Cyberattack](https://www.securityweek.com/industrial-automation-giant-phoenix-contact-hit-by-cyberattack/)
- [Mistral AI Discloses Security Breach Affecting Vibe Users](https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/)
- [UK Telecommunications Company Vodafone Says Digital Business Hit by a Cyberattack](https://www.securityweek.com/uk-telecommunications-company-vodafone-says-digital-business-hit-by-a-cyberattack/)
- [Blackboard Breach Triggers Global Learning Platform Outage](https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/)
- [Dutch Court Bans Sales of Meta Glasses in the Netherlands Over Privacy Concerns](https://www.securityweek.com/dutch-court-bans-sales-of-meta-glasses-in-the-netherlands-over-privacy-concerns/)
- [PaperCut NG/MF Zero-Days Exploited in AI-Assisted Attacks](https://www.securityweek.com/papercut-ng-mf-zero-days-exploited-in-ai-assisted-attacks/)
- [Canadian Telecom Giant Rogers Discloses Second Data Breach of 2026](https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/)

### The Record
- [University of Arizona delays classes after cyberattack](https://therecord.media/arizona-cyberattack-university-ai)
- [Cyberattack disrupts access to hundreds of scientific journals](https://therecord.media/cyberattack-disrupts-access-to-science-journals)
- [Cyberattack targets Hamburg hacker conference, sends fake security warnings to attendees](https://therecord.media/cyberattack-targets-hamburg-hacker-conference)
- [Coinbase confirms security incident after $84 million stolen on Christmas Day](https://therecord.media/coinbase-crypto-theft-cyberattack)
- [French law firm whose clients include Telegram’s Durov confirms cyberattack](https://therecord.media/france-cyberattack-ransomware-anubis)

### Infosecurity Magazine
_No new items / feed unavailable this run._

### CyberScoop
- [Google is putting crypto-cracking guardrails on Gemini](https://cyberscoop.com/google-gemini-carbon-neon-cryptography-guardrails-pqc/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [Abuse With RMMs: The Needle in a Haystack](https://unit42.paloaltonetworks.com/rmm-abuse-threat-hunting/)

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
_No new items / feed unavailable this run._

### Securelist (Kaspersky)
- [What happens after infection? A look at common C2 communication methods](https://securelist.com/tr/how-malware-communicates-with-c2-servers/122579/)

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