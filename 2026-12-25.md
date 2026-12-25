# Winjit Daily TI Digest — 2026-12-25

_Auto-generated. Window: last ~24h. Fetched at 2026-12-25T10:02:22.322637+00:00Z_

**At a glance:** 0 new KEV · 81 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-159152 | 10.0 | 0.9% | facileManager before 6.0.11 contains a missing authentication vulnerability in the client-installer branch of admin-servers.php that allows unauthenticated attackers to retrieve stored ssh_* options.  |
| CVE-2026-159443 | 10.0 | n/a | facileManager before 6.0.11 contains an sql injection vulnerability that allows unauthenticated attackers to inject SQL through POST parameter names in admin-servers.php client registration. Attackers |
| CVE-2026-159562 | 9.9 | n/a | Argo CD 1.8.0 before 3.4.19, 3.5.0 before 3.5.13, and 3.6.0 before 3.6.7 lets the repo-server, and the commit-server when the Source Hydrator is enabled, follow committed symbolic links into their clo |
| CVE-2026-159564 | 9.9 | n/a | Argo CD from 2.1.0 before 3.4.19, 3.5.13, and 3.6.7 contains an argument injection vulnerability that allows authenticated users with applications,get permission to execute commands in repo-server via |
| CVE-2026-159640 | 9.9 | n/a | Dokploy 0.28.0 before 0.31.0 contains an OS command injection and path traversal vulnerability in generateApplyPatchesCommand() that allows authenticated users to inject shell commands via an unsaniti |
| CVE-2026-159153 | 9.8 | 0.8% | Platypush before 1.4.2 contains a path traversal vulnerability in the unauthenticated GET /resources/<path> route that allows attackers to read files by bypassing an unnormalized startswith() check. A |
| CVE-2026-159174 | 9.8 | 0.9% | Tanq16 local-content-share through 37 contains a path traversal vulnerability in the /raw/, /download/, /delete/, /edit/ and /rename/ handlers in main.go. Unauthenticated remote attackers can send enc |
| CVE-2020-37295 | 9.8 | n/a | node-git-lib through 1.6.0 contains an OS command injection vulnerability in the add() function in git.js that concatenates the files argument into a git add command. Attackers who control the value p |
| CVE-2026-159138 | 9.1 | 0.5% | Kirschbaum-development eloquent-power-joins before 4.4.0 contains an sql injection vulnerability that allows attackers to inject SQL by supplying a crafted aggregation argument to orderByPowerJoins(). |
| CVE-2026-159159 | 9.1 | 0.7% | libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability in ValidateHttpRequest path matching because the radix tree lookupRecursive() compares escaped path segments without  |
| CVE-2026-159160 | 9.1 | 0.7% | Pb33f libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to evade security requirements by exploiting segment-unaware server base  |
| CVE-2026-159417 | 9.1 | n/a | Convex Auth before 0.0.99 contains an improper authentication vulnerability in createVerificationCodeImpl() that lets unauthenticated attackers take over accounts by supplying an email parameter to ph |
| CVE-2026-159629 | 9.1 | n/a | The ccsds CFDP module 0.4.0 through 1.0.8 contains a path traversal vulnerability in FilesystemBasedFilestore.constructTarget() that allows unauthenticated remote CFDP entities to escape the filestore |
| CVE-2026-159139 | 8.8 | 2.8% | Dagu before 2.29.0 contains an OS command injection vulnerability in internal/cmn/value/pipeline.go that allows operator-role attackers to execute commands by supplying command substitutions in expand |
| CVE-2026-159162 | 8.8 | 0.5% | openDCIM 26.01 before 26.02 contains an sql injection vulnerability in PowerDistribution::UpdatePDU() that allows authenticated users with write access to inject SQL through the unquoted PanelPole2 pr |
| CVE-2026-159444 | 8.8 | n/a | Platypush before 1.4.2 contains a stored cross-site scripting vulnerability that allows unauthenticated attackers to inject script by embedding HTML in track artist and title metadata rendered with v- |
| CVE-2026-157950 | 8.8 | n/a | A flaw was found in the Model Context Protocol (MCP) server implementation within the Quarkus MCP extension. The issue occurs because transient notification connections use predictable sequential iden |
| CVE-2026-159510 | 8.8 | n/a | treg (tools-registry) 0.1.0 before 0.28.0 contains an argument injection vulnerability in run_tool_server() that allows authenticated org members to execute commands by bypassing catalog deny patterns |
| CVE-2026-159635 | 8.8 | n/a | PGYER CodeFever before commit 2c86ec4 contains an OS command injection vulnerability in GitCommand::showTagCommit() that allows authenticated users with push permission to execute commands via unquote |
| CVE-2026-159568 | 8.7 | n/a | Argo CD from 1.2.0 before 3.4.19, 3.5.x before 3.5.13, and 3.6.x before 3.6.7 contains a stored cross-site scripting vulnerability in the unauthenticated /api/badge endpoint, which inserts Application |
| CVE-2026-159572 | 8.5 | n/a | Argo CD 2.4.0 and later 2.x releases, 3.x before 3.3.16, 3.4.x before 3.4.11, 3.5.x before 3.5.5, and 3.6.0-rc1 and 3.6.0-rc2 contain a path traversal in tar extraction because entry paths are checked |
| CVE-2026-159580 | 8.5 | n/a | Argo CD from 2.8.0 before 2.10.0 fails to enforce the --allowed-scm-providers allowlist for Bitbucket Cloud and Azure DevOps pull request generators. Non-admin users who can manage ApplicationSets can |
| CVE-2026-159141 | 8.3 | 0.6% | FileGator 8.0.0-rc1 before 8.1.3 contains an authentication bypass vulnerability in Provider.fetch() that caches SQL user lookups under lowercased usernames without verifying the requested name. On ca |
| CVE-2026-159334 | 8.3 | n/a | A security vulnerability has been detected in HarnessRouter up to 0.44.4. This issue affects some unknown processing of the file ui/src/lib/selfhost-auth.ts of the component Console. The manipulation  |
| CVE-2026-159571 | 8.2 | n/a | Argo CD from 2.9.0 before 3.4.19, 3.5.13, and 3.6.7 forwards client-supplied identity and target cluster headers to proxy extension backends when it lacks its own values. Authenticated users, includin |
| CVE-2026-159625 | 8.2 | n/a | Kamailio through 6.1.6 contains a stack-based buffer overflow vulnerability in imc_inv_callback() of the imc module that copies room URIs into 256-byte buffers without length checks. Remote attackers  |
| CVE-2026-159626 | 8.2 | n/a | HAProxy 3.5.0 before 3.5.2 contains a heap-based buffer overflow in ssl_ocsp_create_request_details() that serializes OCSP requests into a fixed-size buffer without length checks. Remote attackers can |
| CVE-2026-159132 | 8.1 | 0.5% | GoClaw 3.15.0-beta.44 through 3.15.0-beta.362 contains an authorization bypass vulnerability that allows paired browser holders to impersonate users by supplying arbitrary user IDs. Attackers can send |
| CVE-2026-159133 | 8.1 | 0.5% | GoClaw 3.15.0-beta.44 through 3.15.0-beta.362 contains an improper privilege management vulnerability in RoleFromTenantRole() that maps tenant owners to deployment-wide RoleOwner. Attackers owning one |
| CVE-2026-159157 | 8.1 | 0.5% | SonicJS through 3.0.1 contains a password reset poisoning vulnerability in the POST /auth/request-password-reset handler that builds reset links from the unvalidated Origin header. Unauthenticated att |
| CVE-2026-159168 | 8.1 | 0.5% | Directus 11.7.0 before 12.8.0 contains an incorrect authorization vulnerability in the apply-query filter logic that silently drops permission rules whose _some or _none sub-filters contain _and or _o |
| CVE-2026-159435 | 8.1 | n/a | rConfig Core 8.0.0 before 8.3.11 and rConfig Pro 8.0.0 before 8.5.1 contain an authentication bypass vulnerability in ResetPasswordController that signs users in without checking is_socialite_approved |
| CVE-2026-159537 | 8.1 | n/a | Argo CD 2.8.0 before 3.4.15, 3.5.0 before 3.5.9 and 3.6.0 before 3.6.3 contains a stored cross-site scripting vulnerability because the web UI opens the Chart.yaml home URL without scheme validation.  |
| CVE-2026-159691 | 8.1 | n/a | Pages CMS through 2.1.8 contains an incorrect authorization vulnerability in the files route settings branch that only checks for a linked GitHub username via assertGithubIdentity(). Invited collabora |
| CVE-2026-159430 | 8.0 | n/a | phpRedisAdmin through 1.29.0 contains a command injection vulnerability in export_redis() in export.php that escapes exported keys and values only with addslashes(), leaving newline characters intact. |
| CVE-2026-159645 | 8.0 | n/a | Huginn before 2026.12.25 contains an improper removal of sensitive information vulnerability in WebhookAgent#receive_web_request that copies Cookie and Authorization headers into event payloads. Authe |
| CVE-2026-159436 | 7.8 | n/a | rConfig Core 8.0.0 before 8.3.11 on native installs contains an incorrect permission assignment in setup_apache.sh that lets the web server user control the symlinked Apache site configuration rconfig |
| CVE-2026-159631 | 7.8 | n/a | Robbyant lingbot-map from commit f9b3ae4 through commit 238d9d7 contains an insecure deserialization vulnerability that allows attackers to execute code via crafted checkpoint files. demo.py, demo_ren |
| CVE-2026-159184 | 7.7 | 0.4% | Filestash before commit efb6752 contains a server-side request forgery vulnerability in OnlyOfficeEventHandler() that allows attackers holding a document key to make the server fetch arbitrary URLs. A |
| CVE-2026-159418 | 7.7 | n/a | Tianji before 2.1.1 contains a server-side request forgery vulnerability in the request() helper exposed to custom monitor scripts by runCodeInIVM() and runCodeInVM2(). Authenticated workspace writers |
| CVE-2026-159570 | 7.7 | n/a | Argo CD 2.x from 2.14.0, 3.x before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 contain an authorization flaw where a repository or write repository create request with the upsert option overwr |
| CVE-2026-159579 | 7.7 | n/a | Argo CD 2.4.0 and later 2.x versions, 3.x before 3.3.19, 3.4.x before 3.4.13, 3.5.x before 3.5.7, and 3.6.0 pre-releases expose cluster credentials because the ApplicationSet cluster generator passes  |
| CVE-2026-159169 | 7.5 | 0.7% | Directus before 12.8.0 contains a denial of service vulnerability in convertWildcards() that allows attackers with collection read access to exhaust memory by supplying a wildcard alias key. Attackers |
| CVE-2026-159177 | 7.5 | 0.7% | GoDoxy 0.19.0 before 0.36.0 contains an authentication bypass vulnerability in middleware bypass rules that allows unauthenticated attackers to skip authentication by abusing semicolon path parameters |
| CVE-2026-159427 | 7.5 | n/a | rpc-websockets before 10.0.5 contains an uncaught exception vulnerability in Server._runMethod() that allows unauthenticated WebSocket clients to crash the server via non-iterable params. Attackers ca |
| CVE-2026-159566 | 7.5 | n/a | Argo CD from 0.5.0 before 3.4.15, 3.5.0 before 3.5.9, and 3.6.0 before 3.6.3 contains a nil pointer dereference in argocd-server's pre-authentication repository URL rewriting, allowing unauthenticated |
| CVE-2026-159577 | 7.5 | n/a | Argo CD from 0.4.0 before 3.1.0 contains an improper array index validation in getURLRegex in util/webhook, which indexes past the end of an empty string when a webhook push event's repository URL has |
| CVE-2026-159296 | 7.5 | n/a | A vulnerability was detected in Linksys MR7350 1.1.7.216943. This affects an unknown part of the file /etc/init.d/service_httpd/lighttpd-rainier-conf.lua of the component Web Server. The manipulation  |
| CVE-2026-159624 | 7.5 | n/a | Kamailio 6.1.0 through 6.1.6 contains a stack-based buffer overflow in the auth module that allows unauthenticated remote attackers to corrupt stack memory via SHA-512 digest responses. Attackers can  |
| CVE-2026-159630 | 7.5 | n/a | @libp2p/kad-dht before 16.4.16 contains an allocation of resources without limits vulnerability that allows unauthenticated remote peers to exhaust memory by sending unbounded repeated protobuf fields |
| CVE-2026-159363 | 7.5 | n/a | A weakness has been identified in OpenAirInterface oai-cn5g-amf up to 2.2.2. This affects the function n1_n2_message_transfer of the file src/sbi/impl/N1N2MessageCollectionDocumentApiImpl.cpp of the c |
| CVE-2026-159364 | 7.5 | n/a | A security vulnerability has been detected in OpenAirInterface oai-cn5g-amf up to 2.2.1. This impacts the function n1_n2_message_transfer of the file src/sbi/impl/N1N2MessageCollectionDocumentApiImpl. |
| CVE-2026-159543 | 7.5 | n/a | A vulnerability was determined in D-Link DIR-1260 4.0.1. Affected by this issue is some unknown functionality of the component anweb. This manipulation causes uncontrolled recursion. The attack may be |
| CVE-2026-159545 | 7.5 | n/a | A security flaw has been discovered in D-Link DIR-X3000Z 1.0.3.250716. This vulnerability affects the function urldecode of the file /cgi-bin/backup of the component BusyBox. Performing a manipulation |
| CVE-2026-159420 | 7.4 | n/a | Convex Auth before 0.0.100 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() that keys failed-attempt limits on the client-supplied email param. Unauth |
| CVE-2026-159421 | 7.4 | n/a | Convex Auth 0.0.25 before 0.0.98 contains an improper restriction of excessive authentication attempts in verifyCodeAndSignInImpl() and verifyCodeOnly() that allows unauthenticated attackers to bypass |
| CVE-2026-159426 | 7.4 | n/a | Certimate through 0.4.42 contains a key exchange without entity authentication vulnerability that allows network attackers to impersonate SSH targets because the internal/tools/ssh client uses ssh.Ins |
| CVE-2026-159594 | 7.4 | n/a | A flaw was found in bluez. An integer overflow exists in encode_pdu() within src/shared/att.c when calculating the outgoing Attribute Protocol (ATT) PDU size for signed writes. When processing a large |
| CVE-2026-159632 | 7.4 | n/a | @yawlabs/fetch-mcp 0.3.0 before 0.7.1 contains a server-side request forgery vulnerability in httpRequest() and sendHop() that skips validation for literal-IP redirect hops. Attackers using prompt inj |
| CVE-2026-159269 | 7.3 | n/a | A vulnerability was identified in SepineTam mcp-for-stata up to 1.22.0. This affects the function _execute_windows/_execute_windows_with_monitors of the file src/stata_mcp/stata/stata_do/do.py of the  |
| CVE-2026-159270 | 7.3 | n/a | A security flaw has been discovered in alldatacenter alldata up to 0.7.1. This vulnerability affects the function add/execute of the file JobInfoController.java of the component service-data-dts. Perf |
| CVE-2026-159271 | 7.3 | n/a | A weakness has been identified in the-book-group_admin edu_mall_java_api up to 20261211. This issue affects some unknown processing of the file edu-mall_orderField-sql-injection_EN.md. Executing a man |
| CVE-2026-159272 | 7.3 | n/a | A security vulnerability has been detected in bensonarts GalleryCMS 2.0. Impacted is an unknown function of the file application/config/config.php of the component Session Authentication. The manipula |
| CVE-2026-159274 | 7.3 | n/a | A flaw has been found in alldatacenter alldata up to 0.7.1. The impacted element is the function getColumnsByQuerySql/getColumnNames of the file DatasourceQueryServiceImpl.java of the component data-d |
| CVE-2026-159283 | 7.3 | n/a | A vulnerability was identified in Canner WrenAI GenBI Classic up to 0.29.2. Affected by this vulnerability is the function saveDataSource of the file wren-ui/src/apollo/server/resolvers/projectResolve |
| CVE-2026-159295 | 7.3 | n/a | A security vulnerability has been detected in D-Link DIR-1260 up to 4.5.2. Affected by this issue is the function cpe_end_point of the file anweb. The manipulation of the argument Password leads to mi |
| CVE-2026-159331 | 7.3 | n/a | A vulnerability was identified in Securo-Finance Securo up to 0.19.0. Affected by this issue is some unknown functionality of the file backend/app/core/config.py of the component JWT Authentication. S |
| CVE-2026-159336 | 7.3 | n/a | A flaw has been found in itsourcecode Stock Management System 1.0. The affected element is an unknown function of the file php_action/core.php. This manipulation causes missing authentication. Remote  |
| CVE-2026-159341 | 7.3 | n/a | A security flaw has been discovered in PENTAMIS MIS-Final-Project up to 700fdefad283a7778efce8ee5d40ada43cf7543a. Affected by this vulnerability is an unknown functionality of the file project_file.ph |
| CVE-2026-159342 | 7.3 | n/a | A weakness has been identified in PENTAMIS MIS-Final-Project up to 700fdefad283a7778efce8ee5d40ada43cf7543a. Affected by this issue is some unknown functionality of the file project_file_upload.php. T |
| CVE-2026-159345 | 7.3 | n/a | A flaw has been found in PENTAMIS MIS-Final-Project up to 700fdefad283a7778efce8ee5d40ada43cf7543a. This issue affects the function addEvent of the file calender_functions.php. Executing a manipulatio |
| CVE-2026-159350 | 7.3 | n/a | A vulnerability was identified in ImageCMS up to 4.12.1. This affects an unknown function of the file application/third_party/filemanager/config/config.php of the component Bundled Responsive FileMana |
| CVE-2026-159353 | 7.3 | n/a | A security vulnerability has been detected in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this vulnerability is an unknown functionalit |
| CVE-2026-159358 | 7.3 | n/a | A vulnerability was determined in ExpressLRS ExpressLRS-Configurator up to 1.8.3. Impacted is an unknown function of the file src/api/src/library/AmazonS3/index.ts of the component AmazonS3 Handler. E |
| CVE-2026-159359 | 7.3 | n/a | A vulnerability was identified in GuMengYu music-you up to 3.0.1. The affected element is an unknown function of the file /api of the component Local API Server. The manipulation leads to server-side  |
| CVE-2026-159154 | 7.2 | 0.6% | Webmin before 2.680 contains an incorrect authorization vulnerability in useradmin/save_user.cgi that allows delegated Webmin users to assign UIDs outside their permitted uedit range. Attackers restri |
| CVE-2026-159432 | 7.2 | n/a | Zr.Admin.NET through 4.0.0 contains an authorization bypass vulnerability that allows authenticated operators to modify users outside their department data scope by supplying arbitrary UserId values.  |
| CVE-2026-159172 | 7.1 | 0.4% | Workout-tracker before 3.1.0 contains a path traversal vulnerability that allows authenticated low-privileged users to import files from arbitrary directories by setting the auto_import_directory prof |
| CVE-2026-159576 | 7.1 | n/a | Argo CD 2.8.0 before 3.4.15, 3.5.x before 3.5.9, and 3.6.x before 3.6.3 contains an authorization bypass because the API server's ApplicationSet delete endpoint skips the allowed-namespace check that  |
| CVE-2026-159646 | 7.1 | n/a | Huginn before 2026.12.25 contains an authorization bypass vulnerability in LiquidInterpolatable#valid? that treats Agents as valid when a Liquid error interrupts ownership validation. Authenticated us |
| CVE-2026-159689 | 7.1 | n/a | Pages CMS through 2.1.8 contains an incorrect authorization vulnerability in the actions route POST handler that allows authenticated editors to dispatch arbitrary GitHub Actions workflows. Attackers  |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-jj7r-qjc5-g5gm | CVE-2026-159677 | medium | Missing Authorization vulnerability in Podlove org Podlove Podcast Publisher podlove-podcasting... |
| GHSA-6gf4-qm7q-jp9r | CVE-2026-94234 | high | The EMMA APP has an identity authentication bypass vulnerability. Successful exploitation of this... |
| GHSA-2r25-wx6w-c25q | CVE-2026-159545 | high | A security flaw has been discovered in D-Link DIR-X3000Z 1.0.3.250716. This vulnerability affects... |
| GHSA-q36h-7r2r-62px | CVE-2026-159653 | medium | A flaw has been found in OpenAirInterface oai-cn5g-amf up to 2.2.2. The affected element is the... |
| GHSA-wpfh-4jrp-5r88 | CVE-2026-159670 | medium | Missing Authorization vulnerability in Podlove org Podlove Podcast Publisher podlove-podcasting... |
| GHSA-jf27-jv8j-8vwj | CVE-2026-159544 | low | A vulnerability was identified in D-Link DIR-1260 4.0.1. This affects the function Download of... |
| GHSA-g4mp-grjc-79gq | CVE-2026-159543 | high | A vulnerability was determined in D-Link DIR-1260 4.0.1. Affected by this issue is some unknown... |
| GHSA-x88m-4mcp-7hw9 | CVE-2026-159710 | medium | An authorization bypass in the getNotes WebSocket command handler (meshuser.js) in MeshCentral... |
| GHSA-g7w3-p83m-fj8r | CVE-2026-159668 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-427j-997v-ppc2 | CVE-2026-159313 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-p274-x44f-8fg2 | CVE-2026-159669 | medium | Missing Authorization vulnerability in Podlove org Podlove Podcast Publisher podlove-podcasting... |
| GHSA-22gq-pxrv-6cff | CVE-2026-159542 | medium | A vulnerability was found in D-Link DIR-1260 up to 4.0.7. Affected by this vulnerability is an... |
| GHSA-97jf-3vmw-phc6 | CVE-2026-159538 | medium | A weakness has been identified in OpenAirInterface oai-cn5g-nef up to 1.5.1/2.2.1. The affected... |
| GHSA-w85m-6h33-4f3f | CVE-2026-159539 | medium | A security vulnerability has been detected in OpenAirInterface oai-cn5g-nef up to 2.2.1. The... |
| GHSA-7gmp-vg24-3qh9 | CVE-2026-159540 | medium | A vulnerability was detected in OpenAirInterface oai-cn5g-nef up to 2.2.1. This affects the... |
| GHSA-fw9f-6hmp-r259 | CVE-2026-159390 | medium | Missing Authorization vulnerability in Webba Plugins Webba Booking webba-booking-lite allows... |
| GHSA-4q8x-xgm6-pfj5 | CVE-2026-159105 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-8r44-q378-5vfj | CVE-2026-159312 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-ch5q-2w8q-j48q | CVE-2026-152557 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-pv7j-mm9c-v44g | CVE-2026-159364 | high | A security vulnerability has been detected in OpenAirInterface oai-cn5g-amf up to 2.2.1. This... |
| GHSA-5mp2-pvj2-2f9p | CVE-2026-158846 | medium | Sleipnir Mobile for iPhone / iPad and Sleipnir Mobile for iPhone / iPad Black Edition are... |
| GHSA-p467-77hh-4wxr | CVE-2026-159360 | medium | A security flaw has been discovered in GuMengYu music-you up to 3.0.1. The impacted element is an... |
| GHSA-9mjc-vm4c-89hh | CVE-2026-159363 | high | A weakness has been identified in OpenAirInterface oai-cn5g-amf up to 2.2.2. This affects the... |
| GHSA-96fh-7v6x-2677 | CVE-2026-159365 | medium | A vulnerability was detected in OpenAirInterface oai-cn5g-amf up to 2.1.9/2.2.2. Affected is the... |
| GHSA-jfj7-97xc-xh4g | CVE-2026-108508 | medium | An improper access control vulnerability exists in the telephony service module of the ZTE Z80... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| CSX Group | Whitearmor | US | 2026-12-25T04:29:26.445410+00:00 |
| AAR CORP | Falcon | US | 2026-12-24T23:22:42.999081+00:00 |
| Erotikk1.no | Whitearmor | NO | 2026-12-24T21:04:01.485400+00:00 |
| DeQueen Public School | interlock | US | 2026-12-24T18:10:58.272548+00:00 |
| Conduent Incorporated | Falcon | US | 2026-12-24T17:22:03.341524+00:00 |
| R... | SilentRansomGroup |  | 2026-12-24T16:48:21.280991+00:00 |
| Premier Inc | Redwire | US | 2026-12-24T16:32:57.643770+00:00 |
| Regence | Redwire | US | 2026-12-24T16:32:13.839876+00:00 |
| Intermountain Health | Redwire | US | 2026-12-24T16:31:28.672561+00:00 |
| UniNet | Vexy Ransomware | ID | 2026-12-24T23:29:25.393408+00:00 |
| GKSS Limited | interlock | GB | 2026-12-24T15:10:29.945447+00:00 |
| Liewen Dobaussen | Booba Project | LU | 2026-12-24T14:50:46.761424+00:00 |
| Lelie zorggroep | Booba Project | NL | 2026-12-24T14:51:07.648377+00:00 |
| Eye Associates | Booba Project | US | 2026-12-24T14:51:28.479727+00:00 |
| Access Health Louisiana | Booba Project | US | 2026-12-24T14:52:09.950068+00:00 |
| University Hospitals Health System | rhysida | US | 2026-12-24T13:12:26.759444+00:00 |
| TUS Network | Vexy Ransomware | ID | 2026-12-24T18:31:41.842920+00:00 |
| Event USA | incransom | US | 2026-12-24T15:09:50.246565+00:00 |
| Regard Caméra | Vexy Ransomware | FR | 2026-12-24T18:32:02.767551+00:00 |
| boad.org | lockbit5 |  | 2026-12-24T14:08:08.443105+00:00 |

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
| 66.132.172.207 | 10 |
| 193.47.62.152 | 10 |
| 193.47.62.153 | 10 |
| 64.62.197.32 | 9 |
| 64.62.197.62 | 9 |
| 66.132.172.132 | 9 |
| 66.132.172.134 | 9 |
| 66.132.195.92 | 9 |
| 66.132.195.96 | 9 |
| 66.132.195.102 | 9 |
| 85.217.140.20 | 9 |
| 85.217.140.26 | 9 |
| 85.217.149.30 | 9 |
| 85.217.149.61 | 9 |
| 85.217.149.73 | 9 |
| 93.123.109.181 | 9 |
| 103.26.136.3 | 9 |
| 167.94.146.52 | 9 |
| 167.94.146.58 | 9 |

### OpenPhish (live phishing URLs)
- https://mail-cpec-gov-pk-2faregistration.pages.dev/
- https://syshub.com.au/?r=99e7ed2e-f0cd-4746-90b6-0d28d69e1995&rg=us
- http://mrityunjaydeepak.github.io/Netflix_Clone_css_javascript_html.github.io
- https://signin.broker/E.BMr3kd_TpfzU?/link?url=d42cf86bz535433d4918f6725dca3821r_348756293
- https://www.ysguie-mai384903l.surge.sh/
- https://xin365nn.cc:8443/index.html
- https://www.roblox.et/users/5392218533/profile
- https://ns5033919.ip-148-113-213.net/
- http://wallet-audit.vercel.app/
- https://terqelo-mpt-fanmavi-u8c1ra65.pages.dev/thn-yjm-uio-lkh?welcome=1325932737262667&stt=1325932737262667&name_stt=Vite%20%26%20S%C3%BBr%20224appeals%2Fsubmit-appeal-form%2Freturn%2F/
- https://www.roblox.ss/users/1946433177/profile.
- https://s.team-ys.cc/p/sst-cgj/pfsaclhu
- https://gh-z5h8mq4lf-8mh.pages.dev/gh-z5h8mq4lf/
- https://auth-gstage-identify.click/youtube/apploginlight/?landingId=calendly
- https://r28r99mf.mr2dr.com/chat-proxy/
- https://wa-verinest.com/
- https://differentiation-complexification-c6fd.90527901.workers.dev/analysis_workspace/
- https://support-wallet-ledger-live-logincdn.vercel.app/ledger%20form/verify.html
- https://differentiation-complexification-c6fd.90527901.workers.dev/
- https://support-wallet-ledger-live-login-cd-lyart.vercel.app/ledger%20form/verify.html

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6.1 | https://ded6220.inmotionhosting.com/~mueblesparabanov/- |
| 3.9 | https://vh482.timeweb.ru/parking/?ref=cv672725.tw1.ru |
| 7.6 | http://wordpress-ionos-validation10102908.netlify.app/ |
| 6.6 | https://adfgfad432.eu.cc/ |
| 6.6 | https://adfgfad432z.eu.cc/ |
| 7.3 | https://hgoverseas.in/cgi-sys/suspendedpage.cgi |
| 7.3 | https://pko-poland.play-bananza.net/?gaid=&bnm_cid=dcmecej7mlec73eg3ks0 |
| 7.3 | https://www.waceso.site/ |
| 7.2 | http://indianplayzone.com/ |
| 6.8 | http://dafavin.com/ |
| 7.8 | http://itauuruguay.netlify.app/ |
| 7.4 | https://prestamosseguroclick.click/ |
| 7 | https://app.prestafacil.click/ |
| 6.8 | https://vehicularampliiamos.sbs/ |
| 9.1 | https://dineroalinstante.solicitarcreditoperu.sbs/web-credito/beneficio/ |
| 7.3 | https://empiezatucredi.viazonapersonal.sbs/ |
| 7.5 | http://buhtaobmena.cfd/ |
| 6.1 | https://xiaosanhao.eu.cc/ |
| 7.8 | https://produbancoprestahoy.vercel.app/ |
| 7.1 | https://pko-bank-poland-casino-legal-play-market.lucky-stors-premium.net/?gaid=&bnm_cid=dckompj7mlec73dr3l2g |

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
- 1.0.175.184
- 1.1.220.166
- 1.116.144.211
- 1.117.221.10
- 1.14.43.237
- 1.146.85.26
- 1.15.135.116
- 1.162.235.56
- 1.179.247.18
- 1.187.164.8
- 1.187.172.52
- 1.2.252.192
- 1.20.101.33
- 1.20.178.157
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.14.3.170
- 1.183.225.6
- 1.192.129.106
- 1.192.216.192
- 1.193.63.212
- 1.193.63.233
- 1.193.63.234
- 1.193.63.32
- 1.193.63.41
- 1.20.151.114
- 1.209.37.33
- 1.214.29.155
- 1.221.65.174
- 1.223.11.69
- 1.233.158.9
- 1.24.16.106
- 1.24.16.11
- 1.24.16.112
- 1.24.16.125

## News (last ~36h, across outlets)
### The Hacker News
- [iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap](https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html)
- [Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)
- [Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html)
- [PaperCut Warns of Active Exploitation of Multiple Unpatched Flaws in Internet-Facing NG/MF Servers](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html)
- [Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals](https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html)
- [ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet and 17 More Stories](https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html)
- [Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure](https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html)
- [Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html)
- [Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html)
- [Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html)

### BleepingComputer
- [Singapore healthcare data breach impacts 1.1 million people](https://www.bleepingcomputer.com/news/security/singapore-healthcare-data-breach-impacts-11-million-people/)
- [KFC Japan warns of data breach affecting up to 17.45 million customers](https://www.bleepingcomputer.com/news/security/kfc-japan-warns-of-data-breach-affecting-up-to-1745-million-customers/)
- [PaperCut NG, MF servers targeted in AI-assisted zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/)
- [Microsoft shares mitigations for unpatched Windows SMB flaw](https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/)
- [MongoDB warns of critical flaw enabling admin password resets](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [The Case for Boring Cybersecurity: Why the Basics Still Do the Heavy Lifting](https://www.darkreading.com/cybersecurity-operations/boring-cybersecurity-basics-still-do-heavy-lifting)
- [As AI Finds More Flaws, Insurers Debate the Breach Risk](https://www.darkreading.com/cyber-risk/ai-finds-flaws-insurers-debate-breach-risk)
- [F5 Bets Agent Intent Will Become a Critical Security Control](https://www.darkreading.com/identity-access-management-security/f5-ai-agent-intent-critical-cybersecurity-control)
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
- [CISA Orders Urgent Fixes for Two Quantum CatDV Zero-Days](https://www.securityweek.com/cisa-orders-urgent-fixes-for-two-quantum-catdv-zero-days/)
- [Three Movable Type Vulnerabilities Exploited in Attacks](https://www.securityweek.com/three-movable-type-vulnerabilities-exploited-in-attacks/)
- [ScyllaDB Cloud Breach Exposes Customer Data and Source Code](https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/)
- [Palo Alto Networks to Acquire Terra Security in Reported $500 Million Deal](https://www.securityweek.com/palo-alto-networks-to-acquire-terra-security-in-reported-500-million-deal/)
- [Open Source Projects Fix 21,000 Issues Reported by Anthropic’s AI Scanner](https://www.securityweek.com/open-source-projects-fix-21000-issues-reported-by-anthropics-ai-scanner/)

### The Record
- [Pentagon turns to private sector to bolster offensive cyber capabilities](https://therecord.media/pentagon-turns-to-private-sector-offensive-hacking)
- [SpaceX confirms it imposed speed limit that cut off Ukrainian drones, two months after Musk pointed to Washington](https://therecord.media/spacex-confirms-it-imposed-ukraine-starlink-limits)

### Infosecurity Magazine
- [Com-Linked Murder Plot Not an Isolated Incident, Researcher Warns](https://www.infosecurity-magazine.com/news/comlinked-murder-plot-not-isolated/)
- [HAECHI VII Operation Yields $142m in Seized Assets](https://www.infosecurity-magazine.com/news/haechi-vii-operation-yields-142m/)
- [Demon Cookies Kit Fakes Adobe Sign to Target Microsoft 365](https://www.infosecurity-magazine.com/news/demon-cookies-fake-adobe-sign/)

### CyberScoop
- [Exposed servers reveal how AI agents are going after the US government](https://cyberscoop.com/exposed-servers-artex-ai-agents-target-us-government-defense-suppliers/)
- [Pentagon unveils new cyber strategy that highlights AI threats and opportunities](https://defensescoop.com/2026/12/24/defense-department-2026-cyber-strategy-hegseth/)
- [Trump’s AI task force tells agencies to address risks with existing laws](https://fedscoop.com/trump-ai-force-agencies-risks-existing-law-memo/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [2026 Wrapped: Unit 42 Insights Edition](https://unit42.paloaltonetworks.com/2026-insights-wrapped/)

### Microsoft Security Blog
- [Behind the prompts: What agentic attackers’ own conversations reveal](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
_No new items / feed unavailable this run._

### Securelist (Kaspersky)
- [Detecting OS vulnerabilities: the problems we faced and how we solved them in Kaspersky VM](https://securelist.com/operation-system-vulnerability-management/122477/)

### CrowdStrike Blog
- [ARTEX Has Called In Your Access Debt](https://www.crowdstrike.com/en-us/blog/artex-has-called-in-your-access-debt/)
- [Investigate AI Threats with Falcon Guardian and CrowdStrike MCP](https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/)
- [CrowdStrike Capabilities Aligned to the CISA Logging Reference Architecture](https://www.crowdstrike.com/en-us/blog/crowdstrike-cisa-logging-reference-architecture/)
- [How the Falcon Platform Defends Against CVE-2026-142748 (NemesIIS)](https://www.crowdstrike.com/en-us/blog/crowdstrike-falcon-platform-defends-against-nemesiis/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)

### FortiGuard Threat Signal
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal