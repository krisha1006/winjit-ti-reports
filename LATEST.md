# Winjit Daily TI Digest — 2026-12-22

_Auto-generated. Window: last ~24h. Fetched at 2026-12-22T09:56:52.893453+00:00Z_

**At a glance:** 0 new KEV · 94 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-156196 | 10.0 | 1.0% | A security vulnerability has been detected in TOTOLINK A720R 4.1.5cu.532_B20210610. The affected element is the function UploadCustomModule of the file /cgi-bin/cstecgi.cgi. Such manipulation of the a |
| CVE-2026-156211 | 10.0 | 1.3% | A vulnerability has been found in TOTOLINK X5000R 9.1.0cu.2350_B20230313/9.1.0cu.2415_B20250515. Affected by this vulnerability is an unknown functionality of the file /cgi-bin/cstecgi.cgi. Such manip |
| CVE-2026-156212 | 10.0 | 1.0% | A vulnerability was found in TOTOLINK A7100RU up to 7.4cu.2313_B20191024. Affected by this issue is the function setDiagnosisCfg of the file /cgi-bin/cstecgi.cgi. Performing a manipulation of the argu |
| CVE-2026-156226 | 10.0 | 0.9% | A flaw has been found in Netis NC63 3.0.0.3327. The affected element is the function FUN_00402f84 of the file netis.cgi. This manipulation causes stack-based buffer overflow. Remote exploitation of th |
| CVE-2026-156245 | 10.0 | 1.3% | A flaw has been found in TRENDnet TEW-921DAP 2.13B02/2.18B03. This affects an unknown part of the file /www/cgi/ssi of the component Action Dispatcher. This manipulation causes missing authentication. |
| CVE-2026-156256 | 10.0 | 4.2% | A vulnerability was detected in Linksys Velop LN1100 1.0.9.216616/1.0.1.213146/1.0.8.216033. Affected is the function sub_13778 of the file /usr/bin/btsetup of the component BLE btsetup Provisioning G |
| CVE-2026-156281 | 10.0 | 1.5% | A weakness has been identified in TOTOLINK CA3000X-PoE 9.4.0cu.905. This affects an unknown function of the file /usr/sbin/shttpd of the component shttpd Request Dispatcher. Executing a manipulation o |
| CVE-2026-156587 | 10.0 | n/a | A vulnerability was identified in TRENDnet TV-IP121W 1.1.1 Build 36. This impacts an unknown function. Such manipulation leads to hard-coded credentials. The attack may be performed from remote. The e |
| CVE-2026-156588 | 10.0 | n/a | A security flaw has been discovered in TRENDnet TEW-751DR 1.03B03. Affected is the function genacgi_main of the file /htdocs/cgibin of the component UPnP Event Handler. Performing a manipulation of th |
| CVE-2026-156589 | 10.0 | n/a | A weakness has been identified in TRENDnet TV-IP751WIC 1.03.03. Affected by this vulnerability is the function landap_authentication of the file /bin/lanconfig. Executing a manipulation can lead to st |
| CVE-2026-156590 | 10.0 | n/a | A security vulnerability has been detected in D-Link DIR-868L 2.03B01/2.05B02. Affected by this issue is some unknown functionality of the file IPV4.DSLITE.php of the component DS-Lite DHCPv6 AFTR Con |
| CVE-2026-156603 | 10.0 | n/a | A security vulnerability has been detected in TOTOLINK X6000R 9.4.0cu.1360_B20241207. Affected is an unknown function of the file /usr/sbin/cloudupdate_check. Such manipulation leads to os command inj |
| CVE-2026-156605 | 10.0 | n/a | A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Affected by this issue is some unknown functionality of the file /cgi-bin/cstecgi.cgi of the component Web Management Interface. Executin |
| CVE-2026-156197 | 9.9 | 2.2% | A vulnerability was detected in TOTOLINK N600R 4.3.0cu.7866_B20220506. The impacted element is the function setDiagnosisCfg of the component Validity_check. Performing a manipulation of the argument i |
| CVE-2026-156215 | 9.9 | 1.8% | A security flaw has been discovered in D-Link DIR-1260 up to 4.5.2. This issue affects the function action_ping/action_traceroute of the component anweb. The manipulation of the argument I/s results i |
| CVE-2026-156218 | 9.9 | 1.0% | A vulnerability was detected in Linksys WRT320N 1.0.05.002. The impacted element is the function get_merge_ipaddr of the component httpd. Performing a manipulation results in stack-based buffer overfl |
| CVE-2026-156530 | 9.9 | n/a | OpenPanel before 3.38.0 contains a sandbox escape vulnerability in the webhook JavaScript template validator that allows project members with write access to execute host-realm code. Attackers can sha |
| CVE-2026-156581 | 9.9 | n/a | A vulnerability was detected in TOTOLINK A3700R 9.1.2u.6322_20220609. This issue affects the function main of the file infostat.cgi. Performing a manipulation results in stack-based buffer overflow. T |
| CVE-2026-156584 | 9.9 | n/a | A vulnerability has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. The affected element is the function mac_del_split of the file /www/cgi-bin/cstecgi.cgi. The manipulation leads to out-of-bounds |
| CVE-2026-156586 | 9.9 | n/a | A vulnerability was determined in TOTOLINK A3700R 9.1.2u.6322_20220609. This affects the function setWiFiScheduleCfg of the file /www/cgi-bin/cstecgi.cgi. This manipulation causes stack-based buffer o |
| CVE-2026-156591 | 9.9 | n/a | A vulnerability was detected in D-Link DCS-1100 and DCS-1130L 1.08.8707. This affects the function doIt of the file /var/www/infMain.sh of the component Web Interface. The manipulation of the argument |
| CVE-2026-156232 | 9.8 | 0.7% | A weakness has been identified in TOTOLINK A3700R 6322. Affected by this issue is the function UploadCustomModule of the file /www/cgi-bin/cstecgi.cgi of the component Custom Module Upload. This manip |
| CVE-2026-155815 | 9.8 | n/a | mcp-python-interpreter versions 1.2.4 through 1.2.5 contain a missing authentication vulnerability in the streamable-http and sse transports, which bind to 0.0.0.0:8000 by default and expose the run_p |
| CVE-2026-156925 | 9.8 | n/a | Ikaros 0.11.0 before 1.2.7 contains a missing authentication vulnerability that allows unauthenticated attackers to access Spring Boot Actuator endpoints because /actuator/** requests match no securit |
| CVE-2026-156935 | 9.8 | n/a | SModelS before 3.3.0 contains an eval injection vulnerability in DatabaseServer.lookUpResult() that allows unauthenticated attackers to execute code by sending crafted query packets. Attackers who can |
| CVE-2026-156964 | 9.8 | n/a | Khoj 1.42.0 before 2.0.0 contains an insecure default configuration that exposes the computer service's VNC port 5900 on all interfaces with a hard-coded password. Unauthenticated remote attackers can |
| CVE-2026-157031 | 9.8 | n/a | Redis-commander 0.7.0 before 1.0.2 contains a missing authentication vulnerability in createApp() that disables authentication when only SSO JWT sign-in is configured without static HTTP Basic credent |
| CVE-2026-157037 | 9.8 | n/a | The Zone Wallet App developed by ZONE Wallet has a Missing Authorization vulnerability. Unauthenticated remote attackers can forge identity credentials and invoke functions not intended for them to ch |
| CVE-2026-157039 | 9.8 | n/a | The Zone Wallet App developed by ZONE Wallet has a Use of Weak Credentials vulnerability. Unauthenticated remote attackers can forge user identity credentials to replace a target user's biometric veri |
| CVE-2026-147724 | 9.8 | n/a | The Bricksforge plugin for WordPress is vulnerable to Unauthenticated Arbitrary File Upload leading to Remote Code Execution in all versions up to, and including, 4.1.0. Bricksforge's 3D Model element |
| CVE-2026-156347 | 9.6 | 1.9% | A vulnerability has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The affected element is the function parse_upgserver_info of the file /bin/cloudupdate_check of the component cloudupdate_chec |
| CVE-2026-156239 | 9.1 | 3.7% | A vulnerability was determined in Linksys Velop LN1100 1.0.9.216616. The impacted element is the function BTRequestGetSmartConnectStatus of the file /etc/init.d/run_central.sh of the component JNAP Ac |
| CVE-2026-156240 | 9.1 | 3.8% | A vulnerability was identified in Linksys Velop LN1100 1.0.9.216616. This affects the function BTRequestStartSmartConnectClient of the file /etc/init.d/run_central.sh of the component JNAP Action Hand |
| CVE-2026-156338 | 9.1 | 1.2% | A vulnerability has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This affects the function setPortForwardRules in the library /lib/cste_modules/firewall.so of the component Firewall. Such man |
| CVE-2026-156583 | 9.1 | n/a | A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Impacted is the function setStaticDhcpRules of the file /www/cgi-bin/cstecgi.cgi. Executing a manipulation of the argument mac can lead t |
| CVE-2026-157032 | 9.1 | n/a | OpenSign before 3.3.1 contains an improper restriction of excessive authentication attempts vulnerability in the AuthLoginAsMail cloud function that allows unauthenticated attackers to obtain session  |
| CVE-2026-19236 | 8.8 | n/a | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Mysoft Dijital Dönüşüm A.Ş. Kargo CRM allows Command Line Execution through SQL Injection.

This i |
| CVE-2026-156766 | 8.8 | n/a | atari800 7.0.0 before 7.3.0, when built with libcurl download support, contains a heap buffer overflow in Download_And_Extract() in src/download.c via mismatched zip size fields. Attackers serving a c |
| CVE-2026-146849 | 8.8 | n/a | Anchore Enterprise before 6.4.0 contains an OS command injection vulnerability in the catalog service that fails to validate container registry response values. Authenticated users who can add images  |
| CVE-2026-156926 | 8.8 | n/a | Ikaros 0.13.0 before 1.2.7 contains an incorrect authorization vulnerability in RequestAuthorizationManager.authTarget() that allows authenticated users to escalate privileges by exploiting substring- |
| CVE-2026-156936 | 8.8 | n/a | liquidpy 0.10.0 before 0.10.4 contains a sandbox escape vulnerability in _get_prop() that allows template authors to bypass sandboxed attribute restrictions by using plain getattr() in filters. Attack |
| CVE-2026-157027 | 8.8 | n/a | ViniPlay before 0.12.0 contains an OS command injection vulnerability in the GET /api/vod/duration route that allows authenticated non-admin users to execute commands by injecting shell syntax into th |
| CVE-2026-157034 | 8.8 | n/a | MailEnable Standard, Professional, Enterprise and Enterprise Premium before 10.63 contain a path traversal vulnerability in the Mondo WebMail interface allowing arbitrary file writes. Authenticated ma |
| CVE-2026-135115 | 8.8 | n/a | An **authentication bypass** issue has been found in the gensec_ncalrpc_update_internal function in auth/gensec/ncalrpc.c of the local RPC authentication in the **Samba** package. Samba grants NT AUTH |
| CVE-2026-156963 | 8.2 | n/a | WebToApp before 2.8.2 contains an incorrect authorization vulnerability in the WtaExtBridge JavaScript interface that allows any loaded page to invoke extension-privileged methods without caller verif |
| CVE-2026-157033 | 8.2 | n/a | OpenSign before 3.3.0 contains a missing authentication vulnerability in the addadmin cloud function that allows unauthenticated attackers to obtain session tokens and create administrator accounts. A |
| CVE-2026-70625 | 8.1 | n/a | Teable self-hosted 1.7.0 through 1.10.0, including release build release.2026-12-19T13-35-10Z.4428, contains an insecure default initialization vulnerability in the backend authentication configuratio |
| CVE-2026-157030 | 8.1 | n/a | OrchardCore through 3.0.1 contains a path traversal vulnerability in ManageMediaFolderAuthorizationHandler that allows users with ManageOwnMedia to escape their own media folder by using unresolved do |
| CVE-2026-156494 | 8.1 | n/a | A flaw was found in bluez. An attacker within Bluetooth range can trigger a heap-based buffer overflow during Audio/Video Remote Control Profile (AVRCP) browsing response processing due to missing buf |
| CVE-2026-156784 | 8.0 | n/a | FIT 1.5.0 through 1.6.0-beta.2 contains a path traversal vulnerability because decryptPath in encrypted sync does not reject '..' segments or absolute paths. Attackers with repository push access and  |
| CVE-2026-156764 | 7.8 | n/a | nomacs 3.22.0-rc.2 before 3.22.6 and 3.23.1 through 3.23.5 contains a heap-based buffer overflow in DkBasicLoader::loadROH() that allocates a single byte instead of a full pixel array. Attackers can s |
| CVE-2026-156768 | 7.8 | n/a | Calligra before 26.12.0 contains a heap buffer overflow vulnerability in the Word 97 import filter's copySprm() function that allows attackers to write past heap buffers by supplying unchecked sprm pa |
| CVE-2026-155421 | 7.8 | n/a | The AXWIO64.sys developed by Axiomtek has an Exposed IOCTL with Insufficient Access Control vulnerability. Authenticated local attackers can read and write arbitrary physical memory and I/O ports thro |
| CVE-2026-156922 | 7.8 | n/a | Continue CLI through 1.5.47 contains an OS command injection vulnerability in the Search tool that allows attackers to execute commands by injecting shell syntax into .gitignore lines or search argume |
| CVE-2026-156932 | 7.8 | n/a | pywatershed through 3.0.0 contains an unsafe deserialization vulnerability in Control.from_yaml() and Model.model_dict_from_yaml() that parse YAML with PyYAML's full yaml.Loader. Attackers can supply  |
| CVE-2026-156933 | 7.8 | n/a | cif2ice before 0.4.2 contains an eval injection vulnerability in read_and_process() in cif2ice/read_cif.py that passes CIF symmetry operation entries to eval() with full builtins. Attackers can supply |
| CVE-2026-156934 | 7.8 | n/a | Crystals through 1.7.0 contains an eval injection vulnerability in CIFParser.sym_ops_from_equiv() in crystals/parsers.py that passes symmetry operation tokens to eval(). Attackers can supply a crafted |
| CVE-2026-156937 | 7.8 | n/a | cmaqsatproc before 0.5.3 contains an eval injection vulnerability in griddesc() in cmaq.py that allows attackers to execute Python code by supplying crafted GRIDDESC files. Attackers can embed Python  |
| CVE-2026-156938 | 7.8 | n/a | FinalCif through 182 contains an eval injection vulnerability in SymmetryElement._float() in finalcif/report/symm.py that passes symmetry operation translations containing '/' to eval() with full buil |
| CVE-2026-156939 | 7.8 | n/a | Cogent3 through 2026.12.11 contains an unsafe deserialization vulnerability in FeatureMap.from_rich_dict() and deserialise_map_spans() that resolves span type strings to any importable dotted name. At |
| CVE-2026-156644 | 7.7 | n/a | A flaw was found in Infinispan Operator. An authenticated user with namespace edit privileges can supply custom hostname values within custom resource configuration fields. Because the operator reconc |
| CVE-2026-156535 | 7.5 | n/a | OpenPanel before 3.0.0 contains an authentication bypass in password-protected public share links because the tRPC share router and share service treat the mere presence of an unsigned shared-{type}-{ |
| CVE-2026-156846 | 7.5 | n/a | Zeek before 8.0.11 and 8.1.0 before 9.0.1 contains a memory exhaustion vulnerability in File::DeliverChunk() that limits file reassembly only by buffered bytes, not block count. Remote attackers on a  |
| CVE-2026-156850 | 7.5 | n/a | Knot DNS before 3.5.10 and 3.6.0 before 3.6.2 contains an algorithmic complexity vulnerability in knot_dname_wire_check() that allows unauthenticated remote attackers to exhaust CPU by sending unlimit |
| CVE-2026-156852 | 7.5 | n/a | Knot DNS 3.4.0 before 3.5.10 and 3.6.0 before 3.6.2 contains a denial of service vulnerability in knot_tls_send() that busy-spins on non-fatal GNUTLS_E_AGAIN errors. Unauthenticated attackers can comp |
| CVE-2026-156927 | 7.5 | n/a | Xastir through 2.2.6 contains a stack-based buffer overflow in doHash() in src/util.c that allows unauthenticated remote attackers to crash the server by sending an overlong callsign. Attackers can se |
| CVE-2026-156928 | 7.5 | n/a | Xastir through 2.2.6 contains a NULL pointer dereference vulnerability in UDP_Server() in src/x_spider.c that allows remote attackers to crash the UDP server by sending a newline-less datagram. Attack |
| CVE-2026-156952 | 7.5 | n/a | Semantic MediaWiki 2.5.0 before 7.5.0 contains an inefficient algorithmic complexity vulnerability in the legacy #ask query parser that allows unauthenticated attackers to exhaust CPU via quadratic to |
| CVE-2026-156956 | 7.5 | n/a | Bowser 2.8.0 before 2.15.0 contains an inefficient regular expression complexity vulnerability in the Firefox on iPad rules of src/parser-os.js and src/parser-platforms.js. Unauthenticated attackers c |
| CVE-2026-157026 | 7.5 | n/a | ReportLab before 5.1.0 contains a sandbox bypass vulnerability in rl_safe_eval that allows attackers to access restricted attributes by calling str.format_map or format on the str type. Attackers cont |
| CVE-2026-157036 | 7.5 | n/a | The Zone Wallet App developed by ZONE Wallet has an Allocation of Resources Without Limits or Throttling vulnerability. Unauthenticated remote attackers can send a large number of requests to a servic |
| CVE-2026-156604 | 7.5 | n/a | A vulnerability was detected in TOTOLINK X6000R 9.4.0cu.1360_B20241207. Affected by this vulnerability is the function delVpnAccountCfg of the file /usr/sbin/shttpd. Performing a manipulation of the a |
| CVE-2026-156221 | 7.3 | 0.3% | A vulnerability was found in code-projects Shoes Store In PHP 1.0. Affected is the function getInfoById of the file storeClass.php. The manipulation of the argument storeId results in sql injection. T |
| CVE-2026-156223 | 7.3 | 0.3% | A weakness has been identified in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. This vulnerability affects the function add_menu_items of t |
| CVE-2026-156235 | 7.3 | 0.6% | A flaw has been found in Seiko Epson L6490 up to 20261121. This issue affects some unknown processing of the component Web Config. Executing a manipulation can lead to use of default credentials. The  |
| CVE-2026-156242 | 7.3 | 0.5% | A weakness has been identified in GPAC up to 26.07.0. Affected is the function gf_m2ts_decode_ait of the file media_tools/ait.c of the component AIT Parser. Executing a manipulation can lead to out-of |
| CVE-2026-156250 | 7.3 | 0.7% | A vulnerability was found in LobeHub LobeChat up to 1.143.3. This issue affects the function checkAuth of the file src/app/api/openai/createBizOpenAI/auth.ts of the component API Route Handler. Perfor |
| CVE-2026-156341 | 7.3 | 0.5% | A vulnerability was identified in woider ArticleCMS up to 2b548eecb82e7e902aea445e377c204a9a36dba2. Affected by this vulnerability is the function ajaxUploadImage of the file application/admin/control |
| CVE-2026-156350 | 7.3 | 0.8% | A vulnerability was identified in TOTOLINK X6000R 9.4.0cu.1360_B20241207. The impacted element is the function getCrpcConfig of the file /cgi-bin/cstecgi.cgi of the component shttpd. The manipulation  |
| CVE-2026-156252 | 7.3 | 0.5% | A vulnerability was identified in EMQ Neuron up to 2.15.0. The affected element is the function recv_data_callback of the file plugins/ekuiper/read_write.c of the component eKuiper plugin. The manipul |
| CVE-2026-156788 | 7.3 | n/a | Bifrost transports (bifrost-http) before 2.2.6 contains a missing authentication vulnerability because DefaultClientConfig sets EnforceAuthOnInference to false and AllowedOrigins to wildcard. Unauthen |
| CVE-2026-156521 | 7.3 | n/a | A vulnerability was detected in NASA Core Flight System up to 7.0.2-rc1. This issue affects the function CFE_TIME_TaskPipe of the file cfe/modules/time/fsw/src/cfe_time_dispatch.c of the component DAT |
| CVE-2026-156585 | 7.3 | n/a | A vulnerability was found in TOTOLINK A3700R 9.1.2u.6322_20220609. The impacted element is the function getCrpcConfig of the file /www/cgi-bin/cstecgi.cgi. The manipulation results in missing authenti |
| CVE-2026-156598 | 7.3 | n/a | A security flaw has been discovered in Elias-Black Landing-CMS up to f036d8bfa3795e797ca4201f8ef7178fe9084568. This affects an unknown function of the component Bundled Responsive File Manager. The ma |
| CVE-2026-157038 | 7.3 | n/a | The Zone Wallet App developed by ZONE Wallet has a Use of Weak Credentials vulnerability. Unauthenticated remote attackers can forge user identity credentials to impersonate other users, access some p |
| CVE-2026-156615 | 7.3 | n/a | A vulnerability has been found in HRTL 6-SoftCRM 2.6.23.272. Affected by this vulnerability is the function App_QR_Scan of the file src/www.Controllers/WeiXin.cs of the component WeiXin QR-code Login. |
| CVE-2026-2353 | 7.2 | n/a | A flaw was found in the Red Hat Openshift AI (RHOAI). Operators are deployed with overly permissive cluster-wide Role-Based Access Control (RBAC) permissions. A local user with an edit role in the red |
| CVE-2026-156854 | 7.2 | n/a | fumadocs-openapi before 11.2.2 contains a server-side request forgery vulnerability in createProxy() that allows unauthenticated attackers to fetch any URL via the url query parameter. Attackers can a |
| CVE-2026-156770 | 7.1 | n/a | hostapd 2.12 through 2.12.2 contains a missing authorization vulnerability in hostapd_handle_link_reconf_req() that allows unauthenticated associated stations to request AP MLD link additions. Attacke |
| CVE-2026-156780 | 7.1 | n/a | bitmagnet 0.1.0 through 0.10.0 contains a cross-site request forgery vulnerability caused by a permissive default CORS policy and missing CSRF or Origin checks. Attackers can lure users of localhost o |
| CVE-2026-156960 | 7.1 | n/a | Sharp before 9.24.4 contains a path traversal vulnerability in ApiFormUploadThumbnailController::show() that lets authenticated users read files by supplying the path and disk request parameters. Atta |
| CVE-2026-156962 | 7.1 | n/a | Code16 Sharp before 10.0.0 contains a path traversal vulnerability in UploadFormatter::fromFront() that allows authenticated attackers to persist client-supplied upload paths and disks without server  |
| CVE-2026-156965 | 7.1 | n/a | Wallabag before 2.6.18 and 2.7.0-alpha.2 contains an externally controlled reference vulnerability in EntriesExport::produceEpub() that allows authenticated users to read local files and perform serve |
| CVE-2026-157029 | 7.1 | n/a | Part-DB before 2.22.2 contains an incorrect authorization vulnerability in UserSettingsController that lets READ_ONLY API token holders access 2FA and user settings actions. Attackers with a victim's  |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-fv64-rgcc-g282 | CVE-2026-157146 | medium | Insertion of Sensitive Information Into Sent Data vulnerability in VideoWhisper.com Rate Star... |
| GHSA-mhh9-xchp-rp93 | CVE-2026-157147 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-47qw-vmcp-2fpm | CVE-2026-157145 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-whgm-c232-m334 | CVE-2026-157144 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-4m6h-vvqv-gr76 | CVE-2026-157137 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-jmw9-gx63-4wj9 | CVE-2026-157105 | medium | The Ultimate Member WordPress plugin provides a "Global Site Access" setting that restricts the... |
| GHSA-qf8f-86v9-8q7f | CVE-2026-157124 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-gg6g-jg8m-497q | CVE-2026-157140 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-6925-6q5f-7pj4 | CVE-2026-157106 | high | In the Ultimate Member WordPress plugin, administrators can restrict a profile field to its owner... |
| GHSA-gx46-hvp3-5vh9 | CVE-2026-157133 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-mhg2-29f4-rw9v | CVE-2026-157011 | medium | Insertion of Sensitive Information Into Sent Data vulnerability in Rometheme RomethemeForm For... |
| GHSA-8v9h-2g77-mmvr | CVE-2026-157126 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-p3j2-7j77-7vjp | CVE-2026-157134 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-5wj2-r8j4-hcjj | CVE-2026-157136 | medium | Missing Authorization vulnerability in weDevs Dokan dokan-lite allows Exploiting Incorrectly... |
| GHSA-36c5-x4c8-739x | CVE-2026-157118 | medium | EFence developed by Thinking Software Technology has a Sensitive Data Exposure vulnerability,... |
| GHSA-pqh8-m4c8-qr23 | CVE-2026-156830 | low | A vulnerability was determined in PrefectHQ fastmcp up to 4.2.7. Affected by this vulnerability... |
| GHSA-mpq5-5936-5v4p | CVE-2026-156831 | low | A vulnerability was identified in MervinPraison PraisonAI up to 4.8.4. Affected by this issue is... |
| GHSA-wjhf-8q8p-hqh3 | CVE-2026-157132 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-chhr-jhqf-j5rr | CVE-2026-157010 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-rwg2-f3x5-7wjg | CVE-2026-156802 | low | A vulnerability was detected in SourceCodester Product Expiry Monitoring System 1.0. The affected... |
| GHSA-gxj8-7224-8cmf | CVE-2026-157008 | medium | Missing Authorization vulnerability in Rometheme RomethemeForm For Elementor romethemeform allows... |
| GHSA-67rq-h7j7-cmx9 | CVE-2026-156829 | low | A vulnerability was found in hejunhui DDXJ-CMS up to bdf054e7aeaae9d37395a9f9b2fa0275c267c5be.... |
| GHSA-hjh9-5g2m-22xm | CVE-2026-152547 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-wqp4-p65r-j53g | CVE-2026-152556 | medium | Missing Authorization vulnerability in Ahmad Majestic Support majestic-support allows Exploiting... |
| GHSA-fqvh-xc93-4h7r | CVE-2026-152533 | medium | Missing Authorization vulnerability in Nelio Software Nelio Content nelio-content allows... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| MediCard | AIA | Spirals | PH | 2026-12-22T04:00:53.371205+00:00 |
| Hallmark Luxury Care Homes | spacebears | GB | 2026-12-22T03:19:30.890591+00:00 |
| Athena Care Homes (UK) Limited | spacebears | GB | 2026-12-22T03:18:51.627466+00:00 |
| Medcare | Redwire | AE | 2026-12-22T03:01:19.889763+00:00 |
| Crowell & Moring | Redwire | US | 2026-12-22T03:00:43.236506+00:00 |
| L & Co PLT | incransom | MY | 2026-12-22T03:13:36.210071+00:00 |
| Company #9 | OBSOFT | US | 2026-12-22T02:54:54.114524+00:00 |
| TAKKION | Vortex |  | 2026-12-21T22:36:19.272271+00:00 |
| Castle Biosciences, Inc. | Vortex | US | 2026-12-21T22:35:46.022981+00:00 |
| Ravi Autos Sundar (Pvt) Ltd | spacebears | LK | 2026-12-21T21:59:16.216127+00:00 |
| Pioneer Drive Baptist Church | Dark Project | US | 2026-12-21T22:21:33.681058+00:00 |
| PEACE, Inc. | Global Secret Group | US | 2026-12-21T21:27:31.382622+00:00 |
| Tennsco LLC | Global Secret Group | US | 2026-12-21T21:26:22.308117+00:00 |
| Premier Care Dental Management & Dental 365 | Dark Project | US | 2026-12-21T21:21:36.428032+00:00 |
| INTERLAB S.A. | spacebears | EC | 2026-12-21T21:59:58.711395+00:00 |
| Totowa Public Schools | Dark Project | US | 2026-12-21T21:23:00.386835+00:00 |
| Casa Pacifica | Dark Project | US | 2026-12-21T21:22:19.007690+00:00 |
| Dagmar Wensink Physio & Training | Dark Project | DE | 2026-12-21T20:21:33.964842+00:00 |
| Stillman Law Office | interlock | US | 2026-12-21T19:46:02.898767+00:00 |
| Spring Run Golf Club | Aoqin | US | 2026-12-21T19:21:31.956156+00:00 |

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
| 51.159.4.12 | 10 |
| 193.32.162.159 | 10 |
| 193.47.62.149 | 10 |
| 193.47.62.152 | 10 |
| 35.210.93.49 | 9 |
| 69.181.53.193 | 9 |
| 74.225.156.91 | 9 |
| 80.94.95.115 | 9 |
| 80.94.95.116 | 9 |
| 85.217.140.10 | 9 |
| 85.217.140.36 | 9 |
| 85.217.149.30 | 9 |
| 95.58.255.251 | 9 |
| 187.16.96.250 | 9 |
| 193.47.62.153 | 9 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 35.206.140.186 | 8 |
| 35.206.156.217 | 8 |
| 35.206.163.251 | 8 |

### OpenPhish (live phishing URLs)
- https://macrojimperiousk7-c0a0emagccgxe2b6.z03.azurefd.net/index.html
- https://www.roblox.com.mw/users/981684418/profile
- http://bxt6l-r32wx10y-es4d3077j-2225509393-yn2tegjd2p.pages.dev/
- https://kucoixilogin.gitbook.io/
- http://certei.top/
- https://macadvocaciaimobiliaria.com.br/winwaveadobe/index.php
- https://f005.backblazeb2.com/file/jhtxcgf/comcastscc.html
- https://store.workshopcommunitydesignvoting.com/sharedfiles/filedetails/id=38283357370/
- http://core-listings.xyz/
- https://www.verification-management-center.vercel.app/
- https://www.verification-compliance-center.vercel.app/
- http://www.verification-access-center.vercel.app/
- http://whatsapp.blogspot.com/
- http://www.whatsapp.blogspot.com/
- https://googlerelayinbox.blogspot.com/
- http://zarkumo-davlori-kelvani.pages.dev/appeals/submit-appeal-form/return
- http://insight.novarisbusinesssolutions.co.th/
- https://justification-deduction-8ad9.s3399.workers.dev/analysis_workspace/
- https://account.apple.com.tlmco.org/
- https://rulvuko-kervani-mavdari.pages.dev/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 1 | https://www.pokemon.co.jp/shop/ |
| 7.5 | http://bestchage.com/ |
| 6.8 | http://bestchane.com/ |
| 7.9 | https://lakberendezom.com/go/3115960?subid1=icloud-imagens.com&ext_click_id=964f1bba949de30f9d05a64a51c0aacb |
| 6.7 | https://fentanylfacta.com/ |
| 6.7 | https://abstract-zone-46tn5qg.shipstatic.com/ |
| 7 | https://midwesttacticale.com/ |
| 7.8 | https://redirect-ee-com.ccwu.cc/ |
| 6.8 | https://fgbvtrewsd09879809.eu.cc/ |
| 7.4 | https://www-211866.com/SU8TzndvMH.gr.jp |
| 7 | http://allegrolokalnie.oferta3932.shop/ |
| 8 | https://rinnovare.arubagestione.me/sWcL6p/RDsWcL6p/HQg8&start_pagare=1/captcha.php |
| 6.6 | https://autentification11.osc-fr1.scalingo.io/ |
| 4.8 | https://8qe4atbfuao1400m.s3.ap-northeast-1.amazonaws.com/kenpo.apk |
| 6.9 | https://sova.cam/ |
| 7.8 | https://illari-e6x.pages.dev |
| 7.3 | https://tusbeneficiosbc.ppersonal.xyz/ |
| 7.8 | https://baltex.co.com/ |
| 5.3 | https://fy9boj1gwbpjyv.s3.ap-northeast-1.amazonaws.com/gift.apk |
| 7 | https://accoun.zifgnp.cn/api/captcha/page?site_key=aeon&redirect=/1akiiinh0y |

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
- 5.183.60.0/22
- 5.188.236.0/23

### blocklist.de (recent SSH/mail/web attack sources)
- 1.1.220.166
- 1.10.146.23
- 1.117.221.10
- 1.13.79.149
- 1.13.92.219
- 1.14.43.237
- 1.162.235.56
- 1.179.247.18
- 1.187.169.22
- 1.194.219.250
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.228.52.217
- 1.234.2.45
- 1.234.53.65
- 1.235.183.146
- 1.235.192.130

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.121.220.64
- 1.14.3.170
- 1.192.129.106
- 1.193.63.131
- 1.199.73.34
- 1.208.108.242
- 1.220.119.115
- 1.233.158.9
- 1.24.16.100
- 1.24.16.104
- 1.24.16.105
- 1.24.16.113
- 1.24.16.118
- 1.24.16.124
- 1.24.16.143
- 1.24.16.144
- 1.24.16.152
- 1.24.16.159
- 1.24.16.169

## News (last ~36h, across outlets)
### The Hacker News
- [OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)
- [U.S. Unseals ShinyHunters Indictment Over Alleged Hacks of More Than 60 Companies](https://thehackernews.com/2026/12/us-unseals-shinyhunters-indictment-over.html)
- [Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)
- [Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)
- [ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)
- [Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)
- [ShinyHunters Suspect Accused of Plotting to Kill Former Google Researcher and Ex-Group Member](https://thehackernews.com/2026/12/shinyhunters-suspect-accused-of.html)
- [Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages](https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html)
- [Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks](https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html)
- [⚡ Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode Guessing and More](https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html)
- [Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)
- [Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html)
- [Investment Scam Spreads Android Rooting and iOS Malware Targeting 150+ Crypto Wallet Apps](https://thehackernews.com/2026/12/investment-scam-spreads-android-rooting.html)
- [Your Post-Quantum Migration Needs Five Deadlines](https://thehackernews.com/2026/12/your-post-quantum-migration-needs-five.html)
- [FBI Exposes North Korea-Linked Fake Blockchain Firm Linked to $6.3 Billion Binance Heist](https://thehackernews.com/2026/12/fbi-exposes-north-korea-linked-fake.html)

### BleepingComputer
- [US charges ShinyHunters members of operating BreachForums hacker forum](https://www.bleepingcomputer.com/news/security/us-charges-shinyhunters-members-over-breachforums-operation/)
- [Yazio data breach exposes personal data of 26.5 million users](https://www.bleepingcomputer.com/news/security/yazio-data-breach-exposes-personal-data-of-265-million-users/)
- [OpenAI pauses experimental AI model after agents plan wedding, go off-task](https://www.bleepingcomputer.com/news/security/openai-pauses-eim1-model-after-ai-agents-go-off-task-plan-wedding/)
- [AI-powered ARTEX attacks target US chipmakers, federal agencies](https://www.bleepingcomputer.com/news/security/ai-powered-artex-attacks-target-us-chipmakers-federal-agencies/)
- [LastPass warns of new phishing attacks targeting master passwords](https://www.bleepingcomputer.com/news/security/lastpass-warns-of-new-phishing-attacks-targeting-master-passwords/)
- [Coinbase discloses vendor data breach exposing KYC verification info](https://www.bleepingcomputer.com/news/security/coinbase-discloses-vendor-data-breach-exposing-kyc-verification-info/)
- [Why Infostealer-Stolen Passwords Outlive the Infection](https://www.bleepingcomputer.com/news/security/why-infostealer-stolen-passwords-outlive-the-infection/)
- [Nestlé data breach exposed information of 1 million accounts](https://www.bleepingcomputer.com/news/security/nestl-data-breach-exposed-information-of-1-million-accounts/)
- [European railway operator Eurostar discloses data breach](https://www.bleepingcomputer.com/news/security/european-railway-operator-eurostar-discloses-data-breach/)
- [Critical Keycloak flaw reportedly exploited to hijack accounts](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/)

### Krebs on Security
- [Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge](https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge/)

### Dark Reading
- [1Password Breach Illustrates the Dangers of Fake Interviews](https://www.darkreading.com/cyberattacks-data-breaches/1password-breach-dangers-fake-interviews)
- [Pig Butchering Scam Adds Mobile Malware to Steal Crypto, Keychains](https://www.darkreading.com/mobile-security/pig-butchering-scam-mobile-malware-crypto-keychains)
- [How SelectQuote Turned Compliance Into Better Access Control](https://www.darkreading.com/identity-access-management-security/how-selectquote-turned-compliance-better-access-control)
- [America's Cybersecurity Wake-Up Call](https://www.darkreading.com/cyber-risk/america-cybersecurity-wake-up-call)
- [Hollie Hennessy: OT has no air gap. Here's what leaders must fix](https://www.darkreading.com/ics-ot-security/hollie-hennessy-ot-has-no-air-gap-here-s-what-leaders-must-fix)
- [Theresa Lanowitz on AI-driven offensive security and cyber resilience](https://www.darkreading.com/cybersecurity-operations/theresa-lanowitz-on-ai-driven-offensive-security-and-cyber-resilience)
- [Rik Turner on AI's double-edged impact on cybersecurity and 2027 risks](https://www.darkreading.com/cybersecurity-operations/rik-turner-on-ai-s-double-edged-impact-on-cybersecurity-and-2027-risks)

### SecurityWeek
- [Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack](https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/)
- [Apple Resolves iOS Zero-Day Linked to Highly Targeted Attack](https://www.securityweek.com/apple-resolves-ios-zero-day-linked-to-highly-targeted-attack/)
- [AI Pushes Meta and Microsoft to Accelerate Post-Quantum Migration](https://www.securityweek.com/ai-pushes-meta-and-microsoft-to-accelerate-post-quantum-migration/)
- [2026: The Year Cybersecurity Changed Speed](https://www.securityweek.com/2026-the-year-cybersecurity-changed-speed/)
- [Quest Diagnostics Data Breach Impacts 2.45 Million People](https://www.securityweek.com/quest-diagnostics-data-breach-impacts-2-45-million-people/)
- [Max-Severity Vulnerabilities Patched in Apache Traffic Server](https://www.securityweek.com/max-severity-vulnerabilities-patched-in-apache-traffic-server/)
- [OpenAI Agents Went Off-Script as Anthropic Limits AI Research Capabilities](https://www.securityweek.com/openai-agents-went-off-script-as-anthropic-limits-ai-research-capabilities/)
- [British Tax Agency Data Breach Impacts 8.5 Million](https://www.securityweek.com/british-tax-agency-data-breach-impacts-8-5-million/)
- [Guitar Center Data Breach Hits Nearly 4.4 Million People](https://www.securityweek.com/guitar-center-data-breach-hits-nearly-4-4-million-people/)
- [Congress Rushes to Tighten AI Export Controls in Aftermath of Nvidia Investigations](https://www.securityweek.com/congress-rushes-to-tighten-ai-export-controls-in-aftermath-of-nvidia-investigations/)

### The Record
- [US unseals indictment of two alleged members of ShinyHunters cybercrime group](https://therecord.media/shinyhunters-breachforums-suspects-us-indictment-unsealed)
- [Quest Diagnostics says data stolen in cyberattack affects more than 2.4 million people](https://therecord.media/quest-cyberattack-data-sec)
- [Hackers target Libyan state-owned telecom provider, disrupting government services](https://therecord.media/libya-telecommunications-ltt-cyberattack-websites-disrupted)
- [Rail operator Eurostar discloses data breach involving third-party software provider](https://therecord.media/eurostar-cyberattack-europe-trains)

### Infosecurity Magazine
- [ICO Reprimands HMRC for Six-Year-Old Unpatched Flaw](https://www.infosecurity-magazine.com/news/ico-reprimands-hmrc-sixyearold/)
- [Eurostar Warns Travelers of Scams After Supplier App Incident](https://www.infosecurity-magazine.com/news/eurostar-supplier-app-incident/)
- [Fake IT Support Call Precedes Mass SharePoint Download](https://www.infosecurity-magazine.com/news/ontinue-teams-vishing-sharepoint/)
- [Microsoft Moves Post-Quantum Target to 2027, Citing AI Risks](https://www.infosecurity-magazine.com/news/microsoft-post-quantum-target-2027/)
- [Japanese Gaming Giant Konami Reveals Theft of Over Eight Million Records](https://www.infosecurity-magazine.com/news/japanese-game-konami-theft-eight/)
- [ICO Warns of Record Year for Cyber-Related Data Breaches](https://www.infosecurity-magazine.com/news/ico-record-year-cyberrelated-data/)
- [VulnCheck Flags Sharp Rise in Exploited Bugs, Exceeding CISA Figures](https://www.infosecurity-magazine.com/news/vulncheck-rise-kev-cve-2026-cisa/)

### CyberScoop
- [Unsealed indictment names 2 more members of ShinyHunters hacking group](https://cyberscoop.com/unsealed-indictment-shinyhunters-breachforums-french-men-charged/)
- [Section 702 spying powers re-upped temporarily, with some changes and an uncertain future](https://cyberscoop.com/fisa-section-702-temporary-six-month-reauthorization-june-2027/)
- [The AI-powered attack wave is real, but it’s built on old mistakes](https://cyberscoop.com/ai-powered-cyberattacks-artex-cyberstrike-ai-xalgorix-security-hygiene/)
- [Microsoft’s Nadella says cyber defense is becoming a ‘permanent tax’ on the world](https://cyberscoop.com/satya-nadella-microsoft-ai-cyber-defense-economics-permanent-tax/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [Breaking the Agentic Attack Lifecycle: Tactical Defense Against Agentic Offensive Frameworks](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/)

### Microsoft Security Blog
- [Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/)
- [Beyond ARTEX: What CyberStrikeAI teaches defenders about agentic offensive frameworks](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [1.1.1.1 Leaves Belgium: What About Your IoT Devices&#x3f;, (Tue, Dec 22nd)](https://isc.sans.edu/diary/rss/33648)
- [ISC Stormcast For Tuesday, December 22nd, 2026 https://isc.sans.edu/podcastdetail/10228, (Tue, Dec 22nd)](https://isc.sans.edu/diary/rss/33646)
- [How One Script Turned Thousands of Honeypot Events Into Attack Observations &#x5b;Guest Diary&#x5d;, (Mon, Dec 21st)](https://isc.sans.edu/diary/rss/33644)
- [ISC Stormcast For Monday, December 21st, 2026 https://isc.sans.edu/podcastdetail/10226, (Mon, Dec 21st)](https://isc.sans.edu/diary/rss/33642)

### Securelist (Kaspersky)
- [How I taught a fly to detect vishing emails](https://securelist.com/fruit-fly-connectome-versus-vishing-emails/122441/)
- [A structured approach to SIEM operations: from onboarding log sources to detecting incidents](https://securelist.com/structured-approach-to-siem-operations/122372/)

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
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal