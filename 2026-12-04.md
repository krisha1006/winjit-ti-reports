# Winjit Daily TI Digest — 2026-12-04

_Auto-generated. Window: last ~24h. Fetched at 2026-12-04T04:01:36.375654+00:00Z_

**At a glance:** 1 new KEV · 64 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-87887 | Acronis | Acronis Backup | Acronis Acronis Backup Incorrect Authorization Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-13136 | 10.0 | 1.6% | An incorrect authorization in the remote service of Synology MailPlus Server before 4.0.1-21663 and 4.0.1-31663 allows remote attackers to read or write arbitrary files and conduct denial-of-service a |
| CVE-2026-133300 | 10.0 | n/a | Incorrect authorization in Azure Center for SAP Solutions allows an unauthorized attacker to execute code over a network. |
| CVE-2026-142475 | 9.9 | 0.4% | A vulnerability was determined in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. This affects an unknown part of the file /vendor/etc/init/hw/init.rk30board.rc of the component flash_img vendor_in |
| CVE-2026-18919 | 9.9 | 0.8% | An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticate |
| CVE-2026-19214 | 9.9 | 0.9% | An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticate |
| CVE-2026-19215 | 9.9 | 0.9% | An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticate |
| CVE-2026-19216 | 9.9 | 0.9% | An improper neutralization of special elements used in an SQL command vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticate |
| CVE-2026-119106 | 9.8 | 1.0% | IBM AIX 7.2, and 7.3 and VIOS 4.1 could allow a remote attacker to execute arbitrary code due to a heap-based buffer overflow. |
| CVE-2026-141455 | 9.8 | 1.7% | The WP Event Aggregator: Import Eventbrite events, Meetup events, social events and any iCal Events into Event Calendar plugin for WordPress is vulnerable to Remote Code Execution in all versions up t |
| CVE-2026-60051 | 9.8 | 0.6% | An unauthenticated remote attacker can use static login data for the devices MQTT service allowing changing arbitrary device configs. This can result in a total loss of confidentiality, integrity and  |
| CVE-2026-143966 | 9.8 | n/a | Nik Voice Ticketing AI before 1.2.5 contains an unrestricted file upload vulnerability that allows unauthenticated attackers to upload PHP files via the /nikvotia/v1/submit REST route. Attackers can s |
| CVE-2026-108183 | 9.8 | n/a | IBM i 7.3, 7.4, 7.5, and 7.6 could allow an unauthenticated remote attacker to execute arbitrary commands in Advanced Job Scheduler for i. By sending specially crafted network requests to the service, |
| CVE-2025-15660 | 9.6 | 0.8% | A use of cryptographically weak pseudo-random number generator (PRNG) in the redis of Synology MailPlus Server before 4.0.0-21657 and 4.0.0-31657 allows adjacent attackers to read or write arbitrary f |
| CVE-2026-13660 | 9.6 | 0.6% | A missing authorization vulnerability in Central Management System package in DSM before 3.2.0-1257 allows remote authenticated users to write arbitrary files and conduct denial-of-service attacks in  |
| CVE-2026-18155 | 9.6 | n/a | IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 and could allow a remote attacker to execute arbitrary code du |
| CVE-2026-18160 | 9.6 | n/a | IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 through 4.0.11.1 could allow a remote attacker to execute arbitrary code due to |
| CVE-2026-142709 | 9.1 | 3.3% | A vulnerability has been found in TRENDnet TEW-821DAP 1.12B01. The impacted element is an unknown function of the file /www/cgi/ssi of the component Configuration Backup Export. The manipulation of th |
| CVE-2026-143883 | 9.1 | n/a | A flaw has been found in Edimax BR-6208AC 1.03. The impacted element is the function formAccept of the file /goform/formAccept of the component Web-based Configuration Interface. This manipulation of  |
| CVE-2026-143935 | 9.1 | n/a | A vulnerability has been found in Edimax BR-6208AC 1.03. This affects the function formWlbasic of the file /goform/formWlbasic of the component Web-based Configuration Interface. Such manipulation of  |
| CVE-2026-120601 | 8.8 | 0.6% | IBM Langflow OSS 1.0.0 through 1.13.0 could allow an authenticated user to execute arbitrary commands with elevated privileges on the system due to improper validation of user supplied input. |
| CVE-2026-16549 | 8.8 | 0.7% | A missing authorization vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users to read or write arbitrary files and c |
| CVE-2026-143825 | 8.8 | n/a | A vulnerability was identified in NetEase AcFilter64 2.0.1.7. The impacted element is an unknown function in the library AcFilter64.sys of the component WFP Callout Communication Handler. Such manipul |
| CVE-2026-19689 | 8.7 | 0.9% | An improper limitation of a pathname to a restricted directory vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote authenticated users |
| CVE-2026-144579 | 8.6 | n/a | curl_cffi 0.15.0 through 0.17.0 contains a server-side request forgery protection bypass in allow_redirects='safe' mode because is_internal_ip() omits 0.0.0.0 and IPv4-mapped IPv6 addresses. Malicious |
| CVE-2026-128877 | 8.5 | 0.4% | IBM Langflow OSS 1.0.0 through 1.13.0 agentic MCP endpoint uses an internal client to send requests to the server's own API, and this client is intended to contact only the server itself. The destinat |
| CVE-2026-143862 | 8.3 | n/a | A vulnerability was found in ProFTPD up to 1.3.10rc5. Affected by this issue is the function auth_user of the file modules/mod_auth.c. The manipulation results in improper authentication. The attack m |
| CVE-2026-144607 | 8.3 | n/a | Tencent WeKnora 0.3.2 through 0.9.1 contains an incorrect authorization vulnerability that allows any self-registered tenant admin to replace the global DocumentReader address via the docreader reconn |
| CVE-2026-19690 | 8.2 | 0.6% | An incorrect authorization vulnerability in Central Management System package in DSM before 2.1.5-0744, 3.1.2-1025, and 3.2.1-1259 allows remote attackers to read arbitrary files and write limited fil |
| CVE-2026-144586 | 8.2 | n/a | LangBot through 4.11.9 contains a symlink following vulnerability in MCP stdio workspace staging that allows sandboxed code to delete or overwrite host files outside the Box sandbox. Code running in t |
| CVE-2026-120068 | 8.1 | 0.5% | IBM Langflow OSS 1.0.0 through 1.13.0 could allow an unauthenticated attacker to execute arbitrary code on the server due to a missing authorization check in the public flow build functionality. |
| CVE-2026-102498 | 8.1 | n/a | A flaw was found in FreeIPA. The VLV feature entry's ACI grants the proxy right to unauthenticated clients. An unauthenticated LDAP client can exploit this, combined with how the directory server eval |
| CVE-2026-144588 | 8.1 | n/a | turbo-graph 2.8.9 before 3.0.0 contains a cross-site request forgery vulnerability that allows malicious web pages to run Turborepo tasks because the /api/run and /api/graph handlers lack Origin, Refe |
| CVE-2026-144598 | 8.1 | n/a | Homebox 0.22.0-rc.2 through 0.27.1 contains an authentication bypass vulnerability in UserService.LoginOIDC that allows attackers to take over existing accounts by matching unverified OIDC email addre |
| CVE-2026-144674 | 8.1 | n/a | UVdesk core-framework through 1.1.7 contains a missing authorization vulnerability in EmailSettingsXHR::updateSettingsXHR that allows any authenticated agent to overwrite config/packages/uvdesk.yaml b |
| CVE-2026-144446 | 7.8 | n/a | bitproto before 1.3.3 contains a code injection vulnerability that allows attackers to inject code into generated sources by embedding double quotes in .bitproto string constants. Attackers can supply |
| CVE-2026-144447 | 7.8 | n/a | MassCube before 1.2.23 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying crafted pickle-based MS/MS library files to load_ms2_db. Attackers can dist |
| CVE-2026-144448 | 7.8 | n/a | Cell-ACDC through 1.9.0 contains a code injection vulnerability that allows attackers to execute code by supplying malicious combined-measurement equations evaluated with pandas DataFrame.eval. Attack |
| CVE-2026-144449 | 7.8 | n/a | NNPDF EKO through 0.15.8 contains a path traversal vulnerability in EKO.read that allows attackers to write files outside the extraction directory via symbolic link tar members. Attackers can supply a |
| CVE-2026-144450 | 7.8 | n/a | galpy through 1.12.2 contains an insecure deserialization vulnerability that allows attackers to execute code by supplying a crafted pickle file loaded via the savefilename argument. Attackers can pro |
| CVE-2026-144451 | 7.8 | n/a | VIP (vip-hci) through 2.1.2 contains an unsafe deserialization vulnerability in Saveable.load that allows attackers to execute code by supplying crafted .npz files loaded with allow_pickle enabled. At |
| CVE-2026-144576 | 7.8 | n/a | PDM through 2.29.8 contains a code execution vulnerability that allows malicious repositories to run scripts by shipping a .pdm-python file pointing to an executable. When a user runs commands like pd |
| CVE-2026-144677 | 7.7 | n/a | Flagsmith 2.215.0 through 2.297.1 contains a credential exposure vulnerability that allows organisation members to leak the server-wide GitHub personal access token by submitting code references with  |
| CVE-2026-144603 | 7.6 | n/a | PostGIS before 3.7.0 contains an integer overflow vulnerability in rt_raster_generate_new_band that allows authenticated database roles to access out-of-bounds memory by creating oversized raster band |
| CVE-2026-142692 | 7.5 | 0.7% | pound 4.17 before 4.24 contains an integer underflow vulnerability in the list-valued header parser in src/http.c that allows unauthenticated remote attackers to crash the proxy via a quoted header el |
| CVE-2026-115549 | 7.5 | 0.7% | IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote attacker to obtain sensitive information due to improper input validation. |
| CVE-2026-119355 | 7.5 | 0.4% | IBM Concert 1.0 through 3.0.1.1 could allow a remote attacker to obtain sensitive information due to the use of weak cryptographic algorithms. |
| CVE-2026-120078 | 7.5 | 0.7% | IBM Langflow OSS 1.0.0 through 1.13.0 could allow a remote authenticated attacker to execute arbitrary code due to an authorization bypass resulting from improper enforcement of administrator-only cod |
| CVE-2026-143959 | 7.5 | n/a | SigNoz signoz-mcp-server before 0.18.0 contains a credential disclosure vulnerability that allows unauthenticated attackers to obtain the server-held SigNoz API key by supplying an attacker-controlled |
| CVE-2026-143968 | 7.5 | n/a | Retainful - WooCommerce Abandoned Cart Recovery plugin before 2.6.46 contains an authentication bypass vulnerability in the /retainful-api/v1/coupon REST route that allows unauthenticated attackers to |
| CVE-2026-143977 | 7.5 | n/a | expo-jwt before 1.8.3 contains an authentication bypass vulnerability that allows remote attackers to skip signature verification by setting alg none in the JWT header. Attackers can forge unsigned to |
| CVE-2026-144253 | 7.5 | n/a | RabbitMQ 3.13.x before 3.13.19, 4.0.x before 4.0.24, 4.1.x before 4.1.15, 4.2.x before 4.2.10, and 4.3.x before 4.3.5 allows a policymaker-tagged management user to execute arbitrary BEAM functions be |
| CVE-2026-144438 | 7.5 | n/a | PAPPL 1.2.0 through 1.4.13 contains an integer overflow vulnerability in papplJobFilterImage() in pappl/job-filter.c when computing source rows for fill-scaled images. Unauthenticated remote attackers |
| CVE-2026-144572 | 7.5 | n/a | @libp2p/kad-dht through 16.4.11 contains a record validation bypass in verifyRecord that allows unauthenticated remote peers to store unvalidated DHT records using constructor or toString key namespac |
| CVE-2026-144574 | 7.5 | n/a | geopy through 2.5.0 contains a regular expression denial of service vulnerability in Point.from_string() that allows remote attackers to exhaust CPU by supplying crafted strings under the 256-characte |
| CVE-2026-144590 | 7.5 | n/a | adm-zip through 0.6.1 contains a denial of service vulnerability that allows remote attackers to crash Node.js processes by supplying ZIP archives with malformed STORED or unknown-method entries. The  |
| CVE-2026-144622 | 7.5 | n/a | tusd before 2.10.3 contains an improper access control vulnerability in the gcsstore backend that allows unauthenticated attackers to delete other uploads' data by ID prefix. Attackers can send DELETE |
| CVE-2026-144679 | 7.4 | n/a | Thanos through 0.42.5 contains a path traversal vulnerability in Receive that allows unauthenticated remote-write clients to target the data directory by supplying '.' or '..' as the tenant ID. Attack |
| CVE-2026-142524 | 7.3 | 0.4% | A weakness has been identified in Dipali-Patil-11 Orphanage_Management_System_Php. The affected element is an unknown function of the file donation-form.php. This manipulation of the argument program  |
| CVE-2026-142695 | 7.3 | 0.5% | A vulnerability was found in Textpattern CMS up to 4.9.1. Affected is the function doTxpValidate of the file textpattern/include/txp_auth.php. Performing a manipulation results in authentication bypas |
| CVE-2026-143860 | 7.3 | n/a | A flaw has been found in macrozheng mall-swarm up to 1.0.3. Affected is the function MinioController.upload of the file SaTokenConfig.java of the component MinIO Upload Handler. Executing a manipulati |
| CVE-2026-121847 | 7.2 | n/a | A flaw was found in 389-ds-base. After a client authenticated as a replication bind DN establishes a replication session, the server marks the entire LDAP connection as a trusted replication session i |
| CVE-2026-144611 | 7.2 | n/a | modified eCommerce Shopsoftware through 3.3.0 contains an SQL injection vulnerability that allows authenticated administrators to inject SQL through the unescaped ot_class parameter in admin/orders_ed |
| CVE-2026-144673 | 7.2 | n/a | UVdesk core-framework through 1.1.7 contains a privilege escalation vulnerability that allows agents with the agent-management privilege to create Super Admin accounts via createAgent. Attackers can s |
| CVE-2026-144237 | 7.1 | n/a | RabbitMQ Server 4.4.0 before 4.4.1, 4.3.0 before 4.3.8, 4.2.0 before 4.2.13, 4.1.0 before 4.1.18, and 3.13.0 before 3.13.22 contains an authorization bypass in the LDAP backend because ${username} and |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-g85h-c4q5-35jh | CVE-2026-105108 | medium | An OS command injection vulnerability in the diagnostic utilities (Ping6, Tracert, Ping, Tracert6... |
| GHSA-qwcm-wc76-crjr | CVE-2026-105104 | critical | Use of hard-coded credentials in Elinktek UZ801 4G LTE USB Dongle firmware... |
| GHSA-73q4-x9m2-5h2r | CVE-2026-144684 | high | postcss-selector-parser before 6.1.6 and 7.x before 7.1.8 contains a denial of service... |
| GHSA-qqmq-g6p8-m65q | CVE-2026-105103 | critical | A backdoor in Elinktek UZ801 4G LTE USB Dongle firmware UFI003S_V03_ZX_DD_250226 and earlier... |
| GHSA-q87c-cv36-r3v6 | CVE-2026-144681 | medium | Pydio Cells through 5.1.1 contains an insufficient session expiration vulnerability in the WebDAV... |
| GHSA-7p6g-5xw5-c5pm | CVE-2026-88713 | low | vexa.ai Vexa before 0.12.27 does not refuse a deployment-internal host, i.e., one that only the... |
| GHSA-xqxg-mr2g-8qq3 | CVE-2026-80215 | high | Mahara before 25.04.8 and 26.04.2 has a weak password recovery mechanism for a forgotten password. |
| GHSA-wc46-35fw-qvrc | CVE-2026-105102 | high | An authentication bypass vulnerability in the Boa web interface of BDCOM routers allows... |
| GHSA-hq5r-7x8f-6p23 | CVE-2026-144683 | high | plv8 through 3.2.5 contains an unbounded stack allocation vulnerability in GetJsonbValue that... |
| GHSA-4wp7-r684-j4fh | CVE-2026-105101 | high | An OS command injection vulnerability in the ping diagnostic function (InternetState.java) in... |
| GHSA-crp8-97qg-fr4r | CVE-2026-144682 | medium | Pydio Cells through 5.1.1 contains an authorization flaw in the POST /a/user-meta/search endpoint... |
| GHSA-gv3c-3v65-jjrx | CVE-2026-144679 | high | Thanos through 0.42.5 contains a path traversal vulnerability in Receive that allows... |
| GHSA-32x6-89c5-2pvf | CVE-2026-144685 | medium | GitBucket through 4.48.0 contains a stored cross-site scripting vulnerability that allows... |
| GHSA-chj5-2j3h-6r8f | CVE-2026-144677 | high | Flagsmith 2.215.0 through 2.297.1 contains a credential exposure vulnerability that allows... |
| GHSA-7x8j-wvgj-hr94 | CVE-2026-144680 | medium | Thanos through 0.42.5 contains an authorization bypass vulnerability in Query that allows... |
| GHSA-fmxr-mg9m-93jf | CVE-2026-144678 | medium | Flagsmith through 2.297.1 contains an authorization bypass vulnerability that allows... |
| GHSA-p36q-hrc7-g2pg | CVE-2026-144672 | medium | Kolibri through 0.19.5 contains a path traversal vulnerability that allows malicious channel... |
| GHSA-7rcm-x7jm-f6j5 | CVE-2026-144668 | medium | Pixelfed through 0.15.2 contains an improper authentication vulnerability in DeleteWorker:... |
| GHSA-q7jx-87x5-376f | CVE-2026-144665 | high | Supabase Studio before commit 0433eeb5f5cc (supabase/studio Docker image before 2026.06.01-sha... |
| GHSA-whvv-hvjq-cxf8 | CVE-2026-144664 | medium | MariaDB Server before 10.6.25, 10.7 through 10.11.x before 10.11.16, 11.0 through 11.4.x before... |
| GHSA-pg54-pcxc-p57g | CVE-2026-144661 | low | Bitwarden browser extension before 2026.2.0 contains an origin validation error in isValidRpId()... |
| GHSA-g6c2-9gq9-h4x4 | CVE-2026-144663 | high | MariaDB Server before 10.6.25, 10.7 through 10.11.x before 10.11.16, 11.0 through 11.4.x before... |
| GHSA-74r8-hw92-9jjw | CVE-2026-144667 | low | Immich before 3.4.0 contains an information disclosure vulnerability that allows shared-link key... |
| GHSA-j7h3-7xch-54p2 | CVE-2026-144673 | high | UVdesk core-framework through 1.1.7 contains a privilege escalation vulnerability that allows... |
| GHSA-v4v6-gvv3-3pg8 | CVE-2026-144660 | medium | Nextcloud Android app 3.33.0 through 33.0.1 resets the password of a password-protected share to... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Arhaus | emperador | US | 2026-12-03T22:22:29.587655+00:00 |
| Central Transport | emperador | US | 2026-12-03T21:51:53.568359+00:00 |
| All Kurier | lamashtu | DE | 2026-12-03T20:36:12.846250+00:00 |
| TANYA COLLECTIONS | lamashtu | IN | 2026-12-03T20:35:35.830985+00:00 |
| Daytonfreight | emperador | US | 2026-12-03T21:52:29.786585+00:00 |
| KW Global Technology | lamashtu | TH | 2026-12-03T19:39:24.130680+00:00 |
| Cedar Graphics, Inc | interlock | US | 2026-12-03T18:53:41.602731+00:00 |
| Quarles & Brady | SilentRansomGroup | US | 2026-12-03T18:30:03.145701+00:00 |
| Genpact | takahashi | US | 2026-12-03T18:03:01.185780+00:00 |
| CEPAM Lab | Vexy Ransomware | BR | 2026-12-03T18:30:46.223685+00:00 |
| Cobo Group | everest | SG | 2026-12-03T17:39:02.360646+00:00 |
| Russell Bedford Colombia | everest | CO | 2026-12-03T17:40:41.360970+00:00 |
| Roosevelt & Cross | everest |  | 2026-12-03T17:39:41.686828+00:00 |
| HESQUANDOR | SoulGroup | US | 2026-12-03T14:59:08.519851+00:00 |
| Harney County | Booba Project | US | 2026-12-03T13:20:36.780474+00:00 |
| Commercial Mechanical Inc. | Booba Project | US | 2026-12-03T13:20:57.995573+00:00 |
| Curtis Optometry Clinic | Booba Project | US | 2026-12-03T13:21:19.108500+00:00 |
| Dover Township, York County, PA | Booba Project | US | 2026-12-03T13:21:40.264537+00:00 |
| Lincoln Pediatric Dentistry | Booba Project | US | 2026-12-03T13:22:01.283624+00:00 |
| City of Robinson | Booba Project | US | 2026-12-03T13:22:22.466377+00:00 |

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
| 193.47.62.153 | 11 |
| 193.47.62.152 | 10 |
| 2.57.122.164 | 9 |
| 93.123.109.181 | 9 |
| 193.47.62.148 | 9 |
| 193.47.62.149 | 9 |
| 195.178.110.78 | 9 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 2.57.122.165 | 8 |
| 2.57.122.166 | 8 |
| 18.116.101.220 | 8 |
| 35.206.151.143 | 8 |
| 35.210.11.157 | 8 |
| 35.210.22.77 | 8 |
| 35.210.57.153 | 8 |
| 35.210.71.149 | 8 |
| 35.210.158.208 | 8 |
| 35.210.216.67 | 8 |
| 62.60.130.148 | 8 |

### OpenPhish (live phishing URLs)
- https://aramex.qj-track-au.com/
- http://aramex.qg-track-au.com/
- https://yh7746.craftum.io/
- http://www.pubgtoken.app/
- https://emaiolproactov.typedream.app/
- https://flower-fin-4579.typedream.app/
- http://empowered-sheet-491205.framer.app/
- https://www.netflixclone-pratham.vercel.app/
- http://www.netflix-clone-lyart-mu.vercel.app/
- https://www.netfilx-clone-av.vercel.app/
- https://www.new-netflix-eight.vercel.app/
- https://www.netflix-clone-project-10.vercel.app/
- http://1am1k2amaa.pages.dev/
- https://splendid-listening-905294.framer.app/
- https://risa-2506.github.io/Amazon-Clone/orders.html
- https://cs462343.tw1.ru/irs
- https://mnclk.com/css/
- https://comcastbhdj.weebly.com/
- http://roblox.com.ss/communities/363926328/SHOTERKETU-GIVEAWAYS-FREE-
- https://yulmarn-biz-skarvund-tremqar.pages.dev/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6.8 | https://my-site-108192-100902.weeblysite.com/ |
| 6.8 | https://maxis-r.biz.id/max |
| 9.3 | https://allegrolokalnie.pl-oferta-7308-8038-8038-8397.sbs/playstation-5-pro-2-pady-i-gry/43hpj6uytfvh |
| 6.4 | https://zzryfc.com |
| 6.7 | https://maxis-r.my.id/max |
| 8.2 | https://comcastbhdj.weebly.com/ |
| 6.9 | https://dkb-uberprufung.me/ |
| 5.8 | https://sdlytugong.com |
| 8.3 | https://splendid-listening-905294.framer.app/ |
| 8.1 | https://quiet-snow-913992.framer.app/ |
| 5.2 | https://empowered-sheet-491205.framer.app/ |
| 6.8 | https://bricsstsarderzs.com/ |
| 8.1 | https://allegro.pl-oferta-7308-8038-8038-8397.sbs/playstation-5-pro-2-pady-i-gry/43hpj6uytfvh |
| 6.7 | https://allegrolokalnie.aukcja112.shop |
| 9.1 | http://allegrolokalnie.dk-oferta70417.sbs |
| 6.2 | http://allegro.pl-ogloszezenie1248911.shop |
| 6.8 | https://allegrolokalnie.pl-ogloszezenie1928041.shop |
| 7.8 | http://allegro.dk-oferta70417.sbs |
| 6.7 | http://allegrolokalnie.wkupteraz.shop |
| 7 | http://allegrolokalnie.80931.top |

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
- 1.12.207.124
- 1.12.55.80
- 1.13.156.111
- 1.13.79.149
- 1.14.109.184
- 1.14.43.237
- 1.141.32.230
- 1.15.74.33
- 1.162.233.116
- 1.179.247.18
- 1.183.196.196
- 1.183.196.98
- 1.192.216.175
- 1.20.223.239
- 1.203.149.250
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74

### CINS Army (poorly-rated IPs)
- 1.10.142.128
- 1.117.232.51
- 1.14.3.170
- 1.15.14.29
- 1.170.251.10
- 1.189.41.213
- 1.192.129.106
- 1.193.63.121
- 1.198.30.247
- 1.20.173.47
- 1.214.29.155
- 1.24.16.121
- 1.24.16.130
- 1.24.16.131
- 1.24.16.136
- 1.24.16.14
- 1.24.16.149
- 1.24.16.162
- 1.24.16.164
- 1.24.16.176

## News (last ~36h, across outlets)
### The Hacker News
- [Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass Firewalls with Crafted IPv6 Packets](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html)
- [ThreatsDay: AI Attacks Hit 100+ Firms, GPU Root Exploit, Hackers Hack Hackers + 17 More Stories](https://thehackernews.com/2026/12/threatsday-ai-attacks-hit-100-firms-gpu.html)
- [Critical CODESYS Flaw Lets Hackers Take Over Industrial Controllers Without a Password](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html)
- [8 Malicious PyPI Packages Use Python Dependencies as Keys to Unlock Hidden Malware](https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html)
- [Fake MCP Servers on GitHub Target Claude and Cursor Users with Crypto-Stealing Malware](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)
- [Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension](https://thehackernews.com/2026/12/lunex-stealer-targets-european.html)
- [How Hackers Exploit MFA: Webinar Reveals Lessons From 6,000 Real-World Attacks](https://thehackernews.com/2026/12/how-hackers-exploit-mfa-webinar-reveals.html)
- [Patches Take Weeks, Here's What to Do Until Then](https://thehackernews.com/2026/12/patches-take-weeks-heres-what-to-do.html)
- [Critical vBulletin Flaw Gets Public Exploit for Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html)
- [Autonomous AI Hacker Targets Perplexity, Reportedly Breaches Two Other Companies](https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html)
- [NSA Urges Immediate Post-Quantum Migration After Undisclosed AI Cryptography Discoveries](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html)
- [Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html)
- [Iran-Linked Hackers Escalate Campaign Targeting U.S. and U.K. Water and Energy Systems](https://thehackernews.com/2026/12/iran-linked-hackers-escalate-campaign.html)

### BleepingComputer
- [DoorDash discloses data breach caused by AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)
- [Fake Meta Ads Manager apps in App Store stole Facebook accounts](https://www.bleepingcomputer.com/news/security/fake-meta-ads-manager-apps-in-app-store-stole-facebook-accounts/)
- [American Bar Association battles AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/american-bar-association-battles-ai-powered-cyberattack/)
- [Critical vBulletin flaw lets attackers run commands without logging in](https://www.bleepingcomputer.com/news/security/critical-vbulletin-flaw-lets-attackers-run-commands-without-logging-in/)
- [Critical 21-year-old Linux flaw lets hackers bypass IPv6 firewall rules](https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/)
- [How Attackers Are Adapting ClickFix Into Longer Attack Chains](https://www.bleepingcomputer.com/news/security/how-attackers-are-adapting-clickfix-into-longer-attack-chains/)
- [Device-code phishing campaign plants rogue devices in 305 Entra tenants](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/)
- [Zero-Click attacks in Microsoft 365 Copilot enabled data theft](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/)
- [UK announces ransomware payment ban for public sector orgs](https://www.bleepingcomputer.com/news/security/uk-will-ban-public-sector-orgs-from-paying-ransomware-gangs/)
- [Microsoft: November Windows updates break Autodesk cloud sync](https://www.bleepingcomputer.com/news/microsoft/microsoft-november-windows-11-updates-break-autodesk-cloud-sync/)
- [Port of Rotterdam Authority discloses data breach after cyberattack](https://www.bleepingcomputer.com/news/security/port-of-rotterdam-authority-investigates-data-breach-exposing-employee-info/)
- [Microsoft: Recent Windows updates cause boot issues on some PCs](https://www.bleepingcomputer.com/news/microsoft/microsoft-recent-windows-updates-cause-boot-issues-on-some-pcs/)
- [Osaic Wealth data breach impacts personal info of 3.3 million people](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)
- [Autonomous AI attack targeted Perplexity to steal cloud credentials](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/)
- [New TZRat Android malware silently livestreams victims’ screens](https://www.bleepingcomputer.com/news/security/new-tzrat-android-malware-silently-livestreams-victims-screens/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Water Utilities Face Expertise, Funding Drought While Regulators Debate Fixes](https://www.darkreading.com/ics-ot-security/water-utilities-face-expertise-funding-drought)
- [Game Consoles, Smartwatches Lurk on Critical Networks](https://www.darkreading.com/ics-ot-security/game-consoles-smartwatches-critical-networks)
- [UK to Ban Ransom Payments &amp; Mandate Incident Reporting](https://www.darkreading.com/cybersecurity-operations/uk-ban-ransom-payments-mandate-incident-reporting)
- [What We Missed: 1Password Breached Via GitHub Account](https://www.darkreading.com/cyberattacks-data-breaches/what-we-missed-1password-breached-via-github-account)
- [Cyberattacks on Ghanaian Banks Spark Fears of 'AI Swarms'](https://www.darkreading.com/cyberattacks-data-breaches/cyberattacks-ghanaian-bank-ai-swarms)
- [Hugging Face Kills 3,500 Pages Pushing Fake Game Cheats](https://www.darkreading.com/cyber-risk/hugging-face-kills-3500-pages-fake-game-cheats)
- [Fast but Noisy CyberStrikeAI-Assisted Attack Hits ISP](https://www.darkreading.com/vulnerabilities-threats/fast-but-noisy-cyberstrikeai-attack-isp)

### SecurityWeek
- [Foxconn Confirms Server Hack Amid $15 Million Extortion Attempt](https://www.securityweek.com/foxconn-confirms-server-hack-amid-15-million-extortion-attempt/)
- [GitHub History Exposes Two Years of Chinese Espionage Orders](https://www.securityweek.com/github-history-exposes-two-years-of-chinese-espionage-orders/)
- [Governments, Tech Giants Urge Faster Transition to Post-Quantum Cryptography](https://www.securityweek.com/governments-tech-giants-urge-faster-transition-to-post-quantum-cryptography/)
- [CISO Conversations: Pascal Andrei – Why Airbus Has a CSO and Not a CISO](https://www.securityweek.com/ciso-conversations-pascal-andrei-why-airbus-has-a-cso-and-not-a-ciso/)
- [Django Patches ‘Django4Shell’ Flaw Leading to RCE](https://www.securityweek.com/django-patches-django4shell-flaw-leading-to-rce/)
- [Accenture Responds to INC Ransomware Group’s Data Theft Claims](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/)
- [HPE Patches Critical Flaws in Central On-Premises Platform](https://www.securityweek.com/hpe-patches-critical-flaws-in-central-on-premises-platform/)
- [Android’s December 2026 Updates Patch Vulnerabilities, Improve Protections](https://www.securityweek.com/androids-december-2026-updates-patch-vulnerabilities-improve-protections/)
- [Aikido Security’s Valuation Climbs to $4B With $370M Funding Round](https://www.securityweek.com/aikido-securitys-valuation-climbs-to-4b-with-370m-funding-round/)

### The Record
- [European Commission: Meta likely broke the law by allowing scam ads](https://therecord.media/ec-says-meta-likely-broke-law-scam-ads)
- [Port of Rotterdam investigating theft of employee data](https://therecord.media/rotterdam-port-cyberattack-data)
- [Cyberattack on French bank BRED exposes customer data, disrupts transactions](https://therecord.media/france-cyberattack-bred-breach)
- [UK cyber agency confirms new encryption threat, separate from Anthropic research](https://therecord.media/uk-cryptography-cyber-encryption)
- [UK moves forward on ransomware ban, waters down reporting requirements](https://therecord.media/ransomware-united-kingdom-ban)

### Infosecurity Magazine
- [Lunex Stealer Targets European Hospitality With New Script Chain](https://www.infosecurity-magazine.com/news/lunex-stealer-hospitality-script/)
- [Ransomware Attacks Hit Record Monthly High in November](https://www.infosecurity-magazine.com/news/ransomware-attacks-record-november/)
- [UK Plans Ransomware Payment Ban and Mandatory Reporting For Firms](https://www.infosecurity-magazine.com/news/uk-ransomware-payment-ban-1/)
- [AI-Powered Attacker Bombards Perplexity with 48,000 Requests in Just 13 Minutes](https://www.infosecurity-magazine.com/news/attacker-bombards-perplexity-ai/)
- [UK Government Backs Ofcom Crackdown on Social Media Fraud](https://www.infosecurity-magazine.com/news/government-ofcom-crackdown-social/)
- [NSA Calls for “Immediate” Transition to Post-Quantum Cryptography](https://www.infosecurity-magazine.com/news/nsa-immediate-postquantum/)

### CyberScoop
- [Polish prime minister Donald Tusk alleges NSO Group access to eavesdropping](https://cyberscoop.com/poland-tusk-nso-group-pegasus-spyware-access/)
- [House Dems foreshadow an aggressive tone on AI, regulation](https://cyberscoop.com/house-democrats-ai-regulation-agentic-hacks-hearing/)
- [NSA urges faster move to quantum-resistant encryption](https://cyberscoop.com/nsa-post-quantum-cryptography-advisory/)

### Cisco Talos
- [The Good Chocolate](https://blog.talosintelligence.com/the-good-chocolate/)
- [Countering AI with AI: Reconstructing UAT-10147’s observed operational attack chain](https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/)

### Unit 42 (Palo Alto)
- [The Risk of Consumer-to-Corporate Re-Sent Emails](https://unit42.paloaltonetworks.com/resent-email-phishing-bypass/)
- [Perspectives on the Cryptographic Threat Horizon](https://unit42.paloaltonetworks.com/cryptographic-threat-horizon/)

### Microsoft Security Blog
- [What’s new in Microsoft Security: December 2026](https://www.microsoft.com/en-us/security/blog/2026/12/03/whats-new-in-microsoft-security-december-2026/)
- [Unpacking the SoftwareOK attack chain: A Python RAT and native backdoor](https://www.microsoft.com/en-us/security/blog/2026/12/02/unpacking-the-softwareok-attack-chain-a-python-rat-and-native-backdoor/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Friday, December 4th, 2026 https://isc.sans.edu/podcastdetail/10204, (Fri, Dec 4th)](https://isc.sans.edu/diary/rss/33574)
- ['Yes&#x21;': A Look, a Nod, and a Nudge to Dig Deeper, (Thu, Dec 3rd)](https://isc.sans.edu/diary/rss/33568)
- [&#x5b;Guest Diary&#x5d; Shell probes exposed a potential honeypot fingerprint, (Thu, Dec 3rd)](https://isc.sans.edu/diary/rss/33546)
- [ISC Stormcast For Thursday, December 3rd, 2026 https://isc.sans.edu/podcastdetail/10202, (Thu, Dec 3rd)](https://isc.sans.edu/diary/rss/33572)
- [SSH Bots Are Guessing Passwords for AI Agents' Accounts, (Wed, Dec 2nd)](https://isc.sans.edu/diary/rss/33570)
- [When a "significant" cryptographic weakness is not a critical cyber security issue, (Tue, Dec 1st)](https://isc.sans.edu/diary/rss/33562)

### Securelist (Kaspersky)
- [From EAGERBEE to PhantomNet 2026: tracing the links between backdoors and the HelloNet campaign in attacks on Russia](https://securelist.com/eagerbee-phantomnet-2026-backdoors-hellonet/122145/)

### CrowdStrike Blog
- [Preparing for Post-Quantum Cryptography: What Enterprises Can Do Today](https://www.crowdstrike.com/en-us/blog/preparing-for-post-quantum-cryptography/)
- [CrowdStrike Named a Leader in the 2026 Frost Radar&trade; for Endpoint Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-leader-in-2026-frost-radar-endpoint-security/)
- [Beyond the Container: Securing Kubernetes from Audit Logs to Runtime](https://www.crowdstrike.com/en-us/blog/securing-kubernetes-falcon-runtime-protection/)
- [How CrowdStrike SafeMind Decision Models Catch Malicious Prompts at Scale](https://www.crowdstrike.com/en-us/blog/crowdstrike-safemind-decision-models-catch-malicious-prompts/)
- [CrowdStrike Secures AI Agents and the AWS Workloads Behind Them](https://www.crowdstrike.com/en-us/blog/crowdstrike-secures-ai-agents-and-aws-workloads/)
- [Inside the Agents of Chaos Challenge: Winners, Insights, and Lessons Learned](https://www.crowdstrike.com/en-us/blog/crowdstrike-agents-of-chaos-challenge-winners-and-findings/)
- [How Session Token Theft Works and How CrowdStrike Stops It](https://www.crowdstrike.com/en-us/blog/how-session-token-theft-works-how-crowdstrike-stops-it/)
- [At AWS re:Invent, CrowdStrike Connects Build to Runtime to Secure the Cloud AI Runs On](https://www.crowdstrike.com/en-us/blog/crowdstrike-connects-build-to-runtime-aws-reinvent/)
- [Securing Employees&rsquo; AI Use Requires a Unified Architecture](https://www.crowdstrike.com/en-us/blog/securing-employees-ai-use-requires-unified-architecture/)
- [CrowdStrike Accelerates the Shift to the Agentic SOC](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-gartner-mq-isoc/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal