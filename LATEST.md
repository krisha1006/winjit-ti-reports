# Winjit Daily TI Digest — 2026-12-01

_Auto-generated. Window: last ~24h. Fetched at 2026-12-01T20:41:42.459133+00:00Z_

**At a glance:** 2 new KEV · 42 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-125160 | TYPO3 | TYPO3 CMS | TYPO3 CMS Information Disclosure Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-61500 | Rejetto | HTTP File Server (HFS) | Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-138355 | 10.0 | 2.5% | A vulnerability has been found in D-Link R95 1.04B04Beta. This impacts the function SetTriggerPPPoEValidate of the file /bin/ssi of the component DHMAPI SOAP Handler. The manipulation of the argument  |
| CVE-2026-138391 | 10.0 | 0.9% | A vulnerability has been found in D-Link DI-8100 16.07.26A1. Affected by this issue is the function httpd_do_recv of the file /usr/sbin/jhttpd. The manipulation leads to heap-based buffer overflow. Th |
| CVE-2026-138407 | 10.0 | 1.1% | A vulnerability has been found in Beetel 777VR1 Broadband Router 01.00.09/01.00.09_55. This issue affects some unknown processing of the component Router Management Console. The manipulation leads to  |
| CVE-2026-140094 | 9.9 | 0.3% | A flaw was found in openshift-apiserver. Incomplete authorization checks in the TemplateInstance instantiation mechanism allow requests to specify arbitrary group memberships without proper validation |
| CVE-2026-140042 | 9.9 | 0.8% | A vulnerability has been found in WAVLINK WL-WN530BE1-A M30BE1_V251117. This affects the function FUN_0001f94c of the file /protocol.csp of the component ioos. The manipulation of the argument device_ |
| CVE-2023-54425 | 9.8 | 1.1% | Kedacom Phoenix surveillance platform streaming media server through 1R2SP8Fix5L contains an unrestricted file upload vulnerability in the /pmc-bin/upload_fcgi endpoint that allows unauthenticated att |
| CVE-2026-107934 | 9.1 | 0.6% | A privilege escalation from host to domain admin vulnerability was found in the FreeIPA project. The krbPrincipalMatch matching rule used to enforce Kerberos principal name uniqueness does not perform |
| CVE-2026-109102 | 8.8 | 0.4% | A buffer overflow vulnerability in the logon CGI program of Zyxel GS1200-5v3 switch firmware versions through 1.00(ACPS.4)C0 could allow an unauthenticated attacker on the LAN to overwrite a return ad |
| CVE-2026-141342 | 8.8 | n/a | HoloViz Lumen through 1.4.0 contains a remote code execution vulnerability that allows dashboard viewers or Lumen AI chat users to run Python code by submitting YAML parsed with yaml.Loader in lumen.c |
| CVE-2026-129243 | 8.6 | 71.2% | GeoServer is an open source server that allows users to share and edit geospatial data. Prior to "org.geoserver:gs-ows" versions 2.27.7, 2.28.6, and 3.0.2, a service parameter with a prefix, such as s |
| CVE-2026-139872 | 8.1 | 1.2% | Armatiek XSLWeb through 4.2.0 contains a path traversal vulnerability in the unzip XPath extension function that allows attackers to write files outside the extraction directory via crafted archive en |
| CVE-2026-108043 | 8.1 | n/a | An unauthenticated remote attacker who controls the server responses (e.g. through a man-in-the-middle position or a compromised server) can inject arbitrary OpenVPN options into the command line of o |
| CVE-2026-140365 | 8.1 | n/a | ARTEX 0.4.0 before 0.5.1 lacks rate limiting, lockout, or backoff on POST /api/auth/login and accepts 8-character admin passwords. Remote unauthenticated attackers can make unlimited password guesses  |
| CVE-2026-140406 | 8.1 | n/a | Ghost from 1.0.0-alpha.8 before 6.76.0 contains a brute-force protection bypass that lets unauthenticated attackers exceed configured attempt limits via concurrent requests. Attackers can make excess  |
| CVE-2026-140422 | 8.1 | n/a | ARTEX 0.4.0 before 0.5.0 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to claim the admin account by calling the first-run /api/auth/init endpoint withou |
| CVE-2026-141330 | 8.1 | n/a | oPodSync through 0.6.0 contains a session fixation vulnerability that allows unauthenticated attackers to hijack sessions because GPodder::startSession() accepts an attacker-supplied token passed to s |
| CVE-2026-141338 | 7.8 | n/a | inStrain before 1.12.1 contains an OS command injection vulnerability that allows attackers to execute commands by embedding shell syntax in mapping file names. Attackers can supply a BAM or SAM file  |
| CVE-2026-141339 | 7.8 | n/a | Teriks dgenerate 6.0.0 development builds before commit b64fe08 contain an unsafe deserialization vulnerability in load_hunyuan_dit_clip_image_encoder that allows code execution through fallback pickl |
| CVE-2026-141343 | 7.8 | n/a | DLOmix 0.2.8 before 0.4.1 contains an unsafe deserialization vulnerability that allows attackers to execute code by supplying malicious PyTorch model files to InferencePipeline.load. Attackers can pub |
| CVE-2026-140388 | 7.7 | n/a | phpMyFAQ before 4.1.12 contains a stored cross-site scripting vulnerability that allows delegated admins with the CONFIGURATION_EDIT right to inject scripts via the layout.customCss setting. Attackers |
| CVE-2026-141324 | 7.6 | n/a | Taskosaur before 0.1.3 contains a missing authorization vulnerability in ProjectInboxController that allows any registered user to access other projects' inboxes because only JwtAuthGuard is applied w |
| CVE-2026-85464 | 7.6 | n/a | A flaw was found in quay-operator. During an upgrade path, the Clair Postgres database is configured with hardcoded 'postgres' credentials. A remote attacker, from any pod on the cluster network, can  |
| CVE-2023-54424 | 7.5 | 0.6% | JIESHUN JieLink+ Intelligent Terminal Operation Platform contains a SQL injection vulnerability that allows unauthenticated attackers to execute arbitrary SQL queries through the deviceId parameter of |
| CVE-2026-140395 | 7.5 | n/a | Hugo from 0.56.0 before 0.170.0 contains a path traversal vulnerability that allows malicious themes or modules to read arbitrary build host files by supplying '..' segments in _vendor/modules.txt imp |
| CVE-2026-140424 | 7.5 | n/a | markdownify-mcp before 1.2.0 contains a path traversal vulnerability in isWithinDirectory() that allows attackers to bypass MD_ALLOWED_PATHS and MD_SHARE_DIR restrictions. Attackers invoking local-fil |
| CVE-2026-139877 | 7.4 | 0.6% | mysql2 before 3.25.0 contains an sql injection vulnerability in Connection.format() and Connection.escape() because quotes are always backslash-escaped regardless of session SQL mode. When NO_BACKSLAS |
| CVE-2026-140409 | 7.4 | n/a | ZITADEL from 4.0.0 before 4.20.3 contains a missing authentication vulnerability in Login V2 that allows unauthenticated attackers to invoke internal server functions running with the Login V2 service |
| CVE-2026-138335 | 7.3 | 0.7% | A flaw has been found in cshum imagor up to 1.9.12. Affected is the function Path of the file storage/filestorage/filestorage.go. This manipulation causes path traversal. The attack is possible to be  |
| CVE-2026-138395 | 7.3 | 0.5% | A security flaw has been discovered in Black-coffe easy-php-cms 4ca1f761d05fd819b202daf1355ff46881a8f93a/acbb257b2afbf148c8e193d26f277183773572b5. Impacted is the function selectPostFromPostsWithUsers |
| CVE-2026-138434 | 7.3 | 0.5% | A vulnerability was found in Zylon PrivateGPT up to 1.0.1. Affected is the function authenticated of the file private_gpt/server/utils/auth.py of the component API Authentication. Performing a manipul |
| CVE-2026-138438 | 7.3 | 0.5% | A weakness has been identified in RackTables up to 0.22.0. This vulnerability affects the function init_config of the file wwwroot/inc/install.php of the component Installer. This manipulation of the  |
| CVE-2026-139859 | 7.3 | 0.5% | A vulnerability has been found in itsourcecode Stock Management System 1.0. This affects an unknown function of the file php_action/fetchSelectedProduct.php. Such manipulation of the argument productI |
| CVE-2026-139863 | 7.3 | 0.4% | A weakness has been identified in itsourcecode Stock Management System 1.0. This affects an unknown part of the file php_action/fetchProductImageUrl.php. This manipulation of the argument i causes sql |
| CVE-2026-139983 | 7.3 | 0.3% | A vulnerability was identified in walinejs Waline up to 1.43.4. This issue affects some unknown processing. Such manipulation of the argument mail leads to sql injection. The attack can be executed re |
| CVE-2026-140255 | 7.3 | 0.4% | A vulnerability has been found in code-projects POS Pharmacy System 1.0. The impacted element is an unknown function of the file login.php. The manipulation of the argument username/password leads to  |
| CVE-2026-140585 | 7.3 | n/a | A weakness has been identified in Anurag-cod4fun Voting-System up to 40d49f5728c5936dd5bef9c91ba76a0c67b395f6. Impacted is an unknown function of the file Dashboard/candidates.php of the component Das |
| CVE-2026-140383 | 7.2 | n/a | phpMyFAQ from 4.2.0-alpha before 4.2.0-RC.2 contains an authentication bypass vulnerability in PasswordResetTokenService that signs reset tokens using the stored password hash as HMAC key. Attackers w |
| CVE-2026-140413 | 7.1 | n/a | ZITADEL from 4.0.0 before 4.20.3 contains an authentication bypass vulnerability that allows attackers with a known user password to sign in despite organization policies disabling local authenticatio |
| CVE-2026-140427 | 7.1 | n/a | Durable Workflow 2.0.0-alpha.1 before 2.46.1 contains a missing authorization vulnerability that allows worker API callers to act on tasks leased by other workers by supplying only a task id. Attacker |
| CVE-2026-141311 | 7.1 | n/a | Zr.Admin.NET before 4.0.0 contains a path traversal vulnerability that allows any authenticated user to write files outside the upload directory by supplying crafted fileName and fileDir parameters to |
| CVE-2026-140425 | 7.0 | n/a | Hermes Agent 0.16.0 before 0.22.7 contains a permissive CORS and WebSocket origin check that lets other local-port pages steal the dashboard session token. Attacker content on another localhost port r |
| CVE-2026-141340 | 7.0 | n/a | dRep before 4.0.5 contains an OS command injection vulnerability that allows attackers to execute commands by supplying crafted genome file names processed with the ANImf algorithm. Attackers can embe |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-25mm-r35j-6hgm | CVE-2026-140252 | high | node-tar UnpackSync never completes sync-stream extraction after any failing entry (PEND/UNPEND imbalance) |
| GHSA-7c6x-34q5-4g2j | CVE-2026-140015 | high | websocket-driver: Memory exhaustion triggered by buffering of data received after socket is closed |
| GHSA-7487-9gcw-9w8w | CVE-2026-140001 | high | websocket-driver: Memory exhaustion triggered by buffering of zero-length fragmented frames |
| GHSA-v674-7268-hvqh | CVE-2026-140002 | high | websocket-driver: Memory exhaustion triggered by buffering of data received after socket is closed |
| GHSA-3qgw-g8j9-rcg4 | CVE-2026-140095 | high | python-semver: Super-quadratic ReDoS in _LAST_NUMBER via attacker-controlled version strings |
| GHSA-qppr-rxr4-jjq2 | CVE-2026-140098 | medium | Vite [beta only]: files otuside `server.fs.allow` and not included in `server.fs.deny` can be served by two requests using `?worker` |
| GHSA-8wcq-xq25-7fhm | CVE-2026-140014 | medium | cookie: Private cookie nonces can repeat in processes that fork |
| GHSA-w73w-hhm4-q25p | CVE-2026-140099 | low | Forge: RSA multi-prime private keys are read as two-prime keys, and signatures leak a factor of the modulus |
| GHSA-hvp5-3mrg-q5hg | CVE-2026-140102 | high | http-proxy-middleware: Unauthenticated remote gateway crash via an `Upgrade` request to a path outside `pathFilter` followed by a TCP RST (ws: true) |
| GHSA-955h-xwp6-26x3 |  | medium | SiYuan Publish service exposes block memos to Readers |
| GHSA-6jpm-p5cq-9q44 | CVE-2026-140012 | medium | Terser: Input sourcemap sourcesContent leaks, revealing input source code |
| GHSA-pprw-j4qc-27g2 | CVE-2026-141382 | high | Exim before 4.100.3 allows attackers to send SMTP traffic that triggers a heap out-of-bounds... |
| GHSA-3q5c-wj87-5h8g | CVE-2026-67190 | unknown | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| GHSA-6fm7-gx3p-vwm3 | CVE-2026-15268 | high | A flaw was found in libvirt. An unprivileged local user with access to a read-only socket can... |
| GHSA-55mp-j66j-8prw | CVE-2026-67280 | medium | The RouterOS outbound SSH client in "/system ssh" and "/system ssh-exec" accepts unrelated... |
| GHSA-c2cq-qvj5-fjwc | CVE-2026-67604 | medium | RISE Ultimate Project Manager & CRM before 4.2 contains an incorrect authorization vulnerability... |
| GHSA-m42f-wg44-xjrw | CVE-2026-67605 | medium | RISE Ultimate Project Manager & CRM before 4.2 contains a stored cross-site scripting... |
| GHSA-mf5p-r5jp-q5v4 | CVE-2026-141362 | medium | Improperly Controlled Modification of Dynamically-Determined Object Attributes (CWE-915) in... |
| GHSA-q739-f676-c6vm | CVE-2026-141372 | medium | Improper Enforcement of a Single, Unique Action (CWE-837) in the leaderboard award paths of The... |
| GHSA-9cw7-7q2v-vw9x | CVE-2026-67603 | unknown | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| GHSA-r54j-j93w-96hf | CVE-2026-67606 | medium | RISE Ultimate Project Manager & CRM before 4.2 contains a stored cross-site scripting... |
| GHSA-999v-qrmc-ph6p | CVE-2026-140044 | high | Alpine Linux busybox-extras-openrc 1.38.0-r8 starts BusyBox httpd without an explicit document... |
| GHSA-6wv4-j7gj-5636 | CVE-2026-85464 | high | A flaw was found in quay-operator. During an upgrade path, the Clair Postgres database is... |
| GHSA-xgh5-h5xw-xpqh | CVE-2026-124953 | medium | Logitech Rally Bar/Rally Bar Mini/RoomMate/Rally Bar Huddle and Tap IP contain a vulnerability in... |
| GHSA-gfq8-3xv3-jxwg | CVE-2026-124954 | medium | Logitech Rally Bar/Rally Bar Mini/RoomMate/Rally Bar Huddle and Tap IP allow the web... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| iBUYPOWER | takahashi | US | 2026-12-01T16:29:31.145405+00:00 |
| Gulf Agency Company | Wallstreet | AE | 2026-12-01T16:09:27.616428+00:00 |
| Integra Chile | Wallstreet | CL | 2026-12-01T16:09:46.918202+00:00 |
| Batten & Shaw, Inc. | interlock | US | 2026-12-01T15:13:58.568310+00:00 |
| First Baptist Church of Durham | interlock | US | 2026-12-01T15:13:18.282552+00:00 |
| SDI Diagnostic Imaging | Booba Project | US | 2026-12-01T15:51:00.808845+00:00 |
| DIECOM | Booba Project | DO | 2026-12-01T15:51:21.701806+00:00 |
| CSI Engineering, Inc. | Booba Project | US | 2026-12-01T15:51:42.626836+00:00 |
| Biological Dynamics | Booba Project | US | 2026-12-01T15:52:03.488774+00:00 |
| The Dureco AG | Booba Project | CH | 2026-12-01T15:52:24.237702+00:00 |
| Mandom (Malaysia) Sdn. Bhd | Deadlock | MY | 2026-12-01T14:51:00.970350+00:00 |
| TFYLLC | play | US | 2026-12-01T13:15:46.214133+00:00 |
| Midtown Signs | play | US | 2026-12-01T13:15:11.921482+00:00 |
| Aria Systems | play | US | 2026-12-01T13:14:37.692509+00:00 |
| Signworx LLC | play | US | 2026-12-01T13:14:02.859327+00:00 |
| Kirby, Mathews & Walrath | play | US | 2026-12-01T11:54:25.514425+00:00 |
| Canadian Music Centre | play | CA | 2026-12-01T11:53:51.163089+00:00 |
| angleritech | incransom | IN | 2026-12-01T11:51:21.158463+00:00 |
| Company #288 | N0n | US | 2026-12-01T06:53:00.184228+00:00 |
| blackhillsroofing | HYFLOCK | US | 2026-12-01T06:52:12.271657+00:00 |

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
| 195.178.110.78 | 11 |
| 193.47.62.153 | 9 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 2.57.122.164 | 8 |
| 2.57.122.166 | 8 |
| 18.218.118.203 | 8 |
| 35.210.104.233 | 8 |
| 66.132.195.94 | 8 |
| 66.132.224.237 | 8 |
| 93.123.109.181 | 8 |
| 102.220.45.186 | 8 |
| 118.194.228.101 | 8 |
| 119.204.122.94 | 8 |
| 167.94.146.59 | 8 |
| 193.47.62.149 | 8 |
| 193.47.62.152 | 8 |
| 203.252.10.4 | 8 |
| 220.80.223.144 | 8 |
| 2.57.122.150 | 7 |

### OpenPhish (live phishing URLs)
- https://roblox.com.sy/users/9860876547/profile
- http://yutiyaut.blogspot.com/
- https://xflnltyportsecure.s3.us-east-005.backblazeb2.com/index.html
- https://itemstransferbnvnxbvxz-w6di.ipfs.4everland.app/filez.html/#oretsys@cd525578d2fb6dc8ce177d8ee7bbcaecdb03.org
- https://cashapp-secures.io/login
- http://cashapp-secures.io/
- http://nologyinteractive.com/
- https://vendedorcarteiraolx.online/
- https://aruba-assistenza.bar/
- http://id2316.business-support-partner.com/
- https://d33wubrfki0l68.cloudfront.net/d2373ee8-3f6a-4fee-afb0-c0b38f5a2caf/velauth.html#tanet2@7f1b01caf015af338dc5a30608b4911edf32.net
- https://www.quintavernoxium.com/
- http://z6tk9.new-tenant573489534.sbs/
- http://w8m.new-tenant573489534.sbs/
- http://k40y.new-tenant573489534.sbs/
- http://gw2.new-tenant573489534.sbs/
- http://id2313.business-support-partner.com/
- https://www.trlnwl.ink/
- https://availablevoicenote.weebly.com/
- http://www.availablevoicenote.weebly.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 8.7 | https://allegrolokalnie.pl-124387a76.sbs |
| 8.4 | https://je-partage.online/it |
| 6.7 | http://allegrolokalnie.dokoszyka.shop |
| 7.9 | https://iniciador-backoffice-sandbox-nuclea.vercel.app/ |
| 7.4 | https://skfjaie.cfd/AtBhmNWB |
| 8.5 | https://main-bellsouth-att-verifier-sign-in.webflow.io/ |
| 9.1 | http://allegrolokalnie.pl-oferta201859.sbs |
| 7.5 | https://allegro.pl-124387a76.sbs |
| 8.3 | https://sbcglobal-f39a8c.webflow.io/ |
| 7.8 | https://idspectrum-email-update-s.weeblysite.com/ |
| 7.8 | https://lp-bank.vercel.app/ |
| 3.5 | https://dkdi62c415jru.cloudfront.net/ |
| 5.7 | https://je-partage.online/fr/cns |
| 7.8 | http://allegro.pl-oferta201859.sbs |
| 8.6 | https://allegrolokalnie.bdddbw.sbs |
| 8.6 | https://allegro.oswspw.sbs |
| 7.6 | https://urlc-oypn.bolt.host/ |
| 7.5 | https://k91vnzda2.shop/o/47i37/7356201740890368#selectedbank2&LOADS |
| 7.5 | https://eprime-gestion-facturation.com/ |
| 7.8 | https://urlc-oypn.bolt.host/index.html |

### SSL Blacklist (abuse.ch — certs tied to malware/botnet C2)
| SHA1 | Info |
|---|---|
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
| ed6e4229fd18fcea7efde8465e6fd531b717d992 | Vidar C&C |
| 611441266f8dfe1b47f0f7e6aa504617e1f4d981 | Vidar C&C |
| ca762af05d70b15789214db60a0f775de37c7b29 | Malware C&C |
| e3f4ba4c9edce49b6cd05a517115f1c555f35d81 | Vidar C&C |
| fc106a1b721f1e8f48d8992745a69506ffbfb0f7 | Vidar C&C |
| 9ca8233118bf720ea5c2e141f0dde31c4cc9c818 | PureLogsStealer C&C |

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
- 1.1.242.83
- 1.100.15.8
- 1.117.70.64
- 1.117.72.220
- 1.12.238.78
- 1.12.55.80
- 1.12.59.180
- 1.12.65.20
- 1.12.70.212
- 1.14.48.102
- 1.14.64.225
- 1.141.32.230
- 1.15.106.58
- 1.15.233.116
- 1.162.137.219
- 1.162.233.116
- 1.179.247.18
- 1.182.193.186
- 1.182.193.66

### CINS Army (poorly-rated IPs)
- 1.10.142.128
- 1.117.232.51
- 1.12.47.107
- 1.13.91.16
- 1.14.3.170
- 1.15.14.29
- 1.170.251.10
- 1.193.63.117
- 1.193.63.121
- 1.193.63.196
- 1.193.63.239
- 1.193.63.245
- 1.193.63.91
- 1.20.151.114
- 1.20.163.235
- 1.20.174.230
- 1.20.175.175
- 1.24.16.10
- 1.24.16.103
- 1.24.16.107

## News (last ~36h, across outlets)
### The Hacker News
- [WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread](https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html)
- [Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)
- [Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html)
- [Hackers Flood Hugging Face and GitHub With 5,000+ Fake Game Cheat Malware Lures](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)
- [3 Winning Moves to Grow MSSP Profits and Keep SOC Costs Under Control](https://thehackernews.com/2026/12/3-winning-moves-to-grow-mssp-profits.html)
- [ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets](https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html)
- [New Protopterus Windows Spyware Found Targeting Families of Azerbaijani Political Prisoners](https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html)
- [USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain Root Access Without Login](https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html)
- [Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)
- [Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html)
- [Google to Let Users Stop AI Training on Their Data Without Losing Search History](https://thehackernews.com/2026/12/google-to-let-users-stop-ai-training-on.html)
- [Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html)
- [Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html)
- [New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html)
- [GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps](https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html)

### BleepingComputer
- [Fake 2FA and AI apps on Microsoft Store hide backdoors](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)
- [UK probes suspected AI-powered cyberattack on pensions department](https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/)
- [Canada says AI-driven attack breached its export permit system](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/)
- [Anthropic cryptography disclosure draws backlash after RSA panic](https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic/)
- [Google lets users opt out of AI training on Search activity without disabling Search history](https://www.bleepingcomputer.com/news/google/google-lets-users-opt-out-of-ai-training-on-search-activity-without-disabling-search-history/)
- [Why the Service Desk Must Rethink Identity Verification](https://www.bleepingcomputer.com/news/security/why-the-service-desk-must-rethink-identity-verification/)
- [Japan's largest power company JERA hacked, operations unaffected](https://www.bleepingcomputer.com/news/security/japans-largest-power-company-jera-confirms-breach-operations-unaffected/)
- [CISA orders federal agencies to patch HFS servers by Thursday](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/)
- [Microsoft rolls out Entra ID MFA checks to block automated fraud](https://www.bleepingcomputer.com/news/microsoft/microsoft-entra-id-gets-mfa-anti-bot-checks-to-block-automated-fraud/)
- [CISA warns of hackers using AI tools to target federal agencies](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/)
- [Xerox replacing UK printer QR labels after old domain serves porn](https://www.bleepingcomputer.com/news/security/xerox-replacing-uk-printer-qr-labels-after-old-domain-serves-porn/)
- [New Google Authenticator update locks iOS 27 users out of accounts](https://www.bleepingcomputer.com/news/security/google-authenticator-app-crashes-on-ios-blocks-access-to-2fa-codes/)
- [Turnitin confirms student data exposed in education platform breach](https://www.bleepingcomputer.com/news/security/turnitin-confirms-student-data-exposed-in-education-platform-breach/)
- [German drugstore dm discloses Bazaarvoice customer data breach](https://www.bleepingcomputer.com/news/security/german-drugstore-dm-discloses-bazaarvoice-customer-data-breach/)
- [Hackers exploit critical WordPress WP Rocket flaw to breach sites](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Pro-Iran Adversary Builds Attack Platform to Target US Water Systems](https://www.darkreading.com/threat-intelligence/iran-adversary-attack-us-water-systems)
- [Proofpoint's Varonis Bet Hinges on Taming AI Agents](https://www.darkreading.com/cloud-security/proofpoint-s-varonis-bet-hinges-on-taming-ai-agents)
- [Android Fraud Toolkit Puts 182 Banks in Crosshairs](https://www.darkreading.com/mobile-security/android-fraud-toolkit-182-banks-crosshairs)
- [The CISO's Evolving Role: From Risk to Resilience](https://www.darkreading.com/cybersecurity-operations/ciso-evolving-role-risk-resilience)
- ['React2Keys' Campaign Plunders Org Credentials via React2Shell](https://www.darkreading.com/application-security/react2keys-campaign-credentials-react2shell)
- [The Importance of Open Source for Securing AI Workloads: KubeCon 2026 Highlights](https://www.darkreading.com/cloud-security/open-source-secure-ai-workloads-kubecon-2026)
- ['TrojanPony' Targets AI Coding Tools, Sends Malware Galloping Across 400+ Repos](https://www.darkreading.com/application-security/trojanpony-ai-coding-tools-malware-400-repos)

### SecurityWeek
- [easyDNS Data Breach Impacts Customer Information](https://www.securityweek.com/easydns-data-breach-impacts-customer-information/)
- [Typo3 CMS Vulnerability Exploited in Attacks](https://www.securityweek.com/typo3-cms-vulnerability-exploited-in-attacks/)
- [Amid Encryption Rumors, Anthropic Reveals AI-Found Attack on PQC](https://www.securityweek.com/amid-encryption-rumors-anthropic-reveals-ai-found-attack-on-pqc/)
- [React2Keys Campaign Steals 50,000 Credentials via React2Shell Exploitation](https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/)
- [Canadian Government Detects Suspected AI-Assisted Cyberattack, Warns Some Services May Go Offline](https://www.securityweek.com/canadian-government-detects-suspected-ai-assisted-cyberattack-warns-some-services-may-go-offline/)
- [Critical WordPress WP Rocket Vulnerability Exploited Days After Patching](https://www.securityweek.com/critical-wordpress-wp-rocket-vulnerability-exploited-days-after-patching/)
- [Hackers Exfiltrate Data From Japanese Power Giant JERA](https://www.securityweek.com/hackers-exfiltrate-data-from-japanese-power-giant-jera/)
- [Anthropic Delays the Training of Its Latest AI Model Over Safety Concerns](https://www.securityweek.com/anthropic-delays-the-training-of-its-latest-ai-model-over-safety-concerns/)
- [pCloud Says Hackers Accessed Encrypted Password Manager Data](https://www.securityweek.com/pcloud-says-hackers-accessed-encrypted-password-manager-data/)
- [‘4HTTP2SHELL’ Cacti Vulnerability Exploited in Attacks](https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/)

### The Record
- [Russia’s VK sneaks back onto App Store disguised as an app for dog owners](https://therecord.media/vkontakte-sneaks-back-onto-app-store-dog-owner-app)
- [Italian security firm fined for alleged secret tracking of workers’ geolocations](https://therecord.media/securitalia-italy-security-company-fined-tracking-workers)
- [Government systems in Illinois, Alabama taken down after cybersecurity incidents](https://therecord.media/cyberattacks-at-cook-county-circuit-court-alabama-pension-site)
- [Tech startup founders get FBI warning about emerging crypto theft scam](https://therecord.media/tech-startup-founders-crypto-scam-fbi-warning)
- [CISA responding to ‘numerous’ AI attacks on federal, state agencies](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs)

### Infosecurity Magazine
- [Highest Paid US CISOs Earn Seven Times the Median Salary](https://www.infosecurity-magazine.com/news/us-ciso-salaries-drop/)
- [FBI Launches Countershift to Combat AI Cyber-Attacks Using ARTEX-Like Tools](https://www.infosecurity-magazine.com/news/fbi-countershift-combat-ai/)
- [NVIDIA and Microsoft Develop New AI Risk Controls for Open-Weight Models](https://www.infosecurity-magazine.com/news/nvidia-microsoft-risk-controls-ai/)
- [Canada Detects Suspected AI-Enabled Intrusions in Government Networks](https://www.infosecurity-magazine.com/news/canada-government-ai-enabled/)
- [New TZRat Android Malware Abuses Debugging to Stream Screens](https://www.infosecurity-magazine.com/news/tzrat-android-malware-screen/)
- [Japanese Power Generation Giant JERA Reveals Breach](https://www.infosecurity-magazine.com/news/japanese-power-generation-giant/)
- [Experts Urge Firms to Continue PQC Transition Amid Anthropic Rumors](https://www.infosecurity-magazine.com/news/experts-continue-pqc-transition/)
- [Ordinary Telegram Job Ads Tied to Iran-Branded Recruitment Network](https://www.infosecurity-magazine.com/news/telegram-job-ads-iran-recruitment/)
- [Exposed Server Reveals Rhysida Affiliate’s AI Use in Cyber-Attacks](https://www.infosecurity-magazine.com/news/exposed-server-reveals-rhysida/)
- [RuneScape Developer Jagex Urges Password Changes After Breach](https://www.infosecurity-magazine.com/news/jagex-runescape-breach/)
- [AI-Linked Attack on College Board Disrupts Financial Aid Applications](https://www.infosecurity-magazine.com/news/ai-attack-college-board-financial/)
- [Boston Scientific Notifies Customers About Personal Data Breach](https://www.infosecurity-magazine.com/news/boston-scientific-customers/)
- [New Balance Japan Discloses Cyber Incident Affecting Online Store Customers](https://www.infosecurity-magazine.com/news/new-balance-japan-breach/)

### CyberScoop
- [Bipartisan lawmakers press ID verification companies on Nexus breach](https://cyberscoop.com/bipartisan-lawmakers-press-id-verification-companies-on-nexus-breach/)
- [FBI’s Countershift cyber campaign focuses on thwarting attackers’ use of AI tools](https://cyberscoop.com/fbi-countershift-cyber-campaign-artex-ai/)
- [Apparent Azerbaijan government-linked hackers target political prisoners’ spouses, think tank with malware](https://cyberscoop.com/azerbaijani-hackers-protopterus-malware-political-prisoners/)
- [Anthropic’s quantum research is a reason to pay attention, not a reason to worry](https://cyberscoop.com/anthropic-claude-post-quantum-encryption-research/)
- [British man sentenced to more than 14 years in Com network sextortion case](https://cyberscoop.com/beau-jack-mensforth-the-com-sextortion-sentencing/)
- [Anthropic announces six-week delay for latest frontier model to address security](https://cyberscoop.com/anthropic-delays-frontier-ai-model-safety-safeguards/)
- [College Board limits services as it investigates security incident](https://cyberscoop.com/college-board-data-breach-ai-tool-artex/)
- [Train as you fight: Why government cyber readiness must be practiced, not assumed](https://cyberscoop.com/government-cyber-readiness-realistic-exercises/)

### Cisco Talos
- [The times, they are a-changing: A look at evolving third-party testing in the agentic AI era](https://blog.talosintelligence.com/the-times-they-are-a-changing-a-look-at-evolving-third-party-testing-in-the-agentic-ai-era/)

### Unit 42 (Palo Alto)
- [The Evolution of CyberAv3ngers Water and Wastewater Systems Targeting](https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/)

### Microsoft Security Blog
- [Microsoft named a Leader in the first-ever Gartner® Magic Quadrant™ for Integrated Security Operations Center Systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/microsoft-named-a-leader-in-the-first-ever-gartner-magic-quadrant-for-integrated-security-operations-center-systems/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [A few words about Johannes and the Internet Storm Center, (Tue, Dec 1st)](https://isc.sans.edu/diary/rss/33564)
- [When a "significant" cryptographic weakness is not a critical cyber security issue, (Tue, Dec 1st)](https://isc.sans.edu/diary/rss/33562)
- [ISC Stormcast For Tuesday, December 1st, 2026 https://isc.sans.edu/podcastdetail/10198, (Tue, Dec 1st)](https://isc.sans.edu/diary/rss/33560)
- [Backdoored PHP Obfuscator, (Sun, Nov 29th)](https://isc.sans.edu/diary/rss/33556)

### Securelist (Kaspersky)
- [Exploits and vulnerabilities in Q3 2026](https://securelist.com/vulnerabilities-and-exploits-in-q3-2026/122124/)

### CrowdStrike Blog
- [At AWS re:Invent, CrowdStrike Connects Build to Runtime to Secure the Cloud AI Runs On](https://www.crowdstrike.com/en-us/blog/crowdstrike-connects-build-to-runtime-aws-reinvent/)
- [CrowdStrike Accelerates the Shift to the Agentic SOC](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-gartner-mq-isoc/)
- [Securing Employees&rsquo; AI Use Requires a Unified Architecture](https://www.crowdstrike.com/en-us/blog/securing-employees-ai-use-requires-unified-architecture/)
- [Reprioritizing Automated Leads with CrowdStrike Signal](https://www.crowdstrike.com/en-us/blog/reprioritizing-automated-leads-crowdstrike-signal/)
- [Java4Shell (CVE-2026-114938): CrowdStrike Detects Exposure and Post-Exploitation Activity](https://www.crowdstrike.com/en-us/blog/crowdstrike-helps-protect-against-java4shell-cve-2026-114938/)
- [NGINX2Root: Identify and Protect with the CrowdStrike Falcon Platform](https://www.crowdstrike.com/en-us/blog/crowdstrike-helps-protect-against-nginx2root-cve-2026-123007/)
- [CrowdStrike Is Building the Engine of the Agentic SOC with Falcon Next-Gen SIEM](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-gartner-mq-siem/)
- [CrowdStrike Brings the Human Advantage to AI Detection and Response](https://www.crowdstrike.com/en-us/blog/crowdstrike-brings-human-advantage-aidr/)
- [Hidden in the Weights: Supply Chain Risk from Backdoored LoRA Models](https://www.crowdstrike.com/en-us/blog/supply-chain-risk-from-backdoored-lora-models/)
- [Inside Falcon AI Gateway: One Control Point for AI Traffic](https://www.crowdstrike.com/en-us/blog/falcon-ai-gateway-one-control-point-for-ai-traffic/)

### FortiGuard Threat Signal
- [ARTEX AI-Driven Supply Chain Attacks](https://fortiguard.fortinet.com/threat-signal-report/6688)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal