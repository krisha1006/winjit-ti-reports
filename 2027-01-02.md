# Winjit Daily TI Digest — 2027-01-02

_Auto-generated. Window: last ~24h. Fetched at 2027-01-02T10:02:46.981433+00:00Z_

**At a glance:** 0 new KEV · 72 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-163802 | 10.0 | n/a | A vulnerability has been found in D-Link DCS-932L 1.14.04. This impacts the function websKernalParameter of the file /bin/alphapd. Such manipulation of the argument Currenttime leads to os command inj |
| CVE-2026-163799 | 9.9 | n/a | A security vulnerability has been detected in D-Link DAP-1360 6.08b01/6.15E.UB01. The affected element is the function UPGCGI_WebShell of the file /cgi-bin/webupg. The manipulation of the argument cmd |
| CVE-2026-163814 | 9.9 | n/a | A weakness has been identified in TRENDnet TEW-752DRU 1.03B01. Affected by this issue is some unknown functionality of the file /htdocs/cgibin of the component SEAMA Firmware Upload Handler. Executing |
| CVE-2026-163815 | 9.9 | n/a | A security vulnerability has been detected in TRENDnet TEW-752DRU 1.03B01. This affects an unknown part of the component WAN Handler. The manipulation leads to os command injection. The attack is poss |
| CVE-2026-163817 | 9.9 | n/a | A flaw has been found in TRENDnet TEW-752DRU 1.03B01. This issue affects some unknown processing of the file /htdocs/cgibin. This manipulation causes out-of-bounds write. It is possible to initiate th |
| CVE-2026-163740 | 9.8 | 0.8% | Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass vulnerability in check_user_password_ldap() that allows unauthenticated attackers to log in by submitting an empty password. Att |
| CVE-2026-163905 | 9.8 | n/a | NocoBase before 2.2.59 contains an incorrect authorization vulnerability in the @nocobase/database Repository that allows authenticated users to access unauthorized collections by supplying a targetCo |
| CVE-2027-26730 | 9.8 | n/a | Cozy-Nest through 2.4.4 contains a missing authentication vulnerability in the get_image and delete_image handlers that allows unauthenticated attackers to read and delete arbitrary files via the path |
| CVE-2027-26756 | 9.8 | n/a | Jellyfin-MonWUI-Plugin (JMSFusion) through 3.7.0 contains a missing authentication vulnerability in JMSFusionApiController and SliderAssetsController that allows unauthenticated attackers to change pl |
| CVE-2026-163973 | 9.8 | n/a | Data-Analysis-Agent before 1.7.2 contains an unauthenticated remote code execution vulnerability that allows network attackers to launch stdio MCP servers via POST /api/mcp/servers without credentials |
| CVE-2027-26760 | 9.8 | n/a | drag-drop-content-types-strapi5 before 1.1.1 contains a missing authentication vulnerability that allows unauthenticated attackers to access arbitrary content types via admin routes registered with au |
| CVE-2026-156503 | 9.8 | n/a | The TranslatePress – Translate Multilingual sites with AI Translation plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 3.4.3 via the 'language |
| CVE-2026-163741 | 9.1 | 0.7% | OpenGRC before 1.1.0 contains a missing authentication vulnerability in the vendor portal survey access page that allows unauthenticated attackers to overwrite vendor user passwords via the setPasswor |
| CVE-2026-163768 | 9.1 | 0.9% | WGDashboard 4.3.0 before 4.3.5 contains an improper restriction of excessive authentication attempts vulnerability that allows unauthenticated attackers to take over client accounts by brute-forcing s |
| CVE-2026-163919 | 9.1 | n/a | jmal-cloud-server before 2.16.11 contains a path traversal vulnerability in MultipartUpload that allows attackers holding a folder share link to manipulate files via unvalidated chunked upload identif |
| CVE-2026-163951 | 9.1 | n/a | HomeTube before 2.16.0 contains a path traversal vulnerability in app/main.py that allows unauthenticated remote attackers to control file paths by supplying unvalidated Video name input used as base_ |
| CVE-2026-163975 | 9.1 | n/a | OpenLearnX before 3.0.1 contains an authentication bypass vulnerability in the wallet_login() handler for POST /api/auth/wallet-login because verify_wallet_signature() is a stub returning True. Unauth |
| CVE-2026-163887 | 8.8 | n/a | huggingface_hub 1.9.0 before 1.29.0 contains an insecure deserialization vulnerability in _load_sharded_checkpoint() that allows attackers to bypass safetensors validation using an extension-only shar |
| CVE-2026-163888 | 8.8 | n/a | calibre before 9.22.0 contains an incomplete recipe filter in is_recipe_fmt() that allows authenticated Content server users to execute code by bypassing recipe format checks. Attackers with default w |
| CVE-2027-26739 | 8.8 | n/a | DeskDuet 9.0.0 before 9.1.0 contains an authentication bypass vulnerability in vncd that allows agents with limited tokens to gain full scopes through an unauthenticated loopback health-check listener |
| CVE-2026-163922 | 8.8 | n/a | jmal-cloud-server before 2.16.11 contains an authorization bypass vulnerability in UserServiceImpl.updatePass and resetPass that allows low-privilege users to change any account's password. Attackers  |
| CVE-2026-163923 | 8.8 | n/a | jmal-cloud-server before 2.16.11 contains a mass assignment vulnerability in UserServiceImpl.update that allows authenticated users to modify roles and groups via PUT /api/user/update. Low-privilege u |
| CVE-2026-163935 | 8.8 | n/a | @cloudcmd/fileop before 9.1.3 contains a path traversal vulnerability in socket.io copy, move, remove, pack and extract operations because server/operate.js does not confine resolved paths to the conf |
| CVE-2026-163955 | 8.8 | n/a | Sozoro Bridge before 1.162.2 contains a missing authentication vulnerability in GET /api/gallery that allows network peers to retrieve stored gallery entries, including symlinked files. Attackers cont |
| CVE-2026-163890 | 8.1 | n/a | PGYER CodeFever before commit a698d5a contains an incorrect authorization vulnerability that allows disabled users to retain access because u_status is checked only at web login. Disabled users can re |
| CVE-2027-26732 | 8.1 | n/a | DVC through 3.68.0 contains an improper link resolution vulnerability in the Output.is_in_repo check that allows attackers to write files outside the workspace by committing symlinked directories. Att |
| CVE-2026-163924 | 8.1 | n/a | jmal-cloud-server before 2.16.11 contains an authorization bypass vulnerability in OssController presign endpoints that lack permission annotations and ownership checks on objectName. Authenticated at |
| CVE-2026-163930 | 8.1 | n/a | Coderaiser restafary before 13.1.4 contains a path traversal vulnerability in remove() in server/fs/remove.js that fails to validate file names from DELETE request bodies. Attackers with REST API acce |
| CVE-2026-163937 | 8.1 | n/a | Cloud Commander before 19.25.2 contains an improper restriction of excessive authentication attempts vulnerability in server/server.js that allows unauthenticated attackers to bypass login rate limiti |
| CVE-2027-26759 | 8.1 | n/a | AudioBookRequest before 2.0.4 contains a missing authentication vulnerability in the POST /init/hx-init setup endpoint that allows unauthenticated attackers to create root administrators after restart |
| CVE-2026-163904 | 8.0 | n/a | PostGIS before 3.3.11, 3.4.7, 3.5.8, 3.6.5, and 3.7.1 contains a stored sql injection vulnerability in the postgis_topology extension that allows database roles to inject SQL via unescaped topology na |
| CVE-2026-163738 | 7.8 | 0.4% | SModelS through 3.3.0 contains an eval injection vulnerability in getParticlesFromSLHA() that passes key and value tokens from SLHA BLOCK QNUMBERS lines to eval(). Attackers can trick users or analysi |
| CVE-2027-26734 | 7.8 | n/a | BEIR through 2.2.0 contains an insecure deserialization vulnerability in pickle_load() that passes caller-supplied files to pickle.load() without integrity checks or a restricted unpickler. Attackers  |
| CVE-2027-26735 | 7.8 | n/a | Sniffles 2.0.1 through 2.8.1 contains an insecure deserialization vulnerability in SNFileBase.unserialize_block() that passes .snf block data to pickle.loads() without a restricted unpickler. Attacker |
| CVE-2027-26736 | 7.8 | n/a | DeepKE through 2.2.7 contains an insecure deserialization vulnerability in load_pkl() within ioUtils.py that calls pickle.load() on caller-supplied paths without a restricted unpickler. Attackers can  |
| CVE-2027-26737 | 7.8 | n/a | GluonCV through 0.10.5.post0 contains an insecure deserialization vulnerability in load_pickle() that passes caller-supplied files to pickle.load() without a restricted unpickler. Attackers can supply |
| CVE-2027-26738 | 7.8 | n/a | Spektral through 1.3.1 contains an insecure deserialization vulnerability in load_binary() that passes dataset files to joblib.load() and pickle.load() without integrity checks. Attackers can supply c |
| CVE-2026-163952 | 7.8 | n/a | Sozoro Bridge before 1.163.1 contains a command execution vulnerability that allows attackers to run shell commands via repository-defined .gtrconfig postCreate and preRemove hooks. Attackers can plan |
| CVE-2026-163953 | 7.8 | n/a | Sozoro Bridge 1.58.0 before 1.163.1 contains a missing authentication vulnerability in ManagedCodexAppServer that allows local users to access an unauthenticated loopback codex app-server WebSocket. W |
| CVE-2026-163957 | 7.8 | n/a | rumdl 0.1.12 before 0.5.0 contains a local command execution vulnerability that allows untrusted repositories to run commands through the code block tools feature. Attackers can define tool commands i |
| CVE-2026-163885 | 7.7 | n/a | Label Studio before 1.23.1 contains a server-side request forgery vulnerability that allows users with projects_change permission to reach internal services by registering ML backend URLs. Attackers c |
| CVE-2026-163920 | 7.7 | n/a | jmal-cloud-server before 2.16.11 contains a server-side request forgery vulnerability in MarkdownServiceImpl.uploadMarkdownLinkImage that fetches client-supplied URLs without restricting internal dest |
| CVE-2026-163960 | 7.7 | n/a | MonitoRSS through 7.5.3 and 8.0.0-rc.1 before 8.0.0-rc.2 contains a server-side request forgery vulnerability in findOrFetchFeedArticles() external property handling, which fetches article links witho |
| CVE-2026-163743 | 7.5 | 0.9% | RDoc 4.0.0 before 8.2.0 contains a path traversal vulnerability in RDoc::RI::Servlet#asset that allows unauthenticated remote attackers to read files by using backslash traversal segments. Attackers r |
| CVE-2026-163744 | 7.5 | 0.7% | Needle before 2.9.2 and 3.5.2 contains an uncaught exception in send_request() and StreamDecoder that allows malicious servers to crash clients via inherited property names. Attackers can return Conte |
| CVE-2026-163770 | 7.5 | 0.6% | fastavro before 1.16.0 contains an allocation of resources without limits vulnerability in read_array() that trusts the 64-bit block count from Avro data. Attackers can supply a few-byte payload with  |
| CVE-2026-163880 | 7.5 | n/a | Countly Server before 24.05.53 and 25.03.0 before 25.03.53-LTS contains a prototype pollution vulnerability that allows unauthenticated attackers to pollute Object.prototype by submitting event segmen |
| CVE-2026-163892 | 7.5 | n/a | Aureus ERP before 1.8.1 contains an authorization bypass vulnerability in the AcceptInvitation Livewire component, which lets holders of an earlier invitation claim other pending invitations because t |
| CVE-2026-163899 | 7.5 | n/a | bloodpdf before 1.7.0 contains an inefficient algorithmic complexity vulnerability that allows attackers to exhaust CPU or memory by supplying crafted HTML or CSS for rendering. Attackers can submit a |
| CVE-2026-163906 | 7.5 | n/a | NocoBase before 2.2.57 contains a path traversal vulnerability in the @nocobase/server gateway that allows unauthenticated attackers to read arbitrary files via unvalidated package names under /static |
| CVE-2026-163907 | 7.5 | n/a | HyScribe before 0.2.13 contains an inefficient algorithmic complexity vulnerability in parse_slug_list() that allows unauthenticated remote attackers to exhaust CPU through quadratic duplicate slug re |
| CVE-2027-26731 | 7.5 | n/a | Phpscript-sgh through 1.5.0 contains an unauthenticated sql injection vulnerability in src/admin/transactions-ajax.php, which omits the admin session check and interpolates the member_id POST paramete |
| CVE-2026-163931 | 7.5 | n/a | edward before 16.0.7 contains a path traversal vulnerability in staticFn() in server/index.js that allows remote attackers to read files outside the package directory. Attackers can send raw requests  |
| CVE-2026-163932 | 7.5 | n/a | dword before 16.0.7 contains a path traversal vulnerability in staticFn() in server/index.js that allows remote attackers to read files outside the package directory. Attackers can send raw requests w |
| CVE-2026-163933 | 7.5 | n/a | Deepword before 11.0.4 contains a path traversal vulnerability in staticFn() in server/index.js that allows remote attackers to read files by escaping the package directory. Attackers can send raw req |
| CVE-2026-163934 | 7.5 | n/a | qword before 1.1.26 contains a path traversal vulnerability in staticFn() in server/index.js that fails to confine normalized request paths to the package directory. Attackers who can reach the /qword |
| CVE-2026-163954 | 7.5 | n/a | Sozoro Bridge before 1.163.1 contains an uncaught exception vulnerability that allows unauthenticated attackers to crash the process by sending unparseable request targets or Host headers. Attackers c |
| CVE-2026-163801 | 7.5 | n/a | A flaw has been found in D-Link DAP-1360 6.15E.UB01. This affects an unknown function of the file /cgi-bin/webproc of the component CGI. This manipulation causes stack-based buffer overflow. The attac |
| CVE-2026-163816 | 7.5 | n/a | A vulnerability was detected in TRENDnet TEW-752DRU 1.03B01. This vulnerability affects unknown code of the file /htdocs/cgibin of the component Web Management Backend. The manipulation results in nul |
| CVE-2026-163891 | 7.4 | n/a | PGYER CodeFever before commit a698d5a contains a two-factor authentication bypass vulnerability that allows attackers with a user's password to brute force verification codes. Attackers can send repea |
| CVE-2026-163962 | 7.4 | n/a | TrailSnap before 0.23.1 contains an improper restriction of excessive authentication attempts vulnerability in the password reset flow of package/server/app/api/auth.py that allows unauthenticated att |
| CVE-2026-163938 | 7.3 | n/a | Cloud Commander before 19.25.3 contains a stored cross-site scripting vulnerability in route() in server/route.js that serves files inline without X-Content-Type-Options or attachment headers. Attacke |
| CVE-2026-163792 | 7.3 | n/a | A flaw has been found in yorickchan mcp_youtube_dlp up to cd18f0fa996e7259af351473c1dacb2628830d9b. Affected is the function download_youtube_video/download_youtube_audio of the file main.py. Executin |
| CVE-2026-163961 | 7.3 | n/a | TrailSnap before 0.23.1 contains a missing authentication vulnerability in the /tasks API router that allows unauthenticated attackers to manage background tasks because endpoints lack the get_current |
| CVE-2026-163803 | 7.3 | n/a | A vulnerability was identified in averygan ReClip up to 1d161d15a4fe93d9b3371377f0a421dc3e965b10. Affected by this issue is the function get_info/get_playlist_info/run_download of the file app.py of t |
| CVE-2026-163804 | 7.3 | n/a | A security flaw has been discovered in code-projects Concert Hall 1.0. This affects an unknown part of the file ajax_php/myConcert_Get_Hall_SeatsValue_toDraw.php. The manipulation of the argument serv |
| CVE-2026-163805 | 7.3 | n/a | A weakness has been identified in code-projects Concert Hall 1.0. This vulnerability affects unknown code of the file ajax_php/myConcert_Get_BookedSeats.php. This manipulation of the argument serverEv |
| CVE-2026-163808 | 7.3 | n/a | A flaw has been found in deic-dk user_group_admin up to 528ee7094ae4d70f2c021f72e660c5c9678adf93. The affected element is the function CheckGroup of the file external_collaborator_signup.php. Executin |
| CVE-2026-163811 | 7.3 | n/a | A vulnerability was determined in deic-dk files_sharding up to 11f07802183a28f870d94b0a9d57f55ee8cb8692. This impacts the function checkIP of the file ws/get_session.php of the component ws API Handle |
| CVE-2026-163735 | 7.1 | 0.4% | Krayin CRM before 2.2.9 contains an authorization bypass vulnerability in QuoteRepository::update() and LeadRepository::update() that fails to verify line item ownership. Authenticated users with quot |
| CVE-2026-163742 | 7.1 | 0.5% | MaxKB 2.0.0 through 2.10.11-lts and 3.0.0 before 3.1.0 contains an authorization bypass vulnerability that allows authenticated users to delete other users' files by supplying a controlled meta.source |
| CVE-2026-163999 | 7.1 | n/a | Phase Console before 2.79.0 contains a server-side request forgery vulnerability in the GitHub Enterprise OAuth flow that allows authenticated users to redirect backend requests via an unvalidated hos |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-5g23-5h34-4gxc | CVE-2026-52079 | medium | Cesanta Mongoose before 7.22 has an RX descriptor handling flaw in the RW612 ENET driver.... |
| GHSA-gcjf-f7gv-gxfp | CVE-2026-52076 | high | Cesanta Mongoose before 7.22 has an out-of-bounds write in cyw_spi_tx() in the CYW Wi-Fi SPI... |
| GHSA-jm53-62vx-24cr | CVE-2026-52346 | unknown | An out-of-bounds read vulnerability exists in MikroTik RouterOS before 7.21.4 and 7.22.x before 7... |
| GHSA-6wm6-xhr5-chfc | CVE-2026-52077 | low | Cesanta Mongoose before 7.22 has an out-of-bounds read in cyw_handle_scan_result() when parsing... |
| GHSA-qfc8-fjx5-7882 | CVE-2026-52078 | low | Cesanta Mongoose before 7.22 has a stack-based buffer overflow in the Windows implementation of... |
| GHSA-8vxq-655g-hhmw | CVE-2026-52075 | medium | Cesanta Mongoose before 7.22 silently degrades TLS entropy when the cryptographic RNG is... |
| GHSA-mp7m-m6rr-wc8r | CVE-2026-52073 | low | Cesanta Mongoose before 7.22 uses an attacker-controlled length field from IPCP packets without... |
| GHSA-cgxp-362x-vfj6 | CVE-2026-52071 | medium | Cesanta Mongoose before 7.22 has an out-of-bounds read in mg_tls_verify_cert_signature() when... |
| GHSA-prc8-vhwx-3fr8 | CVE-2026-52070 | low | Cesanta Mongoose before 7.22 has an insufficient minimum length check in rx_ndp_ns() when... |
| GHSA-wrcj-9xpp-pfwf | CVE-2026-52074 | high | Cesanta Mongoose before 7.22 has an out-of-bounds write in cyw_sdio_poll() in the CYW Wi-Fi SDIO... |
| GHSA-cg2w-fr63-2gv2 | CVE-2026-52072 | low | Cesanta Mongoose before 7.22 has insufficient length validation in mg_tls_client_recv_hello() in... |
| GHSA-x4mm-qf8w-xgq2 | CVE-2026-52066 | low | Cesanta Mongoose before 7.22 validates TLS certificate expiration against a hardcoded... |
| GHSA-hq76-rmrh-2vc2 | CVE-2026-52069 | medium | Cesanta Mongoose before 7.22 has an integer overflow in rx_dhcp_client() when converting DHCP... |
| GHSA-v4wm-46fm-q8j3 | CVE-2026-52067 | medium | Cesanta Mongoose before 7.22 has an unsigned integer underflow in DHCP options parsing when the... |
| GHSA-m6r5-7m2j-x8wj | CVE-2026-52064 | medium | Cesanta Mongoose before 7.22 uses sequential DNS transaction IDs for concurrent DNS requests.... |
| GHSA-687v-4p3v-v4xx | CVE-2026-52063 | medium | Cesanta Mongoose before 7.22 has a stack-based buffer overflow in cyw_wifi_connect() and... |
| GHSA-5pf6-f4p8-4xp8 | CVE-2026-52062 | medium | Cesanta Mongoose before 7.22 has an unsigned integer underflow in trim_len() in the builtin TCP... |
| GHSA-c8rx-rjm3-3g2j | CVE-2026-52065 | low | Cesanta Mongoose before 7.22 has an out-of-bounds read in the TLS key_share extension parser in... |
| GHSA-xjrx-pcqx-r6gc | CVE-2026-52059 | low | Cesanta Mongoose before 7.22 has incomplete RSA-PSS signature verification in the builtin TLS... |
| GHSA-9mx3-7w2r-2332 | CVE-2026-52060 | low | Cesanta Mongoose before 7.22 does not check the return value of mg_der_next() when parsing TLS... |
| GHSA-x5j4-94v4-6856 | CVE-2026-52055 | medium | Cesanta Mongoose before 7.22 has an integer overflow in mg_der_parse() when validating DER... |
| GHSA-q98f-jxxx-x63h | CVE-2026-52057 | high | Cesanta Mongoose before 7.22 has unbounded recursion in mg_der_find_oid() in the builtin TLS... |
| GHSA-743q-j6x4-54jr | CVE-2026-52058 | medium | Cesanta Mongoose before 7.22 has an out-of-bounds read in mg_der_to_tlv() when parsing long-form... |
| GHSA-gv4v-g9f2-xgr5 | CVE-2026-52056 | medium | Cesanta Mongoose before 7.22 has an off-by-one out-of-bounds read in skip_chunk() when parsing... |
| GHSA-5826-f6xc-prrj | CVE-2026-52053 | medium | Cesanta Mongoose before 7.22 has an out-of-bounds read in rx_ip6() when parsing IPv6 extension... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| GreenFi | CuckLeaks | US | 2027-01-02T01:51:03.947022+00:00 |
| Clayton Homes | Whitearmor | US | 2027-01-02T03:59:11.126493+00:00 |
| Chartwell Law | Paradox | GB | 2027-01-01T22:55:42.335181+00:00 |
| Sovos | Whitearmor | US | 2027-01-01T23:29:02.290485+00:00 |
| Y.CO (moodboard PII + gated inventory exposure) | h4x0r LAaB | MC | 2027-01-01T22:06:23.567768+00:00 |
| Sanlorenzoyacht.com (Appdealer customer records + Staff) | h4x0r LAaB | IT | 2027-01-01T22:06:03.827693+00:00 |
| rupp.edu.kh | Kodot | KH | 2027-01-01T19:52:55.543911+00:00 |
| *****.gouv.fr | Kodot | FR | 2027-01-01T19:52:41.059933+00:00 |
| RUMP STRAHLANLAGEN GmbH & Co. KG | payload | DE | 2027-01-01T19:13:22.032089+00:00 |
| Springer GmbH | payload | DE | 2027-01-01T19:12:31.312247+00:00 |
| T** | Paradox |  | 2027-01-01T15:30:56.964937+00:00 |
| posteitaliane.it | lockbit5 | IT | 2027-01-01T16:16:21.043981+00:00 |
| elmobadara.com | lockbit5 | EG | 2027-01-01T16:14:22.090117+00:00 |
| tokengroup.com | lockbit5 | CN | 2027-01-01T16:18:17.188670+00:00 |
| islandsmilesdental.com | lockbit5 | US | 2027-01-01T16:20:16.809358+00:00 |
| T*** | Paradox |  | 2027-01-01T10:56:49.189524+00:00 |
| DFD Russell Medical | incransom | US | 2027-01-01T09:31:16.469755+00:00 |
| Carter Ledyard & Milburn | Paradox | US | 2027-01-01T01:28:51.663354+00:00 |
| AXA Sigorta | Wasp | TR | 2027-01-01T18:53:54.759395+00:00 |
| hy***al | Redpipe |  | 2027-01-01T17:32:05.235301+00:00 |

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
| 193.47.62.152 | 10 |
| 66.132.172.196 | 9 |
| 66.132.195.116 | 9 |
| 85.217.149.0 | 9 |
| 85.217.149.30 | 9 |
| 85.217.149.41 | 9 |
| 85.217.149.61 | 9 |
| 167.94.146.50 | 9 |
| 167.94.146.53 | 9 |
| 167.94.146.54 | 9 |
| 167.94.146.58 | 9 |
| 167.94.146.62 | 9 |
| 167.94.146.63 | 9 |
| 193.47.62.153 | 9 |
| 2.57.121.112 | 8 |
| 31.14.32.4 | 8 |
| 35.206.147.18 | 8 |
| 35.210.19.110 | 8 |
| 35.210.22.147 | 8 |

### OpenPhish (live phishing URLs)
- https://s.teaqwg.homes/p/bas-egi/jmencser/
- https://trewzorisoestart.gitbook.io/us
- https://trewzorisoestart.gitbook.io/
- https://www.official-music.online/
- http://roblox.com.pt/communities/722799972079/Salis3D
- https://home-start-ttrezr.gitbook.io/us
- https://home-start-ttrezr.gitbook.io/
- https://treser-bridge-docs.gitbook.io/
- https://impots-gouv-fr-remboursement.winstonbuilds.com/impots/d638e1b4-2c01-4fdc-ac09-d0b344879e30?url=aHR0cHM6Ly9pbXBvdHMtZ291di1mci1yZW1ib3Vyc2VtZW50LndpbnN0b25idWlsZHMuY29tL2ltcG90cy8vY2FjaGUvZDMxY2U4YmUtOGVjMS00YjVjLWE4N2ItYmQzZmM5NDAzMzE2Pw==
- http://lilremzy.github.io/Rps-Obrazec
- https://blainebrasseur-cubuvia.pages.dev/help/contact/558758739662050
- https://blainebrasseur-cubuvia.pages.dev/help/contact/77180514099010
- https://daurmamet1414-gif.github.io/Insta-push/
- https://blainebrasseur-cubuvia.pages.dev/help/contact/710618882344607
- https://blainebrasseur-cubuvia.pages.dev/help/contact/136014444806594
- https://blainebrasseur-cubuvia.pages.dev/help/contact/794737747326666
- https://blainebrasseur-cubuvia.pages.dev/help/contact/366735955513223
- https://help-to-work-5g0.pages.dev/appeals/submit-appeal-form/return/
- https://blainebrasseur-cubuvia.pages.dev/help/contact/427700943431440
- http://www.roblox.com.ss/communities/9544863881/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.6 | https://interface-newdesktop.systeme.io/home |
| 7.6 | https://kyokaikenpo.ccwu.cc/P1.html |
| 4 | https://global-desktoplives.systeme.io/home |
| 7.3 | https://allegrolokalnie.745541fg.top/ |
| 8.2 | http://www.allegrolokalnie.order3194.shop/ |
| 6.7 | https://allegrolokalnie.p1bf95rzerwacjai9.shop/ |
| 8.2 | https://allegro-lokalnie.order28498.shop/ |
| 7 | https://allegrolokainie.order28498.shop/ |
| 6.6 | https://drkjyl.com/ |
| 8.1 | http://www.allegrolokalnie.80a58208d44f1782407e2a4521629661.xyz/ |
| 9.3 | https://allegrolokalnie.pl-oferta9984061.cfd/gainward-rtx-5060-ti-python-iii/y5h5idvy5r83 |
| 8.1 | https://olx.pl-oferta9984061.cfd/geforce-rtx-5070-ti-eagle-oc-ice/hbkf89ewxm5h |
| 8.1 | https://www.allegrolokainie.80a58208d44f1782407e2a4521629661.xyz/ |
| 7.6 | https://hub-ldgercom.systeme.io/en-us |
| 4.8 | https://www.ustaxhistorymuseum.com/ |
| 8.1 | http://www.allegro-lokalnie.80a58208d44f1782407e2a4521629661.xyz/ |
| 5 | https://bangban47.screenconnect.com/Bin/ScreenConnect.ClientSetup.exe |
| 7.2 | https://pub-5a47fc2c76a640f4a905c6a2a7f1fe55.r2.dev/Documentsigned.exe |
| 8.3 | http://allegrolokainie.thatindexblack83.sbs/ |
| 7.5 | http://okta-migration.com/ |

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
- 1.12.55.80
- 1.13.79.144
- 1.14.1.5
- 1.141.42.74
- 1.15.100.114
- 1.15.127.23
- 1.15.135.116
- 1.15.149.217
- 1.15.179.199
- 1.15.236.69
- 1.15.24.14
- 1.15.60.197
- 1.15.97.181
- 1.161.159.22
- 1.162.202.173
- 1.179.247.18
- 1.190.6.215
- 1.194.218.28
- 1.212.225.99

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.14.3.170
- 1.15.14.29
- 1.161.161.122
- 1.170.212.186
- 1.193.63.131
- 1.193.63.202
- 1.193.63.244
- 1.193.63.32
- 1.193.63.36
- 1.20.151.114
- 1.203.77.140
- 1.213.214.233
- 1.221.174.2
- 1.221.38.205
- 1.221.65.174
- 1.24.16.10
- 1.24.16.102
- 1.24.16.103
- 1.24.16.115

## News (last ~36h, across outlets)
### The Hacker News
- [New d0wnp0ur Exploit Kit Targets iOS 27 Users Through Hacked Websites Without User Interaction](https://thehackernews.com/2027/01/new-d0wnp0ur-exploit-kit-targets-ios-27.html)
- [AI-Powered Autonomous Pentesting in 2027: Why Proof of Exploit Beats Vulnerability Count](https://thehackernews.com/2027/01/ai-powered-autonomous-pentesting-in.html)
- [ProjectDiscovery’s Own AI Agents Push Credential-Stealing Code Into Nuclei Templates](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html)
- [Anthropic Admits Sharing Claude Chat Titles With Fraud Detection Firm for 2.5 Years](https://thehackernews.com/2027/01/anthropic-admits-sharing-claude-chat.html)
- [Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html)
- [Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens](https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html)
- [CISA Orders Federal Agencies to Patch HaloPSA by January 3 Amid Active Exploitation](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)
- [ThreatsDay: FBI Data Breach, Record OpenSSH Fixes, AI-Run Ransomware and 17 More Stories](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)

### BleepingComputer
- [New iOS exploit kit "d0wnp0ur" targets iPhones to steal session cookies](https://www.bleepingcomputer.com/news/security/new-ios-exploit-kit-d0wnp0ur-targets-iphones-to-steal-session-cookies/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
_No new items / feed unavailable this run._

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
_No new items / feed unavailable this run._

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
- SANS Internet Storm Center RSS -> malformed/unparseable feed (<unknown>:2:0: syntax error)

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal