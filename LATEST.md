# Winjit Daily TI Digest — 2026-12-05

_Auto-generated. Window: last ~24h. Fetched at 2026-12-05T11:39:45.339580+00:00Z_

**At a glance:** 3 new KEV · 64 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-139934 | Microsoft | Azure API Management (APIM) | Microsoft Azure API Management Incorrect Authorization Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-80325 | Ping Identity | PingIDM | Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-80326 | Ping Identity | PingIDM | Ping Identity PingIDM Improper Preservation of Permissions Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-144884 | 10.0 | n/a | A vulnerability was determined in D-Link DIR-505 1.10B02. The affected element is the function get_input_entries of the file webfile_cgi.cgi of the component Web UI. Executing a manipulation can lead  |
| CVE-2026-145040 | 9.8 | n/a | WWBN AVideo before 29.9.0 contains a blind sql injection vulnerability that allows unauthenticated attackers to infer database contents by supplying unsafe sort keys to the public video listing ORDER  |
| CVE-2026-145051 | 9.8 | n/a | WWBN AVideo before 29.9.0 contains an authentication bypass vulnerability in the LoginWordPress plugin that allows unauthenticated attackers to log in as any account by matching usernames on the confi |
| CVE-2026-145055 | 9.8 | n/a | PraisonAI pip praisonai before 4.8.0, praisonaiagents and npm praisonai before 1.8.0, and praisonai-bot, praisonai-browser, praisonai-code, praisonai-deploy, praisonai-mcp and praisonai-sandbox before |
| CVE-2026-142640 | 9.8 | n/a | The FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin & Cart Abandonment plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions |
| CVE-2026-142685 | 9.8 | n/a | The Essential Widgets plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 3.2.1 This is due to the `ew_tags_render_short |
| CVE-2026-144337 | 9.3 | n/a | osTicket before 1.17.9 and 1.18.0 before 1.18.5 contains an unauthenticated stored cross-site scripting vulnerability in email-derived collaborator display names. User::fromVars() applies Format::html |
| CVE-2026-145062 | 8.8 | n/a | SiYuan 3.8.10 before 3.8.11 fails to escape custom block attribute names from imported .sy.zip files in openFileAttr's attribute panel. Attackers can craft an attribute name containing an img onerror  |
| CVE-2026-145038 | 8.3 | n/a | SiYuan 3.8.8-alpha.4 before 3.8.11 contains a stored cross-site scripting vulnerability because the unused asset cleanup dialog for encrypted notebooks does not treat imported asset names as plain tex |
| CVE-2026-144586 | 8.2 | 0.7% | LangBot through 4.11.9 contains a symlink following vulnerability in MCP stdio workspace staging that allows sandboxed code to delete or overwrite host files outside the Box sandbox. Code running in t |
| CVE-2026-144944 | 8.1 | n/a | Dolibarr ERP CRM versions 22.0.0 through 24.0.3 contain a broken object-level authorization vulnerability in the EventAttendees REST API that allows authenticated users with generic project permission |
| CVE-2026-144969 | 8.1 | n/a | ZITADEL 4.0.0 before 4.20.8 contains an account takeover vulnerability in Login V2 that allows unauthenticated attackers to hijack external IdP sign-ins by spoofing public host headers. Attackers send |
| CVE-2026-145022 | 8.1 | n/a | ZITADEL from 4.0.0 before 4.20.5 contains an MFA bypass vulnerability in Login V2 that allows attackers knowing a user's password to enroll new authenticators without verifying the enrolled second fac |
| CVE-2026-145259 | 8.1 | n/a | RayLabsHQ gitea-mirror before 3.57.0 contains a missing authorization vulnerability in /api/auth/sso/register that allows any authenticated user to register a domain-verified OIDC provider for another |
| CVE-2026-92728 | 8.1 | n/a | A heap out-of-bounds write flaw was found in GRUB2's DNS response parser. In recv_hook() (grub-core/net/dns.c), the address array is allocated from the DNS answer count (ancount), but A/AAAA appends a |
| CVE-2026-145359 | 8.1 | n/a | MCPJungle 0.1.11 through 0.4.7 contains a missing authentication vulnerability in the POST /init endpoint that allows unauthenticated attackers to initialize uninitialized enterprise-mode servers. Att |
| CVE-2026-144448 | 7.8 | 0.4% | Cell-ACDC through 1.9.0 contains a code injection vulnerability that allows attackers to execute code by supplying malicious combined-measurement equations evaluated with pandas DataFrame.eval. Attack |
| CVE-2026-145173 | 7.8 | n/a | radare2 6.1.6 through 6.2.6 contains an OS command injection vulnerability that allows attackers to execute commands by supplying crafted r2pipe:// map URIs in RPRJ project files. The rprj_maps_restor |
| CVE-2026-144677 | 7.7 | 0.6% | Flagsmith 2.215.0 through 2.297.1 contains a credential exposure vulnerability that allows organisation members to leak the server-wide GitHub personal access token by submitting code references with  |
| CVE-2026-144622 | 7.5 | 0.9% | tusd before 2.10.3 contains an improper access control vulnerability in the gcsstore backend that allows unauthenticated attackers to delete other uploads' data by ID prefix. Attackers can send DELETE |
| CVE-2026-144965 | 7.5 | n/a | Docutils before 0.23.1 contains a local file disclosure vulnerability in the HTML and ODT writers that embed image directive files despite file_insertion_enabled being disabled. Attackers supplying re |
| CVE-2026-135109 | 7.5 | n/a | An **allocation of resources without limits or throttling** issue has been found in the dcesrv_samr_ChangePasswordUser4 function in samr_password.c of the SAMR password-change handling in the **Samba* |
| CVE-2026-145028 | 7.5 | n/a | WWBN AVideo before 29.9.0 contains a missing authorization vulnerability in the public Roku feed (feed/index.php?roku=1) that allows unauthenticated attackers to bypass video password protection. Atta |
| CVE-2026-145031 | 7.5 | n/a | Zebra zebrad before 7.1.0, zebra-consensus before 19.0.0, and zebra-network before 16.0.0 trust a downloaded block's coinbase height before validating it against the header-committed Merkle root or pa |
| CVE-2026-145042 | 7.5 | n/a | Zebra zebrad before 7.1.0 and zebra-state before 17.0.0 contain a memory exhaustion vulnerability because each non-finalized chain fork and each block finalization makes a full copy of the created_utx |
| CVE-2026-145060 | 7.5 | n/a | pypdf before 7.1.1 contains a resource exhaustion vulnerability that allows attackers to cause large memory usage through crafted PDF files. Attackers can supply a PDF with many cross-reference stream |
| CVE-2026-145069 | 7.5 | n/a | Zebra zebrad before 7.1.0 and zebra-state before 17.0.0 treat any queued child of the last checkpoint-verified block as the end of checkpoint sync in StateService::queue_and_commit_to_non_finalized_st |
| CVE-2026-145078 | 7.5 | n/a | SiYuan before 3.8.11 contains a stored cross-site scripting vulnerability because the transactions WebSocket push fails to filter handler-named block attributes. Attackers can supply a .sy.zip import  |
| CVE-2026-145082 | 7.5 | n/a | pypdf before 7.1.1 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage by supplying crafted page label prefixes. Attackers can craft a PDF wit |
| CVE-2026-145085 | 7.5 | n/a | pypdf before 7.1.1 does not enforce cross-reference stream entry limits when parsing PDFs with hybrid cross-reference tables, because overly broad exception handling suppresses the limit violations. A |
| CVE-2026-145091 | 7.5 | n/a | pypdf before 7.1.1 contains a resource exhaustion vulnerability that allows attackers to trigger large memory usage through the inline image fallback parsing path. Attackers can craft a malicious PDF  |
| CVE-2026-145164 | 7.5 | n/a | domutils 2.8.0 before 4.1.0 contains a memory exhaustion vulnerability in getFeed() that allows remote attackers to crash Node.js processes by supplying feeds with nested items. Attackers can nest man |
| CVE-2026-145182 | 7.5 | n/a | Mullvad gotatun 0.1.0 before 0.10.1 contains a denial of service vulnerability that allows unauthenticated remote attackers to crash the Linux UDP receive task by sending an empty datagram. The recvmm |
| CVE-2026-145191 | 7.5 | n/a | ChronoFrame before 1.2.0 contains a missing authorization vulnerability in the single-setting settings API route that allows unauthenticated attackers to read secret settings because GET requests lack |
| CVE-2026-144813 | 7.5 | n/a | A flaw has been found in Shenzhen Xiaopai Technology LC2310-CSD53 1.00.18. This affects an unknown part of the component RTSP Service. Executing a manipulation can lead to denial of service. The attac |
| CVE-2026-144815 | 7.5 | n/a | A flaw has been found in EZVIZ CS-C2C and CS-C6c 5.3. This impacts an unknown function of the component RTSP Service. Executing a manipulation can lead to resource consumption. The attack can be execu |
| CVE-2026-144817 | 7.5 | n/a | A vulnerability was found in EZVIZ CS-C2C and CS-C6c 5.3. Affected by this vulnerability is an unknown functionality of the component RTSP Service. The manipulation results in resource consumption. Th |
| CVE-2026-144497 | 7.5 | n/a | Chaptarr before 0.9.999 contains an authentication bypass vulnerability that allows remote attackers to access the UI by exploiting missing HTTP Host header validation when local-address authenticatio |
| CVE-2026-118203 | 7.5 | n/a | The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 7.4.10 via the 'form |
| CVE-2026-136895 | 7.5 | n/a | The Arigato Autoresponder and Newsletter plugin for WordPress is vulnerable to blind SQL Injection via the 'wpforms[fields][<name_field_id>][first] / [last]' parameter in all versions up to, and inclu |
| CVE-2026-144956 | 7.4 | n/a | Hoverfly before 1.12.17 contains an improper certificate validation vulnerability in GetHttpClient in core/http.go that disables upstream TLS verification when -client-authentication-ca-cert is unset. |
| CVE-2026-145360 | 7.4 | n/a | bb-browser 0.12.0 through 0.14.2 contains a missing authentication vulnerability that allows remote attackers to invoke browser commands by reaching the Pinix hub when Hub mode registers the 'browser' |
| CVE-2026-144745 | 7.3 | n/a | A vulnerability was determined in OpenBMB Internet of Agents up to 9d78e88e47160eb42ee1ee8538c05e1c2c47877a. Affected by this vulnerability is the function launch_goal of the file im_client/main.py of |
| CVE-2026-144776 | 7.3 | n/a | A security flaw has been discovered in toss es-toolkit up to 1.53.0. Affected by this vulnerability is the function template of the file src/compat/string/template.ts. Performing a manipulation result |
| CVE-2026-145020 | 7.3 | n/a | SiYuan from 3.8.7 before 3.8.11 contains a TLS enforcement bypass vulnerability that allows remote attackers to receive the authentication page over plaintext HTTP by adding '://' to the request query |
| CVE-2026-144886 | 7.3 | n/a | A security flaw has been discovered in Kinkando Dormitory-Management-System fec1a4d56880483124294772e42369cb319ae99b/4a1e43cc62ec46d92e1380ce2d3baed1a4a24955. This affects the function checkValid of t |
| CVE-2026-144912 | 7.3 | n/a | A vulnerability was detected in SourceCodester Online Clothing Store 1.0. This vulnerability affects unknown code of the file check.php. Performing a manipulation of the argument hello results in sql  |
| CVE-2026-144914 | 7.3 | n/a | A vulnerability has been found in Youzan ZanProxy 5.0.0/5.1.0. Impacted is the function getDataFilePath of the file src/core/services/mock.ts of the component Mock Data Service. The manipulation of th |
| CVE-2026-144916 | 7.3 | n/a | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.3. The impacted element is an unknown function of the file packages/dbgpt-serve/src/dbgpt_serve/connector/api/endpoints.py of the compon |
| CVE-2026-144962 | 7.2 | n/a | Nginx UI from 2.4.1 before 2.9.2 contains a directive denylist bypass in internal/config/validation.go that allows authenticated users with configuration write access to smuggle blocked directives by  |
| CVE-2026-145033 | 7.2 | n/a | Grav from 1.7.0 before 1.7.53.11 contains a privilege escalation vulnerability that allows non-super-admin user managers with admin.users permission to take over super-admin accounts because Flex user |
| CVE-2026-116760 | 7.2 | n/a | The The Plus Addons for Elementor – Mega Menu, Header Footer, Post Grid, AI Widgets & Templates plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'replytocom' parameter in all  |
| CVE-2026-129138 | 7.2 | n/a | The Fluent Forms – Customizable Contact Forms, Survey, Quiz, & Conversational Form Builder plugin for WordPress is vulnerable to Stored Cross-Site Scripting via context-insensitive SmartCode substitut |
| CVE-2026-129331 | 7.2 | n/a | The WPLP Cookie Consent – Cookie Banner & Consent Management for GDPR, CCPA & Google Consent Mode plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'form_data[wpl_datarequest_n |
| CVE-2026-133402 | 7.2 | n/a | The Events Manager plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the '#_CONTACTNAME', '#_CONTACTPHONE' and '#_CONTACTMETA' contact placeholders in versions up to, and including |
| CVE-2026-137040 | 7.2 | n/a | The 우커머스 포트원 플러그인 (국내 모든 PG를 한 번에) plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'reason' parameter in all versions up to, and including, 3.5.0 due to insufficient input sa |
| CVE-2026-137047 | 7.2 | n/a | The Click to Chat – HoliThemes plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'position' parameter in all versions up to, and including, 4.47 due to insufficient input sanit |
| CVE-2026-137146 | 7.2 | n/a | The ELEX WooCommerce Request a Quote plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'order_comments' parameter in all versions up to, and including, 2.4.2 due to insufficien |
| CVE-2026-142509 | 7.2 | n/a | The InPost PL plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'extensions.inpost.inpost-parcel-locker-id (Store API) / parcel_machine_id (classic)' parameter in all versions  |
| CVE-2026-97018 | 7.2 | n/a | The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'booking_id' parameter in all versions up to, and inc |
| CVE-2026-144971 | 7.1 | n/a | compressing before 2.1.4 contains a symlink containment bypass in makeUncompressFn in lib/utils.js that lets attackers plant symlinks pointing outside the extraction root. Attackers can supply a craft |
| CVE-2026-145026 | 7.1 | n/a | The wasmtime-wasi crate in Wasmtime before 36.0.22, 37.x through 48.x before 48.0.10, 49.x before 49.0.7, and 50.x before 50.0.3 on Windows mis-resolves drive-prefixed path components such as ./C:foo  |
| CVE-2026-145189 | 7.1 | n/a | Wiki.js 3.0.0 before 3.3.0 contains an authorization bypass vulnerability in backend/api/assets.ts that allows authenticated users to write into denied folders by varying folder path casing. Attackers |
| CVE-2026-145355 | 7.1 | n/a | Turso AgentFS 0.4.0 through 0.6.4 contains a path traversal vulnerability that allows NFS clients to escape the overlay base directory by supplying absolute or '../' filenames in LOOKUP requests. Atta |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-48jj-vg4p-w8xp | CVE-2026-144052 | medium | Missing Authorization vulnerability in Equalize Digital Accessibility Checker by Equalize Digital... |
| GHSA-w98p-q6fh-w6x2 | CVE-2026-144057 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-qv46-jrgp-h726 | CVE-2026-144055 | medium | Missing Authorization vulnerability in POSIMYTH Innovations UiChemy uichemy allows Exploiting... |
| GHSA-898h-cvw2-mf79 | CVE-2026-97405 | medium | The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is... |
| GHSA-f284-fhwr-hxxj | CVE-2026-144915 | medium | A vulnerability was found in Youzan ZanProxy up to 5.1.0. The affected element is the function... |
| GHSA-w45x-h733-2x6r | CVE-2026-144914 | medium | A vulnerability has been found in Youzan ZanProxy 5.0.0/5.1.0. Impacted is the function... |
| GHSA-2267-w5fc-rgjr | CVE-2026-142631 | medium | The Payment forms, Buy now buttons, and Invoicing System | GetPaid plugin for WordPress is... |
| GHSA-qpx6-3h55-73h7 | CVE-2026-141069 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in WP... |
| GHSA-mwxh-q5v4-qx6r | CVE-2026-141419 | medium | The MainWP Child Reports plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site... |
| GHSA-h8jf-p95x-4w2m | CVE-2026-142462 | medium | The Wp Post Views – WordPress Post views counter plugin for WordPress is vulnerable to Stored... |
| GHSA-h8xw-9w94-752g | CVE-2026-141065 | medium | Missing Authorization vulnerability in WPFunnels Team WPFunnels wpfunnels allows Exploiting... |
| GHSA-8v38-3p9m-jcq2 | CVE-2026-141067 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-r96g-rh3c-cqq2 | CVE-2026-144050 | medium | Missing Authorization vulnerability in HivePress HivePress hivepress allows Exploiting... |
| GHSA-p689-rh69-r7c8 | CVE-2026-141071 | medium | Missing Authorization vulnerability in Kriesi Enfold enfold.This issue affects Enfold: from n/a... |
| GHSA-xvhq-rj75-jvrh | CVE-2026-141057 | medium | Missing Authorization vulnerability in WPFunnels Team WPFunnels wpfunnels allows Exploiting... |
| GHSA-5p29-pwh2-5h4w | CVE-2026-141063 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-r99g-rwrg-cx3p | CVE-2026-141058 | medium | Missing Authorization vulnerability in WPFunnels Team WPFunnels wpfunnels allows Exploiting... |
| GHSA-cxmh-f33p-cmfg | CVE-2026-141055 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-43jc-hphh-p92g | CVE-2026-141064 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-r8qm-mqm2-grc6 | CVE-2026-141051 | medium | Missing Authorization vulnerability in WPFunnels Team WPFunnels wpfunnels allows Exploiting... |
| GHSA-3gv7-q93c-q7rq | CVE-2026-140058 | medium | The Falang multilanguage for WordPress plugin for WordPress is vulnerable to Stored Cross-Site... |
| GHSA-m6g5-5qvp-87r7 | CVE-2026-140027 | medium | The WC – APG NIF/CIF/NIE Field plugin for WordPress is vulnerable to Stored Cross-Site Scripting... |
| GHSA-ghrq-x5hw-pr8g | CVE-2026-141038 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-57p2-gq78-f659 | CVE-2026-139975 | medium | The Compact WP Audio Player plugin for WordPress is vulnerable to Stored Cross-Site Scripting via... |
| GHSA-766r-5fj4-hw77 | CVE-2026-138539 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Turkish Airlines Business Class Services | SoulGroup | TR | 2026-12-05T04:27:08.151868+00:00 |
| Ochsner Health | Redwire | US | 2026-12-05T04:25:21.503072+00:00 |
| Graphic Packaging International | takahashi | US | 2026-12-05T03:43:27.351497+00:00 |
| Certificate Retrieval System | Nexent Innovations | Spirals | US | 2026-12-05T01:36:09.351926+00:00 |
| L... G... | SilentRansomGroup |  | 2026-12-04T21:30:22.858791+00:00 |
| Consolidated Electrical Distributors | takahashi | US | 2026-12-04T20:25:47.979303+00:00 |
| dubapp.com | Kotik | IE | 2026-12-04T19:52:16.492030+00:00 |
| Jasper County Remc | play | US | 2026-12-04T19:51:52.230515+00:00 |
| Bauer Engineering India Private | Global Secret Group | IN | 2026-12-04T19:22:47.194544+00:00 |
| Company #356 | N0n |  | 2026-12-04T19:09:21.612448+00:00 |
| Company #355 | N0n | GB | 2026-12-04T19:08:44.343639+00:00 |
| Company #354 | N0n | GB | 2026-12-04T19:08:07.550283+00:00 |
| Company #353 | N0n | GB | 2026-12-04T19:07:30.705769+00:00 |
| Company #352 | N0n | GB | 2026-12-04T19:06:53.819579+00:00 |
| Company #351 | N0n | GB | 2026-12-04T19:06:16.861574+00:00 |
| Company #350 | N0n | GB | 2026-12-04T19:05:39.601382+00:00 |
| Company #349 | N0n |  | 2026-12-04T19:05:00.954477+00:00 |
| Company #348 | N0n | GB | 2026-12-04T19:04:14.145697+00:00 |
| Company #347 | N0n | GB | 2026-12-04T19:03:38.318701+00:00 |
| Company #345 | N0n | GB | 2026-12-04T19:02:24.741076+00:00 |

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
| 193.47.62.152 | 11 |
| 193.47.62.153 | 11 |
| 2.57.122.166 | 10 |
| 138.226.239.233 | 10 |
| 138.226.239.234 | 10 |
| 193.47.62.149 | 10 |
| 2.57.122.165 | 9 |
| 62.60.130.148 | 9 |
| 93.123.109.181 | 9 |
| 2.57.122.164 | 8 |
| 71.6.146.186 | 8 |
| 80.94.92.142 | 8 |
| 80.94.95.115 | 8 |
| 102.220.45.186 | 8 |
| 103.248.120.6 | 8 |
| 119.204.122.94 | 8 |
| 167.94.146.57 | 8 |
| 193.46.255.86 | 8 |
| 193.47.62.147 | 8 |
| 193.47.62.148 | 8 |

### OpenPhish (live phishing URLs)
- https://s.teaqqr.homes/p/art-thf/jmencser/
- https://s.teams-ef.com/p/fjbd-cbch/hnpsfjal/
- http://t9g6e-sn1-42oc-i8e00-02122026-hh.pages.dev/
- https://latam-promo.vercel.app/
- https://2023-charter-communications-all-rights-reserved-106131.square.site/
- https://my-site-101806-108952.square.site/
- https://mqxvn8p42-z7k3w5t-9j4d6g-vr18.pages.dev/
- https://att-103830-104993.square.site/
- https://started-trazur.systeme.io/start
- https://mybell-box-104044.square.site/
- http://www.facebook-channel.blogspot.com/
- https://www.roblox.com.ss/games/126815230666914/Forsaken-Combat?privateServerLinkCode=06233992435126380460316665470075
- https://www.roblox.com.ss/games/139410450104051/Chat-with-AI-Emiko?privateServerLinkCode=06233992435126380460316665470075
- https://www.roblox.com.ss/games/100968599141301/4nn1s-PIace?privateServerLinkCode=06233992435126380460316665470075
- https://bdlrp.com/page/docs
- https://s.teaqqr.homes/p/ehv-efz/jmencser/
- https://www.rolex86032.com/
- https://www.roblox.com.ss/communities/3453437602/condo-community
- http://pectrax-xx-interface-trustcard.pages.dev/
- https://allegrolokalnie.dk-oferta75438.sbs/oferta/lego-technic-porsche-911-gt3-rs-42056-komplet-z-pudelkiem--produkt-jest-orginalny-830649

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.5 | https://allegrolokalnie.pl-2138943.sbs/ |
| 7.2 | https://a-gossamer.cfd/review/NnFhBgKI |
| 8 | http://allegro.huntbrand.cfd/v3yx9edk3ptmf |
| 7.1 | https://a-euphemism.cfd/review/5ugvt4mW |
| 7.1 | https://a-penumbra.cfd/review/97z41xNP |
| 6.8 | http://allegro.huntbrand.cfd/ |
| 6.6 | https://hostgatorcoupon411.com/review/wkt1Dk65 |
| 8 | http://allegro.districtshine.cfd/ |
| 5.5 | https://zlq-hy.com/yaSCLttDKbrv |
| 7.2 | https://a-salient.cfd/review/nYFaFLEY |
| 4.7 | https://towaysdnn.com |
| 7.8 | https://bancol-three.vercel.app/ |
| 8.3 | https://comcastbhdj.weebly.com/authorization.html |
| 7.8 | https://concave-mercury-608652.framer.app/ |
| 8.1 | https://att-103830-104993.square.site/ |
| 8.2 | https://xfinitysigninpages.weebly.com/ |
| 7.5 | https://prime-factu-43.com/ |
| 8.2 | https://xfinity-account-access.weebly.com/ |
| 8.2 | https://onlineepaiy.weebly.com/ |
| 6.6 | https://m-v-m-next.ellectrical.com/h.u2026/ |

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
- 1.1.183.37
- 1.1.220.166
- 1.12.55.80
- 1.13.156.111
- 1.14.43.237
- 1.141.32.230
- 1.15.231.179
- 1.15.74.33
- 1.170.71.196
- 1.193.60.206
- 1.20.223.239
- 1.203.149.250
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.220.198.126
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.234.53.65

### CINS Army (poorly-rated IPs)
- 1.10.142.128
- 1.117.232.51
- 1.14.3.170
- 1.170.196.184
- 1.170.251.10
- 1.189.41.213
- 1.192.129.106
- 1.193.63.121
- 1.193.63.125
- 1.193.63.156
- 1.193.63.91
- 1.198.30.247
- 1.20.173.47
- 1.223.11.69
- 1.24.16.106
- 1.24.16.11
- 1.24.16.118
- 1.24.16.121
- 1.24.16.124
- 1.24.16.128

## News (last ~36h, across outlets)
### The Hacker News
- [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)
- [The State of Cybersecurity in the Age of AI](https://thehackernews.com/2026/12/the-state-of-cybersecurity-in-age-of-ai.html)
- [Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html)
- [Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)
- [CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html)
- [Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin](https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html)
- [GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers](https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html)
- [Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)
- [ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway](https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html)
- [New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html)
- [U.K. to Ban Hospitals, Schools, and Critical Infrastructure From Paying Ransomware Gangs](https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html)
- [Hackers Target Acronis Backup Plugin for cPanel and WHM in Active Exploitation Campaign](https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html)

### BleepingComputer
- [G.SKILL website hacked to distribute malware in software downloads](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)
- [Critical JetBrains TeamCity flaw exploited to hijack build agents](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/)
- [Google Chrome to block ECDSA P-256 CA certs amid cryptography warnings](https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/)
- [Vibe hacking: AI lowers the bar for tinkerers and attackers](https://www.bleepingcomputer.com/news/security/vibe-hacking-ai-lowers-the-bar-for-tinkerers-and-attackers/)
- [Hackers use 820 YouTube videos to spread Roblox-themed malware](https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/)
- [OpenEMR healthcare software bugs exploited for credential theft](https://www.bleepingcomputer.com/news/security/openemr-healthcare-software-bugs-exploited-for-credential-theft/)
- [Hackers now exploiting critical Veeam flaws patched in August](https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/)
- [Meta faces massive EU fine over Facebook, Instagram scam ads](https://www.bleepingcomputer.com/news/security/meta-faces-massive-eu-fine-over-facebook-instagram-scam-ads/)
- [Woolworths discloses data breach affecting up to 14 million Australians](https://www.bleepingcomputer.com/news/security/woolworths-discloses-data-breach-affecting-14-million-australians/)
- [Hackers exploit new Acronis Backup vulnerability in the wild](https://www.bleepingcomputer.com/news/security/acronis-warns-of-new-backup-plugin-flaw-exploited-in-attacks/)
- [DoorDash discloses data breach caused by AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Millions of PLCs At Risk From 40 New CODESYS Bugs](https://www.darkreading.com/ics-ot-security/millions-plcs-risk-40-codesys-bugs)
- [November's Outages Are a Resilience Wake-up Call](https://www.darkreading.com/cyber-risk/november-outages-resilience-wake-up-call)
- [Who's Responsible for the AI Agents Running in Your Network?](https://www.darkreading.com/vulnerabilities-threats/who-is-accountable-ai-agents-running-your-network)
- [Pressure Mounts for PQC Migration as AI Finds Cracks in Cryptographic Armor](https://www.darkreading.com/cybersecurity-operations/us-post-quantum-encryption-warning-ai-cracks-armor)

### SecurityWeek
- [In Other News: Exploited Veeam Bugs, AI-Assisted Linux Hacking, PLC2Shell Vulnerabilities](https://www.securityweek.com/in-other-news-exploited-veeam-bugs-ai-assisted-linux-hacking-plc2shell-vulnerabilities/)
- [Industry Reactions to AI-Driven Encryption Warnings: Feedback Friday](https://www.securityweek.com/industry-reactions-to-ai-driven-encryption-warnings-feedback-friday/)
- [DoorDash User Information Compromised in AI-Assisted Attack](https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/)
- [Acquia Data Breach Puts Customer Credentials at Risk](https://www.securityweek.com/acquia-data-breach-puts-customer-credentials-at-risk/)
- [JetBrains TeamCity Vulnerability Exploited One Day After Disclosure](https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/)
- [UK Advances Targeted Ransomware Payment Ban](https://www.securityweek.com/uk-advances-targeted-ransomware-payment-ban/)
- [F5 Bets $700 Million on AI Agent Security With Zenity Deal](https://www.securityweek.com/f5-bets-700-million-on-ai-agent-security-with-zenity-deal/)
- [Another Acronis Backup Plugin Zero-Day Exploited in Attacks](https://www.securityweek.com/another-acronis-backup-plugin-zero-day-exploited-in-attacks/)

### The Record
- [American Bar Association: ‘AI-powered malicious activity’ has kept website down for 10 days](https://therecord.media/american-bar-extended-website-outage-ai-attacks)
- [DOJ issues guidance on corporate use of AI, saying it will not be a ‘general regulator’ of deployment](https://therecord.media/artificial-intelligence-doj-regulation)
- [DoorDash says AI tools used to steal user data](https://therecord.media/doordash-data-breach-used-ai-tools)
- [Texas investigating cyberattack on state environmental agency](https://therecord.media/texas-cyberattack-environmental-outage)
- [Polish public health institute restricts IT access after cyber incident](https://therecord.media/polish-national-public-health-institute-cyber-disruption)

### Infosecurity Magazine
- [DoorDash Hit by AI Attack, Customer Data Breached](https://www.infosecurity-magazine.com/news/doordash-ai-attack-data-breached/)
- [Three Zero-Click Vulnerabilities Discovered in Microsoft 365 Copilot](https://www.infosecurity-magazine.com/news/releak-vulnerabilities-microsoft/)
- [Woolworths Cyber-Attack Exposes Personal Information of 14 Million Australians](https://www.infosecurity-magazine.com/news/woolworths-attack-personal/)
- [ENISA Joins CISA and MITRE As Top-Level Root in the CVE Program](https://www.infosecurity-magazine.com/news/enisa-cve-program-top-level-root/)

### CyberScoop
- [Attackers move swiftly to exploit flaws in OpenEMR, open-source tool that serves 200 million patients](https://cyberscoop.com/openemr-vulnerabilities-exploited-vulncheck-cisa-kev/)
- [NIST mulls more ‘aggressive’ timeline on PQC migration as Google phases out older forms of encryption](https://cyberscoop.com/nist-post-quantum-encryption-standards-deprecation-timeline/)
- [F5 to buy AI agent security firm Zenity for about $700 million](https://cyberscoop.com/f5-to-acquire-zenity-ai-agent-security/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [Exposing a Vulnerable Keycloak Server to the Internet, (Fri, Dec 4th)](https://isc.sans.edu/diary/rss/33576)
- [ISC Stormcast For Friday, December 4th, 2026 https://isc.sans.edu/podcastdetail/10204, (Fri, Dec 4th)](https://isc.sans.edu/diary/rss/33574)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

### CrowdStrike Blog
- [Falcon Exposure Management Introduces Compensating Control Awareness](https://www.crowdstrike.com/en-us/blog/falcon-exposure-management-compensating-control-awareness/)
- [Preparing for Post-Quantum Cryptography: What Enterprises Can Do Today](https://www.crowdstrike.com/en-us/blog/preparing-for-post-quantum-cryptography/)
- [CrowdStrike Named a Leader in the 2026 Frost Radar&trade; for Endpoint Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-leader-in-2026-frost-radar-endpoint-security/)
- [Beyond the Container: Securing Kubernetes from Audit Logs to Runtime](https://www.crowdstrike.com/en-us/blog/securing-kubernetes-falcon-runtime-protection/)
- [How CrowdStrike SafeMind Decision Models Catch Malicious Prompts at Scale](https://www.crowdstrike.com/en-us/blog/crowdstrike-safemind-decision-models-catch-malicious-prompts/)
- [CrowdStrike Secures AI Agents and the AWS Workloads Behind Them](https://www.crowdstrike.com/en-us/blog/crowdstrike-secures-ai-agents-and-aws-workloads/)
- [Inside the Agents of Chaos Challenge: Winners, Insights, and Lessons Learned](https://www.crowdstrike.com/en-us/blog/crowdstrike-agents-of-chaos-challenge-winners-and-findings/)
- [How Session Token Theft Works and How CrowdStrike Stops It](https://www.crowdstrike.com/en-us/blog/how-session-token-theft-works-how-crowdstrike-stops-it/)
- [At AWS re:Invent, CrowdStrike Connects Build to Runtime to Secure the Cloud AI Runs On](https://www.crowdstrike.com/en-us/blog/crowdstrike-connects-build-to-runtime-aws-reinvent/)
- [Securing Employees&rsquo; AI Use Requires a Unified Architecture](https://www.crowdstrike.com/en-us/blog/securing-employees-ai-use-requires-unified-architecture/)

### FortiGuard Threat Signal
- [NSA Post-Quantum Cryptography Advisory](https://fortiguard.fortinet.com/threat-signal-report/6690)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal