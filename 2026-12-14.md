# Winjit Daily TI Digest — 2026-12-14

_Auto-generated. Window: last ~24h. Fetched at 2026-12-14T18:49:36.881182+00:00Z_

**At a glance:** 0 new KEV · 120 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-150454 | 10.0 | 0.7% | A vulnerability has been found in NASA Core Flight System up to 7.0.2-rc2-oss. Affected by this issue is the function TO_LAB_ProcessGroundCommand of the file apps/to_lab/fsw/src/to_lab_dispatch.c. Suc |
| CVE-2026-150458 | 10.0 | 0.9% | A security flaw has been discovered in BlackVue K970X Plus 1.003. Impacted is the function main of the file /res/System/www/blackvue_gps.cgi. The manipulation of the argument del results in stack-base |
| CVE-2026-150795 | 10.0 | 1.0% | A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5204_B20210112/4.1.2cu.5268_B20221104. This affects an unknown function of the file /bin/cste_sub. The manipulation results in stack-based buffer o |
| CVE-2026-151104 | 10.0 | n/a | A security vulnerability has been detected in Fanvil i16S up to 2.12.19. This affects an unknown part of the file /customer/bin/I10V of the component Diagnostic Endpoint. Such manipulation leads to os |
| CVE-2026-151105 | 10.0 | n/a | A vulnerability was detected in Fanvil V64 up to 2.12.17.7/2.12.26.1. This vulnerability affects unknown code of the component XGUI Embedded Web Server. Performing a manipulation results in os command |
| CVE-2026-151106 | 10.0 | n/a | A flaw has been found in BlackVue K970X Plus 1.003. This issue affects the function main of the file /res/System/www/blackvue_log.cgi of the component Boa CGI. Executing a manipulation of the argument |
| CVE-2026-151116 | 10.0 | n/a | A flaw has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this vulnerability is an unknown functionality of the component mini_httpd. Executing a manipulation can lead to out-of-bounds  |
| CVE-2026-151156 | 10.0 | n/a | A security vulnerability has been detected in Ruijie ReyeeOS 2.248. Impacted is an unknown function of the component Easydisc SON EasyDiscovery Discovery Daemon. Such manipulation of the argument netw |
| CVE-2026-150737 | 9.9 | 0.9% | A flaw has been found in Tenda AC8 02.03.01.90_multi. The impacted element is an unknown function of the file /goform/setWifi. Executing a manipulation of the argument wifiSSID can lead to stack-based |
| CVE-2026-150804 | 9.9 | 0.8% | A security flaw has been discovered in open-gsd gsd-core up to 1.24.0. This impacts the function createStateIO of the file src/state-io.cts of the component gsd-mcp-server. The manipulation of the arg |
| CVE-2026-151115 | 9.9 | n/a | A vulnerability was detected in TRENDnet TEW-635BRM 1.00.1C. Affected is the function vi_save of the file setup.cgi. Performing a manipulation of the argument savetopath/outlog_Display results in file |
| CVE-2026-151117 | 9.9 | n/a | A vulnerability has been found in TRENDnet TEW-635BRM up to 20261115. Affected by this issue is the function ping_test/vpn_connect/vpn_drop of the file /usr/sbin/setup.cgi. The manipulation of the arg |
| CVE-2026-151681 | 9.9 | n/a | Source review identified potential unauthorized operator installation in Automation Portal Operator. A tenant-created portal resource can cause a Subscription in openshift-operators or a cluster-scope |
| CVE-2026-151073 | 9.8 | 10.2% | D-Link DIR-820LW rev A1 firmware through 1.01ALB12 contains an os command injection vulnerability in the ncc2 mydlink dispatcher via the api_page parameter. Unauthenticated attackers can send a crafte |
| CVE-2026-151154 | 9.8 | 3.1% | FusionPBX through 5.6.5 contains an OS command injection vulnerability in the inbound fax hangup hook hangup_rx.lua that allows unauthenticated remote attackers to execute commands via a crafted calle |
| CVE-2026-150724 | 9.1 | 3.6% | A vulnerability was determined in D-Link E15 1.20. This vulnerability affects the function nf_handle_time of the file /bin/httpd of the component DHMAPI. This manipulation of the argument NTPServer ca |
| CVE-2026-151066 | 9.1 | 0.8% | D-Link DIR-820L rev B1 firmware 2.02B04 through 2.03B01 contains a path traversal vulnerability in the jjhttpd multipart upload handler serving cfg_op.ccp, fwupgrade.ccp and lang_upgrade.ccp. Unauthen |
| CVE-2026-151682 | 9.1 | n/a | Source review identified potential custom-host authorization bypass in Automation Orchestrator Operator. A tenant-controlled ingress hostname is copied into a Route created with the operator's broader |
| CVE-2026-150457 | 8.8 | 0.9% | A vulnerability was identified in BlackVue DR590X-2CH 1.010. This issue affects some unknown processing of the file /mnt/nand/System/main_app. The manipulation of the argument sta_ssid leads to os com |
| CVE-2026-151059 | 8.8 | 0.8% | SiYuan 3.9.0 before 3.9.1 contains a stored cross-site scripting vulnerability in renderFlashcardV2AnkiTemplate() that allows attackers supplying an Anki deck to execute script. Field content substitu |
| CVE-2026-151063 | 8.8 | 0.3% | SD.Next through 2026-12-01 contains a cross-site request forgery vulnerability that allows a malicious web page to execute Python code because the unauthenticated API lacks Origin checks. Attackers ca |
| CVE-2026-151096 | 8.8 | 0.7% | MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a CRLF injection vulnerability that allows authenticated client accounts to execute operating system commands via unfiltered voicemail d |
| CVE-2026-151097 | 8.8 | 0.6% | MagnusBilling 7 through 7.8.5.9 and 8 through 8.0.0.27 contains a missing authorization vulnerability in the DID Destination module that allows authenticated client accounts to inject Asterisk dialpla |
| CVE-2026-151108 | 8.8 | n/a | A vulnerability was found in MSI Gaming App 6.2.0.98. The affected element is an unknown function in the library WinRing0x64.sys of the component WinRing0 Kernel Driver. The manipulation results in in |
| CVE-2026-150218 | 8.6 | n/a | Nagios XI before 2026R2.1 contains an unauthenticated server-side request forgery vulnerability in the legacy dashlet wrapper where classic-dashlet-wrapper.php accepts a base64-encoded JSON args param |
| CVE-2026-151497 | 8.2 | n/a | WWBN AVideo before 29.10.0 contains an improper authentication vulnerability in plugin/Live/verifyToken.json.php that accepts any publicly rendered getToken() value without binding users_id or purpose |
| CVE-2026-151155 | 8.1 | 0.8% | NASA SBN-Client through v1.0_cfe_6.7 contains a stack-based buffer overflow vulnerability in recv_msg() and ingest_app_message() caused by an unchecked MsgSz header field. Attackers controlling or inj |
| CVE-2026-150223 | 8.1 | n/a | Invoice Ninja 5.12.52 through 5.14.1 contains a password reset poisoning vulnerability that allows unauthenticated attackers to take over user and client portal accounts by manipulating the Host heade |
| CVE-2026-150717 | 7.8 | 0.2% | A security flaw has been discovered in PureVPN up to 7.2.1 on macOS. The impacted element is the function connectWithPaths:withArguments:WithReply: of the component com.purevpn.macapp.HelperTool. The  |
| CVE-2026-151061 | 7.8 | 0.2% | OpenIDEA 0.1.57 before 0.1.58 contains a missing consent vulnerability in the Agent Plugins hub that allows malicious plugin authors to run commands as the user by defining LSP servers. Attackers can  |
| CVE-2026-151185 | 7.8 | 1.1% | Vim 9.2.0839 before 9.2.1346 contains an OS command injection vulnerability in runtime/ftplugin/ps1.vim that allows attackers to run PowerShell code because the :GetHelp keywordprg only escapes ASCII  |
| CVE-2026-101124 | 7.8 | n/a | A flaw was found in StackRox (Red Hat Advanced Cluster Security). The Central Clusters and Collection gRPC services authorize any valid sensor service certificate for sensitive methods, including clus |
| CVE-2026-151109 | 7.8 | n/a | A vulnerability was determined in CXWorld CapFrameX up to 1.9.2. The impacted element is an unknown function in the library WinRing0x64.sys of the component PMC Reader Plugin. This manipulation causes |
| CVE-2026-151237 | 7.8 | n/a | A flaw was found in Evince. The incomplete fix for CVE-2026-46529 quoted attacker-influenced values passed to ev_spawn(), but g_app_info_create_from_commandline() still expands desktop-entry field cod |
| CVE-2026-5763 | 7.8 | n/a | A heap buffer overflow vulnerability was found in QEMU. A time-of-check-time-of-use (TOCTOU) race condition on the virtio-scsi cdb_size configuration field, when an IOThread is configured, allows a gu |
| CVE-2026-151647 | 7.8 | n/a | Game Music Emu (libgme) before 0.6.6 contains a heap-based buffer overflow vulnerability because Vgm_Emu::load_mem_() accepts VGM header PSG clock values without a lower bound. Attackers can supply a  |
| CVE-2026-150761 | 7.6 | 0.3% | SpeexDSP through 1.2.1 contains an integer overflow vulnerability in update_filter() in libspeexdsp/resample.c that allows attackers controlling resampler sample rates to write out of heap bounds. Att |
| CVE-2026-151060 | 7.6 | 0.7% | Higress 2.0.0 before 2.2.8 contains an authentication bypass by spoofing vulnerability in the basic-auth, hmac-auth and oauth Wasm plugins that allows authenticated consumers to impersonate other cons |
| CVE-2026-151424 | 7.6 | n/a | ProcessWire before 3.0.260 contains a stored cross-site scripting vulnerability in ProcessPageAdd::executeNavJSON() that builds Add New bookmark labels from unencoded page titles. Authenticated users  |
| CVE-2026-151067 | 7.5 | 0.7% | pypiserver through 2.4.3 contains an allocation of resources without limits vulnerability in handle_rpc() that allows unauthenticated attackers to exhaust server resources by sending oversized XML-RPC |
| CVE-2026-150725 | 7.5 | 1.4% | A vulnerability was identified in D-Link E15 1.20.01. This issue affects some unknown processing of the file /bin/httpd of the component DHMAPI Login Action. Such manipulation leads to null pointer de |
| CVE-2026-151151 | 7.5 | 0.5% | Dropbear 2026.90 before 2026.95 contains an incorrect permission assignment vulnerability in the scp client sink() function that allows malicious SCP servers to create setuid or setgid files on client |
| CVE-2026-151153 | 7.5 | 0.7% | ImageMagick before 6.9.13-63 and 7.x before 7.1.2-38 contains an infinite loop vulnerability in ReadFITSImage() in coders/fits.c that allows attackers to exhaust CPU via crafted FITS images. Attackers |
| CVE-2026-151174 | 7.5 | 0.6% | Fontkit through 3.0.0 contains an uncontrolled resource allocation vulnerability that allows attackers supplying a font file to exhaust memory by triggering unbounded cmap range expansion. Attackers c |
| CVE-2026-151175 | 7.5 | 0.6% | fontkit through 3.0.0 contains an uncontrolled recursion vulnerability in OTProcessor.applyLookupList() that allows attackers supplying a font file to exhaust CPU or the call stack. Attackers can craf |
| CVE-2026-151176 | 7.5 | 0.6% | fontkit through 3.0.0 contains an uncontrolled recursion vulnerability in CFFGlyph._getPath() that allows attackers to hang the process by supplying crafted CFF or CFF2 fonts. Attackers can make subro |
| CVE-2026-151180 | 7.5 | 0.6% | YurunHttp before 5.1.1 contains a server-side request forgery vulnerability that allows remote attackers to reach non-HTTP targets because parseRedirectLocation() in THandler.php follows redirect Loca |
| CVE-2026-145195 | 7.5 | 0.9% | A flaw was found in GStreamer's RTSP authentication credential parsing. When an RTSP Digest challenge or Authorization header contains no parameters, a NULL parameter array can be returned and later d |
| CVE-2026-150796 | 7.5 | 0.8% | A vulnerability was determined in nfdump up to 1.7.10. This impacts the function Process_ipfix_template_add/Process_ipfix_option_templates of the file src/netflow/ipfix.c of the component IPFIX Parser |
| CVE-2021-48029 | 7.5 | n/a | libcddb through 1.3.2 contains a stack-based buffer overflow in cddb_write_data() where the CDDB_WRITE_APPEND macro advances past a 4096-byte stack buffer without bounds checking. Attackers controllin |
| CVE-2026-151499 | 7.5 | n/a | Parse Server before 9.12.0-alpha.7 contains a denial of service vulnerability that allows unauthenticated attackers to block the Node.js event loop by sending object writes with many keys. Attackers c |
| CVE-2026-151508 | 7.5 | n/a | vLLM 0.17.1 before 0.34.0 contains a denial of service vulnerability in Model Runner V1 (MRV1) because the scheduler pads grammar-rejected speculative draft-token slots with -1 instead of removing the |
| CVE-2026-151515 | 7.5 | n/a | Axios 0.28.0 before 0.35.0 and 1.0.0 before 1.21.0 contains a denial of service vulnerability in formDataToJSON that lets attackers exhaust CPU and memory through large numeric field indices. Attacker |
| CVE-2026-151516 | 7.5 | n/a | Axios 0.27.0 before 0.35.0 and 1.0.0 before 1.21.0 contains an uncontrolled resource consumption vulnerability in the default toFormData visitor and utils.toArray, which trust an unbounded numeric len |
| CVE-2026-151522 | 7.5 | n/a | Axios 0.20.0 before 0.35.0 and 1.0.0 before 1.21.0 contains an uncontrolled recursion vulnerability in utils.merge(), which deep-copies plain-object params during config merging without a depth limit. |
| CVE-2026-151527 | 7.5 | n/a | AzuraCast through 0.24.1 contains a command injection vulnerability that allows users with only Manage Station Media permission to inject Liquidsoap playlist entries by renaming media files to paths c |
| CVE-2026-151531 | 7.5 | n/a | pnpm from 11.5.3 before 11.28.5 contains a verification bypass that lets attackers evade tarball URL binding by wrapping attacker tarballs in variations resolutions within pnpm-lock.yaml. Attackers ca |
| CVE-2026-151643 | 7.5 | n/a | ToolJet before 4.0.11-lts contains an information disclosure vulnerability that allows unauthenticated attackers to retrieve LDAP bind passwords via the public login-configs endpoint. Attackers can qu |
| CVE-2026-150220 | 7.5 | n/a | Pathway versions 0.17.0 through 0.34.0 contain an insecure deserialization vulnerability in its input connectors that unpickles pw.PyObjectWrapper column values without integrity verification. Attacke |
| CVE-2026-151064 | 7.4 | 0.5% | Question2Answer through 1.8.8 contains a weak password recovery vulnerability that allows unauthenticated attackers to take over accounts by reusing the emailcode embedded in mailing unsubscribe links |
| CVE-2026-151181 | 7.4 | 0.3% | YurunHttp before 5.2.0 contains an improper certificate validation vulnerability because HttpRequest::$isVerifyCA defaults to false, disabling TLS verification. Attackers in a man-in-the-middle positi |
| CVE-2026-151184 | 7.4 | 0.3% | YurunHttp before 5.1.1 contains an improper certificate validation vulnerability in the Swoole handler that skips TLS verification for HTTP/2 requests even when isVerifyCA is enabled. SwooleHttp2Conne |
| CVE-2026-150439 | 7.3 | 0.3% | A vulnerability was detected in OutSystems Ultimate PDF up to 15.0.1. Affected is an unknown function of the file /UltimatePDF_Management/Home of the component UltimatePDF_Management. The manipulation |
| CVE-2026-150440 | 7.3 | 0.5% | A flaw has been found in PromtEngineer localGPT-Vision up to f9fa76c55a8b512a2dd3e23e00bb864994acecbe. Affected by this vulnerability is the function chat of the file app.py. This manipulation of the  |
| CVE-2026-150456 | 7.3 | 0.5% | A vulnerability was determined in Microweber up to 2.0.20. This vulnerability affects unknown code. Executing a manipulation can lead to missing authentication. The attack may be performed from remote |
| CVE-2026-150462 | 7.3 | 0.3% | A vulnerability was detected in code-projects Inventory Management System 1.0. This affects an unknown function of the file /php_action/fetchSelectedUser.php. Performing a manipulation of the argument |
| CVE-2026-150618 | 7.3 | 0.3% | A flaw has been found in Jinher OA 1.0. This issue affects some unknown processing of the file /C6/jhsoft.web.workflat/RssModulesMoreList.aspx of the component WorkFlat Module. This manipulation of th |
| CVE-2026-150634 | 7.3 | 0.4% | A vulnerability was determined in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected is an unknown function of the file registerParentProcess.php |
| CVE-2026-150635 | 7.3 | 0.4% | A vulnerability was identified in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this vulnerability is an unknown functionality of the fil |
| CVE-2026-150636 | 7.3 | 0.4% | A security flaw has been discovered in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this issue is some unknown functionality of the file |
| CVE-2026-150637 | 7.3 | 0.4% | A weakness has been identified in PHPGurukul User Management System 1.0. This affects an unknown part of the file /ums-sp/admin/index.php. This manipulation of the argument Username causes sql injecti |
| CVE-2026-150702 | 7.3 | 0.8% | A vulnerability has been found in Dev-syphax LANserve up to 1.0.2. This vulnerability affects the function handleGet/handlePost of the file server/handlers.go. Such manipulation leads to path traversa |
| CVE-2026-150719 | 7.3 | 0.7% | A security vulnerability has been detected in chenfan0 fideo-live-record 1.1.0/2.0.0/2.1.0. This impacts the function startFrpcLocalServer of the file src/main/frpc/index.ts of the component Web Contr |
| CVE-2026-150720 | 7.3 | 0.7% | A vulnerability was detected in BlueBubblesApp bluebubbles-server 1.9.9. Affected is an unknown function of the component HTTP Socket.IO API. Performing a manipulation results in missing authenticatio |
| CVE-2026-150721 | 7.3 | 2.2% | A flaw has been found in BlueBubblesApp bluebubbles-server up to 1.9.9. Affected by this vulnerability is the function getLogs/readLastLines of the file packages/server/src/server/api/http/api/v1/sock |
| CVE-2026-150734 | 7.3 | 0.7% | A weakness has been identified in pinpoint-apm pinpoint up to 4.0.1. This issue affects some unknown processing of the file collector/src/main/resources/application.yml of the component Collector. Thi |
| CVE-2026-150741 | 7.3 | 0.7% | A vulnerability was determined in tinybirdco mcp-tinybird 1.0.0/1.0.1/1.0.2/1.0.3. This affects the function main of the file src/mcp_tinybird/run_sse.py of the component SSE Transport. Executing a ma |
| CVE-2026-150745 | 7.3 | 0.7% | A security vulnerability has been detected in hua1995116 webchat up to 2.2.0. Affected by this issue is some unknown functionality of the file config/jwt.js of the component JWT Authentication. Such m |
| CVE-2026-150746 | 7.3 | 0.4% | A vulnerability was detected in itsourcecode Laundry Management System 1.0. This affects an unknown part of the file /manage_inv.php. Performing a manipulation of the argument ID results in sql inject |
| CVE-2026-150767 | 7.3 | 0.5% | A vulnerability was found in C4illin ConvertX up to 0.20.0. This vulnerability affects unknown code of the file src/services/user.ts. Performing a manipulation results in hard-coded credentials. It is |
| CVE-2026-150768 | 7.3 | 0.4% | A vulnerability was determined in Aklivity Zilla 2.6.0/2.7.1/2.8.4. This issue affects the function enterQualified_name of the file incubator/binding-pgsql/src/main/java/io/aklivity/zilla/runtime/bind |
| CVE-2026-150769 | 7.3 | 0.8% | A vulnerability was identified in samanhappy MCPHub up to 1.3.1. Impacted is the function resolveBetterAuthUser of the file src/services/betterAuthSession.ts of the component Better Auth SSO Session R |
| CVE-2026-150770 | 7.3 | 0.7% | A security flaw has been discovered in EKKOLearnAI ekko-studio up to 0.8.41. The affected element is the function bootstrapDefaultSuperAdmin of the file packages/server/src/modules/studio/repositories |
| CVE-2026-150771 | 7.3 | 0.8% | A weakness has been identified in whiteguo233 OpenBiliClaw up to 0.3.228. The impacted element is the function bilibili_auth_export of the file src/openbiliclaw/api/app.py of the component API. This m |
| CVE-2026-150772 | 7.3 | 0.7% | A security vulnerability has been detected in whiteguo233 OpenBiliClaw up to 0.3.228. This affects the function update_config of the file src/openbiliclaw/api/app.py of the component API. Such manipul |
| CVE-2026-150773 | 7.3 | 0.8% | A vulnerability was detected in oomol-lab open-connector up to 1.9.9. This impacts the function hasValidToken of the file src/server/api/auth.ts of the component Local auth middleware. Performing a ma |
| CVE-2026-150774 | 7.3 | 0.6% | A flaw has been found in the-momentum open-wearables up to 0.10.0. Affected is the function seed_admin of the file backend/app/config.py of the component Backend Admin Account Seeding. Executing a man |
| CVE-2026-150780 | 7.3 | 0.5% | A security flaw has been discovered in yuzutech kroki up to 0.34.0. This issue affects some unknown processing of the file server/src/main/java/io/kroki/server/service/Bytefield.java. Performing a man |
| CVE-2026-150781 | 7.3 | 0.4% | A weakness has been identified in Sakar1601 College-management-system up to 5137e943442677ee08d32b5b329c8794b8eb0631. Impacted is an unknown function of the file Collage_managment_system-master/index. |
| CVE-2026-150783 | 7.3 | 0.4% | A vulnerability was detected in itsourcecode Laundry Management System 1.0. The impacted element is an unknown function of the file /manage_laundry.php. The manipulation of the argument ID results in  |
| CVE-2026-150784 | 7.3 | 0.4% | A flaw has been found in itsourcecode Laundry Management System 1.0. This affects an unknown function of the file manage_receiving.php. This manipulation of the argument ID causes sql injection. Remot |
| CVE-2026-150786 | 7.3 | 0.7% | A vulnerability was found in LyricTian gin-admin 10.0.0/10.0.1/10.0.2. Affected is an unknown function of the file configs/dev/middleware.toml of the component JWT Authentication. Performing a manipul |
| CVE-2026-150787 | 7.3 | 0.4% | A vulnerability was determined in SourceCodester Computer Repair Shop Management System 1.0. Affected by this vulnerability is an unknown functionality of the file admin/user/manage_user.php. Executin |
| CVE-2026-150789 | 7.3 | 0.4% | A security flaw has been discovered in Vicnovais odata-sequelize 2.0.0. This affects the function buildFunctionComparison of the file index.js of the component Function Comparison. The manipulation re |
| CVE-2026-150792 | 7.3 | 0.5% | A vulnerability was detected in zhangbw409 library_manager_system f6c9d9c96bf5d2a32ef741daeaa29d80e6db166b/56514767a5207caf5e04c2cea379dfaa8cb5f00b. Impacted is an unknown function of the file src/mai |
| CVE-2026-150802 | 7.3 | 0.7% | A vulnerability was found in DoltHub dolt up to 2.4.2. The affected element is the function ServeHTTP of the file go/libraries/doltcore/remotesrv/http.go of the component remotesrv. Performing a manip |
| CVE-2026-150805 | 7.3 | 0.7% | A weakness has been identified in linnovate mean up to 5c12e1303c911345f17229ce0b5efbfd3e0a32df. Affected is an unknown function of the file docker-compose.yml of the component Jwt Authentication. Thi |
| CVE-2026-150806 | 7.3 | 0.7% | A security vulnerability has been detected in eddycjy go-gin-example up to 4f5174ca325b37f23edadad7c88d49586816a69c. Affected by this vulnerability is an unknown functionality of the file conf/app.ini |
| CVE-2026-150807 | 7.3 | 0.5% | A flaw has been found in lxf746 any-auto-register up to a6e481eb554b56a9aae6519d10d367c2ae7f9c9a. This affects an unknown part of the file customer_portal_api/app/config.py. Executing a manipulation o |
| CVE-2026-150808 | 7.3 | 0.5% | A vulnerability has been found in hooparam ownphotos 0.1/0.2.0-rc. This vulnerability affects unknown code of the file ownphotos/docker-compose.yml. The manipulation leads to use of hard-coded cryptog |
| CVE-2026-150809 | 7.3 | 0.7% | A vulnerability was determined in Buuntu fastapi-react 1.0.0/1.1.0/1.2.0. Impacted is an unknown function of the file cookiecutter.json of the component Backend JWT Authentication. This manipulation c |
| CVE-2026-150810 | 7.3 | 0.5% | A vulnerability was identified in Naccl NBlog up to b8e537cb27bb6635a0e0ecea0b51fcc327e2e32c. The affected element is an unknown function of the file blog-api/src/main/resources/application-dev.proper |
| CVE-2026-150811 | 7.3 | 0.7% | A security flaw has been discovered in piupuer gin-web 1.2.0/1.2.1/1.2.2/1.2.2-simple/1.2.3. The impacted element is an unknown function of the file conf/config.dev.yml of the component JWT Authentica |
| CVE-2026-150812 | 7.3 | n/a | A weakness has been identified in wassim249 fastapi-langgraph-agent-production-ready-template up to 8acf495ad9c64a7cc8af95e06c0494e486ab91d2. This affects an unknown function of the file docker-compos |
| CVE-2026-150813 | 7.3 | n/a | A security vulnerability has been detected in GrowChief up to 0.3.0. This impacts the function signJWT/verifyJWT of the file docker-compose.yml of the component JWT Authentication. The manipulation le |
| CVE-2026-151114 | 7.3 | n/a | A security vulnerability has been detected in BeikeShop up to 2.0.0.32. This impacts the function verifyAndChangePassword of the file beike/Shop/Services/AccountService.php of the component Password R |
| CVE-2026-151161 | 7.3 | n/a | A vulnerability was determined in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. Affected is the function download_file of the file application/modules/filemanager/controllers/f |
| CVE-2026-151162 | 7.3 | n/a | A vulnerability was identified in lelong182 FileManager up to a7497307d444f795d4f4186b9704c1b73204cb23. Affected by this vulnerability is the function create_folder/rename_folder of the file applicati |
| CVE-2026-151163 | 7.3 | n/a | A security flaw has been discovered in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. Affected by this issue is some unknown functionality of the file admin/login_q |
| CVE-2026-151164 | 7.3 | n/a | A weakness has been identified in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. This affects an unknown part of the file admin/save_user.php. Executing a manipulat |
| CVE-2026-151165 | 7.3 | n/a | A security vulnerability has been detected in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. This vulnerability affects unknown code of the file admin/update_user.p |
| CVE-2026-151166 | 7.3 | n/a | A vulnerability was detected in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. This issue affects some unknown processing of the file admin/add_logs.php. The manipu |
| CVE-2026-151168 | 7.3 | n/a | A vulnerability has been found in 37954679 cak-filemanagement-system up to 5e6433246475e66462e1fea980688de96a049297. The affected element is the function mysqli_query of the file admin/file_delete.php |
| CVE-2026-151172 | 7.3 | n/a | A security flaw has been discovered in oretnom23 php-travel-agency-system up to 4e28b8f84d72420373dd15c3ae32900beb7e0635. Affected is an unknown function of the file admin/new_admin_insert.php. The ma |
| CVE-2026-150763 | 7.1 | 0.3% | ntfy before 2.38.2 contains an incorrect authorization vulnerability in otherAccessCount() that allows authenticated users to reserve topics covered by administrator-defined wildcard access entries co |
| CVE-2026-150765 | 7.1 | 0.4% | changedetection.io before 0.71.3 contains a permissive cross-origin resource sharing vulnerability that allows malicious websites to read application pages through a visitor's browser due to CORS(app) |
| CVE-2026-151149 | 7.1 | 0.2% | pickleDB 1.0 before 1.6.1 contains a link following vulnerability in PickleDB.save() that allows local attackers to overwrite arbitrary files writable by the process using the database. Attackers with |
| CVE-2026-151152 | 7.1 | 0.2% | pypiserver through 2.4.3 contains a cross-site request forgery vulnerability in the update() handler for POST / that allows remote attackers to delete hosted packages. Attackers can lure a user with c |
| CVE-2026-151186 | 7.1 | 0.5% | mcp-memory-service 12.4.0 before 12.11.0 contains an incorrect authorization vulnerability that allows store-scoped write clients to modify memories in ungranted stores via auto_extract. Attackers can |
| CVE-2026-151648 | 7.0 | n/a | Game Music Emu (libgme) before 0.6.6 contains an out-of-bounds write vulnerability because Ay_Emu::apu_addr is never initialized before AY data port writes. Attackers can supply a crafted AY file that |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-wr2q-49hx-qw4q | CVE-2026-76643 | medium | Leantime prior to 3.10.2 contains an authorization bypass vulnerability in the file download... |
| GHSA-3fwg-c8w9-p6g7 | CVE-2026-50626 | medium | A heap buffer overflow was found in QEMU's common virtio layer. The virtio_queue_set_num function... |
| GHSA-83mh-75f5-pq5q | CVE-2026-50624 | medium | A use-after-free was found in QEMU's virtio-rng frontend. When a virtio-rng device is hot... |
| GHSA-mf42-jrjv-r6r9 | CVE-2026-50625 | medium | A use-after-free was found in QEMU's virtio-crypto frontend. When a virtio-crypto device with a... |
| GHSA-w87j-6j5v-jv2m | CVE-2026-82173 | medium | Dell Inventory Collector Client, versions prior to 15.0.3, contains an XML Injection (aka Blind... |
| GHSA-377p-2f69-w7v9 | CVE-2026-77213 | unknown | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority. |
| GHSA-pp3j-5f5c-7mrm | CVE-2026-48915 | medium | A heap buffer overflow was found in QEMU's UEFI variable JSON import. The parse_hexstr function... |
| GHSA-p4hr-q8mx-ffcr | CVE-2026-48004 | medium | A use-after-free was found in QEMU's virtio-9p (VirtFS) implementation. The v9fs_co_readdir_many... |
| GHSA-gh7v-pgcf-j89v | CVE-2026-48003 | medium | An out-of-bounds read was found in QEMU's VNC server. The vnc_update_freq function uses incorrect... |
| GHSA-3v34-j829-h9vv | CVE-2026-151681 | critical | Source review identified potential unauthorized operator installation in Automation Portal... |
| GHSA-hhmc-2hjx-8qh6 | CVE-2026-151172 | medium | A security flaw has been discovered in oretnom23 php-travel-agency-system up to... |
| GHSA-4g2v-5wqp-jg3g | CVE-2026-151688 | high | Type confusion between a scalar string and an array in S2OPC index range write service allows an... |
| GHSA-vvxc-jmpc-g2v8 | CVE-2026-151693 | unknown | A potential privilege-escalation flaw was identified in the Kiali Operator when namespaced Kiali... |
| GHSA-j8jg-qvhj-4fh6 | CVE-2026-151682 | critical | Source review identified potential custom-host authorization bypass in Automation Orchestrator... |
| GHSA-cc6v-cj96-v7hf | CVE-2026-151168 | medium | A vulnerability has been found in 37954679 cak-filemanagement-system up to... |
| GHSA-78w2-9w6r-69cx | CVE-2026-151169 | low | A vulnerability was found in 37954679 cak-filemanagement-system up to... |
| GHSA-9j8h-rpqj-ff34 | CVE-2026-151238 | low | A weakness has been identified in vanna-ai vanna up to 2.0.2. Affected by this issue is the... |
| GHSA-wh4j-5q4c-94rh | CVE-2026-151170 | low | A vulnerability was determined in vanna-ai vanna up to 2.0.2. This affects the function... |
| GHSA-wqfc-76f9-hqvh | CVE-2026-151171 | low | A vulnerability was identified in vanna-ai vanna up to 2.0.2. This impacts the function... |
| GHSA-86p6-wrpx-f4c8 | CVE-2026-151167 | low | A flaw has been found in 37954679 cak-filemanagement-system up to... |
| GHSA-6jpw-p254-38jw | CVE-2026-151164 | medium | A weakness has been identified in 37954679 cak-filemanagement-system up to... |
| GHSA-8jgw-49q9-5w62 | CVE-2026-151166 | medium | A vulnerability was detected in 37954679 cak-filemanagement-system up to... |
| GHSA-59fx-wx83-hgjc | CVE-2026-151165 | medium | A security vulnerability has been detected in 37954679 cak-filemanagement-system up to... |
| GHSA-82ww-wx8w-fvrm | CVE-2026-151163 | medium | A security flaw has been discovered in 37954679 cak-filemanagement-system up to... |
| GHSA-m5qv-mv39-ww93 | CVE-2026-151162 | medium | A vulnerability was identified in lelong182 FileManager up to... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| gr-groups.ru | Gorgona | RU | 2026-12-14T14:25:41.265306+00:00 |
| MASTERPATH INC | Booba Project | US | 2026-12-14T14:21:08.298087+00:00 |
| meg*********tel.ru | Gorgona | RU | 2026-12-14T13:21:56.509820+00:00 |
| Alameda County Community Food Bank | Shiba | US | 2026-12-14T11:40:13.839420+00:00 |
| Relias.com / Nurse.com | azur | US | 2026-12-14T10:44:46.510019+00:00 |
| f***.ru | Gorgona | RU | 2026-12-14T10:23:37.195465+00:00 |
| Preface: Data Breaches | HYFLOCK | US | 2026-12-14T05:22:36.924798+00:00 |
| RYBOA HAIMA TRADING CO LLC | spacebears | AE | 2026-12-14T02:58:52.688451+00:00 |
| Envoy Source | akira |  | 2026-12-14T13:29:56.278480+00:00 |
| Construction and Restoration | akira |  | 2026-12-14T13:29:36.630822+00:00 |
| Scorziello Sasa | akira |  | 2026-12-14T13:29:16.392004+00:00 |
| Chamberlain Companies | akira | US | 2026-12-14T13:28:56.642740+00:00 |
| IPLOCA | akira | GB | 2026-12-14T13:28:36.811219+00:00 |
| NaturaSì, Healtion, la Finestra Dul Cielo | akira | IT | 2026-12-14T13:28:17.182831+00:00 |
| Atlantique Caisses Systèmes (ACS) | Alduin | FR | 2026-12-14T01:20:07.719343+00:00 |
| Midea | Whitearmor | CN | 2026-12-13T23:32:38.262566+00:00 |
| Interfaith Community Services | Shard | US | 2026-12-13T21:26:35.717899+00:00 |
| MECA Therapies | incransom | US | 2026-12-13T19:39:22.957082+00:00 |
| Better Properties Eastside | N0n | US | 2026-12-13T18:23:14.455592+00:00 |
| Hadef & Partners | Syntax | AE | 2026-12-13T17:32:48.574957+00:00 |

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
| 64.62.197.62 | 10 |
| 167.94.146.48 | 10 |
| 36.64.68.99 | 9 |
| 66.132.159.97 | 9 |
| 77.239.124.161 | 9 |
| 93.123.109.183 | 9 |
| 167.94.146.55 | 9 |
| 167.94.146.57 | 9 |
| 167.94.146.58 | 9 |
| 193.47.62.152 | 9 |
| 199.165.159.129 | 9 |
| 3.129.187.38 | 8 |
| 18.218.118.203 | 8 |
| 35.206.143.91 | 8 |
| 35.206.191.72 | 8 |
| 35.210.93.49 | 8 |
| 35.210.142.71 | 8 |
| 35.210.148.173 | 8 |
| 35.210.236.56 | 8 |
| 36.66.16.233 | 8 |

### OpenPhish (live phishing URLs)
- http://supportsite.help/Dv8
- https://www.tryghjbnbnjn.gt.tc/
- https://tryghjbnbnjn.gt.tc/
- https://lolike.cyou/kt32sswzd2/
- http://ledger-black-glass-preview.pages.dev/
- https://cueie.romafitness.live/
- http://1nstagram.vercel.app/
- https://metmskwidlogwinuio.gitbook.io/
- https://9-205-255-27.cprapid.com/pl/update.php?s3e7uikrpr924vyzcz6n
- https://cateringkoeln.net/
- https://facebook.185-215-180-52.sslip.io/
- https://s.teambqi.com/p/bsd-gwe/KWPVGTSV/
- https://sicredi.atendimento-empresa.com/
- https://39a2b2f4.pinme.dev/#salum@0dc0e95c64af6ae93166a61ac3a3193488a1.net
- https://facebook-developers.blogspot.com/
- https://mydpd.wdbjg.cc/track-ch/#/index
- https://mydpd.cbcci.cc/track-ch
- http://support-coinbase-help.vercel.app/
- https://saribasambiental.com.br/hp
- https://facebookuserlogin.blogspot.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7 | https://evaluacionvehicularjuntosvamospormas.click/ |
| 6.6 | https://www.renditorwenki.net/ |
| 8.3 | https://sbc-updating-signin.webflow.io/ |
| 7 | https://buchwertanz-ia.net/ |
| 7.3 | https://xz367243872487487438.gettinginto.work/ |
| 6.9 | https://lohtragenz-ch.com/ |
| 7.1 | https://45-79-253-148.ip.linodeusercontent.com/ |
| 8.2 | https://att-103448-103909.square.site/ |
| 9.3 | https://guygufytjgyudtrd564646ghfdfrtsdr.cfolks.pl/wp-content/coci/payo/web/login.php |
| 4.8 | https://www.brt-rce.eu.cc/it/ |
| 5.2 | https://www.brt-rcn.eu.cc/it/ |
| 5.7 | https://www.brt-rcv.eu.cc/it/ |
| 5.1 | https://www.brt-rct.eu.cc/it/ |
| 5.7 | https://www.brt-rcx.eu.cc/it/ |
| 4.8 | https://www.brt-rcs.eu.cc/it/ |
| 8.1 | https://autentification11.osc-fr1.scalingo.io/index.php?id=54fc376e6155e69e |
| 8.6 | https://www.microsoft-cloudplatform.com/ |
| 7.8 | http://allegrolokalnie.ywsyws.cfd/logowanie |
| 7.8 | https://sagawa-expg6b.club/ |
| 5.3 | https://www.brt-rcr.eu.cc/it/ |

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
- 1.13.152.226
- 1.14.43.237
- 1.14.60.125
- 1.15.64.129
- 1.162.241.239
- 1.179.247.18
- 1.194.219.250
- 1.197.169.48
- 1.203.149.250
- 1.209.148.143
- 1.212.225.99
- 1.214.214.114
- 1.215.138.43
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.234.27.159
- 1.234.53.65

### CINS Army (poorly-rated IPs)
- 1.13.79.252
- 1.14.3.170
- 1.14.97.198
- 1.145.6.181
- 1.177.162.2
- 1.189.41.213
- 1.192.216.192
- 1.193.57.92
- 1.193.63.125
- 1.193.63.41
- 1.199.73.6
- 1.20.151.114
- 1.204.35.143
- 1.221.38.205
- 1.221.65.174
- 1.233.158.9
- 1.24.16.10
- 1.24.16.102
- 1.24.16.103
- 1.24.16.109

## News (last ~36h, across outlets)
### The Hacker News
- [Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html)
- [Police Seize Over 300 Servers and Domains, €3 Million in Akira Ransomware Takedown](https://thehackernews.com/2026/12/police-seize-over-300-servers-and.html)
- [⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants, Fake AI Tools and More](https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html)
- [Researchers Identify Kryptos Logic as Supplier of Zero-Days Used in Predator Spyware Attacks](https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html)
- [Official Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS](https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html)
- [Your CI/CD Pipeline Has Production Access. Who Controls It?](https://thehackernews.com/2026/12/your-cicd-pipeline-has-production.html)
- [Malware Found in Official Mailbird Email Client Installers and In-App Updates for Windows](https://thehackernews.com/2026/12/malware-found-in-official-mailbird.html)
- [Etherscan Says Attackers Exploited ASP.NET and IIS Flaws to Breach Some Servers](https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html)
- [India Orders WhatsApp, Telegram, and Signal to Bind Accounts to SIMs From January 2027](https://thehackernews.com/2026/12/india-orders-whatsapp-telegram-and.html)
- [Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)
- [Mitel Issues Revised MiCollab Hardening Script for Actively Exploited Flaws Ahead of Patches](https://thehackernews.com/2026/12/mitel-issues-revised-micollab-hardening.html)

### BleepingComputer
- [Akira ransomware disrupted in global takedown of 300 servers, domains](https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/)
- [Backup is now a security control: Building the 2027 MSP stack](https://www.bleepingcomputer.com/news/security/backup-is-now-a-security-control-building-the-2027-msp-stack/)
- [Microsoft 365 flaw let hackers spoof 100+ brands in phishing emails](https://www.bleepingcomputer.com/news/security/microsoft-365-flaw-let-hackers-spoof-100-plus-brands-in-phishing-emails/)
- [Microsoft: Windows Server 2016 reaches end of support next month](https://www.bleepingcomputer.com/news/microsoft/microsoft-windows-server-2016-reaches-end-of-support-next-month/)
- [Microsoft says December security updates may fail on some PCs](https://www.bleepingcomputer.com/news/microsoft/microsoft-says-december-windows-updates-may-fail-on-some-pcs/)
- [Deloitte discloses data breach affecting employee payroll info](https://www.bleepingcomputer.com/news/security/deloitte-discloses-data-breach-affecting-employee-payroll-info/)
- [Microsoft releases emergency fix for Windows Bluetooth issues](https://www.bleepingcomputer.com/news/microsoft/microsoft-releases-emergency-fix-for-windows-bluetooth-issues/)
- [Cloudflare to stop its 1.1.1.1 DNS service in Belgium on January 2](https://www.bleepingcomputer.com/news/security/cloudflare-to-stop-its-1111-dns-service-in-belgium-on-january-2/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Shai-Hulud Returns, This Time Targeting AI Agents](https://www.darkreading.com/cyberattacks-data-breaches/shai-hulud-returns-targeting-ai-agents)

### SecurityWeek
- [Suspected Kazu Ransomware Operator Arrested in Morocco](https://www.securityweek.com/suspected-kazu-ransomware-operator-arrested-in-morocco/)
- [Medical Imaging Giant RadNet Discloses Multiple Cybersecurity Incidents](https://www.securityweek.com/medical-imaging-giant-radnet-discloses-multiple-cybersecurity-incidents/)
- [Critical Vite Vulnerability Exploited Before CVE Publication](https://www.securityweek.com/critical-vite-vulnerability-exploited-before-cve-publication/)
- [Social Security Administration Cuts Off Some Computer Connections From States Amid Cyberattacks](https://www.securityweek.com/social-security-administration-cuts-off-some-computer-connections-from-states-amid-cyberattacks/)
- [MedCom Solutions Data Breach Affects 500,000 People](https://www.securityweek.com/medcom-solutions-data-breach-affects-500000-people/)
- [Deloitte Notifies US Employees of Payroll Data Breach](https://www.securityweek.com/deloitte-notifies-us-employees-of-payroll-data-breach/)
- [US Government Servers Hacked via NemesIIS Flaw in AI-Driven Attacks](https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks/)
- [British Leader Says Russia was Behind a Cyberattack on the UK Energy Sector in June](https://www.securityweek.com/british-leader-says-russia-was-behind-a-cyberattack-on-the-uk-energy-sector-in-june/)
- [Trump Orders Federal Cybersecurity Review as AI-Fueled Attacks Hit States](https://www.securityweek.com/trump-orders-federal-cybersecurity-review-as-ai-fueled-attacks-hit-states/)
- [Five European Airlines Disclose Customer Data Breaches](https://www.securityweek.com/five-european-airlines-disclose-customer-data-breaches/)

### The Record
- [International law enforcement maneuver takes down Akira ransomware gang](https://therecord.media/akira-ransomware-takedown)
- [Moscow film school suspends instructor after hackers expose sexual harassment allegations](https://therecord.media/moscow-film-school-suspens-instructor-hack-sexual-harassment)
- [EU sanctions Iranian cyber unit over fridge sabotage attacks in France](https://therecord.media/iran-cyberattacks-france-eu)
- [Social Security Administration cuts links to state systems](https://therecord.media/social-security-cuts-links-to-state-systems-unemployment)
- [Poland’s national airline confirms data theft as cyberattacks hit European aviation](https://therecord.media/poland-airline-cyberattack-europe)

### Infosecurity Magazine
- [Vite Flaw Exploited to Steal AI Coding Tool Logins](https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/)
- [Global Law Enforcement Operation Targets Akira Ransomware Gang](https://www.infosecurity-magazine.com/news/law-enforcement-operation-akira/)
- [UK Blames Russia's FSB For June Cyber-Attack on Energy Sector](https://www.infosecurity-magazine.com/news/uk-fsb-centre-16-energy-cyber/)
- [Monash IVF Patient Data Published Online Following Cyber-Attack](https://www.infosecurity-magazine.com/news/monash-ivf-data-published/)
- [International Law Enforcement Dismantles Kazu Ransomware Operation](https://www.infosecurity-magazine.com/news/law-enforcement-dismantles-kazu/)
- [UK Holds Largest Ever Cyber-Attack Exercise](https://www.infosecurity-magazine.com/news/uk-holds-largest-ever-cyberattack/)
- [Scores of US Government Sites Compromised by NemesIIS and ARTEX](https://www.infosecurity-magazine.com/news/us-govt-sites-compromised-nemesiis/)

### CyberScoop
- [Akira ransomware gang’s infrastructure seized in 12-country crackdown](https://cyberscoop.com/akira-ransomware-gangs-infrastructure-seized-in-12-country-crackdown/)
- [The FCC must secure the nervous system of the AI age](https://cyberscoop.com/fcc-chinese-optical-transceivers-ai-data-center-security-op-ed/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [Multiple Stages Phishing with Lure Stored in an HTML <div>, (Mon, Dec 14th)](https://isc.sans.edu/diary/rss/33622)
- [ISC Stormcast For Monday, December 14th, 2026 https://isc.sans.edu/podcastdetail/10216, (Mon, Dec 14th)](https://isc.sans.edu/diary/rss/33620)
- [ArtexPot: Defensive Deception, (Sun, Dec 13th)](https://isc.sans.edu/diary/rss/33618)

### Securelist (Kaspersky)
- [The cloud’s External layer: how pentesters cross the first trust boundary](https://securelist.com/how-pentesters-cross-the-first-trust-boundary/122280/)

### CrowdStrike Blog
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)
- [CrowdStrike Advances Open Standards for AI Agent Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-advances-open-standards-ai-agent-security/)
- [December 2026 Patch Tuesday: 1,314 CVEs Include Four Zero-Days, 105 Critical Vulnerabilities](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/)
- [LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)
- [CrowdStrike Integrates SGNL into Falcon to Advance Continuous Identity](https://www.crowdstrike.com/en-us/blog/crowdstrike-integrates-sgnl-into-falcon/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal