# Winjit Daily TI Digest — 2026-12-03

_Auto-generated. Window: last ~24h. Fetched at 2026-12-03T01:52:10.995847+00:00Z_

**At a glance:** 0 new KEV · 55 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-142475 | 9.9 | n/a | A vulnerability was determined in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. This affects an unknown part of the file /vendor/etc/init/hw/init.rk30board.rc of the component flash_img vendor_in |
| CVE-2026-104695 | 9.8 | n/a | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in 3K Yazılım ve Bilişim Sistemleri Smart Mite Web Konsol allows SQL Injection.

This issue affects S |
| CVE-2026-137330 | 9.8 | n/a | vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1 and 6.2.4 Patch Level 1 contains a PHP object injection vulnerability in BBCode attachment settings parsed via the contententry_editor render  |
| CVE-2026-142489 | 9.8 | n/a | Weborf before 1.8 contains a CRLF injection vulnerability in auth_check_request() in auth.c that allows unauthenticated remote attackers to bypass the external authentication provider. Attackers can e |
| CVE-2026-142097 | 9.1 | n/a | Swoole before 6.1.14 and 6.2.x before 6.2.7 contains an out-of-bounds read in onAccept() of swoole_http_server_coro.cc that mishandles requests prefixed with CRLFCRLF. Remote unauthenticated attackers |
| CVE-2026-93356 | 8.8 | n/a | Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in several web management pages (Wi-Fi Basic Settings, Wi-Fi Statistics, Custom Script, LTE SIM and OpenVPN) th |
| CVE-2026-142278 | 8.8 | n/a | Papermerge Core 3.6.0a5 through 3.6.0a16 contains a privilege escalation vulnerability that allows authenticated users to obtain superuser rights by minting API tokens with unrestricted scopes. Attack |
| CVE-2026-142181 | 8.6 | n/a | Dgraph 25.4.0 through 25.5.1 contains an information disclosure vulnerability that allows unauthenticated remote attackers to read the Zero admin token by querying unsanitized /debug/pprof/cmdline and |
| CVE-2026-142693 | 8.6 | n/a | walt.id Wallet API v2 before 1.2.1 contains an unauthenticated server-side request forgery vulnerability in the resolve-offer endpoint that fetches attacker-chosen credential issuer metadata. Attacker |
| CVE-2026-142150 | 8.1 | n/a | CodeIgniter4 before 4.7.6 contains an SQL injection vulnerability in Query::matchNamedBinds(), which substitutes named :name: bind placeholders across the entire SQL text, including values already esc |
| CVE-2026-142209 | 8.1 | n/a | sabre/dav through 4.7.1 contains a path traversal vulnerability in Sabre\DAV\FS\Directory that allows remote clients to escape the configured root by sending percent-encoded dot segments that survive  |
| CVE-2026-142275 | 8.1 | n/a | Filestash before commit a634722 contains an open redirect vulnerability in the MCP OAuth flow that allows remote attackers to steal session tokens via an unvalidated redirect_uri. Attackers can lure l |
| CVE-2026-142296 | 8.1 | n/a | Zoraxy through 3.3.5 contains an open redirect token leakage vulnerability in the ZorxAuth SSO gateway handleAuthPage handler that allows unauthenticated attackers to steal one-time session codes via  |
| CVE-2026-142691 | 8.1 | n/a | Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass and path traversal vulnerability in htdocs/dav/fileserver.php that allows unauthenticated attackers to write arbitrary files whe |
| CVE-2026-142205 | 7.8 | n/a | PocketSphinx through 5.1.1 contains heap buffer overflow vulnerabilities in its acoustic model, language model and feature transform loaders because file-supplied counts and indices go unvalidated. At |
| CVE-2026-142491 | 7.8 | n/a | eole through 0.6.8 contains an eval injection vulnerability in pydantic configuration validators that allows attackers to execute Python code by supplying a crafted model directory. Attackers can dist |
| CVE-2026-142246 | 7.7 | n/a | KEDA through 2.21.1 contains a nil pointer dereference vulnerability in decryptClientKey in pkg/util/tls_config.go that allows namespace users to crash the keda-operator by supplying a non-PEM TLS cli |
| CVE-2026-142320 | 7.7 | n/a | Palmr through 3.3.2-beta contains a missing authentication vulnerability in the s3StorageRoutes plugin that allows unauthenticated attackers to manage stored objects without session or ownership check |
| CVE-2026-135643 | 7.5 | 0.7% | The Video Gallery – Vimeo and YouTube Gallery plugin for WordPress is vulnerable to time-based SQL Injection via the 'HTTP_CLIENT_IP (fallback HTTP_X_FORWARDED_FOR)' parameter in all versions up to, a |
| CVE-2026-133401 | 7.5 | 0.6% | The Bit integrations – Form Integration, Webhook, Spreadsheets, CRM, LMS & Email Automation plugin for WordPress is vulnerable to generic SQL Injection via the '_wpcf7' parameter in all versions up to |
| CVE-2026-126044 | 7.5 | n/a | The Woostify Pro plugin for WordPress is vulnerable to blind SQL Injection via the 'keyword' parameter in all versions up to, and including, 1.9.5 due to insufficient escaping on the user supplied par |
| CVE-2026-137328 | 7.5 | n/a | vBulletin before 6.2.2 Patch Level 1, 6.2.3 Patch Level 1 and 6.2.4 Patch Level 1 contains a missing authorization vulnerability that allows unauthenticated guests to read private messages via AJAX AP |
| CVE-2026-142183 | 7.5 | n/a | fflate through 0.8.3 contains a denial of service vulnerability in unzipSync and unzip that allows attackers to cause excessive iteration via a crafted ZIP64 end of central directory entry count. Atta |
| CVE-2026-142190 | 7.5 | n/a | Knex through 3.3.0 contains an sql injection vulnerability that allows attackers to inject SQL into DDL statements by supplying enum values containing single quotes to the enu() column method. Attacke |
| CVE-2026-142191 | 7.5 | n/a | Knex through 3.3.0 contains an sql injection vulnerability in the MSSQL dialect that allows attackers to inject T-SQL via table or view names. Attackers can supply names containing a single quote to c |
| CVE-2026-142192 | 7.5 | n/a | Knex through 3.3.0 contains an sql injection vulnerability in the Oracle dialect refreshMaterializedView() that allows attackers to inject PL/SQL by supplying crafted view or schema names. Attackers c |
| CVE-2026-142194 | 7.5 | n/a | Latte through 3.1.10 contains a sandbox bypass vulnerability that allows template authors to call arbitrary PHP functions by passing string callables to the |map and |filter filters. Attackers can sup |
| CVE-2026-142206 | 7.5 | n/a | PyPika through 0.51.1 contains an sql injection vulnerability that allows attackers to inject SQL through unescaped pattern arguments in ClickHouse search functions and ToFixedString. Attackers contro |
| CVE-2026-142212 | 7.5 | n/a | YamlDotNet through 18.1.0 contains an uncontrolled recursion vulnerability in YamlSequenceNode and YamlMappingNode GetHashCode that allows unauthenticated remote attackers to crash applications using  |
| CVE-2026-142226 | 7.5 | n/a | DeepSeek Harness experimental inspector through 0.2.3-alpha.3 contains a remote code execution vulnerability that allows local processes or malicious web pages to run code via an unauthenticated CDP W |
| CVE-2026-142241 | 7.5 | n/a | Mljar Mercury from 3.0.1 before 3.2.12 contains a missing authentication vulnerability in MercuryContentsHandler that allows unauthenticated attackers to read notebooks via the /api/contents route. At |
| CVE-2026-142253 | 7.5 | n/a | InvoiceShelf through 2.4.8 contains a remote code execution vulnerability that allows network-positioned attackers to install malicious updates because SiteApi::getRemote() disables TLS certificate ve |
| CVE-2026-142271 | 7.5 | n/a | Claroline through 15.0.15 contains an unrestricted file upload vulnerability that allows authenticated quiz editors to write PHP files by supplying a crafted image type in Graphic questions. Attackers |
| CVE-2026-142295 | 7.5 | n/a | Mathesar 0.7.0 through 0.12.0 contains an unauthenticated memory exhaustion vulnerability because _get_publicly_shared_form_from_request in mathesar/auth.py caches HttpRequest objects indefinitely. At |
| CVE-2026-142692 | 7.5 | n/a | pound 4.17 before 4.24 contains an integer underflow vulnerability in the list-valued header parser in src/http.c that allows unauthenticated remote attackers to crash the proxy via a quoted header el |
| CVE-2026-142239 | 7.4 | n/a | SimpleSAMLphp SAML2 library before 5.0.14, 6.1.11, 6.2.9, 6.3.5, and 7.0.0-rc6 contains a signature verification bypass in HTTPRedirect::receive(), which checks signatures against a public test key. R |
| CVE-2026-142245 | 7.4 | n/a | kin-openapi through 0.153.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to skip security requirements by sending percent-encoded request paths, due to an inco |
| CVE-2026-142254 | 7.4 | n/a | LimeSurvey through 7.12.1+261125 contains an improper expiration check in Authentication::newPassword() that allows unauthenticated attackers to reuse expired password reset or invitation keys. Attack |
| CVE-2026-142327 | 7.4 | n/a | Artalk through 2.10.1 contains an authentication bypass vulnerability that allows remote attackers to take over administrator accounts by social login with unverified emails. Attackers can register a  |
| CVE-2026-142300 | 7.3 | n/a | PairDrop through 1.11.3 contains a prototype pollution vulnerability in the server/ws-server.js signaling server that allows unauthenticated WebSocket clients to pollute Object.prototype by sending pu |
| CVE-2026-142029 | 7.3 | n/a | A vulnerability was found in TCL UnionTV R609. Impacted is an unknown function of the file /vendor/etc/tbrowser2/config/crt/client/client_cert_config.xml of the component tbrowser2 Client. Performing  |
| CVE-2026-142471 | 7.3 | n/a | A vulnerability was identified in faysalridoy Orphanage-Management-System. The impacted element is an unknown function of the file userLogin.php of the component User Login. The manipulation of the ar |
| CVE-2026-142472 | 7.3 | n/a | A vulnerability was detected in Shenzhen Hugsun Technology OTT OTA Management Platform 2026.11. This impacts an unknown function of the file /api/v1/admin/device-model-options of the component Adminis |
| CVE-2026-142473 | 7.3 | n/a | A vulnerability has been found in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. Affected by this vulnerability is the function HttpUtils of the file FactoryTest.apk of the component com.francis.f |
| CVE-2026-142474 | 7.3 | n/a | A vulnerability was found in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. Affected by this issue is some unknown functionality of the file FotaUpdate.apk of the component FOTA OTA Update Client. |
| CVE-2026-142476 | 7.3 | n/a | A vulnerability has been found in Webkul Bagisto up to 2.4.10. The impacted element is the function prepareForCart of the file packages/Webkul/Product/src/Type/Simple.php of the component Shop Cart. S |
| CVE-2026-120118 | 7.2 | 0.5% | The Email Tracker plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'message / subject' parameter in all versions up to, and including, 5.3.17 due to insufficient input sanitiz |
| CVE-2026-136599 | 7.2 | 0.4% | The CubeWP Framework plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'mt_keywords[]' parameter in all versions up to, and including, 1.1.33 due to insufficient inpu |
| CVE-2026-137042 | 7.2 | 0.4% | The EU Withdrawal Button for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'customer_name' parameter in all versions up to, and including, 2.2.0 due to insuffic |
| CVE-2026-118234 | 7.2 | n/a | The Tangible: Loops & Logic plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'data[data][<field>][]' parameter in all versions up to, and including, 4.3.3 due to insufficient  |
| CVE-2026-130325 | 7.2 | n/a | The WPML Multilingual & Multicurrency for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wcml_stripe_currency' parameter in all versions up to, and including, 5 |
| CVE-2026-93359 | 7.2 | n/a | Advantech WISE-6610 firmware before 1.2.6 contains an OS command injection vulnerability in the OpenVPN settings that allows authenticated users with write access to execute arbitrary commands as root |
| CVE-2026-142307 | 7.1 | n/a | Graylog through 7.2.3 contains a missing authorization vulnerability that allows any authenticated user to stop, start, or remove Data Nodes via the bulk_stop, bulk_start, and bulk_remove endpoints. L |
| CVE-2026-142502 | 7.1 | n/a | libheif 1.16.0 before 1.23.6 contains an out-of-bounds read vulnerability in Op_Any_RGB_to_YCbCr_420_Sharp::convert_colorspace() that passes unchecked 10-bit or 12-bit RGB samples to SharpYuvConvert() |
| CVE-2026-142196 | 7.0 | n/a | PyTorch Lightning through 2.6.6 contains an insecure deserialization vulnerability in FSDPStrategy.load_checkpoint that ignores weights_only=True when loading local single-file checkpoints. Attackers  |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-hhpj-h56m-9f2p | CVE-2026-135389 | critical | Pion DTLS: Client authentication bypass through premature DTLS 1.2 session caching |
| GHSA-6m9p-4h64-m6vh | CVE-2026-92542 | medium | Moby allows unprivileged local users to inject frames into encrypted Swarm overlay networks |
| GHSA-q5pw-pp6j-mvfc |  | high | CredSweeper GitHub Action argument injection allows arbitrary command execution via --log_config |
| GHSA-2m57-xxmh-v696 | CVE-2026-10055 | high | Eclipse Theia: SSRF and internal response disclosure via request-service RPC |
| GHSA-78g8-vm3p-97c6 | CVE-2026-10054 | high | Theia WebSocket Origin Validation Bypass Enables Terminal Command Execution |
| GHSA-x5pg-547h-6r2p | CVE-2026-77132 | medium | TYPO3 CMS backend exposes restricted page information through the localization wizard |
| GHSA-v7c9-gjc9-fv7g | CVE-2026-69180 | high | TastyIgniter: Forged Webhook Payload Leads to Order Fraud Without Payment |
| GHSA-cffv-grgg-g429 | CVE-2026-14535 | high | Fickling MLAllowlist analysis can miss non-allowlisted imports |
| GHSA-2hf2-3v47-96mq | CVE-2026-142474 | medium | A vulnerability was found in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. Affected by this... |
| GHSA-ccqf-prf6-x6hg | CVE-2026-142473 | medium | A vulnerability has been found in Shenzhen Hugsun Technology HS86Pro14 E1010.667.FE. Affected by... |
| GHSA-7hc6-q58g-595m | CVE-2026-1240 | medium | IBM Security Directory Integrator 7.2.0.0 through 7.2.0.15 and 10.0.0.0 through 10.0.0.6 and IBM... |
| GHSA-x5wf-4jpp-v8jp | CVE-2026-135255 | medium | HashiCorp Consul Community Edition and Consul Enterprise 1.17.0 up to 2.1.0 are vulnerable to an... |
| GHSA-3x54-387h-9662 | CVE-2026-135265 | high | HashiCorp Consul Community Edition and Consul Enterprise up to 2.1.0 are vulnerable to a denial... |
| GHSA-wmv8-74jw-3w64 | CVE-2026-142471 | medium | A vulnerability was identified in faysalridoy Orphanage-Management-System. The impacted element... |
| GHSA-v4hc-247f-m4gj | CVE-2026-135251 | medium | HashiCorp Consul Community Edition and Consul Enterprise are vulnerable to an authorization... |
| GHSA-6w58-8h5w-wh2q | CVE-2026-142472 | medium | A vulnerability was detected in Shenzhen Hugsun Technology OTT OTA Management Platform 2026.11.... |
| GHSA-r729-mx2j-c3pv | CVE-2026-142045 | medium | In JetBrains Ktor before 3.6.2 responses to authorized requests could be disclosed to other users... |
| GHSA-69jm-5wqh-3hrw | CVE-2026-142048 | medium | In JetBrains Ktor before 3.6.2 authentication bypass was possible when several authentication... |
| GHSA-3m93-829x-h7mx | CVE-2026-142043 | high | In JetBrains Ktor before 3.6.2, 3.5.3 information disclosure was possible via servlet web resources |
| GHSA-5835-697w-266p | CVE-2026-142044 | high | In JetBrains Ktor before 3.6.2, 3.5.3, 3.4.4 authentication bypass was possible in LDAP... |
| GHSA-q5vw-5p2v-rmr3 | CVE-2026-142049 | medium | In JetBrains Ktor before 3.6.2 proxy credentials could be disclosed to HTTPS origin servers in... |
| GHSA-c5jv-3rm7-hgwj | CVE-2026-142047 | medium | In JetBrains Ktor before 3.6.2, 3.5.3, 3.4.4 improper issuer validation in JWT authentication... |
| GHSA-hppq-3vj3-mmwc | CVE-2026-136959 | high | Sonatype Nexus Repository 3 CE/Pro does not treat the Git submodules of a proxied CocoaPods... |
| GHSA-p8p7-gw79-pc7f | CVE-2026-136960 | medium | Sonatype Nexus Repository 3 contains an incorrect authorization vulnerability in Terraform hosted... |
| GHSA-748f-m5m9-mg75 | CVE-2026-142046 | high | In JetBrains Ktor before 3.6.2 authentication bypass was possible via nested authentication blocks |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| G... | SilentRansomGroup |  | 2026-12-02T20:11:17.328243+00:00 |
| Hospital Albert Einstein | Whitearmor | BR | 2026-12-02T18:14:28.416139+00:00 |
| PrintersPlus | Aoqin | CA | 2026-12-02T17:21:05.613181+00:00 |
| Btech C | Aoqin | ES | 2026-12-02T17:20:31.807232+00:00 |
| Toronto Metropolitan University | Aoqin | CA | 2026-12-02T16:20:40.616896+00:00 |
| Everest Leak: 15 Companies, 6.1 TB | everest |  | 2026-12-02T17:55:51.680462+00:00 |
| OMLAW.COM | clop |  | 2026-12-02T15:47:03.632998+00:00 |
| Regional Cardiology Associates | N0n | US | 2026-12-02T12:00:27.991693+00:00 |
| Affinity Heart Care | N0n | US | 2026-12-02T11:59:43.891035+00:00 |
| Scott County Hospital & Big South Fork Medical Center | Dark Project | US | 2026-12-02T05:51:11.118165+00:00 |
| WCG Clinical Research Services, Inc. | Vortex | US | 2026-12-02T03:16:45.901970+00:00 |
| Mertin Financial | N0n | CA | 2026-12-02T03:02:33.980874+00:00 |
| Your CFO Advisory Group | N0n | CA | 2026-12-02T03:01:54.172645+00:00 |
| Brinet Financial | N0n | CA | 2026-12-02T02:55:57.138029+00:00 |
| American Eagle Outfitters, Inc. | N0n | US | 2026-12-02T02:51:59.320237+00:00 |
| HUTNÍ PROJEKT | lamashtu | CZ | 2026-12-02T02:20:40.751975+00:00 |
| Winchester, Sellers, Foster & Steele | lamashtu | US | 2026-12-02T02:20:02.475380+00:00 |
| Contrologic | lamashtu | TH | 2026-12-02T02:19:21.867708+00:00 |
| Axsome Therapeutics, Inc. | Vortex | US | 2026-12-02T02:06:27.060940+00:00 |
| Glaukos Corporation | Vortex | US | 2026-12-02T02:05:51.713439+00:00 |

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
| 193.47.62.153 | 12 |
| 193.47.62.149 | 10 |
| 193.47.62.152 | 10 |
| 195.178.110.78 | 10 |
| 62.60.130.148 | 9 |
| 66.132.195.114 | 9 |
| 66.132.224.228 | 9 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 2.57.122.165 | 8 |
| 35.206.151.143 | 8 |
| 35.210.24.61 | 8 |
| 35.210.220.9 | 8 |
| 64.62.197.107 | 8 |
| 66.132.195.126 | 8 |
| 80.94.95.115 | 8 |
| 80.94.95.116 | 8 |
| 88.96.39.28 | 8 |
| 93.123.109.116 | 8 |
| 93.123.109.181 | 8 |

### OpenPhish (live phishing URLs)
- http://roblox.ly/communities/1371631068/xias-hood
- https://wvvw--roblox.com/users/703448677/profile
- https://apps-talktalk-co-uk-appsuite.framer.ai/
- https://security-server-stat-e8il.bolt.host/
- http://cerozai.lol/
- http://cof-ddrp-t4u-q84uo-fzxxy.pages.dev/
- https://mongo-db-amazon-clone-w1eu.vercel.app/
- http://www.mongo-db-amazon-clone-w1eu.vercel.app/
- https://inicio-anular-solicitud.lxi.be/
- https://powered.steamcommunite.com/profile/76561116233252110
- https://nvidia-global-head.us-sea-1.linodeobjects.com/index.html
- https://magazines-vehicles-url-silver.trycloudflare.com/
- https://mtmskchrpmxtnsion.gitbook.io/
- http://www.softbanana.online/Norwesco/nor.html
- https://spotifypremiumm.com.in/
- https://www.roblox.com.ss/games/127764019442807/Fame-20?privateServerLinkCode=44971076919986586143681178530162
- https://olx.pl-oferta8219319391.sbs/boss-kurtka-zimowa-meska/1
- https://olx.pl-oferta8219319391.sbs/karta-graficzna-geforce-rtx-3060/1
- https://netflix-clone-ahpn.vercel.app/latest
- http://utfgg-e5d-gnf6-a2s6n-22-11-2026-aa.pages.dev/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.8 | http://skxcalas1.brshops26.shop/ |
| 8.3 | https://account-att-com-c0ccc7.webflow.io/ |
| 7.2 | http://conta-pj.app/ |
| 7.7 | https://ram45795277.pro/abonnements.php |
| 8.6 | https://ope45795276.pro/loading.php |
| 7.6 | https://mycharterservermail.weeblysite.com/ |
| 9.3 | https://allegrolokalnie.pl-oferta8219319391.sbs/karta-graficzna-geforce-rtx-3060/1k1pln3 |
| 7.9 | https://cita-registro-digital-atgbma-2026.cr-web.workers.dev/servicios |
| 8.4 | https://ram45795277.pro/loading.php |
| 7.7 | https://dsgvfssxccsc.weebly.com/ |
| 7 | http://portalempresario.digital/ |
| 6.7 | http://jttwed.brshops26.shop/ |
| 8.1 | https://allegro.pl-oferta8219319391.sbs/karta-graficzna-geforce-rtx-3060/1k1pln3 |
| 8.4 | http://allegrolokalnie.pl-7294723.click/oferta/id-wwwt06c-konsola-playstation-5-pro-digital-2tb-pad-zestaw |
| 7.8 | https://bdll45795280.pro/abonnements.php |
| 7.7 | https://bdll45795280.pro/ |
| 7.8 | https://cita-registro-digital-atgbma-2026.cr-web.workers.dev/ |
| 8.2 | https://clk.owengraysonjournal.net/?u=euUeymUSE2Qn0T6RZ1mm4nbYM-XZqcJ-wJUioaAzw1Lt-oXU5kpniMFHN7KUr6OlxNLSdG0m7SwLX07sfhYYO9BXxQuk2wbTraQlqVRTTXGDS2l6NJTdqDkVpljhm_I5fRDJKhEwPHh69wmLK9Rfeql0ZW6w5HgBY5fpKZ3dUXHpZCOIKWLAR-WBePmKak-Ckp2NxyG1q9TrsBJ5pz7_W8Wi4k1KgEg4KrIgH8hL7lcMi3UQWRdYltetUBH_0Gg4vzNa62ssqTR0hLS9UKkbOZIjax9xVYu4Le--f79Vw4GWT5Qbev9M90rsMOawUBCV2wrm3FCNPA0GZkrwOrZdtDv7MUMXjo3MGCtqUq57Q4KlMB3cMQIm6qbusB2C_zPkSfBi9weAoSN_5RGms1a3J15n4FSGOTn70FJFc1O-oN0F2pt4O_5Td-P-rxFqTDXgWK0_UruVyRetH679bARxWtKwe3VewwbSjkUN5ZEdb7w9lW9mWnER15gQTt8jfVasfQFgOtuNGD6pxVOlk8-RZNTn-wTqgNIPtMN3FEIFBxuqof-ZHm__oyZ24zvj_0F1t5dqyNGai3ux9V93isv0U7SKInPN0X3R |
| 8.2 | https://08626436372522.weebly.com/ |
| 6.7 | https://ope45795276.pro/abonnements.php |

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
- 1.12.59.180
- 1.13.156.111
- 1.13.79.149
- 1.14.109.184
- 1.14.43.237
- 1.141.32.230
- 1.15.106.58
- 1.15.233.116
- 1.162.233.116
- 1.162.242.67
- 1.179.247.18
- 1.182.193.186
- 1.182.193.66
- 1.183.196.196
- 1.183.196.98
- 1.192.216.175
- 1.194.29.23

### CINS Army (poorly-rated IPs)
- 1.10.142.128
- 1.117.232.51
- 1.12.47.107
- 1.13.245.241
- 1.14.3.170
- 1.15.14.29
- 1.170.195.220
- 1.170.251.10
- 1.189.41.213
- 1.193.63.117
- 1.193.63.121
- 1.198.30.247
- 1.20.163.235
- 1.20.173.47
- 1.20.174.230
- 1.20.175.175
- 1.20.186.3
- 1.204.32.166
- 1.24.16.103
- 1.24.16.111

## News (last ~36h, across outlets)
### The Hacker News
- [Google Fixes Android Video Decoder and IMS Flaws That Could Allow RCE Without User Interaction](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html)
- [HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access](https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html)
- [New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html)
- [Foundational Doesn't Mean Easy: The Security Questions Business Leaders Should Ask About AI](https://thehackernews.com/2026/12/foundational-doesnt-mean-easy-security.html)
- [New TZRat Android Malware Silently Hijacks Phones and Streams Victims' Screens](https://thehackernews.com/2026/12/new-tzrat-android-malware-silently.html)
- [Microsoft Details AI-Assisted ISP Attack That Compromised Three Peer Servers in 13 Minutes](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)
- [WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread](https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html)
- [Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)
- [Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html)

### BleepingComputer
- [Osaic Wealth data breach impacts personal info of 3.3 million people](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)
- [Autonomous AI attack targeted Perplexity to steal cloud credentials](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/)
- [New TZRat Android malware silently livestreams victims’ screens](https://www.bleepingcomputer.com/news/security/new-tzrat-android-malware-silently-livestreams-victims-screens/)
- [AI pentest tool used to breach ISP’s Linux servers, steal customer data](https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/)
- [Foxconn confirms security breach after hackers demand $15 million](https://www.bleepingcomputer.com/news/security/foxconn-confirms-security-breach-after-hackers-demand-15-million/)
- [AI Agents Are Turning the Open Web Into a Checkpoint Web](https://www.bleepingcomputer.com/news/security/ai-agents-are-turning-the-open-web-into-a-checkpoint-web/)
- [pCloud confirms hackers accessed encrypted password vaults](https://www.bleepingcomputer.com/news/security/pcloud-confirms-hackers-accessed-encrypted-password-vaults/)
- [WhatsApp blocks logins on iPhones running older iOS versions](https://www.bleepingcomputer.com/news/security/whatsapp-blocks-logins-on-iphones-running-older-ios-versions/)
- [HPE warns of hardcoded credentials in Networking COP platform](https://www.bleepingcomputer.com/news/security/hpe-warns-admins-of-networking-cop-hardcoded-credentials/)
- [FBI warns of scammers impersonating European venture capitalists](https://www.bleepingcomputer.com/news/security/fbi-warns-us-startups-of-scammers-impersonating-european-venture-capitalists/)
- [Google upgrades Android security and scam protection features](https://www.bleepingcomputer.com/news/google/google-upgrades-android-security-and-scam-protection-features/)
- [Docker Sandboxes bug could leak AI API keys via malicious updates](https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/)
- [Fake 2FA and AI apps on Microsoft Store hide backdoors](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)
- [UK probes suspected AI-powered cyberattack on pensions department](https://www.bleepingcomputer.com/news/security/uk-probes-suspected-ai-powered-cyberattack-on-pensions-department/)
- [Canada says AI-driven attack breached its export permit system](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/)

### Krebs on Security
- [Lawmakers Probe Data Security at ID Verification Firms](https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/)

### Dark Reading
- [Hugging Face Kills 3,500 Pages Pushing Fake Game Cheats](https://www.darkreading.com/cyber-risk/hugging-face-kills-3500-pages-fake-game-cheats)
- [Fast But Noisy CyberStrikeAI-Assisted Attack Hits ISP](https://www.darkreading.com/vulnerabilities-threats/fast-but-noisy-cyberstrikeai-attack-isp)
- [Artex Flaw Turns Websites into Platforms for Attacker Commands](https://www.darkreading.com/vulnerabilities-threats/artex-flaw-turns-websites-platforms-attacker-commands)
- [API Security Weaknesses Trigger Massive Welfare Fraud in South Africa](https://www.darkreading.com/cyberattacks-data-breaches/api-security-weaknesses-massive-welfare-fraud-south-africa)
- [Canada Spots AI Threats to Government Networks](https://www.darkreading.com/cyber-risk/canada-ai-threats-government-networks)
- [ArtexPot Looks to Turn Tables on AI Pen Testing Tool](https://www.darkreading.com/cybersecurity-operations/artexpot-turns-tables-ai-pen-testing-tool)
- [Pro-Iran Adversary Builds Attack Platform to Target US Water Systems](https://www.darkreading.com/threat-intelligence/iran-adversary-attack-us-water-systems)

### SecurityWeek
- [Rival Security Launches With $10 Million and a Pay-for-Results Pricing Model](https://www.securityweek.com/rival-security-launches-with-10-million-and-a-pay-for-results-pricing-model/)
- [Mint Security Emerges From Stealth With $35 Million in Funding](https://www.securityweek.com/mint-security-emerges-from-stealth-with-35-million-in-funding/)
- [2026 CISO Salary Report: Company Size Matters More Than AI](https://www.securityweek.com/2026-ciso-salary-report-company-size-matters-more-than-ai/)
- [Chrome 158 Update Patches 229 Vulnerabilities](https://www.securityweek.com/chrome-158-update-patches-229-vulnerabilities/)
- [Proliance Surgeons, Omni Insurance Data Breaches Each Affect Over 1 Million](https://www.securityweek.com/proliance-surgeons-omni-insurance-data-breaches-each-affect-over-1-million/)
- [Telegram, WhatsApp Urge Users to Immediately Update Older iPhones](https://www.securityweek.com/telegram-whatsapp-urge-users-to-immediately-update-older-iphones/)
- [Canada Confirms Government Data Stolen in Cyberattack as Carney Warns of AI Threat](https://www.securityweek.com/canada-confirms-government-data-stolen-in-cyberattack-as-carney-warns-of-ai-threat/)
- [Federal Agencies Targeted in AI-Assisted Attacks as CISA, FBI Release Guidance](https://www.securityweek.com/federal-agencies-targeted-in-ai-assisted-attacks-as-cisa-fbi-release-guidance/)
- [UK’s Hardest AI Hacking Test Doesn’t Survive Its First Round](https://www.securityweek.com/uks-hardest-ai-hacking-test-doesnt-survive-its-first-round/)
- [Osaic Wealth Data Breach Affects 3.3 Million Individuals](https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/)

### The Record
- [Flock announces major staff reduction amid ongoing backlash](https://therecord.media/flock-safety-cameras-layoffs)
- [NSO Group had ‘full access’ to data collected through spyware, Polish PM says](https://therecord.media/spyware-pegasus-poland-israel)
- [Accenture, Foxconn confirm breaches after ransomware groups claim attacks](https://therecord.media/accenture-foxconn-ransomware-cyber)
- [Feds: AI firms disclosed ‘recent discoveries’ on cryptography; NSA wants quicker switch to quantum resistance](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance)
- [Russian hackers target Kyiv electric utility website amid widespread power outages](https://therecord.media/russia-kyiv-cyberattack-electricity)

### Infosecurity Magazine
- [DevGating PyPI Malware Hides Until it Reaches Developers](https://www.infosecurity-magazine.com/news/devgating-pypi-malware-devs/)
- [Canada Says Export Permit Breach Affected 125,000 Documents](https://www.infosecurity-magazine.com/news/canada-nexcol-breach-125000-docs/)
- [CyberStrikeAI Used to Compromise ISP and Access Customer Data in Minutes](https://www.infosecurity-magazine.com/news/cyberstrikeai-isp-customer-data/)
- [Google Adds New Security Features to Android Advanced Protection](https://www.infosecurity-magazine.com/news/google-updates-android-advanced/)
- [FCA Chief Warns UK Financial Sector Not Ready for Cyber Crisis](https://www.infosecurity-magazine.com/news/fca-dont-wait-crisis-before/)
- [UK Security Agencies Warn of Major Shift in AI’s Offensive Capabilities](https://www.infosecurity-magazine.com/news/uk-security-agencies-warn-shift/)
- [Highest Paid US CISOs Earn Seven Times the Median Salary](https://www.infosecurity-magazine.com/news/us-ciso-salaries-drop/)
- [FBI Launches Countershift to Combat AI Cyber-Attacks Using ARTEX-Like Tools](https://www.infosecurity-magazine.com/news/fbi-countershift-combat-ai/)
- [NVIDIA and Microsoft Develop New AI Risk Controls for Open-Weight Models](https://www.infosecurity-magazine.com/news/nvidia-microsoft-risk-controls-ai/)
- [Canada Detects Suspected AI-Enabled Intrusions in Government Networks](https://www.infosecurity-magazine.com/news/canada-government-ai-enabled/)
- [New TZRat Android Malware Abuses Debugging to Stream Screens](https://www.infosecurity-magazine.com/news/tzrat-android-malware-screen/)

### CyberScoop
- [House Dems foreshadow an aggressive tone on AI, regulation](https://cyberscoop.com/house-democrats-ai-regulation-agentic-hacks-hearing/)
- [NSA urges faster move to quantum-resistant encryption](https://cyberscoop.com/nsa-post-quantum-cryptography-advisory/)
- [AI hacking frameworks are speeding up cyberattacks in every corner of the world](https://cyberscoop.com/cisa-guide-agentic-offensive-frameworks-ai-cyberattacks/)
- [Bipartisan lawmakers press ID verification companies on Nexus breach](https://cyberscoop.com/bipartisan-lawmakers-press-id-verification-companies-on-nexus-breach/)
- [FBI’s Countershift cyber campaign focuses on thwarting attackers’ use of AI tools](https://cyberscoop.com/fbi-countershift-cyber-campaign-artex-ai/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [Perspectives on the Cryptographic Threat Horizon](https://unit42.paloaltonetworks.com/cryptographic-threat-horizon/)
- [Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/)
- [Pushing the Boundaries of PPL: EDR Tampering via PPLhost](https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost/)
- [A Tipping Point: Incident Response and  This Moment in Cybersecurity](https://unit42.paloaltonetworks.com/black-october/)

### Microsoft Security Blog
- [Threat actors use AI-assisted framework to target Linux systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/)
- [Microsoft named a Leader in the first-ever Gartner® Magic Quadrant™ for Integrated Security Operations Center Systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/microsoft-named-a-leader-in-the-first-ever-gartner-magic-quadrant-for-integrated-security-operations-center-systems/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [SSH Bots Are Guessing Passwords for AI Agents' Accounts, (Wed, Dec 2nd)](https://isc.sans.edu/diary/rss/33570)
- [When a "significant" cryptographic weakness is not a critical cyber security issue, (Tue, Dec 1st)](https://isc.sans.edu/diary/rss/33562)
- [ISC Stormcast For Wednesday, December 2nd, 2026 https://isc.sans.edu/podcastdetail/10200, (Wed, Dec 2nd)](https://isc.sans.edu/diary/rss/33566)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

### CrowdStrike Blog
- [How CrowdStrike SafeMind Decision Models Catch Malicious Prompts at Scale](https://www.crowdstrike.com/en-us/blog/crowdstrike-safemind-decision-models-catch-malicious-prompts/)
- [CrowdStrike Secures AI Agents and the AWS Workloads Behind Them](https://www.crowdstrike.com/en-us/blog/crowdstrike-secures-ai-agents-and-aws-workloads/)
- [Inside the Agents of Chaos Challenge: Winners, Insights, and Lessons Learned](https://www.crowdstrike.com/en-us/blog/crowdstrike-agents-of-chaos-challenge-winners-and-findings/)
- [How Session Token Theft Works and How CrowdStrike Stops It](https://www.crowdstrike.com/en-us/blog/how-session-token-theft-works-how-crowdstrike-stops-it/)
- [At AWS re:Invent, CrowdStrike Connects Build to Runtime to Secure the Cloud AI Runs On](https://www.crowdstrike.com/en-us/blog/crowdstrike-connects-build-to-runtime-aws-reinvent/)
- [Securing Employees&rsquo; AI Use Requires a Unified Architecture](https://www.crowdstrike.com/en-us/blog/securing-employees-ai-use-requires-unified-architecture/)
- [CrowdStrike Accelerates the Shift to the Agentic SOC](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-gartner-mq-isoc/)
- [Reprioritizing Automated Leads with CrowdStrike Signal](https://www.crowdstrike.com/en-us/blog/reprioritizing-automated-leads-crowdstrike-signal/)
- [NGINX2Root: Identify and Protect with the CrowdStrike Falcon Platform](https://www.crowdstrike.com/en-us/blog/crowdstrike-helps-protect-against-nginx2root-cve-2026-123007/)
- [Java4Shell (CVE-2026-114938): CrowdStrike Detects Exposure and Post-Exploitation Activity](https://www.crowdstrike.com/en-us/blog/crowdstrike-helps-protect-against-java4shell-cve-2026-114938/)

### FortiGuard Threat Signal
- [ARTEX AI-Driven Supply Chain Attacks](https://fortiguard.fortinet.com/threat-signal-report/6688)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal