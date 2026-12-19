# Winjit Daily TI Digest — 2026-12-19

_Auto-generated. Window: last ~24h. Fetched at 2026-12-19T08:58:50.333256+00:00Z_

**At a glance:** 10 new KEV · 39 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-152070 | Acronis | Acronis Backup | Acronis Backup Improper Authorization Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-152079 | Acronis | Acronis Backup | Acronis Backup OS Command Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-146888 | Mitel | MiCollab | Mitel MiCollab OS Command Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-146879 | Mitel | MiCollab | Mitel MiCollab Use of Hard-coded Credentials Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-146868 | Mitel | MiCollab and MiVoice | Mitel MiCollab and MiVoice Unrestricted Upload of File with Dangerous Type Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-146859 | Mitel | MiCollab | Mitel MiCollab OS Command Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-146857 | Mitel | MiCollab | Mitel MiCollab SQL Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-155117 | Mitel | MiCollab | Mitel MiCollab Untrusted Search Path Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-155111 | Mitel | MiCollab | Mitel MiCollab Initialization of a Resource with an Insecure Default Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-155112 | Mitel | MiCollab | Mitel MiCollab OS Command Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-155295 | 10.0 | n/a | A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1640_B20260528. Impacted is the function getVpnAccountCfg/setVpnAccountCfg/delVpnAccountCfg of the component shttpd. The manipulat |
| CVE-2026-155181 | 9.9 | 3.1% | A vulnerability was identified in DrayTek Vigor2960 1.5.1.6. Impacted is the function doAPMUpload of the file mainfunction.cgi of the component apmupload Handler. The manipulation leads to command inj |
| CVE-2026-128891 | 9.8 | n/a | IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a remote attacker to execute arbitrary c |
| CVE-2026-155908 | 9.8 | n/a | Agenta before 0.133.2 contains a use of default credentials vulnerability that allows unauthenticated remote attackers to gain administrator access when AGENTA_AUTH_KEY is unset or left as 'replace-me |
| CVE-2026-155911 | 9.8 | n/a | LinkPi ENC1 builds 20231130 through 20260930 contain a missing authentication vulnerability in /link/relay.php that allows unauthenticated attackers to invoke arbitrary Link\Ctx class methods via the  |
| CVE-2026-155912 | 9.8 | n/a | LinkPi ENC1 firmware builds 20260731 through 20260930 contain an unauthenticated OS command injection vulnerability in the /link/upgrade.php endpoint, which lacks the session.php login check. Attacker |
| CVE-2026-155920 | 9.8 | n/a | llama.cpp b12658 through b13467 contains an out-of-bounds read and write vulnerability in deserialize_tensor() that allows unauthenticated remote attackers to bypass bounds checks using zero-stride qu |
| CVE-2026-155597 | 9.6 | n/a | ZITADEL from 4.15.2 before 4.20.8 contains a privilege escalation vulnerability that allows organization administrators to impersonate users in other organizations by creating service users with a cho |
| CVE-2026-155680 | 9.1 | n/a | GuruxDLMS.c before 9.0.2608.1701 contains an out-of-bounds write vulnerability in apdu_parsePDU() that allows remote unauthenticated attackers to overflow the 8-byte sourceSystemTitle field via unciph |
| CVE-2026-155809 | 8.8 | n/a | qcadoo MES before 3.2.3 contains a missing authorization vulnerability in the plugin installer of the qcadoo framework, where the performDownload.html action of PluginManagmentUrlController has no rol |
| CVE-2026-128888 | 8.8 | n/a | IBM Netezza Appliance CallHome 1.0.0.0 - 1.0.2.7, NPS 11.3.0.2-IF2 - 11.3.1.5, Cyclops 11.3.0.2-IF2 - 11.3.1.5, and Platform 1.0.0.0 - 1.0.2.0 SP04 could allow a local attacker to gain elevated privil |
| CVE-2026-32855 | 8.6 | n/a | IFM (Improved File Manager) before 4.2.0 contains a server-side request forgery vulnerability in the remoteUpload function in src/main.php, where checkUrlSsrf() validates the host returned by parse_ur |
| CVE-2026-155490 | 8.5 | n/a | A privilege escalation flaw was found in Migration Toolkit for Virtualization (MTV). Via OLMv0 role aggregation, a namespace-scoped user with edit permissions can access MTV custom resources that the  |
| CVE-2026-155626 | 8.1 | n/a | GoTrue through 1.0.1 contains an account pre-hijacking vulnerability in internalExternalProviderCallback that confirms unconfirmed accounts on external provider login without clearing the existing enc |
| CVE-2026-155645 | 8.1 | n/a | phpxmlrpc before 4.11.7 contains a PHP code injection vulnerability in Wrapper::buildWrapMethodSource that allows malicious XML-RPC servers to execute code by supplying unescaped method names. Attacke |
| CVE-2026-155682 | 8.1 | n/a | Nextcloud Server before 33.0.11, 34.0.6 and 35.0.3 contains a two-factor authentication bypass vulnerability that allows attackers with a known password to skip the second factor by appending a NUL by |
| CVE-2026-13085 | 7.8 | n/a | A flaw was found in PackageKit when used with the classic DNF backend. UpgradeSystem does not validate the caller-supplied distro_id before using it as release_ver in root-owned cache paths under /var |
| CVE-2026-155914 | 7.8 | n/a | GPy 1.8.1 before 1.16.1 contains an eval injection vulnerability in Model.from_dict() that passes the deserialized model "class" string to eval(). Attackers can supply a crafted saved model JSON or gz |
| CVE-2026-155915 | 7.8 | n/a | yq 4.35.1 through 4.55.1 contains a code injection vulnerability in the Lua output encoder that writes !!int, !!bool or !!float tagged scalar values unquoted into generated Lua source. Attackers contr |
| CVE-2026-155917 | 7.8 | n/a | ComfyUI-Easy-Use 1.3.6 through 1.4.2 contains an eval injection vulnerability in evaluate_formula() that allows attackers to execute Python code via formula widget values. Attackers can craft a workfl |
| CVE-2026-155909 | 7.6 | n/a | TastyIgniter ti-ext-api before 4.6.1 contains an authorization bypass vulnerability in the Orders API accept() and reject() actions that lack staff-only checks and customer ownership scoping. Authenti |
| CVE-2026-155593 | 7.5 | n/a | ZITADEL from 4.0.0 before 4.20.8 contains an unauthenticated information disclosure vulnerability in the /saml/v2/attribute endpoint that answers SAML attribute queries without checking the requester. |
| CVE-2026-155651 | 7.5 | n/a | pdf-reader through 2.16.0 contains an infinite loop vulnerability in PDF::Reader::Filter::Depredict#tiff_depredict that allows attackers to hang parsing by supplying non-positive /Columns or /Colors v |
| CVE-2026-155794 | 7.5 | n/a | svglib before 2.6.0 contains an uncontrolled resource consumption vulnerability in svg2rlg() because the use clone budget in _UseExpansionCounter.allow_clone ignores element size. Attackers can supply |
| CVE-2026-155890 | 7.5 | n/a | venomous-maker Grav before 1.21.0 contains an inefficient algorithmic complexity vulnerability in grav_str_hash() that hashes HashMap string keys with an unseeded 31-bit FNV-1a function. Attackers can |
| CVE-2026-155891 | 7.5 | n/a | venomous-maker Grav 1.13.0 before 1.21.0 contains an uncontrolled resource allocation vulnerability in HTTP/2 header block assembly in lib/net/grpc.grav and lib/net/http2.grav. Unauthenticated remote  |
| CVE-2026-155892 | 7.5 | n/a | venomous-maker Grav 1.13.0 before 1.21.0 contains a denial of service vulnerability in grav_hp_decode() in lib/net/http2.grav that lacks any decoded header list size limit. Unauthenticated attackers c |
| CVE-2026-155893 | 7.5 | n/a | venomous-maker Grav 1.17.0 before 1.21.0 contains an allocation of resources without limits vulnerability in GrpcConn.onHeaders() in lib/net/grpc.grav that allows unauthenticated remote attackers to e |
| CVE-2026-155895 | 7.5 | n/a | venomous-maker Grav 1.13.0 before 1.21.0 contains an improper restriction of recursive references vulnerability in YamlParser.nodeAt() and the flow collection parser in lib/data/yaml.grav. Attackers c |
| CVE-2026-155903 | 7.5 | n/a | venomous-maker Grav before 1.21.0 contains an algorithmic complexity vulnerability in FormData.parse in lib/net/http.grav that accepts client-chosen multipart boundaries up to 16384 bytes. Unauthentic |
| CVE-2026-155599 | 7.4 | n/a | VoidAuth through 1.19.4 contains an authentication bypass vulnerability that allows attackers to skip TOTP multi-factor authentication by enrolling passkeys through password-reset endpoints. Attackers |
| CVE-2026-155595 | 7.3 | n/a | ZITADEL 4.0.0 before 4.20.8 contains an authorization bypass vulnerability in the User Service v2 password_reset endpoint that returns reset codes without the user.write permission. Malicious applicat |
| CVE-2026-155655 | 7.2 | n/a | RaspAP raspap-webgui through 3.6.0 contains an OS command injection vulnerability in saveDHCPConfig that allows authenticated administrators to execute commands via the interface POST parameter. Attac |
| CVE-2026-154579 | 7.1 | 0.3% | A flaw was found in Red Hat Advanced Cluster Management for Kubernetes (RHACM) in the multiclusterhub-operator. During the window between operator installation and the first creation of the Multiclust |
| CVE-2026-155631 | 7.1 | n/a | olsrd 0.5.6 through 0.9.8 contains an out-of-bounds write vulnerability in olsr_calculate_tc_border() that uses unchecked TC message border flags as byte indexes. Unauthenticated adjacent attackers ac |
| CVE-2026-32858 | 7.1 | n/a | ServerKit before 1.7.114 contains a missing authorization vulnerability in the workspace creation endpoint, where create_workspace() in backend/app/api/workspaces.py is protected only by @jwt_required |
| CVE-2026-154625 | 7.1 | n/a | A vulnerability was identified in JetKVM up to 0.5.11. This vulnerability affects the function handleLocalWebRTCSignal of the file web.go of the component Local WebRTC Signaling Endpoint. Such manipul |
| CVE-2026-155810 | 7.1 | n/a | Ghost Commander File Manager before 1.64.2b5 contains a path traversal vulnerability in FileCommander.getFileUriFromContentUri(), where the filename returned in the OpenableColumns.DISPLAY_NAME column |
| CVE-2026-155918 | 7.0 | n/a | Sudo 1.8.6 through 1.9.17p2 contains a privilege escalation vulnerability that allows local users to bypass site Defaults settings because sudo_sss_getdefs() treats failed SSSD cn=defaults queries as  |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-q547-vf7v-cc94 | CVE-2026-128977 | high | Use-after-free in the NXP Vivante/Galcore GPU kernel
driver's DRM/Galcore bridge may allow a... |
| GHSA-f6gf-j5x7-xh25 | CVE-2026-141740 | medium | Incorrect reference resolution in Cache in Google Chrome on on Mac prior to 158.0.8127.107... |
| GHSA-vp96-93qv-ch2w | CVE-2026-77039 | critical | Because the web management interface sets session cookies without the Secure attribute, an... |
| GHSA-r3hf-8f58-85fm | CVE-2026-141691 | critical | Use after free in ANGLE in Google Chrome on on Android prior to 158.0.8127.107 allowed a remote... |
| GHSA-jv53-3q23-wv4f | CVE-2026-141710 | critical | Use after free in SurfaceCapture in Google Chrome on on Windows prior to 158.0.8127.107 allowed a... |
| GHSA-4j9p-q6f9-vmwg | CVE-2026-136173 | low | Cross-Site Scripting in Vaadin Icon via an SVG Loaded Through the src Property |
| GHSA-25pm-c39m-65gr | CVE-2026-120350 | medium | Vaadin Rich Text Editor video embeds enable stored cross-site scripting |
| GHSA-gw7g-m6j7-48mw | CVE-2026-110737 | low | Vaadin Flow push endpoint permits cross-origin reads |
| GHSA-r86g-382c-jjp2 | CVE-2026-34583 | high | TerriaJS Server allows server-side request forgery through incomplete reserved IP filtering |
| GHSA-gwfx-7pfc-xg68 | CVE-2026-91860 | medium | Prototype pollution in Vaadin Charts and Component Base deep merge helpers |
| GHSA-c3w7-jjv5-59hw | CVE-2026-155919 | high | Lightpanda Browser 1.0.2 before 1.0.10 contains an integer overflow vulnerability in the... |
| GHSA-rf48-m45r-h2f3 | CVE-2026-155917 | high | ComfyUI-Easy-Use 1.3.6 through 1.4.2 contains an eval injection vulnerability in evaluate_formula... |
| GHSA-q78j-7p3f-mfmm | CVE-2026-155920 | critical | llama.cpp b12658 through b13467 contains an out-of-bounds read and write vulnerability in... |
| GHSA-3mpw-h3f3-c3rv | CVE-2026-155915 | high | yq 4.35.1 through 4.55.1 contains a code injection vulnerability in the Lua output encoder that... |
| GHSA-v57q-p5q4-68pp | CVE-2026-155918 | high | Sudo 1.8.6 through 1.9.17p2 contains a privilege escalation vulnerability that allows local users... |
| GHSA-g74c-jwj2-j4vc | CVE-2026-155916 | medium | FastGPT 4.13.2 through 4.18.3 contains a CSV formula injection vulnerability in the exportLogs... |
| GHSA-h4vh-3j2w-phhx | CVE-2026-155914 | high | GPy 1.8.1 before 1.16.1 contains an eval injection vulnerability in Model.from_dict() that passes... |
| GHSA-7fwq-x3gm-f2ph | CVE-2026-155908 | critical | Agenta before 0.133.2 contains a use of default credentials vulnerability that allows... |
| GHSA-rpqx-2mch-9wqr | CVE-2026-155910 | medium | node-influx 4.0.0 before 5.13.1 contains a CRLF injection vulnerability in writePoints that... |
| GHSA-cj7h-44v2-wcrp | CVE-2026-155913 | medium | LaraAdmin through 1.13.1 contains a missing authorization vulnerability in LALogsController that... |
| GHSA-h544-6c7q-59r7 | CVE-2026-155912 | critical | LinkPi ENC1 firmware builds 20260731 through 20260930 contain an unauthenticated OS command... |
| GHSA-5jhq-r6px-j4c2 | CVE-2026-155911 | critical | LinkPi ENC1 builds 20231130 through 20260930 contain a missing authentication vulnerability in ... |
| GHSA-vwvg-fjq2-qqm2 | CVE-2026-155907 | medium | Potato before 2.16.0 contains an authorization bypass vulnerability in the GET /api/spans/... |
| GHSA-52qg-2j4r-hq69 | CVE-2026-155909 | high | TastyIgniter ti-ext-api before 4.6.1 contains an authorization bypass vulnerability in the Orders... |
| GHSA-gfq8-jq7r-3289 | CVE-2026-155904 | high | venomous-maker Grav before 1.21.0 contains a permissive CORS policy in the Cors class of lib/net... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Banlaw.com | EndZone | AU | 2026-12-19T02:52:18.566684+00:00 |
| UCA General Insurance Services, Inc. | EndZone | PH | 2026-12-19T02:51:58.334828+00:00 |
| Redacted | Handsome Boy Hacking Club |  | 2026-12-19T00:24:18.189063+00:00 |
| USPS — Sample Pack (10 datasets) | TheCabal | US | 2026-12-19T04:02:11.375310+00:00 |
| MERCURY DRUG CORPORATION | Tempest | PH | 2026-12-18T22:04:28.164690+00:00 |
| AidKit | rhysida |  | 2026-12-18T21:17:30.423141+00:00 |
| Levitt-Safety | rhysida | CA | 2026-12-18T21:16:57.678532+00:00 |
| Chiomenti | 2027 Dataleaks | IT | 2026-12-18T20:50:22.105498+00:00 |
| City And County Of Honolulu | Shiba | US | 2026-12-18T17:15:38.086881+00:00 |
| iqvia.com | 2027 Dataleaks | US | 2026-12-18T14:20:26.766491+00:00 |
| VAST Data | Handsome Boy Hacking Club | IL | 2026-12-18T13:23:16.475588+00:00 |
| knightsplc.com | 2027 Dataleaks | GB | 2026-12-18T13:20:26.409580+00:00 |
| Wilshire Law Firm | Sub-Rosa | US | 2026-12-18T11:25:18.267781+00:00 |
| Shelby County, Indiana | rhysida | US | 2026-12-18T09:10:27.169697+00:00 |
| Nanc Contabilidade | rhysida | BR | 2026-12-18T08:14:04.363648+00:00 |
| Hawaii Real Estate Loan Document Archive | medusalocker | US | 2026-12-18T07:43:14.008451+00:00 |
| BSP Equity Trade Documents | medusalocker |  | 2026-12-18T07:42:39.709154+00:00 |
| IT Infrastructure Monitoring Archive | medusalocker |  | 2026-12-18T07:42:09.074746+00:00 |
| File server document dump | medusalocker |  | 2026-12-18T07:41:35.221074+00:00 |
| Ibercaja Banco S.A | medusalocker | ES | 2026-12-18T07:30:47.745507+00:00 |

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
| 193.47.62.152 | 11 |
| 64.62.197.48 | 10 |
| 18.218.118.203 | 9 |
| 65.49.1.132 | 9 |
| 66.132.172.129 | 9 |
| 85.217.149.0 | 9 |
| 85.217.149.66 | 9 |
| 93.123.109.181 | 9 |
| 103.248.120.6 | 9 |
| 125.134.167.124 | 9 |
| 138.226.239.233 | 9 |
| 193.24.211.213 | 9 |
| 193.47.62.148 | 9 |
| 193.47.62.153 | 9 |
| 220.80.223.144 | 9 |
| 2.57.121.112 | 8 |
| 3.130.168.2 | 8 |
| 14.55.199.214 | 8 |
| 31.14.32.4 | 8 |

### OpenPhish (live phishing URLs)
- https://reviewonevent.shop/
- http://melaniemcallister.com/PQJtkKCZjSG/2FEWg0AVc9BiRvJ90qD
- https://misaldodepuntos.click/bac.pa
- https://en-trezor-hardware-wallets.pages.dev/&quot;/&gt;Trezor
- https://trzer-hardwere-walett-in.pages.dev/]Trezor
- https://steps-journeys6kj.swedencentral.cloudapp.azure.com/tracking/track.php
- https://www.instagramlogin74.blogspot.com/
- https://www.roblox.com.ss/users/9142844851/profile
- https://mydpd.kmlfr.top/track-ch/#%252Findex
- https://abholstatus-paket.com/
- https://cr1964.craftum.io/
- https://st91732.ispot.cc/e/index.php
- http://kiziltastur.com.tr/TTalbott/OLATHEKSI.html
- http://xfinityjiiiuriur.weebly.com/
- https://nt2072.craftum.io/
- https://gb5559.craftum.io/
- http://kejutanwhatsappakhirtahun2018.blogspot.com/
- http://pxj.xvx.mybluehost.me/kv/o.html
- https://www.reblox.vercel.app/
- https://docs-advantech.com/?rid=t0FnP8s

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7 | https://superaredu.com/ |
| 7.1 | https://ludovicpergeperformance.com/- |
| 4.8 | https://3dw.com.br/?gad_source=1&amp;gad_campaignid=24587882385&amp;gbraid=0AAAABFVgPPVdf7ElIJsZoBvDT7Nbu-tE3&amp;gclid=EAIaIQobChMInt_a3t_LmAMVdjIIBR3n2S5nEA |
| 6.7 | https://goandrozidapk.com/ |
| 6.6 | https://simpole.nl/storage/workshops/workshops/filialement/overview/pos.php |
| 6.6 | https://simpole.nl/storage/workshops/workshops/filialement/overview/pos.php |
| 3.8 | https://3dw.com.br/?gad_source=1&amp;gad_campaignid=24587882385&amp;gbraid=0AAAABFVgPPVdf7ElIJsZoBvDT7Nbu-tE3&amp;gclid=EAIaIQobChMInt_a3t_LmAMVdjIIBR3n2S5nEAAYAiAAEgKGtPD_BwE |
| 7.3 | https://wxhxk.com/content/pqyfnznkdi |
| 6.7 | https://lumetronixa.com/m8ubs0iifjuh.php |
| 6.2 | https://empresasbifpe.sbs/ |
| 7.1 | https://wwwirsgovptinrenewal2027f8c969544b3cf2e22a6a5271270eeae6.aascs-ept-angola.org/?59d3fd19-efa0-449f-9f52-0f2f110f1bd0f62ed667ab2c4fc05e60afdf2bbbbe17ptingov |
| 6.6 | https://shrtn.io/ThCMU |
| 8.6 | https://consultalo.alinstante-capitalaprobados.com/ |
| 6.9 | https://ospreyhomesales.com/review/MfX2W4Vr |
| 7.3 | https://bjbaiqiang.cfd/review/9gGO92fQ |
| 7.3 | https://ninanesrandfar.com/main.html |
| 4.8 | https://extraordinary-kringle-b5589a.netlify.app/dns.html |
| 7.8 | https://dominio-servi2.wasmer.app/ |
| 7 | https://kinajkalaoze.forum/ip/ |
| 6 | https://kokkaisecurity.ro/o/ |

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
- 1.13.79.149
- 1.14.43.237
- 1.14.60.125
- 1.15.231.179
- 1.162.221.138
- 1.179.247.18
- 1.183.197.233
- 1.194.219.250
- 1.2.187.234
- 1.209.148.143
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
- 1.14.3.170
- 1.189.37.53
- 1.192.129.106
- 1.193.63.233
- 1.199.73.34
- 1.221.65.174
- 1.24.16.100
- 1.24.16.103
- 1.24.16.117
- 1.24.16.119
- 1.24.16.125
- 1.24.16.127
- 1.24.16.130
- 1.24.16.137
- 1.24.16.14
- 1.24.16.140
- 1.24.16.141
- 1.24.16.148
- 1.24.16.152
- 1.24.16.159

## News (last ~36h, across outlets)
### The Hacker News
- [Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html)
- [Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)
- [Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html)
- [New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html)
- [Hackers Exploit Eight Mitel MiCollab and MiVoice Flaws, Including Critical RCE Bugs](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html)
- [Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)
- [Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors](https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html)
- [How to Prove Your AI Guardrails Stop Real Attacks](https://thehackernews.com/2026/12/how-to-prove-your-ai-guardrails-stop.html)
- [Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 3.1 Flaws Scoring 10.0](https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html)
- [CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal](https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html)
- [1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html)
- [Hackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks](https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html)
- [Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html)
- [SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability](https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html)
- [Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html)

### BleepingComputer
- [Quest Diagnostics breach exposes health data of 2.45 million patients](https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/)
- [FreshBooks takes accounting platform offline after security threat](https://www.bleepingcomputer.com/news/security/freshbooks-takes-accounting-platform-offline-after-security-threat/)
- [Polish energy giants hit by cyberattacks disrupting gas station sales](https://www.bleepingcomputer.com/news/security/polish-energy-giants-hit-by-cyberattacks-disrupting-gas-station-sales/)
- [Side-channel attack could leak 1Password vault data to any site](https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site/)
- [Chatbots Are Your Frontline and Your Biggest Risk](https://www.bleepingcomputer.com/news/security/chatbots-are-your-frontline-and-your-biggest-risk/)
- [New Barracuda ESG vulnerability exploited in zero-day attacks](https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/)
- [Deloitte data breach exposed info of nearly 390,000 employees](https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/)
- [SonicWall warns of critical SMA1000 flaw targeted in attacks](https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/)
- [1Password links November security breach to fake job interview](https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Hackers Hit 2 Polish Energy Companies, Cause Disruption](https://www.darkreading.com/cyberattacks-data-breaches/hackers-hit-2-polish-energy-companies-disruption)
- [Max-Severity Cisco, Barracuda Edge Device Flaws Under Attack](https://www.darkreading.com/perimeter/max-severity-cisco-barracuda-edge-device-flaws-under-attack)
- [Time to Ownership Is Your Largest Hidden Delay in Reducing Risk](https://www.darkreading.com/cyber-risk/ownership-is-your-largest-hidden-delay-reducing-risk)
- [Amid Increasing Attacks, Small Businesses Need More Government Support](https://www.darkreading.com/cybersecurity-operations/increasing-attacks-small-businesses-government-support)
- [LG 조사로 인해 한국의 산업 사이버 방어 체계가 면밀히 검토되고 있다](https://www.darkreading.com/cyberattacks-data-breaches/lg-probe-south-korea-industrial-cyber-defenses-korean)
- [Abbott Suffers 14M+ Data Breach &amp; Class 1 Device Recall](https://www.darkreading.com/cyberattacks-data-breaches/abbott-14m-data-breach-class-1-device-recall)
- [What We Missed: Chinese Code Found in Air Force's Platform One](https://www.darkreading.com/application-security/what-we-missed-chinese-code-air-force-platform-one)

### SecurityWeek
- [In Other News: Deloitte Breach Affects 390k, Google’s Gemini Titanium, Record Crypto Theft](https://www.securityweek.com/in-other-news-deloitte-breach-affects-390k-googles-gemini-titanium-record-crypto-theft/)
- [Fake Job Interview Led to 1Password Data Breach](https://www.securityweek.com/fake-job-interview-led-to-1password-data-breach/)
- [Microsoft Security Scan Triggered Major Azure Outage](https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage/)
- [Palo Alto Networks Confirms Clutch Security Deal Following Reported $500M Talks](https://www.securityweek.com/palo-alto-networks-confirms-clutch-security-deal-following-reported-500m-talks/)
- [Critical Ping Identity Vulnerability Exploited in Attacks](https://www.securityweek.com/critical-ping-identity-vulnerability-exploited-in-attacks/)
- [Second Anthropic-Found Drupal Flaw Comes Under Attack](https://www.securityweek.com/second-anthropic-found-drupal-flaw-comes-under-attack/)
- [Barracuda Warns of Third Exploited ESG Vulnerability Since November](https://www.securityweek.com/barracuda-warns-of-third-exploited-esg-vulnerability-since-november/)
- [SonicWall Fixes SMA 1000 Flaw After Suspected Attacks](https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks/)

### The Record
- [Italy passes social media bill for young teens, joining wave of countries banning access](https://therecord.media/italy-social-media-ban-children)
- [British tax agency was hacked and never told 8.5 million people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)
- [Polish energy giants report cyberattacks, warn of service disruptions, possible data theft](https://therecord.media/poland-orlen-tauron-cyber-incidents-disruptions)
- [FBI warns of fake ‘CITA Lab’ company operating as North Korean front for blockchain attacks](https://therecord.media/fbi-warns-of-fake-cita-lab-company-operating-as-north-korean-front)
- [More than 20 brands hit in 10 days as Britain’s Christmas cyber breach wave spreads](https://therecord.media/british-brands-report-wave-of-christmas-breaches)

### Infosecurity Magazine
- [Critical Cisco Vulnerability Under Active Exploitation](https://www.infosecurity-magazine.com/news/critical-cisco-vulnerability/)
- [North Korean Hackers Set Up Fake Company to Target Crypto Firms: FBI](https://www.infosecurity-magazine.com/news/north-korea-fake-company-crypto/)
- [Employee Readiness for AI Cyber Threats Falls Short](https://www.infosecurity-magazine.com/news/employee-readiness-ai-threats/)

### CyberScoop
- [Microsoft joins tech industry push for faster post-quantum encryption adoption](https://cyberscoop.com/microsoft-accelerates-post-quantum-cryptography-2027-linux-foundation/)
- [Russian man gets 100 months in prison for role in oil and gas hacking conspiracy](https://cyberscoop.com/russian-access-broker-artem-revenskii-100-months-prison-sector16-scada/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [The Com’s Identity-Centric Extortion Operations Are Using Cloud-Enabled Lateral Movement](https://unit42.paloaltonetworks.com/identity-extortion-cloud-lateral-movement/)

### Microsoft Security Blog
- [Accelerating the transition to stronger cryptography](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/)
- [MDASH helps teams strengthen cryptography in source code](https://www.microsoft.com/en-us/security/blog/2026/12/18/mdash-helps-teams-strengthen-cryptography-in-source-code/)
- [How Project Hyenas found a missing reference in ksmbd](https://www.microsoft.com/en-us/security/blog/2026/12/17/hyenas-found-missing-reference-ksmbd/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Friday, December 18th, 2026 https://isc.sans.edu/podcastdetail/10224, (Fri, Dec 18th)](https://isc.sans.edu/diary/rss/33640)
- [Proactive Leadership Communication as Part of Incident Management, (Fri, Dec 18th)](https://isc.sans.edu/diary/rss/33636)

### Securelist (Kaspersky)
- [A new Rekoobe variant seen in the wild](https://securelist.com/new-rekoobe-variant-linux-backdoor/122374/)

### CrowdStrike Blog
- [Investigate AI Threats with Falcon Guardian and CrowdStrike MCP](https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/)
- [CrowdStrike Capabilities Aligned to the CISA Logging Reference Architecture](https://www.crowdstrike.com/en-us/blog/crowdstrike-cisa-logging-reference-architecture/)
- [How the Falcon Platform Defends Against CVE-2026-142748 (NemesIIS)](https://www.crowdstrike.com/en-us/blog/crowdstrike-falcon-platform-defends-against-nemesiis/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)
- [CrowdStrike Advances Open Standards for AI Agent Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-advances-open-standards-ai-agent-security/)

### FortiGuard Threat Signal
- [Oracle24Shell Pre-Authentication Remote Code Execution](https://fortiguard.fortinet.com/threat-signal-report/6720)
- [Cisco ASA and FTD VPN Web Server Remote Code Execution](https://fortiguard.fortinet.com/threat-signal-report/6717)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal