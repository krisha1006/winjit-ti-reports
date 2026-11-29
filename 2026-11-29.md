# Winjit Daily TI Digest — 2026-11-29

_Auto-generated. Window: last ~24h. Fetched at 2026-11-29T11:41:38.307173+00:00Z_

**At a glance:** 0 new KEV · 45 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-138005 | 10.0 | 3.3% | A vulnerability was detected in TRENDnet TEW-751DR 1.03B01. Affected by this vulnerability is the function gena.php::GENA_notify_init of the file htdocs/upnpinc/gena.php of the component UPnP Event Ha |
| CVE-2026-138082 | 10.0 | n/a | A vulnerability has been found in Tenda AC10U 15.03.06.48_multi_TDE01. This vulnerability affects the function ate_ifconfig_set of the file /bin/httpd of the component ATE Service. Such manipulation l |
| CVE-2026-138090 | 10.0 | n/a | A vulnerability was determined in Tenda AC10U 15.03.06.48. Affected by this issue is the function ate_ifconfig_set of the file /bin/httpd of the component ATE Service. Executing a manipulation can lea |
| CVE-2026-138091 | 10.0 | n/a | A vulnerability was identified in Tenda AC10U 15.03.06.48. This affects the function TendaTelnet of the file /goform/telnet of the component Web UI. The manipulation leads to missing authentication. T |
| CVE-2026-138165 | 10.0 | n/a | A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file /flupl/nodered of the component Upload Handler. Executing a manipulation of the argument filename can lead t |
| CVE-2026-138102 | 9.9 | n/a | A security vulnerability has been detected in D-Link DIR-620S 4.0.2. This vulnerability affects unknown code of the file /usr/sbin/anweb of the component Diagnostic Handler. The manipulation of the ar |
| CVE-2026-138199 | 9.9 | n/a | A vulnerability was found in D-Link DIR-629 1.03.B01 CN. This affects the function dhcps4start of the file /etc/services/DHCPS/dhcpserver.php of the component DHCP Server. The manipulation of the argu |
| CVE-2026-138201 | 9.9 | n/a | A vulnerability was identified in D-Link DIR-629 1.03.B01_CN. Affected is an unknown function of the file /etc/services/DEVICE.TIME.php of the component NTP Time Service. Such manipulation of the argu |
| CVE-2026-138119 | 8.8 | 0.7% | Kestra before 1.3.36 contains a reflected cross-site scripting vulnerability that allows unauthenticated attackers to execute JavaScript by injecting HTML into the executions page sort parameter. Atta |
| CVE-2026-138154 | 8.6 | 0.2% | POSTAL 2 before build 26810491 contains a sandbox escape vulnerability that allows malicious Steam Workshop mods to execute code by calling ConsoleCommand with a start file URI. Attackers can ship a b |
| CVE-2026-138117 | 7.8 | 0.2% | HyperSpy from 1.2.0 before 2.6.0 contains a code execution vulnerability that allows attackers to run Python code by embedding malicious expression strings evaluated with sympy.sympify(). Attackers ca |
| CVE-2026-138118 | 7.8 | 0.2% | HyperSpy from 1.4.0 before 2.6.0 contains an insecure deserialization vulnerability that allows attackers to execute arbitrary Python code by supplying crafted stored-model data in .hspy or .zspy file |
| CVE-2026-138160 | 7.8 | 0.2% | Gammu before 1.45.2 contains a stack-based buffer overflow vulnerability in ReadBackupTextLen() that allows attackers to overwrite stack memory via crafted backup files. Attackers can supply overlong  |
| CVE-2026-138161 | 7.8 | 0.2% | Gammu before 1.45.2 contains a buffer overflow vulnerability in LoadBackup() that allows attackers to corrupt memory by supplying an overlong MD5 value in a crafted backup file. Attackers can overwrit |
| CVE-2026-138163 | 7.8 | 0.2% | Gammu before 1.45.2 contains a heap-based buffer overflow in ReadWAPSettingsEntry() that allows attackers to corrupt heap memory via crafted backup files with excess WAP or MMS settings entries. Attac |
| CVE-2026-138159 | 7.5 | 0.5% | edbrowse through 3.8.19 contains an integer overflow in stringAndBytes() that allows malicious servers to write past a heap buffer by sending response bodies larger than 2 GB. When a user browses to a |
| CVE-2026-138294 | 7.5 | n/a | GPAC before 26.07.0 contains a path traversal vulnerability in the httpout filter that allows unauthenticated remote attackers to read files outside the rdirs root by sending unnormalized request path |
| CVE-2026-138099 | 7.5 | n/a | A vulnerability was identified in Tenda AC10U 1.18.6. Affected by this vulnerability is the function readUsb of the component ATE Service. Such manipulation leads to out-of-bounds write. The attack ca |
| CVE-2026-138079 | 7.4 | n/a | A security vulnerability has been detected in TencentCloud Octop up to 1.0.3b7. Affected by this vulnerability is the function _workspace_io_path of the file src/octop/api/routers/workspace.py of the  |
| CVE-2026-138050 | 7.3 | n/a | A weakness has been identified in OpenAirInterface oai-cn5g-udr up to 2.2.2. This vulnerability affects unknown code of the file src/udr_app/database/mysql_db.cpp of the component Nudr_DR. Executing a |
| CVE-2026-138055 | 7.3 | n/a | A vulnerability was found in Cloud-CV EvalAI up to 30128ca50ab24a0c65e556d78199309e8ecc3eae. This affects an unknown function of the file settings/common.py of the component JWT Authentication. Perfor |
| CVE-2026-138056 | 7.3 | n/a | A vulnerability was determined in SonicJs-Org SonicJS up to 3.0.1. This impacts the function AuthManager.verifyToken of the file packages/core/src/middleware/auth.ts. Executing a manipulation can lead |
| CVE-2026-138074 | 7.3 | n/a | A vulnerability was found in go-dev-frame sponge up to 1.16.1. The affected element is an unknown function of the file pkg/jwt/option.go of the component JWT. The manipulation results in use of hard-c |
| CVE-2026-138075 | 7.3 | n/a | A vulnerability was determined in shopizer-ecommerce shopizer up to 3.2.5. The impacted element is an unknown function of the file sm-core/src/main/resources/authentication.properties. This manipulati |
| CVE-2026-138077 | 7.3 | n/a | A security flaw has been discovered in uvwt agentdock up to 1.1.1. This impacts the function runtimeAPIHandler of the file internal/httpx/runtime_api.go of the component Runtime Management API. Perfor |
| CVE-2026-138078 | 7.3 | n/a | A weakness has been identified in 0x2E fusion up to 1.3.0. Affected is an unknown function of the file backend/internal/handler/fever.go of the component Fever API. Executing a manipulation can lead t |
| CVE-2026-138080 | 7.3 | n/a | A vulnerability was detected in TencentCloud Octop up to 1.0.3b7. Affected by this issue is the function _enforce_wizard_token_phase of the file src/octop/api/routers/setup.py of the component Setup W |
| CVE-2026-138083 | 7.3 | n/a | A vulnerability was found in 2227324689 gpmall up to c5dd5bacb052e2d4afda5ed1f7f07c17428192d5. This issue affects the function creatJwtToken/freeJwt of the file user-service/user-provider/src/main/jav |
| CVE-2026-138087 | 7.3 | n/a | A flaw has been found in linhaojun857 aurora up to 07e9524caacf6ceb021f3408e73f900f230d05f2. This impacts the function generalKey of the file aurora-springboot/src/main/resources/application-prod.yml  |
| CVE-2026-138093 | 7.3 | n/a | A weakness has been identified in alexander-torosh yona-cms up to 0.5.0. This issue affects the function loginAction of the file app/modules/Admin/Controller/IndexController.php of the component Admin |
| CVE-2026-138096 | 7.3 | n/a | A vulnerability has been found in weison-tech yii2-cms up to 1.0.2. This affects an unknown function of the file protected/core/config/web.php of the component Admin Auto-Login Identity Cookie. The ma |
| CVE-2026-138097 | 7.3 | n/a | A vulnerability was found in weison-tech yii2-cms up to 1.0.2. This impacts the function isActive of the file AccessControl.php of the component RBAC Admin Module. The manipulation results in missing  |
| CVE-2026-138098 | 7.3 | n/a | A vulnerability was determined in weison-tech yii2-cms up to 1.0.2. Affected is an unknown function of the file protected/core/config/common.php of the component RBAC Authorization. This manipulation  |
| CVE-2026-138100 | 7.3 | n/a | A security flaw has been discovered in MassGen up to 0.1.97. Affected by this issue is the function __init__ of the file massgen/filesystem_manager/_filesystem_manager.py. Performing a manipulation re |
| CVE-2026-138103 | 7.3 | n/a | A vulnerability was detected in ssssssss-team magic-api up to 2.2.2. This issue affects the function saveFile of the file MagicResourceController.java of the component magic-api-core resource save API |
| CVE-2026-138105 | 7.3 | n/a | A vulnerability has been found in ssssssss-team magic-api 2.2.2. The affected element is an unknown function of the file /magic/web/datasource/jdbc/test of the component Datasource JDBC Test Endpoint. |
| CVE-2026-138109 | 7.3 | n/a | A security flaw has been discovered in davenardella snap7 up to 1.4.3. Affected is the function TS7Worker::PerformFunctionWrite of the file src/core/s7_server.cpp of the component S7 Server WriteVar R |
| CVE-2026-138111 | 7.3 | n/a | A security vulnerability has been detected in Armur-Ai Pentest-Swarm-AI up to 0.3.7. Affected by this issue is the function executeWithVars of the file internal/agent/exploit/executor.go of the compon |
| CVE-2026-138112 | 7.3 | n/a | A vulnerability was detected in metadist synaplan up to 5.6.6. This affects the function createApiKey of the file backend/src/Controller/LegacyApiController.php of the component Legacy API Endpoint. P |
| CVE-2026-138113 | 7.3 | n/a | A flaw has been found in metadist synaplan up to 5.6.6. This vulnerability affects the function getUserIdFromRequest of the file backend/src/Controller/LegacyApiController.php of the component Legacy  |
| CVE-2026-138166 | 7.3 | n/a | A vulnerability has been found in wxiaoqi Spring-Cloud-Platform up to 3.0. Affected by this vulnerability is the function RsaKeyHelper.generateKey of the file ace-modules/ace-admin/src/main/resources/ |
| CVE-2026-138200 | 7.3 | n/a | A vulnerability was determined in D-Link DIR-629 1.03.B01. This impacts the function hedwigcgi_main of the file hedwig.cgi of the component Router Firmware. This manipulation causes code injection. It |
| CVE-2026-138202 | 7.3 | n/a | A security flaw has been discovered in Marmotedu iam up to 1.6.3. Affected by this vulnerability is the function newJWTAuth of the file configs/iam-apiserver.yaml of the component iam-apiserver. Perfo |
| CVE-2026-138218 | 7.3 | n/a | A vulnerability was found in itsourcecode Stock Management System 1.0. This issue affects some unknown processing of the file /orders.php?o=editOrd. The manipulation of the argument i results in sql i |
| CVE-2026-138162 | 7.0 | 0.2% | Gammu before 1.45.2 contains a stack-based buffer overflow vulnerability in ALCATEL_EncodeString() that allows attackers to overwrite stack memory via oversized encoded phonebook text. Attackers can s |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-j4r6-qf5f-4m62 | CVE-2026-138210 | low | A vulnerability was determined in BBC bmx 1.6.0. The impacted element is the function mxf_get_ul... |
| GHSA-vvfh-96jg-m487 | CVE-2026-138209 | low | A vulnerability was found in BBC bmx up to 1.7. The affected element is the function... |
| GHSA-75v4-33m7-v829 | CVE-2026-138207 | low | A flaw has been found in letta-ai letta-code up to 0.34.71. This issue affects the function... |
| GHSA-jgmm-v2cg-53qx | CVE-2026-138206 | low | A vulnerability was detected in Neovateai neovate-code up to 0.28.5. This vulnerability affects... |
| GHSA-3p4h-mvrp-h28j | CVE-2026-138208 | low | A vulnerability has been found in MediaArea MediaInfoLib up to 26.10. Impacted is the function... |
| GHSA-jffc-jmxw-c7r6 | CVE-2026-138203 | low | A weakness has been identified in itsourcecode Event Management System 1.0. Affected by this... |
| GHSA-ppv5-69cq-r75g | CVE-2026-138201 | high | A vulnerability was identified in D-Link DIR-629 1.03.B01_CN. Affected is an unknown function of... |
| GHSA-7prv-p3wc-7vc7 | CVE-2026-138200 | medium | A vulnerability was determined in D-Link DIR-629 1.03.B01. This impacts the function... |
| GHSA-q9jg-rqr6-f339 | CVE-2026-138205 | low | A security vulnerability has been detected in shareAI-lab Kode-CLI up to 2.2.1. This affects the... |
| GHSA-4xf9-5w33-p5g5 | CVE-2026-138346 | high | In Y Soft SAFEQ Cloud PC Client for Windows and macOS before 2026.09.03.4, under specific... |
| GHSA-h8v9-w48j-qhgw | CVE-2026-138202 | medium | A security flaw has been discovered in Marmotedu iam up to 1.6.3. Affected by this vulnerability... |
| GHSA-rpqr-mwgf-vhfr | CVE-2026-138170 | low | A security flaw has been discovered in itsourcecode Event Management System 1.0. This issue... |
| GHSA-54j6-gf8w-rvgc | CVE-2026-138199 | high | A vulnerability was found in D-Link DIR-629 1.03.B01 CN. This affects the function dhcps4start of... |
| GHSA-63gv-5j2r-p4r2 | CVE-2026-138169 | low | A vulnerability was identified in itsourcecode Insurance Management System 1.0. This... |
| GHSA-5gh7-v4x9-vfhx | CVE-2026-138345 | high | Y Soft SAFEQ Cloud PC Client for Windows before 2026.09.03.4, when installed or reinstalled with... |
| GHSA-7x69-vhvg-q8mm | CVE-2026-138168 | low | A vulnerability was determined in itsourcecode Insurance Management System 1.0. This affects an... |
| GHSA-36fg-95vv-m24p | CVE-2026-138166 | medium | A vulnerability has been found in wxiaoqi Spring-Cloud-Platform up to 3.0. Affected by this... |
| GHSA-3q78-xjf4-cj6q | CVE-2026-138167 | low | A vulnerability was found in OpenHands software-agent-sdk up to 1.64.1. Affected by this issue is... |
| GHSA-hmq6-2445-qpp7 | CVE-2026-138341 | high | In KDE Smb4K before 4.0.7, the mount helper allows mounting shares with an SMB protocol version... |
| GHSA-8xmc-xfc9-4vww | CVE-2026-138340 | medium | KDE Smb4K before 4.0.8 mishandles '.' as the name of a share, a different vulnerability than CVE... |
| GHSA-gcgv-wg49-4r9x | CVE-2026-138111 | medium | A security vulnerability has been detected in Armur-Ai Pentest-Swarm-AI up to 0.3.7. Affected by... |
| GHSA-cwv9-m6r8-jfxc | CVE-2026-138110 | low | A weakness has been identified in VXControl PentAGI up to 2.2.0. Affected by this vulnerability... |
| GHSA-9vpq-9q48-5898 | CVE-2026-138112 | medium | A vulnerability was detected in metadist synaplan up to 5.6.6. This affects the function... |
| GHSA-rcxx-rqp4-92pc | CVE-2026-138165 | critical | A flaw has been found in D-Link R15 up to 1.22. Affected is an unknown function of the file ... |
| GHSA-2f22-7wf2-f678 | CVE-2026-138113 | medium | A flaw has been found in metadist synaplan up to 5.6.6. This vulnerability affects the function... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Gibson Hill, P.C. law firm (Houston, Texas) | rhysida | US | 2026-11-28T22:42:33.417363+00:00 |
| netprevencion.app | Puppeteer | AR | 2026-11-28T16:54:55.084871+00:00 |
| Chaparral Software | rhysida |  | 2026-11-28T16:08:41.354136+00:00 |
| Dirjen Imigrasi Hendarsam Marantoko membantah | HYFLOCK | ID | 2026-11-28T14:52:10.923809+00:00 |
| Servicios Integrales de Salud SiSalud | rhysida | MX | 2026-11-28T13:44:57.027062+00:00 |
| GAIA Group Srl | payload | IT | 2026-11-28T12:27:40.008567+00:00 |
| Multotec | rhysida | ZA | 2026-11-28T08:41:39.008552+00:00 |
| Decor-rest Furniture | qilin | CA | 2026-11-28T16:07:37.650868+00:00 |
| Samlut and Company, P.A. | incransom | US | 2026-11-27T23:00:19.875313+00:00 |
| Cinelandia S.p.A | incransom | IT | 2026-11-27T21:46:09.068678+00:00 |
| Brit Ltd / Brit Insurance (britinsurance.com) | incransom | GB | 2026-11-27T16:10:45.427021+00:00 |
| rogers-group | iah6477 | CA | 2026-11-27T15:09:03.482985+00:00 |
| blackstone-consulting | iah6477 | US | 2026-11-27T15:08:36.366456+00:00 |
| supplyone | iah6477 |  | 2026-11-27T15:08:09.423313+00:00 |
| Ferrometalco (FMC) | SoulGroup | CO | 2026-11-27T14:58:55.744068+00:00 |
| US CNC Machine Company | SoulGroup | US | 2026-11-27T14:58:16.770093+00:00 |
| avispl | iah6477 | US | 2026-11-27T14:13:22.305438+00:00 |
| resers | iah6477 |  | 2026-11-27T14:12:55.011868+00:00 |
| RHRS Law Firm | Barracuda |  | 2026-11-27T13:50:52.805478+00:00 |
| VC ERP Consulting Pvt. Ltd. | rhysida | IN | 2026-11-27T11:32:52.949834+00:00 |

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
| 193.47.62.153 | 10 |
| 62.60.130.148 | 9 |
| 102.220.161.85 | 9 |
| 102.220.161.171 | 9 |
| 109.205.211.34 | 9 |
| 193.24.211.206 | 9 |
| 193.47.62.149 | 9 |
| 193.187.110.158 | 9 |
| 2.57.122.164 | 8 |
| 35.210.9.177 | 8 |
| 66.132.195.115 | 8 |
| 71.6.146.130 | 8 |
| 102.220.45.186 | 8 |
| 119.204.122.94 | 8 |
| 125.130.102.172 | 8 |
| 167.94.146.56 | 8 |
| 193.47.62.147 | 8 |
| 193.47.62.152 | 8 |
| 195.178.110.228 | 8 |
| 209.99.190.186 | 8 |

### OpenPhish (live phishing URLs)
- http://freeloginxfinity.weebly.com/
- http://soravitgranville.com/Public/kindeditor-415/attached/file/20250605/20250605201824_64222.html
- https://learn-ttrzzor--sso.gitbook.io/
- https://asteriod-v7.github.io/Spotify-Clone/
- https://reverification-registry-3be9.s2467-05b.workers.dev/analysis_workspace/
- https://reverification-traceability-7be4.s2467-05b.workers.dev/analysis_workspace/
- https://reverification-framework-8846.s2466.workers.dev/analysis_workspace/
- https://reverification-focus-3fa0.s2466.workers.dev/analysis_workspace/
- https://ads-6mgu.vercel.app/verify.html
- https://aqeel5577.github.io/amazon-project/
- https://certifying-capability-4a3f.s2470-9b6.workers.dev/analysis_workspace/
- https://reverification-confidence-49fa.s2469-d81.workers.dev/analysis_workspace/
- https://reverification-credentials-1f9b.s2467-05b.workers.dev/analysis_workspace/
- https://aquamarine-starlight-1564bd.netlify.app/
- https://www.roblox.com.et/users/1302653936/profile/
- https://blackmagalu.netlify.app/
- https://rbx.tg/Ppvf-Jkx
- https://www.roblox.com.et/games/16732694052/Fisch-HORSEMAN?privateServerLinkCode=22875733661963450060766549538873
- http://www.xfiikj87.weebly.com/
- http://xfinitydesktoplogin.weebly.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6.3 | https://cloud-speicher.storage.googleapis.com/8c2232b8be994b.html |
| 6.3 | https://rivonela.shop/ |
| 7 | https://hillcrestlogin.com/ |
| 8.3 | https://xflnltyindex-foldersuiteapp.vercel.app/ |
| 8.2 | https://xfinitydesktoplogin.weebly.com/ |
| 7.8 | https://instagramsupporte.vercel.app/ |
| 7.8 | https://poetic-custard-dd0323.netlify.app/ |
| 6.7 | http://allegro-lokalnie.qlu886.sbs/ |
| 8.2 | https://freeloginxfinity.weebly.com/ |
| 7.7 | https://de-104592wedeskpge.weeblysite.com/ |
| 8.2 | https://login-xfitylogin-xfiity.weebly.com/ |
| 7.8 | https://prime-assistance.com/?campaign=araisland |
| 8.2 | https://oauthes-xfinity.weebly.com/ |
| 9 | https://merchant-dashboard-wc-pay.vercel.app/sign-in |
| 6.2 | https://newstatue.com/ |
| 7.7 | https://xfiikj87.weebly.com/ |
| 8.3 | https://aquamarine-starlight-1564bd.netlify.app/ |
| 8.1 | https://site-99gl82852.godaddysites.com/ |
| 7.1 | https://sistemqnbiades.duckdns.org/ |
| 6 | https://cloud-speicher.storage.googleapis.com/b8e81e11fb3643.html |

### SSL Blacklist (abuse.ch — certs tied to malware/botnet C2)
| SHA1 | Info |
|---|---|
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
| 900cfd996ea2d66b333f8a2408cb4071b2239ff7 | FunStealer C&C |
| 0f2c70bc8079380e50364e46bbe8458606091fe3 | Malware distribution |
| d7d6b0e7c29950bee702ea2b0f253d6d4a232bd8 | PureLogsStealer C&C |
| 8ba9366306a3c0801ab5b7a4a52d9a19293cc867 | Vidar C&C |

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
- 1.117.72.220
- 1.12.207.124
- 1.12.252.163
- 1.12.55.80
- 1.12.70.212
- 1.13.156.111
- 1.13.79.149
- 1.14.43.237
- 1.14.64.225
- 1.141.32.230
- 1.162.242.67
- 1.192.216.175
- 1.194.211.36
- 1.196.78.87
- 1.209.148.143
- 1.212.225.99
- 1.214.204.138
- 1.214.214.114
- 1.215.233.74

### CINS Army (poorly-rated IPs)
- 1.117.232.51
- 1.15.14.29
- 1.170.195.220
- 1.189.41.213
- 1.189.82.235
- 1.193.63.117
- 1.193.63.121
- 1.193.63.156
- 1.193.63.196
- 1.193.63.91
- 1.197.250.217
- 1.20.151.114
- 1.20.173.248
- 1.20.175.247
- 1.24.16.101
- 1.24.16.102
- 1.24.16.107
- 1.24.16.110
- 1.24.16.125
- 1.24.16.138

## News (last ~36h, across outlets)
### The Hacker News
- [pCloud Password Manager Hit by Cyber Attack Involving Email Address Exposure and Login Attempts](https://thehackernews.com/2026/11/pcloud-password-manager-hit-by-cyber.html)

### BleepingComputer
- [College Board confirms data breach after unauthorized password changes](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)
- [Q-Dir and DesktopOK Windows utilities compromised to push Python RAT](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
_No new items / feed unavailable this run._

### SecurityWeek
- [Hackers Got Into the Air Force Cloud Computing System but Critical Parts Not Impacted](https://www.securityweek.com/hackers-got-into-the-air-force-cloud-computing-system-but-critical-parts-not-impacted/)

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