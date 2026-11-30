# Winjit Daily TI Digest — 2026-11-30

_Auto-generated. Window: last ~24h. Fetched at 2026-11-30T13:12:13.836988+00:00Z_

**At a glance:** 0 new KEV · 85 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-138165 | 10.0 | 2.5% | A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file /flupl/nodered of the component Upload Handler. Executing a manipulation of the argument filename can lead t |
| CVE-2026-138223 | 10.0 | n/a | A security vulnerability has been detected in David-Crty Databasement up to 1.7.12. This impacts the function toast of the file app/Traits/Toast.php of the component Toast Notification Helper. The man |
| CVE-2026-138225 | 10.0 | n/a | A flaw has been found in D-Link R95 1.04B04Beta. Affected by this vulnerability is the function SetQoSHostInfo of the file /bin/ssi of the component DHMAPI SOAP Interface. This manipulation of the arg |
| CVE-2026-138226 | 10.0 | n/a | A vulnerability has been found in D-Link R95 1.04B04Beta. Affected by this issue is the function SetSecureDNSSettings of the file /bin/ssi of the component DHMAPI SOAP interface. Such manipulation of  |
| CVE-2026-138227 | 10.0 | n/a | A vulnerability was found in D-Link R95 1.04B04Beta. This affects the function SetTimeSettings of the file /bin/ssi of the component DHMAPI. Performing a manipulation of the argument TZLocation result |
| CVE-2026-138274 | 10.0 | n/a | A weakness has been identified in Tenda W12 3.0.0.7. The affected element is the function loginCheck of the file /bin/httpd of the component Web Management Interface. This manipulation causes improper |
| CVE-2026-138278 | 10.0 | n/a | A flaw has been found in D-Link DIR-X1860Z 1.0.7.260821.161908. This impacts the function hexString2bin of the file liblubus.so of the component routerd. Executing a manipulation of the argument key_i |
| CVE-2026-138279 | 10.0 | n/a | A vulnerability has been found in D-Link DIR-X1860Z 1.0.7.260821.161908. Affected is an unknown function of the file /www/cgi-bin/telnet. The manipulation of the argument x leads to os command injecti |
| CVE-2026-138280 | 10.0 | n/a | A vulnerability was found in Tenda FH1201 1.2.0.19(946). Affected by this vulnerability is the function authSecurityHandler of the file /login.asp. The manipulation results in improper authentication. |
| CVE-2026-138286 | 10.0 | n/a | A vulnerability was detected in ComputerUseAgent AutoCua up to 0.1.9. The affected element is the function _is_owner_chat of the file AutoCua/mac/remote_connection/telegram/service.py of the component |
| CVE-2026-138287 | 10.0 | n/a | A flaw has been found in D-Link DSL-2640B 3.0.6.0.41. The impacted element is the function cgiPortMapQrySwitch of the file portmapcfg.cmd of the component Endpoint. This manipulation of the argument p |
| CVE-2026-138288 | 10.0 | n/a | A vulnerability has been found in D-Link DSL-2640B 3.0.6.0.41. This affects the function cgiWanCfg of the file /wancfg.cmd. Such manipulation of the argument ifname leads to os command injection. The  |
| CVE-2026-138290 | 10.0 | n/a | A vulnerability was determined in D-Link DSL-2640B 3.0.6.0.41. Affected is the function scoutflt/scinflt of the component IP Filter. Executing a manipulation of the argument srcAddr can lead to os com |
| CVE-2026-138355 | 10.0 | n/a | A vulnerability has been found in D-Link R95 1.04B04Beta. This impacts the function SetTriggerPPPoEValidate of the file /bin/ssi of the component DHMAPI SOAP Handler. The manipulation of the argument  |
| CVE-2026-138361 | 10.0 | n/a | A security vulnerability has been detected in D-Link R18 1.20.B01. This issue affects the function is_session_valid of the file /bin/httpd of the component DHMAPI. The manipulation of the argument API |
| CVE-2026-138362 | 10.0 | n/a | A vulnerability was detected in D-Link R18 A1 1.20.B01. Impacted is the function GetDeviceSettings of the component httpd. The manipulation results in stack-based buffer overflow. The attack may be la |
| CVE-2026-138365 | 10.0 | n/a | A vulnerability was found in D-Link R18 A1 1.20.B01. This affects the function is_session_valid of the file /bin/httpd. Performing a manipulation results in stack-based buffer overflow. The attack is  |
| CVE-2026-138366 | 10.0 | n/a | A vulnerability was determined in D-Link R18 A1 1.20.B01. This impacts the function GetDeviceSettings_put of the component httpd. Executing a manipulation of the argument Target can lead to stack-base |
| CVE-2026-138391 | 10.0 | n/a | A vulnerability has been found in D-Link DI-8100 16.07.26A1. Affected by this issue is the function httpd_do_recv of the file /usr/sbin/jhttpd. The manipulation leads to heap-based buffer overflow. Th |
| CVE-2026-138407 | 10.0 | n/a | A vulnerability has been found in Beetel 777VR1 Broadband Router 01.00.09/01.00.09_55. This issue affects some unknown processing of the component Router Management Console. The manipulation leads to  |
| CVE-2026-138417 | 10.0 | n/a | A vulnerability was determined in Tenda AX9 22.03.01.46. This issue affects the function system of the file /goform/setMacFilterCfg of the component Web Management Backend. Executing a manipulation of |
| CVE-2026-138102 | 9.9 | 2.2% | A security vulnerability has been detected in D-Link DIR-620S 4.0.2. This vulnerability affects unknown code of the file /usr/sbin/anweb of the component Diagnostic Handler. The manipulation of the ar |
| CVE-2026-138199 | 9.9 | 1.9% | A vulnerability was found in D-Link DIR-629 1.03.B01 CN. This affects the function dhcps4start of the file /etc/services/DHCPS/dhcpserver.php of the component DHCP Server. The manipulation of the argu |
| CVE-2026-138201 | 9.9 | 1.8% | A vulnerability was identified in D-Link DIR-629 1.03.B01_CN. Affected is an unknown function of the file /etc/services/DEVICE.TIME.php of the component NTP Time Service. Such manipulation of the argu |
| CVE-2026-138289 | 9.9 | n/a | A vulnerability was found in D-Link DSL-2640B 3.0.6.0.41. This impacts the function SecCfgMngr::setDmzHost of the component DMZ Host Handler. Performing a manipulation of the argument address results  |
| CVE-2026-138445 | 9.9 | n/a | Umami through 3.5.0 contains an sql injection vulnerability that allows share token holders or authenticated users to inject SQL by supplying a crafted prefix field in Reports API object filters. Atta |
| CVE-2026-138354 | 9.9 | n/a | A flaw has been found in Tenda AC6 15.03.05.19. This affects the function GetValue in the library libCfm.so of the file /bin/httpd of the component Configuration Management. Executing a manipulation o |
| CVE-2026-138357 | 9.9 | n/a | A vulnerability was determined in D-Link DMS-3130 and DXS-3130 1.20.P006. Affected by this vulnerability is an unknown functionality of the file 898_ssl_global.lua of the component SSL Certificate Imp |
| CVE-2026-138358 | 9.9 | n/a | A vulnerability was identified in D-Link DMS-3130 and DXS-3130 1.20.P006. Affected by this issue is the function http_import_nuclias_manager_profile of the file 464_Nuclias_Manager_Settings.lua of the |
| CVE-2026-138392 | 9.9 | n/a | A vulnerability was found in Tenda CP3 Pro 27.5.52.101. This affects the function CNetApp::OnConfigNetwork of the file /bin/Kylin. The manipulation results in command injection. The attack may be laun |
| CVE-2026-138416 | 9.9 | n/a | A vulnerability was found in D-Link R15 1.22.01. This vulnerability affects the function save_CSID_SetDeviceSettings of the file /bin/httpd of the component DHMAPI. Performing a manipulation of the ar |
| CVE-2017-20292 | 9.8 | n/a | Cerio DT-300N CenOS 3.0 firmware through 1.1.12 contains an undocumented operator web account with hard-coded default password 1234 that allows unauthenticated attackers to log in. Attackers can authe |
| CVE-2026-127148 | 9.8 | n/a | The CmpChannelMgr and CmpChannelMgrEmbedded components of the CODESYS Control runtime system performs improper length checking when handling online service packets, resulting in an out-of-bounds write |
| CVE-2026-138356 | 9.1 | n/a | A vulnerability was found in D-Link DMS-3130 and DXS-3130 1.20.P006. Affected is an unknown function of the file application/webroot/lua/DataStore/369_copyfile.lua. The manipulation of the argument ht |
| CVE-2026-138650 | 8.8 | n/a | Property Management System developed by ChanGate has a SQL Injection vulnerability. Authenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents. |
| CVE-2026-138651 | 8.8 | n/a | Property Management System developed by ChanGate has a SQL Injection vulnerability, allowing authenticated remote attackers to inject arbitrary SQL commands to read, modify, and delete database conten |
| CVE-2026-136125 | 8.7 | n/a | A flaw was found in OpenShift's cluster-ingress-operator. The `openshift-ingress-operator-sail-library` ClusterRole, applied when the GatewayAPIWithoutOLM feature is enabled, granted the `escalate` an |
| CVE-2026-127071 | 8.1 | n/a | The affected products contain a use-after-free vulnerability in the WebSocket handling of the web server component. An unauthenticated remote attacker can send specially crafted WebSocket frames to tr |
| CVE-2026-138444 | 7.8 | n/a | CHGNet through 0.4.2 contains an insecure deserialization vulnerability that allows attackers to execute code because CHGNet.from_file() calls torch.load() with weights_only=False. Attackers can suppl |
| CVE-2026-138099 | 7.5 | 0.7% | A vulnerability was identified in Tenda AC10U 1.18.6. Affected by this vulnerability is the function readUsb of the component ATE Service. Such manipulation leads to out-of-bounds write. The attack ca |
| CVE-2026-138374 | 7.5 | n/a | AsyncSSH 2.7.0 before 2.24.2 contains an argument injection vulnerability that allows attackers supplying host or user names to add arguments to the local proxy program by embedding whitespace or quot |
| CVE-2026-138282 | 7.5 | n/a | A vulnerability was identified in Tenda FH1201 1.2.0.19(946). This affects the function TendaAte of the file /goform/ate. Such manipulation leads to stack-based buffer overflow. The attack can be exec |
| CVE-2026-138284 | 7.5 | n/a | A weakness has been identified in Tenda FH1201 1.2.0.19(946). This issue affects the function authSecurityHandler of the file /bin/httpd of the component Login Authentication Handler. Executing a mani |
| CVE-2026-138285 | 7.5 | n/a | A security vulnerability has been detected in Tenda FH1201 1.2.0.19(946). Impacted is the function webCgiGetUploadFile of the file /cgi-bin/UploadCfg of the component Httpd Service. The manipulation o |
| CVE-2026-138311 | 7.5 | n/a | A weakness has been identified in RT-Thread 5.3.0. This impacts the function get_rx_value64_of of the file components/dfs/dfs_v1/filesystems/9pfs/dfs_9pfs.c of the component 9PFS Filesystem Driver. Th |
| CVE-2026-127072 | 7.5 | n/a | The affected products perform insufficient validation of length values when processing WebVisu HTTP or WebSocket requests, resulting in an integer underflow. An unauthenticated remote attacker can exp |
| CVE-2026-127169 | 7.5 | n/a | The affected products do not properly handle certain return values generated during TCP connection processing. An unauthenticated remote attacker can send specially crafted TCP connection requests tha |
| CVE-2026-127170 | 7.5 | n/a | The affected products contain a memory leak in the packet processing of the network stack. An unauthenticated remote attacker can send specially crafted UDP packets to exhaust available packet buffers |
| CVE-2026-79626 | 7.5 | n/a | The affected products contain a use-after-free vulnerability in the WebSocket handling of the web server component. An unauthenticated remote attacker can send a specially crafted WebSocket frame that |
| CVE-2026-115405 | 7.5 | n/a | An out-of-bounds read in the BACnet NPDU parser of the bacrouter service allows an unauthenticated remote attacker to crash the service via a crafted BACnet Network Layer message of type 0x14 with an  |
| CVE-2026-115406 | 7.5 | n/a | An out-of-bounds read in the BACnet NPDU parser of the bacrouter service allows an unauthenticated remote attacker to crash the service via a single crafted, truncated NPDU sent to UDP port 47808, res |
| CVE-2026-138378 | 7.4 | n/a | react-native-pure-jwt before 3.1.1 on Android contains a signature verification bypass vulnerability that allows unauthenticated attackers to forge tokens because RNPureJwtModule decode() calls JJWT p |
| CVE-2026-138093 | 7.3 | 0.4% | A weakness has been identified in alexander-torosh yona-cms up to 0.5.0. This issue affects the function loginAction of the file app/modules/Admin/Controller/IndexController.php of the component Admin |
| CVE-2026-138096 | 7.3 | 0.6% | A vulnerability has been found in weison-tech yii2-cms up to 1.0.2. This affects an unknown function of the file protected/core/config/web.php of the component Admin Auto-Login Identity Cookie. The ma |
| CVE-2026-138097 | 7.3 | 0.4% | A vulnerability was found in weison-tech yii2-cms up to 1.0.2. This impacts the function isActive of the file AccessControl.php of the component RBAC Admin Module. The manipulation results in missing  |
| CVE-2026-138098 | 7.3 | 0.4% | A vulnerability was determined in weison-tech yii2-cms up to 1.0.2. Affected is an unknown function of the file protected/core/config/common.php of the component RBAC Authorization. This manipulation  |
| CVE-2026-138100 | 7.3 | 0.4% | A security flaw has been discovered in MassGen up to 0.1.97. Affected by this issue is the function __init__ of the file massgen/filesystem_manager/_filesystem_manager.py. Performing a manipulation re |
| CVE-2026-138103 | 7.3 | 0.4% | A vulnerability was detected in ssssssss-team magic-api up to 2.2.2. This issue affects the function saveFile of the file MagicResourceController.java of the component magic-api-core resource save API |
| CVE-2026-138105 | 7.3 | 0.5% | A vulnerability has been found in ssssssss-team magic-api 2.2.2. The affected element is an unknown function of the file /magic/web/datasource/jdbc/test of the component Datasource JDBC Test Endpoint. |
| CVE-2026-138109 | 7.3 | 0.5% | A security flaw has been discovered in davenardella snap7 up to 1.4.3. Affected is the function TS7Worker::PerformFunctionWrite of the file src/core/s7_server.cpp of the component S7 Server WriteVar R |
| CVE-2026-138111 | 7.3 | 0.4% | A security vulnerability has been detected in Armur-Ai Pentest-Swarm-AI up to 0.3.7. Affected by this issue is the function executeWithVars of the file internal/agent/exploit/executor.go of the compon |
| CVE-2026-138112 | 7.3 | 0.4% | A vulnerability was detected in metadist synaplan up to 5.6.6. This affects the function createApiKey of the file backend/src/Controller/LegacyApiController.php of the component Legacy API Endpoint. P |
| CVE-2026-138113 | 7.3 | 0.5% | A flaw has been found in metadist synaplan up to 5.6.6. This vulnerability affects the function getUserIdFromRequest of the file backend/src/Controller/LegacyApiController.php of the component Legacy  |
| CVE-2026-138166 | 7.3 | 0.5% | A vulnerability has been found in wxiaoqi Spring-Cloud-Platform up to 3.0. Affected by this vulnerability is the function RsaKeyHelper.generateKey of the file ace-modules/ace-admin/src/main/resources/ |
| CVE-2026-138200 | 7.3 | 0.5% | A vulnerability was determined in D-Link DIR-629 1.03.B01. This impacts the function hedwigcgi_main of the file hedwig.cgi of the component Router Firmware. This manipulation causes code injection. It |
| CVE-2026-138202 | 7.3 | 0.4% | A security flaw has been discovered in Marmotedu iam up to 1.6.3. Affected by this vulnerability is the function newJWTAuth of the file configs/iam-apiserver.yaml of the component iam-apiserver. Perfo |
| CVE-2026-138218 | 7.3 | n/a | A vulnerability was found in itsourcecode Stock Management System 1.0. This issue affects some unknown processing of the file /orders.php?o=editOrd. The manipulation of the argument i results in sql i |
| CVE-2026-138219 | 7.3 | n/a | A vulnerability was determined in itsourcecode Stock Management System 1.0. Impacted is an unknown function of the file index.php of the component Login Form. This manipulation of the argument Usernam |
| CVE-2026-138306 | 7.3 | n/a | A flaw has been found in Youzan ZanProxy up to 5.1.0. This vulnerability affects the function Add of the file src/core/manager/controller/plugin.ts of the component Plugin Installation. This manipulat |
| CVE-2026-138309 | 7.3 | n/a | A vulnerability was identified in lettoz libnodave up to 0.8.5. The impacted element is the function _daveSetupReceivedPDU of the file nodave.c of the component S7 Response PDU Handler. The manipulati |
| CVE-2026-138331 | 7.3 | n/a | A security flaw has been discovered in GopeedLab Gopeed up to 2.0.0-beta.3. The affected element is the function DoProxy of the file pkg/rest/api.go of the component Web Proxy Endpoint. Performing a m |
| CVE-2026-138332 | 7.3 | n/a | A weakness has been identified in xlang-ai OpenAgents up to ff2e46440699af1324eb25655b622c4a131265bb. The impacted element is the function run_program_local of the file real_agents/data_agent/evaluati |
| CVE-2026-138335 | 7.3 | n/a | A flaw has been found in cshum imagor up to 1.9.12. Affected is the function Path of the file storage/filestorage/filestorage.go. This manipulation causes path traversal. The attack is possible to be  |
| CVE-2026-138389 | 7.3 | n/a | A vulnerability was detected in agent0ai agent-zero up to 2.16. Affected is the function requires_auth of the file helpers/api.py of the component Authentication middleware. Performing a manipulation  |
| CVE-2026-138394 | 7.3 | n/a | A vulnerability was identified in romzes13 WorkOrderCMS 0.1.0. This issue affects the function deleteWorkorder of the file WorkorderImpl.php. Such manipulation of the argument ID leads to sql injectio |
| CVE-2026-138395 | 7.3 | n/a | A security flaw has been discovered in Black-coffe easy-php-cms 4ca1f761d05fd819b202daf1355ff46881a8f93a/acbb257b2afbf148c8e193d26f277183773572b5. Impacted is the function selectPostFromPostsWithUsers |
| CVE-2026-138396 | 7.3 | n/a | A weakness has been identified in Black-Coffe easy-php-cms 4ca1f761d05fd819b202daf1355ff46881a8f93a/acbb257b2afbf148c8e193d26f277183773572b5. The affected element is the function selectOne of the file |
| CVE-2026-138397 | 7.3 | n/a | A security vulnerability has been detected in anshikasharma09 Blood-Bank-Management-System 1.0. The impacted element is an unknown function of the file hospitalReg.php of the component Hospital Regist |
| CVE-2026-138402 | 7.3 | n/a | A vulnerability was determined in anshikasharma09 Blood-Bank-Management-System up to 39e2aab0cd81a811e520cb63caab68d9dc28583f. Affected by this issue is some unknown functionality of the file deleteit |
| CVE-2026-138412 | 7.3 | n/a | A security vulnerability has been detected in 0957822 reserve-system ad5e485ad450fdf51485ff4753fbd63e40699152. Affected is an unknown function of the file includes/reserve.inc.php. The manipulation of |
| CVE-2026-127167 | 7.2 | n/a | The CmpLinuxRTDiag component of the CODESYS Control runtime system for Linux performs improper length checking when handling PLC shell requests. By sending a specially crafted request, an authenticate |
| CVE-2026-115404 | 7.2 | n/a | An OS command injection in the ubr_restore endpoint allows a remote attacker with administrative privileges to inject arbitrary OS commands via a crafted filename, which are executed with root privile |
| CVE-2015-20131 | 7.1 | n/a | D-Link DIR-820L rev A before 1.06B02 and rev B before 2.03B01 contain a missing authentication vulnerability in the ncc2 tftpd_ready hook that lets unauthenticated attackers start a TFTP server. Attac |
| CVE-2026-127149 | 7.1 | n/a | The CmpRedundancy component of the CODESYS Control runtime system does not sufficiently verify authorization for redundancy-related operations. An authenticated, low-privileged remote attacker can exp |
| CVE-2026-138382 | 7.0 | n/a | Open Asset Import Library (assimp) 5.3.0 through 6.0.6 contains a use-after-free and double free vulnerability in the IRR importer (IRRLoader.cpp) caused by stale camera and light pointers. Attackers  |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-6v3g-mp55-g9hw | CVE-2026-138421 | low | A security vulnerability has been detected in youseries UReport up to 2.2.9. This affects the... |
| GHSA-852g-5687-f5j4 | CVE-2026-81069 | low | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Use of... |
| GHSA-fv73-h35x-2rr7 | CVE-2026-67090 | low | HCL ZIE for Web is affected by an Inadequate Session Timeout vulnerability, as user sessions... |
| GHSA-6f55-rwr8-cx88 | CVE-2026-138420 | low | A weakness has been identified in youseries UReport up to 2.2.9. The impacted element is the... |
| GHSA-xr87-2rpx-q42m | CVE-2026-66991 | low | Cookie Missing HttpOnly and SameSite Attributes vulnerability affects HCL ZIE for Web as the the... |
| GHSA-mhhm-34g8-j8rp | CVE-2026-138418 | low | A vulnerability was identified in youseries UReport up to 2.2.9. Impacted is the function service... |
| GHSA-h65c-h833-7cx5 | CVE-2026-67094 | low | HCL ZIE for Web is affected by an Autocomplete Enabled vulnerability. This could allow sensitive... |
| GHSA-5jqp-rc23-6528 | CVE-2026-133643 | unknown | Improper neutralization of input during web page generation ('Cross-site Scripting')... |
| GHSA-c4ww-8wjx-7f4w | CVE-2026-133644 | unknown | Incorrect authorization vulnerability in Apache Struts. An action can restrict which HTTP methods... |
| GHSA-g5q8-89f5-g4rf | CVE-2026-138419 | low | A security flaw has been discovered in youseries UReport up to 2.2.9. The affected element is the... |
| GHSA-3xhv-rg28-9w64 | CVE-2026-133639 | unknown | Improper neutralization of input during web page generation ('Cross-site Scripting')... |
| GHSA-mxcr-j5q5-7m98 | CVE-2026-133642 | unknown | Interpretation conflict vulnerability in Apache Struts. When deciding which action a request... |
| GHSA-3xq8-3rrq-3chv | CVE-2025-59850 | low | HCL CAMWorks is affected by an Insecure Binary Compilation vulnerability where an attacker could... |
| GHSA-33cv-52c3-g6g9 | CVE-2026-133638 | unknown | Cross-site request forgery (CSRF) vulnerability in Apache Struts. If the application uses the... |
| GHSA-mq7h-p8jq-h3pp | CVE-2026-133640 | unknown | Asymmetric resource consumption (amplification) vulnerability in Apache Struts. The fix released... |
| GHSA-pmmp-pcg7-2wrm | CVE-2026-81065 | low | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains a Use of... |
| GHSA-2www-j5fx-7287 | CVE-2026-133637 | unknown | Improper neutralization of special elements used in an expression language statement ('Expression... |
| GHSA-jp9r-7grj-9p54 | CVE-2026-81068 | critical | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper... |
| GHSA-64c2-wg8j-rjw6 | CVE-2026-81064 | low | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an... |
| GHSA-f5c2-qw6g-xv3j | CVE-2026-81067 | low | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an... |
| GHSA-xmfx-v6r5-vm54 | CVE-2026-81063 | low | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper... |
| GHSA-2w3j-hfc2-8259 | CVE-2026-138417 | critical | A vulnerability was determined in Tenda AX9 22.03.01.46. This issue affects the function system... |
| GHSA-3c7m-7p78-hpgx | CVE-2026-81062 | high | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper... |
| GHSA-997h-9624-hv9r | CVE-2026-81066 | high | Dell Secure Connect Gateway - Virtual Edition, versions prior to 5.36.00.16, contains an Improper... |
| GHSA-6c5p-fc94-w7q4 | CVE-2026-133641 | unknown | Asymmetric resource consumption (amplification) vulnerability in Apache Struts. When a request... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Walmart, Inc. | Inception | US | 2026-11-30T05:22:30.101710+00:00 |
| Garcia Law, LLC | rhysida | US | 2026-11-29T13:19:04.030289+00:00 |
| NeedThese | incransom | US | 2026-11-30T00:56:10.849048+00:00 |
| Foxxcon | Whitearmor |  | 2026-11-29T12:58:39.651647+00:00 |
| GMG Group | rhysida | GB | 2026-11-29T10:26:36.356266+00:00 |
| Koba Kensetsu Co., Ltd. | incransom | JP | 2026-11-30T00:55:51.696935+00:00 |
| Myler & Szczypka | incransom | US | 2026-11-30T00:55:32.433053+00:00 |
| Sakurai Trading Co., Ltd. | incransom | JP | 2026-11-30T00:55:13.419935+00:00 |
| Arrows Corporation Co., Ltd. | incransom | JP | 2026-11-30T00:54:54.164708+00:00 |
| www.laalaalkuwait.com | Eclipse | KW | 2026-11-29T19:51:32.812125+00:00 |
| High Rise Financial LLC | qilin | US | 2026-11-29T19:21:42.937824+00:00 |
| Digital Software & Solutions | qilin | ES | 2026-11-29T19:21:03.285803+00:00 |
| Illinois Telephone | qilin | US | 2026-11-29T16:52:59.645435+00:00 |
| cfm.com.mx | Eclipse | MX | 2026-11-29T16:21:34.819132+00:00 |
| Ghana Civil Aviation Authority | Eclipse | GH | 2026-11-29T13:51:51.704443+00:00 |
| Legacy Group Holdings | qilin | AU | 2026-11-29T13:16:14.976412+00:00 |
| WRLD Capital Holdings Inc. | qilin | US | 2026-11-29T13:15:44.954647+00:00 |
| Gibson Hill, P.C. law firm (Houston, Texas) | rhysida | US | 2026-11-28T22:42:33.417363+00:00 |
| netprevencion.app | Puppeteer | AR | 2026-11-28T16:54:55.084871+00:00 |
| Chaparral Software | rhysida |  | 2026-11-28T16:08:41.354136+00:00 |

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
| 193.47.62.153 | 10 |
| 18.218.118.203 | 9 |
| 64.62.197.107 | 9 |
| 167.94.146.56 | 9 |
| 167.94.146.57 | 9 |
| 167.94.146.63 | 9 |
| 2.57.121.112 | 8 |
| 2.57.122.164 | 8 |
| 2.57.122.166 | 8 |
| 35.206.181.209 | 8 |
| 62.60.130.148 | 8 |
| 64.62.197.32 | 8 |
| 64.62.197.62 | 8 |
| 64.62.197.152 | 8 |
| 66.132.186.183 | 8 |
| 66.132.195.59 | 8 |
| 66.132.195.107 | 8 |
| 69.5.169.98 | 8 |

### OpenPhish (live phishing URLs)
- https://kie3ei-5.lulitagood544305gw10tr7g.workers.dev/
- http://kie3ei-7.lulitagood544305gw10tr7g.workers.dev/
- https://kie3ei-13.lulitagood544305gw10tr7g.workers.dev/
- https://ktp3ze-5.innapreston544306gwtjh64s.workers.dev/
- https://q1zjz-6lnmi2-xn9-yr4c-hapuo.pages.dev/
- http://sp5ct12-kelvuno-biz.pages.dev/
- https://sp5ct12-ranzelo-biz-2k7.pages.dev/
- http://sp5ct12-lumkuni-biz.pages.dev/
- http://sp5ct12-kulvako-biz.pages.dev/
- https://sp5ct12-kelmako-biz.pages.dev/
- http://sp5ct12-dorvuni-biz.pages.dev/
- https://sp5ct12-zavmelo-biz.pages.dev/
- http://sp5ct12-zolmavi-biz.pages.dev/
- http://sp5ct12-kormelo-biz.pages.dev/
- https://sp5ct12-lormeko-biz.pages.dev/
- https://instagram-clone-simple.vercel.app/
- http://sp5ct12-zavkelo-biz.pages.dev/
- https://sp5ct12-lumkori-biz.pages.dev/
- http://sp5ct12-velmuko-biz.pages.dev/
- https://sp5ct12-vazmero-biz.pages.dev/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 8.5 | https://deathorgloryi.com/sp/ |
| 7.4 | https://blank-webpage-4psmw8.publish.render.ai/ |
| 6.8 | https://maxis-one.my.id/max |
| 8.7 | https://kontabontang1794263724204.0480074.misitiohostgator.com/ALpolc/home/fi-phone.php |
| 7.2 | https://deathorgloryi.com/sp/download.html |
| 6.6 | https://maxis-ai.my.id/max |
| 6.7 | https://sdrystly.com |
| 6.5 | https://starteled.iceiy.com/vole.html |
| 8.3 | https://freefireoffers.vercel.app/ |
| 5.3 | https://www.brt-hl.eu.cc/it/ |
| 4 | https://bns3jidu87c9u.s3.ap-northeast-3.amazonaws.com/kyoukaikenpo.apk |
| 7.2 | https://revorafunds.com/ |
| 4.5 | https://ip5ul8uypjbe9.s3.ap-northeast-3.amazonaws.com/kyoukaikenpo.apk |
| 4.2 | https://6oxdv52u24thsbsv.s3.ap-northeast-3.amazonaws.com/kyoukaikenpo.apk |
| 5.5 | https://www.brt-hs.eu.cc/it/ |
| 7.8 | https://xfinity-voice-message.framer.website/ |
| 4.9 | https://www.brt-cdn.eu.cc/it/ |
| 5.2 | https://www.brt-ops.eu.cc/it/ |
| 4.8 | https://www.brt-hw.eu.cc/it/ |
| 5.2 | https://www.brt-hx.eu.cc/it/ |

### SSL Blacklist (abuse.ch — certs tied to malware/botnet C2)
| SHA1 | Info |
|---|---|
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
| 3ec4de7981b35b599489e6131411bfab779a3993 | Vidar C&C |
| 5531f1af029fc7cccf27c690b6e38a11689308e6 | Vidar C&C |
| 07afce465ef29e5bd8b2bf1c86e81cfe37424878 | PureLogsStealer C&C |
| 040ebeff29b5e3f41e6013e783035be7666fcc53 | WeedStealer C&C |
| 9112f43d7b63c2165e9d4f5e0a4b0fbeb2655e23 | PureLogsStealer C&C |
| 7b9d238f14baeab95bdaf3180491bfe280ce44f3 | OffLoader C&C |
| 2e1c386f86155aa8886428c40f01681c692f286f | FunStealer C&C |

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
- 1.117.70.64
- 1.117.72.220
- 1.12.207.124
- 1.12.238.78
- 1.12.55.80
- 1.12.70.212
- 1.13.79.149
- 1.14.43.237
- 1.14.64.225
- 1.141.32.230
- 1.15.233.116
- 1.162.233.116
- 1.162.242.67
- 1.192.216.175
- 1.209.148.143
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74

### CINS Army (poorly-rated IPs)
- 1.13.17.224
- 1.13.91.16
- 1.14.3.170
- 1.15.14.29
- 1.170.195.220
- 1.189.41.213
- 1.193.63.117
- 1.193.63.156
- 1.193.63.239
- 1.193.63.245
- 1.198.30.247
- 1.20.151.114
- 1.20.163.235
- 1.20.186.132
- 1.208.108.242
- 1.24.16.101
- 1.24.16.106
- 1.24.16.112
- 1.24.16.118
- 1.24.16.12

## News (last ~36h, across outlets)
### The Hacker News
- [ThreatBook Kills Open-Source Version of CyberStrikeAI After Hackers Use It to Automate Attacks](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html)
- [Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html)
- [Android Malware Targets 182 Banks and Uses AI to Find Victims With the Most Money](https://thehackernews.com/2026/11/android-malware-targets-182-banks-and.html)
- [Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html)

### BleepingComputer
- [Insurance provider Pacific Blue Cross investigates cyberattack](https://www.bleepingcomputer.com/news/security/insurance-provider-pacific-blue-cross-investigates-cyberattack/)
- [AI-powered React2Keys campaign steals secrets from 400 organizations](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)
- [Com group leader gets 14.5 years for blackmailing young girls](https://www.bleepingcomputer.com/news/security/com-group-leader-gets-145-years-for-blackmailing-young-girls/)
- [RuneScape dev discloses breach, warns players to change passwords](https://www.bleepingcomputer.com/news/security/runescape-devs-warn-players-to-change-their-passwords-after-breach/)
- [easyDNS data breach exposes customer personal info, AWS keys](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)
- [New Balance Japan suffers breach exposing 3.7 million customer records](https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/)
- [Webz.io launches self-service dark web APIs with free monthly credits](https://www.bleepingcomputer.com/news/security/webzio-launches-self-service-dark-web-apis-with-free-monthly-credits/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
_No new items / feed unavailable this run._

### SecurityWeek
- [Quantum and Cybersecurity – Everything You Wanted to Know, but Were Afraid to Ask](https://www.securityweek.com/quantum-and-cybersecurity-everything-you-wanted-to-know-but-were-afraid-to-ask/)
- [Boston Scientific Data Breach Exposes 177,000 People](https://www.securityweek.com/boston-scientific-data-breach-exposes-177000-people/)
- [UK’s Biggest-Spending Government Department Confirms It Was Hit by a Cyberattack](https://www.securityweek.com/uks-biggest-spending-government-department-confirms-it-was-hit-by-a-cyberattack/)
- [Hackers Got Into the Air Force Cloud Computing System but Critical Parts Not Impacted](https://www.securityweek.com/hackers-got-into-the-air-force-cloud-computing-system-but-critical-parts-not-impacted/)

### The Record
_No new items / feed unavailable this run._

### Infosecurity Magazine
- [AI-Linked Attack on College Board Disrupts Financial Aid Applications](https://www.infosecurity-magazine.com/news/ai-attack-college-board-financial/)
- [Boston Scientific Notifies Customers About Personal Data Breach](https://www.infosecurity-magazine.com/news/boston-scientific-customers/)
- [New Balance Japan Discloses Cyber Incident Affecting Online Store Customers](https://www.infosecurity-magazine.com/news/new-balance-japan-breach/)

### CyberScoop
- [Train as you fight: Why government cyber readiness must be practiced, not assumed](https://cyberscoop.com/government-cyber-readiness-realistic-exercises/)
- [Cryptographers form review group in the midst of rumors over encryption discoveries](https://cyberscoop.com/cryptography-incident-review-group-ai-encryption-rumors/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
- [Defending against ARTEX with Microsoft Perception](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Monday, November 30th, 2026 https://isc.sans.edu/podcastdetail/10196, (Mon, Nov 30th)](https://isc.sans.edu/diary/rss/33558)
- [Backdoored PHP Obfuscator, (Sun, Nov 29th)](https://isc.sans.edu/diary/rss/33556)
- [Holiday Hack Challenge 2026 is Now Open, (Sun, Nov 29th)](https://isc.sans.edu/diary/rss/33544)
- [&#x26;#xa;YARA-X 1.24.0 &#x26; YARA-X 1.25.0 Release, (Sun, Nov 29th)](https://isc.sans.edu/diary/rss/33542)
- [Wireshark 4.6.10 Released, (Sun, Nov 29th)](https://isc.sans.edu/diary/rss/33540)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

### CrowdStrike Blog
- [CrowdStrike Accelerates the Shift to the Agentic SOC](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-gartner-mq-isoc/)
- [Securing Employees&rsquo; AI Use Requires a Unified Architecture](https://www.crowdstrike.com/en-us/blog/securing-employees-ai-use-requires-unified-architecture/)
- [Reprioritizing Automated Leads with CrowdStrike Signal](https://www.crowdstrike.com/en-us/blog/reprioritizing-automated-leads-crowdstrike-signal/)
- [Java4Shell (CVE-2026-114938): CrowdStrike Detects Exposure and Post-Exploitation Activity](https://www.crowdstrike.com/en-us/blog/crowdstrike-helps-protect-against-java4shell-cve-2026-114938/)
- [NGINX2Root: Identify and Protect with the CrowdStrike Falcon Platform](https://www.crowdstrike.com/en-us/blog/crowdstrike-helps-protect-against-nginx2root-cve-2026-123007/)
- [CrowdStrike Is Building the Engine of the Agentic SOC with Falcon Next-Gen SIEM](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-gartner-mq-siem/)
- [CrowdStrike Brings the Human Advantage to AI Detection and Response](https://www.crowdstrike.com/en-us/blog/crowdstrike-brings-human-advantage-aidr/)
- [Hidden in the Weights: Supply Chain Risk from Backdoored LoRA Models](https://www.crowdstrike.com/en-us/blog/supply-chain-risk-from-backdoored-lora-models/)
- [Inside Falcon AI Gateway: One Control Point for AI Traffic](https://www.crowdstrike.com/en-us/blog/falcon-ai-gateway-one-control-point-for-ai-traffic/)
- [CrowdStrike Named a Leader in the 2026 IDC MarketScape for Worldwide Augmented Identity Security Solutions](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-idc-marketscape-worldwide-augmented-identity-security-solutions/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal