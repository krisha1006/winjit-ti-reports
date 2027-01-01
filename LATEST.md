# Winjit Daily TI Digest — 2027-01-01

_Auto-generated. Window: last ~24h. Fetched at 2027-01-01T10:50:17.358840+00:00Z_

**At a glance:** 1 new KEV · 121 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-160777 | Halo Service Solutions | HaloPSA | Halo Service Solutions HaloPSA Authentication Bypass Using an Alternate Path or Channel Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-162635 | 10.0 | 0.9% | A weakness has been identified in Libre Space Foundation upsat-ecss-services up to 616003e52e2ab282054b89c1dfac0b4bd0f96e1b. Impacted is the function power_control_api of the file platform/adcs/power_ |
| CVE-2026-162739 | 10.0 | 3.7% | A vulnerability was found in ICP DAS UA-2200 1.5.6.5/1.5.9.2. Affected by this vulnerability is the function Lan1_SetIpv4StaticIp/Lan2_SetIpv4StaticIp of the file /app/Web/Server/ArmAngstromInstructio |
| CVE-2026-162740 | 10.0 | 3.7% | A vulnerability was determined in ICP DAS UA-5200 1.5.6.5/1.5.8.7. Affected by this issue is the function _GetWebAllLink_ of the file /app/Web/Server/ArmAngstromInstructionSet.js of the component Web  |
| CVE-2026-162960 | 10.0 | n/a | A security vulnerability has been detected in Linksys RE6700 1.2.07.001. Affected is the function systemCommand/pingstart in the library mod_form.so. The manipulation of the argument command/ping_time |
| CVE-2026-162750 | 9.9 | n/a | A security flaw has been discovered in InHand Networks IR302 up to 3.5.119. Affected by this issue is some unknown functionality of the file tcpdump.cgi. Performing a manipulation of the argument ifac |
| CVE-2026-162950 | 9.9 | n/a | A weakness has been identified in Tenda AC15 15.03.05.19. Affected by this vulnerability is the function fromSetWirelessRepeat of the file /goform/WifiExtraSet. This manipulation of the argument wpaps |
| CVE-2022-51038 | 9.8 | 0.8% | Virto Commerce Platform 3.0.0 before 3.216.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge JWT access tokens using a hard-coded signing key. Attackers  |
| CVE-2026-162879 | 9.8 | 0.8% | Magic before 23.5.19 contains a path traversal vulnerability in the unauthenticated download-pdf and download-txt endpoints that allows attackers to read any file under the files/ root via ../ sequenc |
| CVE-2026-162911 | 9.8 | 1.2% | MikoPBX 2021.1.54 before 2026.12.32 contains a dialplan injection vulnerability that allows unauthenticated attackers to inject Asterisk applications by embedding unfiltered SIP call data in ExecIf()  |
| CVE-2026-163464 | 9.8 | n/a | Guaardvark before 3.6.0 contains a missing authentication vulnerability that allows unauthenticated remote attackers to reach POST /api/swarm/launch because auth_guard.py omits it from protected route |
| CVE-2026-163465 | 9.8 | n/a | Guaardvark before 3.7.0 contains a missing authentication vulnerability in plugin control routes of backend/api/plugins_api.py because /api/plugins is absent from the auth_guard protected prefix lists |
| CVE-2026-163473 | 9.8 | n/a | Stormkit before 2026.09.29.1 contains a missing authentication vulnerability in the GET /admin/git/github/callback handler that only validates a JWT state token also issued to anonymous visitors. Unau |
| CVE-2026-163474 | 9.8 | n/a | Stormkit before 2026.09.28.1 contains a missing authentication vulnerability in handlerInboundWebhooks() that allows unauthenticated attackers to trigger deployments by sending unsigned Git provider w |
| CVE-2026-163527 | 9.8 | n/a | MONAI Label 0.1.0 before 0.8.9 contains an insecure default initialization vulnerability that allows unauthenticated attackers to access the server because start_server binds to all interfaces while M |
| CVE-2026-163630 | 9.8 | n/a | imagemagick-webui before 1.1.10 contains an authentication bypass vulnerability that allows unauthenticated attackers to forge login tokens using a default, publicly published jwt_secret value. Attack |
| CVE-2026-163740 | 9.8 | n/a | Dolibarr ERP CRM 8.0.0 through 24.0.4 contains an authentication bypass vulnerability in check_user_password_ldap() that allows unauthenticated attackers to log in by submitting an empty password. Att |
| CVE-2026-163495 | 9.4 | n/a | ComfyUI-Login before 1.0.1 contains an authentication bypass vulnerability in the check_login_status middleware in password.py that skips login checks for paths ending in .js, .css, .css.map or .ico.  |
| CVE-2026-162819 | 9.3 | 0.6% | BaaRai ARTEX 0.7.2 contains a sandbox escape vulnerability that allows remote attackers to execute server-side JavaScript in the panel process by abusing unfiltered shared-browser Playwright MCP tools |
| CVE-2026-162826 | 9.3 | 1.1% | BaaRai ARTEX 0.7.2 contains a remote code execution vulnerability because sandboxCheckBrowserInput inspects only URL arguments and ignores the filename argument of shared-browser MCP tools. A maliciou |
| CVE-2026-162891 | 9.1 | 0.9% | LibreChat before 0.9.0 contains an authentication bypass vulnerability that allows unauthenticated attackers to sign in as other users by supplying unverified provider emails during Discord or OpenID  |
| CVE-2026-162896 | 9.1 | 0.7% | OAuth2 Proxy 7.5.1 before 7.15.5 contains an authentication bypass vulnerability that allows unauthenticated attackers to reach protected resources by exploiting inconsistent skip-auth path interpreta |
| CVE-2026-162952 | 9.1 | n/a | A vulnerability was detected in D-Link DIR-868L 2.03b01/2.05WWB02. This affects the function SetSysEmailSettings of the file /etc/events/SENDMAIL.php of the component HNAP1. Performing a manipulation  |
| CVE-2026-163741 | 9.1 | n/a | OpenGRC before 1.1.0 contains a missing authentication vulnerability in the vendor portal survey access page that allows unauthenticated attackers to overwrite vendor user passwords via the setPasswor |
| CVE-2026-163768 | 9.1 | n/a | WGDashboard 4.3.0 before 4.3.5 contains an improper restriction of excessive authentication attempts vulnerability that allows unauthenticated attackers to take over client accounts by brute-forcing s |
| CVE-2026-162910 | 9.0 | 0.7% | MikoPBX 2026.1.223 before 2026.12.32 contains a stored cross-site scripting vulnerability that allows attackers with SIP extension credentials to inject scripts via the device User-Agent header. When  |
| CVE-2026-162899 | 8.8 | 0.7% | Streama 1.6.0 before 1.11.5 contains an authorization bypass vulnerability in ProfileController that allows authenticated users to modify other users' profiles by supplying arbitrary profile ids. Atta |
| CVE-2027-21410 | 8.8 | 2.8% | CyberPanel before 3.0.9 contains an OS command injection vulnerability in submitWebsiteCreation() that allows authenticated users to execute commands as root via unquoted mailDomain and openBasedir va |
| CVE-2026-162643 | 8.8 | 0.2% | A flaw has been found in DVDFab Passkey 8.0.3.10. The affected element is an unknown function in the library DVDFAB.SYS. This manipulation causes exposed ioctl with insufficient access control. The at |
| CVE-2026-163466 | 8.8 | n/a | Chartbrew before 6.0.1 contains an authorization bypass vulnerability in checkPermissions() of DataRequestRoute.js that allows team owners or admins to access other teams' datasets by supplying an unv |
| CVE-2026-163631 | 8.8 | n/a | imagemagick-webui before 1.1.10 contains an incomplete blocklist in ImageMagickService._validate_raw_token() that allows authenticated users to read and write arbitrary files by using ImageMagick form |
| CVE-2026-163642 | 8.8 | n/a | AnQiCMS before 3.9.2 contains a missing authorization vulnerability in LoginSubWebsite() that allows authenticated administrators to escalate privileges by requesting site login links. Attackers in an |
| CVE-2026-163645 | 8.8 | n/a | Opik TypeScript SDK 2.2.123 before 2.5.13 contains a template injection vulnerability in renderJinja2Template() that allows attackers to resolve inherited prototype members as nunjucks filters. Attack |
| CVE-2026-163680 | 8.8 | n/a | Blood before 0.0.27 contains an incorrect authorization vulnerability in @deriver capability ceiling enforcement that ignores non-stdlib packages in the deriver's transitive execution cone. Attackers  |
| CVE-2026-163684 | 8.8 | n/a | AgentBox before 0.39.0 contains an argument injection vulnerability in the relay's handleGitRpc() function that allows code inside a box to execute host commands via unsanitized git remote values. Att |
| CVE-2026-163694 | 8.8 | n/a | Kilo CLI before 7.4.1 contains a hard-coded credentials vulnerability that allows attackers to authenticate to the background daemon's agent API using the public kilo:kilo HTTP Basic credential on loo |
| CVE-2026-163700 | 8.8 | n/a | LabyMod 4 4.0.0 before 4.4.12 on Windows contains a remote code execution vulnerability that allows malicious Minecraft servers to run code by sending unvalidated OPEN_BROWSER URLs via the Neo protoco |
| CVE-2026-162880 | 8.2 | 0.4% | pullfrog before 0.1.206 contains an improper privilege management vulnerability in the codex harness sandbox that leaves .codex/config.toml writable because it is omitted from read-only binds built by |
| CVE-2026-162887 | 8.2 | 0.8% | Asterisk through 24.0.0 contains an out-of-bounds write vulnerability in iax_parse_ies() of the chan_iax2 driver that allows unauthenticated remote attackers to corrupt memory by sending oversized IAX |
| CVE-2026-162808 | 8.1 | 0.7% | BaaRai ARTEX from 0.5.1 before 0.7.3 contains a rate limit bypass vulnerability that allows remote attackers to brute force the admin password by rotating IPv6 addresses. The loginLimiter.allow functi |
| CVE-2026-162901 | 8.1 | 0.8% | Dolibarr ERP CRM 18.0.0 through 24.0.4 contains an authentication bypass vulnerability in google_oauthcallback.php that reads the id_token email claim without checking it exists. Unauthenticated attac |
| CVE-2026-135913 | 8.1 | n/a | Improper restriction of excessive authentication attempts vulnerability in Talya Bilişim Ticaret ve Sanayi A.Ş. ElektraWeb Otel Yönetim Sistemi allows Authentication Abuse.

This issue affects Elektra |
| CVE-2026-163643 | 8.1 | n/a | AnQiCMS before 3.9.2 contains a path traversal vulnerability in UploadDesignZip() that allows authenticated administrators to write files outside the template directory via an unvalidated package fiel |
| CVE-2026-163490 | 7.8 | n/a | NASA Trick through 25.2.0 contains a stack-based buffer overflow vulnerability in convert_units_spec() that allows attackers to corrupt stack memory via unbounded strcat() calls on unit tokens. Attack |
| CVE-2026-163492 | 7.8 | n/a | pyvcell through 0.5.2 contains an eval injection vulnerability in field_data_refs() in pyvcell/vcml/utils.py that allows attackers to execute Python code via crafted VCML model files. Species mapping  |
| CVE-2026-163494 | 7.8 | n/a | Minari through 0.6.0 contains an unsafe reflection vulnerability in MinariStorage.read() and recover_environment() that passes untrusted env_spec data from metadata.json to gym.make(). Attackers can s |
| CVE-2026-163496 | 7.8 | n/a | pyclibrary before 0.4.3 contains a code injection vulnerability in CParser.eval() that allows attackers to execute Python code by supplying crafted C headers. Attackers can embed malicious expressions |
| CVE-2026-163498 | 7.8 | n/a | sos-julia before 0.20.2 contains a code injection vulnerability in _julia_repr() that allows attackers to execute Julia code by supplying strings with unescaped $, backslash, or quote characters. Atta |
| CVE-2026-163500 | 7.8 | n/a | Rankify through 0.1.4 contains a code execution vulnerability that allows remote attackers to run Python code by abusing hardcoded trust_remote_code=True in model loading. Attackers can publish a mode |
| CVE-2026-163502 | 7.8 | n/a | Janome before 0.6.0 contains an unsafe deserialization vulnerability in CompiledUserDictionary.load_dict() that passes the gunzipped user_entries.data file to pickle.loads(). Attackers can supply a cr |
| CVE-2026-163504 | 7.8 | n/a | sos-bash before 0.21.2 contains an OS command injection vulnerability in get_vars() in src/sos_bash/kernel.py that builds export statements using Python repr() instead of shell quoting. Attackers who  |
| CVE-2026-163506 | 7.8 | n/a | sos-scilab before 0.21.0 contains a code injection vulnerability in _scilab_repr() in src/sos_scilab/kernel.py, which emits Python repr() strings that get_vars() executes as Scilab assignments. Attack |
| CVE-2026-163508 | 7.8 | n/a | sos-matlab before 0.20.5 contains a code injection vulnerability in _Matlab_repr() that emits Python repr() strings into MATLAB or Octave assignments executed by get_vars(). Attackers controlling stri |
| CVE-2026-163510 | 7.8 | n/a | NAP (Nagoya Atomistic-simulation Package) nappy through rev260402 contains an eval injection vulnerability in read_cube() in nappy/io.py that passes atom line fields to eval(). Attackers can supply a  |
| CVE-2026-163514 | 7.8 | n/a | ComPWA TensorWaves before 0.5.2 contains a deserialization of untrusted data vulnerability in YAMLSummary.load_latest_parameters() that parses fit summaries with the unsafe yaml.Loader. Attackers can  |
| CVE-2026-163655 | 7.8 | n/a | jiuwenswarm before 0.2.11 contains an incorrect default permissions vulnerability that allows local users to access the JiuwenBox management socket because _chmod_uds_socket_if_any() applies a default |
| CVE-2026-163738 | 7.8 | n/a | SModelS through 3.3.0 contains an eval injection vulnerability in getParticlesFromSLHA() that passes key and value tokens from SLHA BLOCK QNUMBERS lines to eval(). Attackers can trick users or analysi |
| CVE-2026-130643 | 7.7 | n/a | Missing Authorization vulnerability in Logo Yazılım Sanayi ve Ticaret A.Ş. Logo Pera allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects Logo Pera: before 4.83.10.01. |
| CVE-2026-132120 | 7.7 | n/a | Missing Authorization vulnerability in Logo Yazılım Sanayi ve Ticaret A.Ş. Logo Pera allows Accessing Functionality Not Properly Constrained by ACLs.

This issue affects Logo Pera: before 4.83.10.01. |
| CVE-2026-163686 | 7.7 | n/a | sandboxd 0.1.0 before 0.3.1 contains an improper link resolution vulnerability in v1ListFiles(), v1FileContent() and v1Export() that only validate paths lexically in safeJoin(). Code inside a sandbox  |
| CVE-2026-162821 | 7.5 | 0.5% | BaaRai ARTEX from 0.7.1 before 0.7.3 contains an information disclosure vulnerability that allows credentials to bypass SafeText masking in chat bridge approval messages because masking runs on serial |
| CVE-2026-162554 | 7.5 | 0.9% | A vulnerability has been found in Tenda AC6 15.03.05.16. This vulnerability affects the function formGetDhcpServer of the component httpd. The manipulation of the argument dhcps.start leads to stack-b |
| CVE-2026-162555 | 7.5 | 0.9% | A vulnerability was found in Tenda AC6 15.03.05.16. This issue affects the function formGetSysToolDDNS of the component httpd. The manipulation of the argument adv.ddns1.pwd results in stack-based buf |
| CVE-2026-162556 | 7.5 | 0.5% | A vulnerability was determined in Tenda AC6 15.03.05.16. Impacted is the function formGetPortStatus of the component httpd. This manipulation of the argument wan.ipv6.en causes stack-based buffer over |
| CVE-2026-162875 | 7.5 | 0.4% | OpenSign 2.3.2 through 3.3.3 contains a missing authentication vulnerability in the signPdf Parse cloud function that allows unauthenticated attackers to sign documents as any signer. Attackers knowin |
| CVE-2026-162881 | 7.5 | 0.6% | Dify-Plus before 1.21.1-plus.2 contains an improper authentication vulnerability in DingTalkService.auto_create_user() that allows DingTalk directory members to log in as existing accounts by matching |
| CVE-2026-162883 | 7.5 | 0.7% | ireader media-server through 1.0.0 contains a buffer underwrite vulnerability in rtp_av1_unpack_obu_append() that allows remote RTP senders to modify heap memory before obu.arr. Attackers can send a s |
| CVE-2026-162884 | 7.5 | 0.9% | ireader media-server through 1.0.0 contains an integer underflow in sdt_read() in libmpeg/source/mpeg-sdt.c that allows remote attackers to trigger an out-of-bounds read via a small SDT section_length |
| CVE-2026-154266 | 7.5 | 0.7% | A flaw was found in the rsyslog imdtls input module. When a DTLS peer closed its session, imdtls could keep the session allocated until timeout. Further datagrams for that session could busy-loop the  |
| CVE-2026-139824 | 7.5 | n/a | Use of Hard-coded Credentials vulnerability in Boryaz Kalıp Bilişim A.Ş. BORYAZ Filo SSH Yönetim allows Read Sensitive Constants Within an Executable.

This issue affects BORYAZ Filo SSH Yönetim: from |
| CVE-2026-163457 | 7.5 | n/a | justhtml 3.0.0 before 3.25.0 contains an inefficient algorithmic complexity vulnerability in the default sanitizing parse path in src/justhtml/parser/engine.py. Attackers can submit HTML with many unc |
| CVE-2026-163463 | 7.5 | n/a | Librarr 0.9.0 before 1.4.1 contains a missing authentication vulnerability that allows unauthenticated remote attackers to access OPDS routes because isExempt() exempts every path starting with /opds. |
| CVE-2026-163518 | 7.5 | n/a | BottleCRM 0.47 before 1.69.1 contains an improper case-sensitivity handling vulnerability in UsersListView.post() that matches invitations to existing accounts using case-insensitive email lookups. At |
| CVE-2026-163519 | 7.5 | n/a | BottleCRM 1.3.0 before 1.69.1 contains an inefficient algorithmic complexity vulnerability in readConditionRows() that allows unauthenticated attackers to exhaust frontend CPU via quadratic form parsi |
| CVE-2026-163532 | 7.5 | n/a | MONAI Label 0.5.2 before 0.7.0 contains a missing authentication vulnerability in api_download_dataset() that allows unauthenticated attackers to download datasets via GET /datastore/dataset. Attacker |
| CVE-2026-162937 | 7.5 | n/a | A vulnerability was identified in Tenda AC15 15.03.05.19. This affects the function formGetSysToolDDNS of the file /goform/setcfm of the component httpd. The manipulation of the argument adv.ddns1.pwd |
| CVE-2026-162938 | 7.5 | n/a | A security flaw has been discovered in Tenda AC15 15.03.05.19. This vulnerability affects the function formGetPortStatus of the file /bin/httpd. The manipulation of the argument wan.ipv6.en results in |
| CVE-2026-162939 | 7.5 | n/a | A weakness has been identified in TOTOLINK EX200 5.2.3c.7200_B20190524. This issue affects the function web_getData of the file /cgi-bin/cstecgi.cgi of the component Web Data Handler. This manipulatio |
| CVE-2026-163626 | 7.5 | n/a | JimuBI 2.5.0 before 2.5.6 contains a missing authorization vulnerability that allows unauthenticated attackers to read dashboard definitions via the /drag/page/queryById and /drag/view endpoints. Atta |
| CVE-2026-163641 | 7.5 | n/a | bark-server 2.1.9 before 2.4.2 contains an uncaught exception vulnerability in Push() that allows unauthenticated attackers to crash the server by sending a non-string group value. Attackers can regis |
| CVE-2026-163644 | 7.5 | n/a | AnQiCMS before 3.9.2 contains an authorization bypass vulnerability in ApiGetRetailerInfo() that allows unauthenticated attackers to read user records via the retailer_id parameter. Attackers can iter |
| CVE-2026-163652 | 7.5 | n/a | jiuwenswarm through 0.2.11 contains an improper certificate validation vulnerability in jiuwenbox/docker/Dockerfile that disables TLS verification and RPM signature checks by setting sslverify=false,  |
| CVE-2026-163658 | 7.5 | n/a | aiortc aioquic before 1.11.0 contains an allocation of resources without limits vulnerability in QuicStreamReceiver.handle_frame() that zero-fills gaps before out-of-order CRYPTO and STREAM frame offs |
| CVE-2026-163681 | 7.5 | n/a | Blood before 0.0.27 contains an inefficient algorithmic complexity vulnerability in bproto-generated protobuf decoders for map fields that linearly scan prior entries for each key. Unauthenticated rem |
| CVE-2026-163685 | 7.5 | n/a | bincode-next through 3.2.1 contains a memory allocation with excessive size value vulnerability in the HashMap and HashSet Decode and BorrowDecode implementations in src/features/impl_std.rs. Attacker |
| CVE-2026-163695 | 7.5 | n/a | LabyMod Server API (labymod4-server-api) before 1.0.14 contains a denial of service vulnerability that allows connected clients to exhaust server memory by declaring unchecked collection lengths. Atta |
| CVE-2026-163743 | 7.5 | n/a | RDoc 4.0.0 before 8.2.0 contains a path traversal vulnerability in RDoc::RI::Servlet#asset that allows unauthenticated remote attackers to read files by using backslash traversal segments. Attackers r |
| CVE-2026-163744 | 7.5 | n/a | Needle before 2.9.2 and 3.5.2 contains an uncaught exception in send_request() and StreamDecoder that allows malicious servers to crash clients via inherited property names. Attackers can return Conte |
| CVE-2026-163770 | 7.5 | n/a | fastavro before 1.16.0 contains an allocation of resources without limits vulnerability in read_array() that trusts the 64-bit block count from Avro data. Attackers can supply a few-byte payload with  |
| CVE-2026-162806 | 7.4 | 0.7% | BaaRai ARTEX from 0.7.0 before 0.7.2 contains a symlink-based sandbox escape in ask_operator that allows compromised task workers to read root-owned panel files. Attackers using indirect prompt inject |
| CVE-2026-162838 | 7.4 | 0.8% | BaaRai ARTEX from 0.7.1 before 0.7.3 contains an egress policy bypass in the shared-browser guard that allows prompt-injected agents to reach internal services by using the unblocked browser_evaluate  |
| CVE-2026-162892 | 7.4 | 0.6% | Itsaplan through 2.2.0 contains an improper restriction of excessive authentication attempts vulnerability in packages/auth/src/index.ts that keys sign-in rate limits on the client-supplied X-Forwarde |
| CVE-2026-163044 | 7.4 | n/a | A flaw was found in glib-networking. The macOS OpenSSL TLS backend does not retain User or Admin domain kSecTrustSettingsResultDeny decisions when building the OpenSSL trust store, so a System keychai |
| CVE-2026-162560 | 7.3 | 0.3% | A security vulnerability has been detected in doramart DoraCMS up to 1.1.1. This impacts an unknown function of the file routes/system.js. The manipulation leads to unrestricted upload. The attack may |
| CVE-2026-162639 | 7.3 | 0.4% | A security flaw has been discovered in kylephillips simple-locator 2.0.2/2.0.3/2.0.4. This affects the function taxonomyJoins of the file app/Services/LocationSearch/LocationSearch.php of the componen |
| CVE-2026-162641 | 7.3 | 1.7% | A security vulnerability has been detected in lrnselfreliance WROLPi up to 0.40.0-beta. This issue affects the function run_single_file/take_screenshot/extract_readability of the file docker/archive/m |
| CVE-2026-162752 | 7.3 | n/a | A security vulnerability has been detected in RT-Thread-packages netutils 1.2.0/1.3.0/1.3.1/1.3.2/1.3.3. This vulnerability affects the function tftp_server_request_handle of the file tftp/tftp_server |
| CVE-2026-162755 | 7.3 | n/a | A vulnerability has been found in HollySys Intelligent Integrated Management and Control Platform up to 3.2.4. The affected element is an unknown function of the component BasicAuth. Such manipulation |
| CVE-2026-162757 | 7.3 | n/a | A vulnerability was determined in madong-code madong-admin up to 5.1.6. This affects the function validatePassword of the file app/service/admin/system/admin/AdminService.php of the component Admin AP |
| CVE-2026-162759 | 7.3 | n/a | A security vulnerability has been detected in v-hemanth Payroll Management System 1.0. Affected by this issue is some unknown functionality of the file loginpage.php. Such manipulation of the argument |
| CVE-2026-162764 | 7.3 | n/a | A vulnerability was determined in Dataelement Bisheng 2.6.0/2.6.0-fix/2.6.0-fix2/2.6.0-fix3. The affected element is an unknown function of the file docker/bisheng/config/config.yaml of the component  |
| CVE-2026-162766 | 7.3 | n/a | A security flaw has been discovered in Dataelement BiSheng 2.6.0-fix2. This affects the function UserDao.get_user of the file src/backend/bisheng/open_endpoints/domain/utils.py of the component API Ro |
| CVE-2026-162941 | 7.3 | n/a | A vulnerability was detected in macrozheng mall up to dcaa93b3150352e5044708d7211b5bed0af4509f. The affected element is the function getPayloadFromToken of the file JwtTokenUtil.java of the component  |
| CVE-2026-163647 | 7.3 | n/a | Cloud Commander before 20.0.5 contains a stored cross-site scripting vulnerability in getMediaElement() that renders audio or video file names and paths into innerHTML without escaping. Attackers who  |
| CVE-2026-163648 | 7.3 | n/a | Cloud Commander before 20.0.5 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML through unescaped file names passed to smalltalk dialogs in client/dom/dialog.js |
| CVE-2026-162945 | 7.3 | n/a | A vulnerability was determined in D-Link DIR-868L 2.05WWB02. Affected is an unknown function of the component HNAP1 SOAP Handler. This manipulation causes authentication bypass by capture-replay. The  |
| CVE-2026-162946 | 7.3 | n/a | A vulnerability was identified in radzevich ffmpeg_mcp up to 461f97a1bca52f5c0805e3ca5df7ddb0e3d5dc2a. Affected by this vulnerability is the function run_ffmpeg_command of the file main.py of the comp |
| CVE-2026-162947 | 7.3 | n/a | A security flaw has been discovered in SourceCodester Patients Waiting Area Queue Management System 1.0. Affected by this issue is some unknown functionality of the file pqms/php/api_register_staff.ph |
| CVE-2026-162948 | 7.3 | n/a | A weakness has been identified in SourceCodester Patients Waiting Area Queue Management System 1.0. This affects the function verifyJWT of the file pqms/php/api_token_manager.php of the component JWT  |
| CVE-2026-162953 | 7.3 | n/a | A flaw has been found in code-projects Concert Management System 1.0. This vulnerability affects unknown code of the file login_check.php. Executing a manipulation of the argument id/password can lead |
| CVE-2026-162954 | 7.3 | n/a | A vulnerability has been found in code-projects Concert Management System 1.0. This issue affects some unknown processing of the file managerhome.php of the component Staff Manager Interface. The mani |
| CVE-2026-162955 | 7.3 | n/a | A vulnerability was found in code-projects Concert Management System 1.0. Impacted is an unknown function of the file viewvendor.php. The manipulation of the argument vendorid results in sql injection |
| CVE-2026-162958 | 7.3 | n/a | A security flaw has been discovered in SourceCodester Employee Payslip Generator 1.2.0. This affects the function update_settings_info of the file classes/SystemSettings.php. Performing a manipulation |
| CVE-2026-162959 | 7.3 | n/a | A weakness has been identified in SourceCodester School Management System 1.0. This impacts an unknown function of the file /reportico-4.6/projects/admin/config.php of the component Reportico. Executi |
| CVE-2026-163528 | 7.2 | n/a | InnoShop before 1.0.3 contains a path traversal vulnerability in MediaService::moveDirectory() that allows authenticated panel users with media permission to move arbitrary directories by supplying un |
| CVE-2026-162873 | 7.1 | 0.3% | DRYTRIX TimeTracker 4.0.0 before 5.25.1 contains a missing authorization vulnerability in /api/v1/inventory endpoints that accept project scopes instead of inventory permissions. Authenticated users l |
| CVE-2026-163629 | 7.1 | n/a | Gameyfin 2.7.0 before 2.8.3 contains an improper authentication vulnerability in SSO account linking that allows authenticated low-privileged users to gain administrator rights by renaming their accou |
| CVE-2026-163637 | 7.1 | n/a | Warracker before 1.1.0 contains a missing authorization vulnerability in user_can_link_paperless_document() that allows authenticated users to claim unowned Paperless-ngx documents when paperless_stri |
| CVE-2026-163656 | 7.1 | n/a | SiYuan through 3.9.1 contains a stored cross-site scripting vulnerability that allows attackers to inject script by embedding unescaped image addresses or document paths in kernel notifications. Attac |
| CVE-2026-163657 | 7.1 | n/a | SiYuan through 3.9.1 contains a stored cross-site scripting vulnerability in importSY0() that preserves data-type, data-content and data-node-id attributes on non-query elements during document import |
| CVE-2026-163735 | 7.1 | n/a | Krayin CRM before 2.2.9 contains an authorization bypass vulnerability in QuoteRepository::update() and LeadRepository::update() that fails to verify line item ownership. Authenticated users with quot |
| CVE-2026-163742 | 7.1 | n/a | MaxKB 2.0.0 through 2.10.11-lts and 3.0.0 before 3.1.0 contains an authorization bypass vulnerability that allows authenticated users to delete other users' files by supplying a controlled meta.source |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-2g44-wwcc-8h6f | CVE-2027-26669 | medium | Missing Authorization vulnerability in Creator LMS Creator LMS creatorlms allows Exploiting... |
| GHSA-jj9x-m2mw-cxjj | CVE-2027-26667 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-3qjv-534g-275j | CVE-2027-26665 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-gcm7-qrrg-rjch | CVE-2027-26666 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-7248-29gq-w7gr | CVE-2027-26668 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-rx2r-x5xv-q7vf | CVE-2027-26671 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-5258-2j6g-4vvp | CVE-2026-160018 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-vjvg-h8f5-2879 | CVE-2026-61914 | low | An issue was discovered in Cyrus IMAP before 3.12.5. There is a CalendarEvent/set ACL bypass. An... |
| GHSA-pxxw-p52j-hq2p | CVE-2026-158615 | high | In HAProxy 3.2.5 before 3.2.30, 3.3 before 3.3.21, 3.4 before 3.4.11, and 3.5 before 3.5.2, when... |
| GHSA-qpfm-c3fq-pj9r | CVE-2026-156884 | critical | Pexip Infinity before 41.3, plus 42.0 and 42.1, is affected by improper input validation that... |
| GHSA-ffm5-372g-c9jv | CVE-2026-138584 | high | Pexip Infinity before 42.2 is affected by improper input validation that allows a remote attacker... |
| GHSA-q2fr-f7g3-mrvf | CVE-2026-111860 | medium | Directory traversal in the Sieve script storage of Cyrus IMAP 3.6.0 through 3.12.4 allows an... |
| GHSA-2xjf-92jw-2fww | CVE-2026-111859 | low | The JMAP Mailbox/set shareWith handler in Cyrus IMAP 3.2.0 through 3.12.4 allows an authenticated... |
| GHSA-6vp5-p2w5-2wx8 | CVE-2026-111857 | high | A stack-based buffer overflow in message_guid_decode in Cyrus IMAP 3.0.0 through 3.12.4 allows an... |
| GHSA-6f3h-c956-j3fh | CVE-2027-26554 | medium | PyScada through 0.8.3 contains a missing authorization vulnerability in form_read_all_task that... |
| GHSA-qm6h-v67c-54vg | CVE-2026-163788 | medium | WinNc through 11.7.0.0 on Windows contains a protection mechanism failure that fails to propagate... |
| GHSA-mw67-32j6-jchp | CVE-2026-163789 | medium | Sigma File Manager 2.0.0-beta.3 before 2.4.0 on Windows contains a protection mechanism failure... |
| GHSA-97gj-w26v-6wp5 | CVE-2026-163790 | medium | Unreal Commander before 4.21 build 1761 on Windows contains a protection mechanism failure that... |
| GHSA-46mx-2m8p-v836 | CVE-2026-163785 | medium | Altap Salamander (Open Salamander) through 4.0 on Windows contains a protection mechanism failure... |
| GHSA-5mgv-jm43-v58j | CVE-2026-163786 | medium | Power Software WinArchiver through 6.3.0.0 on Windows contains a protection mechanism failure... |
| GHSA-qvvx-2g2w-8m3g | CVE-2026-163781 | medium | muCommander through 1.6.2-1 on Windows contains a protection mechanism failure that drops Mark-of... |
| GHSA-w532-mp58-rw7g | CVE-2026-163780 | medium | Multi Commander through 16.6.0.3245 contains a protection mechanism failure that omits the Zone... |
| GHSA-m52j-89xp-g4qq | CVE-2026-163779 | medium | Ouch through 0.8.3 on Windows contains a protection mechanism failure that allows attackers to... |
| GHSA-rqj6-653w-7qg9 | CVE-2026-163784 | medium | Double Commander before 1.2.13 on Windows contains a protection mechanism failure that drops the... |
| GHSA-6q99-gmhv-f9j6 | CVE-2026-163787 | medium | fman through 1.7.5 on Windows contains a protection mechanism failure that fails to propagate the... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Carter Ledyard & Milburn | Paradox | US | 2027-01-01T01:28:51.663354+00:00 |
| Carrington Colleges Group | osiris | US | 2027-01-01T04:39:12.781774+00:00 |
| Yingli Green Energy Spain, S.L.U | osiris | ES | 2027-01-01T03:10:10.460849+00:00 |
| Volvo Car Retail Solutions (TACDIS) | Wasp | SE | 2027-01-01T00:31:36.837402+00:00 |
| Cabrini Health | Wasp | AU | 2027-01-01T00:31:02.690576+00:00 |
| freshedgefood | iah6477 | US | 2026-12-31T20:57:26.989197+00:00 |
| medsimple.com | Kodot | BR | 2026-12-31T16:53:41.490085+00:00 |
| WorkWell | Spirals |  | 2026-12-31T13:03:16.513362+00:00 |
| profileproducts.com.au | m3rx | AU | 2026-12-31T12:39:01.645962+00:00 |
| tdk.com | BrainCipher | JP | 2026-12-31T08:21:19.602610+00:00 |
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
| 85.217.140.36 | 10 |
| 167.94.146.53 | 10 |
| 2.57.121.112 | 9 |
| 64.62.197.77 | 9 |
| 64.62.197.137 | 9 |
| 85.217.140.51 | 9 |
| 85.217.149.0 | 9 |
| 85.217.149.41 | 9 |
| 85.217.149.61 | 9 |
| 103.26.136.3 | 9 |
| 167.94.146.49 | 9 |
| 167.94.146.58 | 9 |
| 167.94.146.59 | 9 |
| 193.47.62.149 | 9 |
| 193.47.62.152 | 9 |
| 3.129.187.38 | 8 |
| 31.14.32.4 | 8 |
| 35.210.57.153 | 8 |
| 46.151.178.14 | 8 |
| 64.62.197.92 | 8 |

### OpenPhish (live phishing URLs)
- https://abcde29y-10.shanipolk544309gwmvmno8.workers.dev/
- https://sup-robertgaulin359.pages.dev/help/contact/548261251820442
- https://airbnb-buupu.vercel.app/
- https://jus-sup-21399932.pages.dev/help/contact/172300384445479
- https://customer-sp-bikashdaoust.pages.dev/help/contact/572434616244948
- https://customer-sp-bikashdaoust.pages.dev/help/contact/483743294863755
- https://customer-sp-bikashdaoust.pages.dev/help/contact/144538250237093
- https://customer-sp-cosenzatequila.pages.dev/appeals/submit-appeal-form/return/appeals/submit-appeal-form/return/
- http://www.snap-plus-offre.fr/
- https://www.roblox.com.pt/games/17625359962/RIVALS?privateServerLinkCode=14070169127911708003952536742983
- https://belnor-vantix-biz-horvex-dralik-fdp1912.pages.dev/form_submit_appealappeals/submit-appeal-form/appeals/submit-appeal-form/return/
- https://free-fire.h-u.web.id/
- https://osc.fie.biz.id/
- https://netflix-2.vercel.app/
- https://jamieppauleyn.pages.dev/fbuwj-att-playoff-playlist-live-2025-nuiut/
- https://miraxo-meta-ventir-business-28126.pages.dev/appeals/submit-appeal-form/return/appeals/submit-appeal-form/return/
- http://mbusiness-service.mfbid.com/page/user=desktop/
- http://blainebrasseur-cubuvia.pages.dev/2606:4700:310c::ac42:2f05appeals/appeals/appeals/submit-appeal-form/return/
- http://blainebrasseur-cubuvia.pages.dev/2606:4700:310c::ac42:2f05appealsappeals/submit-appeal-form/return/
- http://blainebrasseur-cubuvia.pages.dev/2606:4700:310c::ac42:2f05appeals/appeals/submit-appeal-form/appeals/submit-appeal-form/return/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6.2 | https://fengshuimirror.com/ |
| 8.1 | https://site-ffoy5i65m.godaddysites.com/ |
| 7 | https://gogin.essb888.com/spootu120361333.ct3znJiSfhnhmxn0tP5Xk-2FLsUc15GKDMUoR5RZ6oG8Y3GM7lmWH-2BizEa7H1X |
| 6.4 | https://hispeedmail00.flazio.com/ |
| 8.1 | https://allegrolokalne.80a58208d44f1782407e2a4521629661.xyz/ |
| 6.6 | https://phngh.com |
| 8 | https://allegro.80a58208d44f1782407e2a4521629661.xyz/ |
| 7.8 | https://kyokai.ccwu.cc/main.html |
| 8.3 | https://spectrumusermailboxreport.vercel.app/ |
| 8.1 | https://allegrolokalnie.80a58208d44f1782407e2a4521629661.xyz/ |
| 7.8 | https://tetherswap20.vercel.app/ |
| 8.3 | https://sobootelstwebmaiaisyncc.framer.wiki/ |
| 8.1 | https://allegrolokainie.80a58208d44f1782407e2a4521629661.xyz/ |
| 6.6 | https://wuhenjf.com |
| 9.1 | https://flixify-silk.vercel.app/login |
| 6.8 | https://allegro-lokalnie.80a58208d44f1782407e2a4521629661.xyz/ |
| 5.8 | https://wuhanyuhua.com/ |
| 6.6 | https://idruc.com |
| 6.6 | https://wulianxj.com |
| 6 | https://ylxlp.com/ |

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
- 1.14.190.31
- 1.15.100.114
- 1.15.149.217
- 1.15.179.199
- 1.15.86.179
- 1.15.97.181
- 1.162.202.173
- 1.174.8.158
- 1.179.247.18
- 1.187.218.68
- 1.194.219.250
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.221.195.174
- 1.222.42.237

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.14.3.170
- 1.15.14.29
- 1.170.212.186
- 1.192.129.106
- 1.192.216.192
- 1.193.63.202
- 1.193.63.36
- 1.20.151.114
- 1.203.77.140
- 1.208.108.242
- 1.221.38.205
- 1.221.65.174
- 1.24.16.10
- 1.24.16.101
- 1.24.16.103
- 1.24.16.110
- 1.24.16.12
- 1.24.16.122
- 1.24.16.124

## News (last ~36h, across outlets)
### The Hacker News
- [Anthropic Admits Sharing Claude Chat Titles With Fraud Detection Firm for 2.5 Years](https://thehackernews.com/2027/01/anthropic-admits-sharing-claude-chat.html)
- [Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html)
- [Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens](https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html)
- [CISA Orders Federal Agencies to Patch HaloPSA by January 3 Amid Active Exploitation](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)
- [ThreatsDay: FBI Data Breach, Record OpenSSH Fixes, AI-Run Ransomware and 17 More Stories](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)
- [ZeroTier Discloses Breach Linked to Suspected Zero-Day, Urges Users to Recreate Networks](https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html)
- [GitHub Rushes to Fix Flaw That Could Compromise CI/CD Workflows, Temporarily Disrupting Actions](https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html)
- [Anthropic Also Faced Cyberattack Similar to One That Led to Google’s Gemini 4 Code Theft](https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html)
- [CISA Flags 8 Actively Exploited Flaws in Trellix HX, VMware vCenter, and PaperCut](https://thehackernews.com/2026/12/cisa-flags-8-actively-exploited-flaws.html)
- [Google Rolls Out Post-Quantum TLS Protection for Supported Android 12 and Newer Devices](https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html)
- [NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries](https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html)
- [Zoho Confirms Hackers Stole Customer Data After Compromising Two Employee Accounts](https://thehackernews.com/2026/12/zoho-confirms-hackers-stole-customer.html)
- [AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure](https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html)

### BleepingComputer
- [Virginia declares state of emergency over escalating AI cyberattacks](https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/)
- [Anthropic confirms failed cyberattacks amid Google AI breach](https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/)
- [Vail Resorts data breach exposed personal info of 8.9 million guests](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/)
- [Zoho confirms data breach after hackers compromise employee accounts](https://www.bleepingcomputer.com/news/security/zoho-confirms-data-breach-after-hackers-compromise-employee-accounts/)
- [New Vim flaw allows Linux, macOS command execution when opening files](https://www.bleepingcomputer.com/news/security/vim-flaw-lets-a-crafted-text-file-run-commands-when-opened/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Your Quote-to-Cash System Is the Worst Place to Learn Agentic AI Security](https://www.darkreading.com/cybersecurity-operations/quote-to-cash-system-worst-place-learn-agentic-ai-security)
- [The Good News: Cybersecurity's Bright Spots in 2026](https://www.darkreading.com/cybersecurity-operations/good-news-cybersecurity-bright-spots-2026)
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
- [In Other News: Anthropic Foils Cyberattacks, $100K Starlink Hack, Linux Backdoor](https://www.securityweek.com/in-other-news-anthropic-foils-cyberattacks-100k-starlink-hack-linux-backdoor/)
- [Third VMware vCenter Flaw Flagged as Exploited in Two Months](https://www.securityweek.com/third-vmware-vcenter-flaw-flagged-as-exploited-in-two-months/)
- [Zoho Customer Data Exfiltrated in Social Engineering Attack](https://www.securityweek.com/zoho-customer-data-exfiltrated-in-social-engineering-attack/)
- [US Government Names Crypto Algorithms at Risk From AI Discoveries](https://www.securityweek.com/us-government-names-crypto-algorithms-at-risk-from-ai-discoveries/)

### The Record
- [Italian luxury brand Brunello Cucinelli confirms data theft, ransom demand](https://therecord.media/brunello-cucinelli-confirms-data-breach-ransom)
- [France pulls the plug on state websites amid ‘unprecedented’ hacks](https://therecord.media/france-cyberattacks-website-offline)
- [Spanish soccer federation hit by cyberattack ahead of winter transfer window](https://therecord.media/spain-football-rfef-cyberattack)
- [European banks shut off online services as cyberattacks surge](https://therecord.media/european-banks-shut-online-services-amid-ai-fears)

### Infosecurity Magazine
_No new items / feed unavailable this run._

### CyberScoop
- [First-known exploit chain against Apple’s iOS 27 has some unusual features](https://cyberscoop.com/d0wnp0ur-ios-27-safari-exploit-kit-active-attacks-iverify/)
- [How to decide what to patch in a same-day exploitation era](https://cyberscoop.com/how-to-prioritize-vulnerability-patching-same-day-exploitation-2027/)
- [The velocity gap: AI’s cybersecurity risk is hiding in plain sight](https://cyberscoop.com/ai-velocity-gap-legacy-tech-post-quantum-cryptography-cisco-op-ed/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [Smart Contracts, Smarter Malware: Unmasking On-Chain Command-and-Control Campaigns](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)

### Microsoft Security Blog
- [Changing the economics of agentic cybersecurity with MAI Cyber 2 Flash](https://www.microsoft.com/en-us/security/blog/2026/12/31/changing-the-economics-of-agentic-cybersecurity-with-mai-cyber-2-flash/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [SANS Wouldn't Fire Me, So I Fired Myself, (Thu, Dec 31st)](https://isc.sans.edu/diary/rss/33664)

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