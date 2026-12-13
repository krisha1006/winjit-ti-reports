# Winjit Daily TI Digest — 2026-12-13

_Auto-generated. Window: last ~24h. Fetched at 2026-12-13T17:13:51.096790+00:00Z_

**At a glance:** 0 new KEV · 84 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-150421 | 10.0 | 1.0% | A vulnerability was found in WAVLINK WL-WN570HA1-B and WL-WN570HA2 M_V260622. This impacts an unknown function of the file /protocol.csp of the component Login Handler. The manipulation results in mis |
| CVE-2026-150454 | 10.0 | 0.7% | A vulnerability has been found in NASA Core Flight System up to 7.0.2-rc2-oss. Affected by this issue is the function TO_LAB_ProcessGroundCommand of the file apps/to_lab/fsw/src/to_lab_dispatch.c. Suc |
| CVE-2026-150458 | 10.0 | 0.9% | A security flaw has been discovered in BlackVue K970X Plus 1.003. Impacted is the function main of the file /res/System/www/blackvue_gps.cgi. The manipulation of the argument del results in stack-base |
| CVE-2026-150683 | 9.9 | 0.6% | Incus before 7.7.0 contains an authentication bypass vulnerability that allows restricted TLS certificate holders to impersonate other users by supplying X-Incus-forwarded-* headers on forwarded clust |
| CVE-2026-150684 | 9.9 | 0.4% | Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted CA-issued clients to bypass project restrictions when core.trust_ca_certificates is enabled. Attackers can delet |
| CVE-2026-130877 | 9.9 | 0.8% | A flaw was found in external-secrets-operator. This issue allows privilege escalation when an authenticated user with permissions to manage secret resources configures provider settings that force the |
| CVE-2025-8387 | 9.8 | 1.0% | The Zombify plugin for WordPress is vulnerable to arbitrary file uploads due to missing file type validation in the zf_createFileFromChunks function in all versions up to, and including, 1.7.5. This m |
| CVE-2026-150649 | 9.8 | 0.7% | Letta through 0.16.8 contains an insecure default configuration in compose.yaml that exposes the letta_db PostgreSQL superuser on port 5432 with default letta/letta credentials. Remote unauthenticated |
| CVE-2026-151073 | 9.8 | n/a | D-Link DIR-820LW rev A1 firmware through 1.01ALB12 contains an os command injection vulnerability in the ncc2 mydlink dispatcher via the api_page parameter. Unauthenticated attackers can send a crafte |
| CVE-2026-150514 | 9.6 | 0.4% | Wollomatic socket-proxy 1.8.0 before 1.13.0 contains an incorrect authorization vulnerability that allows permitted clients to bypass the -allowbindmountfrom restriction because checkBindMountRestrict |
| CVE-2026-150428 | 9.1 | 3.3% | A vulnerability has been found in ADSLR HV MB4P up to 20261112. The affected element is an unknown function of the file /var/html/webserver of the component Firmware Upload Handler. Such manipulation  |
| CVE-2026-150724 | 9.1 | n/a | A vulnerability was determined in D-Link E15 1.20. This vulnerability affects the function nf_handle_time of the file /bin/httpd of the component DHMAPI. This manipulation of the argument NTPServer ca |
| CVE-2026-151066 | 9.1 | n/a | D-Link DIR-820L rev B1 firmware 2.02B04 through 2.03B01 contains a path traversal vulnerability in the jjhttpd multipart upload handler serving cfg_op.ccp, fwupgrade.ccp and lang_upgrade.ccp. Unauthen |
| CVE-2026-150494 | 8.8 | 0.9% | Source review identified potential unauthorized OAuthClient lifecycle operations in the reviewed RHODS/OpenDataHub Operator. An annotated Secret in a tenant namespace can cause its SecretGenerator to  |
| CVE-2026-150496 | 8.8 | 0.9% | Source review identified potential privilege escalation through the AgenticRun API bundled with Lightspeed Operator. Its schema permits Secret references, skills images and MCP endpoints that may be p |
| CVE-2026-150505 | 8.8 | 0.7% | Cockpit CMS before 2.14.2 contains an unrestricted file upload vulnerability in modules/Assets/bootstrap.php that allows users with assets/upload permission to store executable PHP files. Attackers ca |
| CVE-2026-150511 | 8.8 | 0.7% | Wiki.js 3.0.0 before 3.3.1 contains a link following vulnerability in the Git storage module that allows attackers with repository write access to write files inside the .git directory. Attackers can  |
| CVE-2026-9020 | 8.8 | 0.7% | The Simple User Registration plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 6.8 This is due to a missing role validation on the wp_field array before  |
| CVE-2026-150669 | 8.8 | 0.5% | Nezha Dashboard from 2.1.0 before 2.6.0 contains an incorrect authorization vulnerability in createCron and updateCron that allows personal access token holders to schedule commands without the nezha: |
| CVE-2026-150457 | 8.8 | 0.9% | A vulnerability was identified in BlackVue DR590X-2CH 1.010. This issue affects some unknown processing of the file /mnt/nand/System/main_app. The manipulation of the argument sta_ssid leads to os com |
| CVE-2026-151059 | 8.8 | n/a | SiYuan 3.9.0 before 3.9.1 contains a stored cross-site scripting vulnerability in renderFlashcardV2AnkiTemplate() that allows attackers supplying an Anki deck to execute script. Field content substitu |
| CVE-2026-151063 | 8.8 | n/a | SD.Next through 2026-12-01 contains a cross-site request forgery vulnerability that allows a malicious web page to execute Python code because the unauthenticated API lacks Origin checks. Attackers ca |
| CVE-2026-150681 | 8.5 | 0.4% | Incus before 7.7.0 contains a project restriction bypass vulnerability in AllowProfileUpdate and allowInstanceUpdate that allows restricted project users to store blocked configuration by exploiting a |
| CVE-2026-150682 | 8.5 | 0.3% | Incus from 7.3.0 before 7.7.0 contains an authorization bypass vulnerability in Router.isRestrictedTLS that treats client certificate fingerprints missing from the certificate cache as unrestricted. C |
| CVE-2026-150680 | 8.3 | 0.4% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Comlink Telehealth module's moduleConfig.php that allows any authenticated user to overwrite telehealth configuration. Attack |
| CVE-2026-150139 | 8.1 | 0.8% | An integer overflow flaw was found in GStreamer's IIR equalizer plugins (gst-plugins-good before 1.28.10). Processing audio with an extremely large number of channels leads to an out-of-bounds write t |
| CVE-2026-150504 | 8.1 | 1.1% | Wizarr 2025.7.5 before 2026.12.0 contains an authentication bypass vulnerability that allows attackers knowing an admin password to skip the passkey second factor via /complete-2fa. Attackers can subm |
| CVE-2026-150513 | 8.1 | 0.4% | Luzifer nginx-sso before 0.27.8 contains an incorrect authorization vulnerability that allows authenticated users to bypass ACL group deny rules depending on group ordering. Because checkAccess in acl |
| CVE-2026-150515 | 8.1 | 0.5% | Hacdias WebDAV before 5.14.2 contains an authorization bypass vulnerability that allows users to evade path rules because newRequest and Rule.Matches evaluate unresolved request paths. Attackers can s |
| CVE-2026-150516 | 8.1 | 0.5% | Hacdias WebDAV 5.14.2 before 5.15.1 contains an incorrect authorization vulnerability in UserPermissions.allowedAt in lib/permissions.go that applies broader path rules to bare collection requests. At |
| CVE-2026-148824 | 8.1 | 1.3% | The AliNext – AliExpress Dropshipping Plugin for WooCommerce plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 3.7.6 via the 'controller' parameter param |
| CVE-2026-121654 | 8.1 | 0.9% | The Complianz | GDPR/CCPA Cookie Consent plugin for WordPress is vulnerable to unauthenticated Arbitrary File Read in versions up to, and including, 7.5.8 The cookie-blocker output filter scans render |
| CVE-2026-150644 | 8.1 | 0.7% | Hanko before 3.2.2 contains a use of default cryptographic key vulnerability that allows unauthenticated attackers to take over accounts on deployments that do not set secret_keys. Attackers can forge |
| CVE-2026-150663 | 7.8 | 0.3% | PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability because JsonConverter.json2object passes stored JSON 'data' fields to eval(). |
| CVE-2026-150664 | 7.8 | 0.4% | PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains an insecure deserialization vulnerability in load_layout_state() that uses pickle.load() on dock layout file |
| CVE-2026-150665 | 7.8 | 0.3% | PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability in the XML settings reader, which passes parameter attributes to eval() in el |
| CVE-2026-150712 | 7.8 | 1.0% | GNU a2ps through 4.15.8 contains an OS command injection vulnerability that allows attackers to execute commands by crafting input file names passed to delegations. The $f and $N meta-sequences expand |
| CVE-2026-150717 | 7.8 | n/a | A security flaw has been discovered in PureVPN up to 7.2.1 on macOS. The impacted element is the function connectWithPaths:withArguments:WithReply: of the component com.purevpn.macapp.HelperTool. The  |
| CVE-2026-151061 | 7.8 | n/a | OpenIDEA 0.1.57 before 0.1.58 contains a missing consent vulnerability in the Agent Plugins hub that allows malicious plugin authors to run commands as the user by defining LSP servers. Attackers can  |
| CVE-2026-150761 | 7.6 | 0.3% | SpeexDSP through 1.2.1 contains an integer overflow vulnerability in update_filter() in libspeexdsp/resample.c that allows attackers controlling resampler sample rates to write out of heap bounds. Att |
| CVE-2026-151060 | 7.6 | n/a | Higress 2.0.0 before 2.2.8 contains an authentication bypass by spoofing vulnerability in the basic-auth, hmac-auth and oauth Wasm plugins that allows authenticated consumers to impersonate other cons |
| CVE-2026-149593 | 7.5 | 1.1% | The Location Weather – WordPress Weather Forecast, Air Quality & Weather Widget plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 3.1.2 via the 'attribut |
| CVE-2026-150287 | 7.5 | 0.6% | A vulnerability was detected in Imou LC-TA4D 3.010.0000000.1.R.250704. Affected by this issue is some unknown functionality of the component RTSP OPTIONS Header Handler. The manipulation results in re |
| CVE-2026-150288 | 7.5 | 0.6% | A flaw has been found in Imou LC-TA4D 3.010.0000000.1.R.250704. This affects an unknown part of the component RTSP OPTIONS Header Handler. This manipulation causes allocation of resources. The attack  |
| CVE-2026-92614 | 7.5 | 0.6% | The Events Manager – Calendar, Bookings, Tickets, and more! plugin for WordPress is vulnerable to Missing Authorization leading to Account Takeover in all versions up to, and including, 7.4.3 The vuln |
| CVE-2026-132253 | 7.5 | 1.4% | The wpDataTables – WordPress Data Table, Dynamic Tables & Table Charts Plugin plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.6.1.2 via the excelBas |
| CVE-2026-150420 | 7.5 | 0.7% | A vulnerability has been found in Wavlink WL-WN570HA1B, WL-WN570HA2 and WL-WN575A3-B M_V260622/A3_V260724. This affects an unknown function of the file /cgi-bin/upload_settings.cgi of the component Up |
| CVE-2026-150640 | 7.5 | 0.9% | Soul before 0.14.3 contains an uncaught exception vulnerability that allows unauthenticated remote attackers to terminate the server process with one malformed WebSocket frame. Attackers can send a pr |
| CVE-2026-150650 | 7.5 | 0.7% | openIMIS before 26.10.2 and 1.8.1 contains a path traversal vulnerability in the reportbro/preview endpoint, letting attackers read arbitrary files through an unvalidated key parameter. Attackers can  |
| CVE-2026-150652 | 7.5 | 0.6% | league/commonmark from 0.6.0 before 2.9.1 contains a regular expression denial of service vulnerability in the FencedCodeStartParser backtick fence pattern that allows unauthenticated attackers to exh |
| CVE-2026-150653 | 7.5 | 0.6% | League CommonMark from 2.6.0 before 2.9.1 contains a denial of service vulnerability in DelimiterStack::processDelimiters because delimiter processor cache keys embed raw run lengths, leaving the key  |
| CVE-2026-150671 | 7.5 | 0.6% | Nezha Dashboard before 2.6.0 contains a memory exhaustion vulnerability in ServeNAT that allows unauthenticated attackers to crash the process by sending oversized NAT request bodies. Attackers can se |
| CVE-2026-150677 | 7.5 | 0.6% | PdfPig through 0.1.16 contains an uncontrolled recursion vulnerability in Page.GetOptionalContentsRecursively that allows attackers to crash applications by supplying deeply nested marked content. Att |
| CVE-2026-150685 | 7.5 | 0.6% | Incus before 7.7.0 contains an improper certificate revocation vulnerability that allows revoked or removed client and cluster certificates to retain access through flawed CRL, trust store, and token  |
| CVE-2026-150705 | 7.5 | 0.6% | goshs 2.1.1 through 2.1.9 contains an authorization bypass vulnerability in the bulkDownload handler that fails open when the .goshs ACL file cannot be read. Unauthenticated attackers can request ?bul |
| CVE-2026-151067 | 7.5 | n/a | pypiserver through 2.4.3 contains an allocation of resources without limits vulnerability in handle_rpc() that allows unauthenticated attackers to exhaust server resources by sending oversized XML-RPC |
| CVE-2026-150674 | 7.4 | 0.7% | better-auth 1.3.7 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability in the emailOTP plugin that allows unauthenticated attackers to reset victims' pass |
| CVE-2026-150675 | 7.4 | 0.7% | @better-auth/electron 1.5.0-beta.12 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability that lets attackers skip two-factor authentication using desktop  |
| CVE-2026-151064 | 7.4 | n/a | Question2Answer through 1.8.8 contains a weak password recovery vulnerability that allows unauthenticated attackers to take over accounts by reusing the emailcode embedded in mailing unsubscribe links |
| CVE-2026-150507 | 7.3 | 0.2% | Leafmap 0.17.1 before 0.64.8 contains an insecure deserialization vulnerability in maxar_items() in leafmap/stac.py that allows local attackers to execute code as another user. Attackers can pre-creat |
| CVE-2026-150432 | 7.3 | 0.3% | A vulnerability was determined in OutSystems Ultimate PDF and UltimatePDF_ExternalLogic 3.0.1/3.1.0/4.0.0. This affects the function IsValidHttpsUri of the file src/UltimatePDF_ExternalLogic/Utils/Url |
| CVE-2026-150439 | 7.3 | 0.3% | A vulnerability was detected in OutSystems Ultimate PDF up to 15.0.1. Affected is an unknown function of the file /UltimatePDF_Management/Home of the component UltimatePDF_Management. The manipulation |
| CVE-2026-150440 | 7.3 | 0.5% | A flaw has been found in PromtEngineer localGPT-Vision up to f9fa76c55a8b512a2dd3e23e00bb864994acecbe. Affected by this vulnerability is the function chat of the file app.py. This manipulation of the  |
| CVE-2026-150456 | 7.3 | 0.5% | A vulnerability was determined in Microweber up to 2.0.20. This vulnerability affects unknown code. Executing a manipulation can lead to missing authentication. The attack may be performed from remote |
| CVE-2026-150462 | 7.3 | 0.3% | A vulnerability was detected in code-projects Inventory Management System 1.0. This affects an unknown function of the file /php_action/fetchSelectedUser.php. Performing a manipulation of the argument |
| CVE-2026-150618 | 7.3 | 0.3% | A flaw has been found in Jinher OA 1.0. This issue affects some unknown processing of the file /C6/jhsoft.web.workflat/RssModulesMoreList.aspx of the component WorkFlat Module. This manipulation of th |
| CVE-2026-150634 | 7.3 | 0.4% | A vulnerability was determined in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected is an unknown function of the file registerParentProcess.php |
| CVE-2026-150635 | 7.3 | 0.4% | A vulnerability was identified in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this vulnerability is an unknown functionality of the fil |
| CVE-2026-150636 | 7.3 | 0.4% | A security flaw has been discovered in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this issue is some unknown functionality of the file |
| CVE-2026-150637 | 7.3 | n/a | A weakness has been identified in PHPGurukul User Management System 1.0. This affects an unknown part of the file /ums-sp/admin/index.php. This manipulation of the argument Username causes sql injecti |
| CVE-2026-150702 | 7.3 | n/a | A vulnerability has been found in Dev-syphax LANserve up to 1.0.2. This vulnerability affects the function handleGet/handlePost of the file server/handlers.go. Such manipulation leads to path traversa |
| CVE-2026-150719 | 7.3 | n/a | A security vulnerability has been detected in chenfan0 fideo-live-record 1.1.0/2.0.0/2.1.0. This impacts the function startFrpcLocalServer of the file src/main/frpc/index.ts of the component Web Contr |
| CVE-2026-150720 | 7.3 | n/a | A vulnerability was detected in BlueBubblesApp bluebubbles-server 1.9.9. Affected is an unknown function of the component HTTP Socket.IO API. Performing a manipulation results in missing authenticatio |
| CVE-2026-150721 | 7.3 | n/a | A flaw has been found in BlueBubblesApp bluebubbles-server up to 1.9.9. Affected by this vulnerability is the function getLogs/readLastLines of the file packages/server/src/server/api/http/api/v1/sock |
| CVE-2026-137118 | 7.2 | 0.6% | The Easy SwipeBox plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (an <a href>) submitted via wp-comments-post.php' parameter in all versions up to, and including, 1 |
| CVE-2026-147720 | 7.2 | 0.5% | The Error Log Viewer by BestWebSoft plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'log line' parameter in all versions up to, and including, 1.1.8 due to insufficient input |
| CVE-2026-149866 | 7.2 | 0.5% | The Custom Checkout Fields for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'order_alg_wc_checkout_field_1' parameter in all versions up to, and including, 1.9 |
| CVE-2026-144398 | 7.2 | 0.5% | The 워드프레스 결제 심플페이 – 우커머스 결제 플러그인 plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'refund_bank_account' parameter in all versions up to, and including, 5.7.3 due to insufficie |
| CVE-2026-150711 | 7.2 | 2.6% | D-Link DIR-865L rev A1 firmware 1.08B01 through 1.20B01 beta01 contains an OS command injection vulnerability that allows authenticated administrators to execute commands by supplying a crafted servic |
| CVE-2026-150638 | 7.1 | 0.4% | changedetection.io before 0.60.3 contains a cross-site request forgery vulnerability because state-changing actions such as /delete, /settings/reset-api-key and /tags/delete_all are registered as GET  |
| CVE-2026-150648 | 7.1 | 0.5% | SGLang 0.5.9 through 1.0.0 with the Mori disaggregation backend contains a missing authentication vulnerability in MoriKVManager's bootstrap worker, which accepts REGISTER and TRANSFER messages from a |
| CVE-2026-150763 | 7.1 | 0.3% | ntfy before 2.38.2 contains an incorrect authorization vulnerability in otherAccessCount() that allows authenticated users to reserve topics covered by administrator-defined wildcard access entries co |
| CVE-2026-150765 | 7.1 | 0.4% | changedetection.io before 0.71.3 contains a permissive cross-origin resource sharing vulnerability that allows malicious websites to read application pages through a visitor's browser due to CORS(app) |
| CVE-2026-150678 | 7.0 | 0.2% | Gitoxide gix before 0.91.0 contains a trust bypass vulnerability in ThreadSafeRepository::open_from_paths that keeps repository-local config at full trust after worktree-induced trust demotion. Attack |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-hcc2-wqc5-m3xv | CVE-2026-150720 | medium | A vulnerability was detected in BlueBubblesApp bluebubbles-server 1.9.9. Affected is an unknown... |
| GHSA-4vvg-6c67-gpgg | CVE-2026-150719 | medium | A security vulnerability has been detected in chenfan0 fideo-live-record 1.1.0/2.0.0/2.1.0. This... |
| GHSA-2jmp-8mmj-7hfw | CVE-2026-150708 | medium | A vulnerability was found in owntracks recorder up to 1.0.5. This issue affects the function... |
| GHSA-jj8q-3fqq-5x7g | CVE-2026-150718 | low | A weakness has been identified in LibRaw up to 0.22.3. This affects the function selectCRXFrame... |
| GHSA-jr96-9mgh-5xqg | CVE-2026-150710 | low | A vulnerability was identified in Ville Helin WLA DX up to 10.7. The affected element is the... |
| GHSA-62fr-pvj2-2wjm | CVE-2026-150700 | low | A vulnerability was detected in SourceCodester Real Estate Property Listing App 1.0. Affected by... |
| GHSA-w34v-x366-j9v2 | CVE-2026-150717 | high | A security flaw has been discovered in PureVPN up to 7.2.1 on macOS. The impacted element is the... |
| GHSA-x7hh-prf2-qj4f | CVE-2026-150702 | medium | A vulnerability has been found in Dev-syphax LANserve up to 1.0.2. This vulnerability affects the... |
| GHSA-p2rf-44mr-h2m6 | CVE-2026-150709 | medium | A vulnerability was determined in magicblack MacCMS10. Impacted is the function Submit of the... |
| GHSA-c9p7-8fh6-27jx | CVE-2026-150701 | medium | A flaw has been found in SourceCodester Bill Payment Reminder 1.0. This affects the function... |
| GHSA-cj8q-px8x-7hjf | CVE-2026-150698 | low | A weakness has been identified in SourceCodester Website Link Extractor 1.0. Affected is the... |
| GHSA-f4g8-c7jm-fwmq | CVE-2026-150699 | low | A security vulnerability has been detected in SourceCodester Secured E-Voting System 1.0.... |
| GHSA-jrpw-qhv9-jf75 | CVE-2026-150697 | low | A security flaw has been discovered in SourceCodester Barangay Resident Profiling and Information... |
| GHSA-2676-vfhg-cr8j | CVE-2026-150696 | low | A vulnerability was identified in SourceCodester Secured E-Voting System 1.0. This affects an... |
| GHSA-2crw-wcxg-77fr | CVE-2026-150695 | low | A vulnerability was determined in plougher squashfs-tools up to 4.7.5. The impacted element is... |
| GHSA-cr95-hmf8-276c | CVE-2026-150692 | low | A flaw has been found in yangzongzhuan RuoYi-Vue up to 3.9.2. This issue affects some unknown... |
| GHSA-rphp-x844-9gfr | CVE-2026-150694 | low | A vulnerability was found in LibRaw up to 0.21.4/0.22.3. The affected element is the function... |
| GHSA-prch-7w7g-h3gv | CVE-2026-150634 | medium | A vulnerability was determined in ngzxing IntellectKindergarten_Managamenet_System up to... |
| GHSA-42f5-h5v6-xr5v | CVE-2026-150636 | medium | A security flaw has been discovered in ngzxing IntellectKindergarten_Managamenet_System up to... |
| GHSA-8wf9-wpj8-7c83 | CVE-2026-150693 | low | A vulnerability has been found in yangzongzhuan RuoYi-Cloud up to 3.6.8. Impacted is an unknown... |
| GHSA-wc23-222w-rww2 | CVE-2026-150635 | medium | A vulnerability was identified in ngzxing IntellectKindergarten_Managamenet_System up to... |
| GHSA-48wg-v2p3-xcq6 | CVE-2026-150637 | medium | A weakness has been identified in PHPGurukul User Management System 1.0. This affects an unknown... |
| GHSA-9wgq-p7xw-2h93 | CVE-2026-150633 | medium | A vulnerability was found in top-think ThinkPHP up to 8.1.4. This impacts the function... |
| GHSA-pf76-prvp-6wvm | CVE-2026-150814 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-3mr3-537g-v7mm | CVE-2026-148778 | medium | Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| prophac.lu | m3rx | LU | 2026-12-13T11:12:03.588219+00:00 |
| Sun City Hilton Head Community Association | Shard | US | 2026-12-13T09:26:39.185121+00:00 |
| sasol.com | Scarlettgroup | ZA | 2026-12-13T07:26:56.216202+00:00 |
| Hampden-Sydney College | qilin | US | 2026-12-13T10:13:54.442337+00:00 |
| Arthrex | Inception | US | 2026-12-12T23:22:26.849353+00:00 |
| Carvana Co. | Inception | US | 2026-12-12T23:22:07.024565+00:00 |
| 460 Realty | anubis | US | 2026-12-12T22:32:48.112840+00:00 |
| Valmet Oyj | Falcon | FI | 2026-12-12T21:22:07.479619+00:00 |
| Druckerei Bloch AG | bravox | CH | 2026-12-12T17:58:23.432200+00:00 |
| State of Alberta (Canada) | azur | CA | 2026-12-12T17:01:28.299244+00:00 |
| James W. Fowler | interlock | US | 2026-12-12T15:11:50.934979+00:00 |
| Directions Group | interlock | GB | 2026-12-12T15:11:18.514796+00:00 |
| Donor Alliance | rhysida | US | 2026-12-12T10:50:32.800858+00:00 |
| OCR | rhysida |  | 2026-12-12T10:49:36.464159+00:00 |
| aafaq.ae | lockbit5 | AE | 2026-12-12T08:15:22.540307+00:00 |
| Hunton Andrews Kurth | SilentRansomGroup | US | 2026-12-12T08:00:22.740010+00:00 |
| Industries of the Blind | Shard | US | 2026-12-12T07:00:28.856759+00:00 |
| Madrone Environmental Services | Shard | CA | 2026-12-12T06:59:49.519156+00:00 |
| City of Moraine | Shard | US | 2026-12-12T06:59:12.287270+00:00 |
| Supply Chain Services International | Shard | US | 2026-12-12T06:58:34.607632+00:00 |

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
| 193.47.62.152 | 10 |
| 64.62.197.62 | 9 |
| 167.71.8.90 | 9 |
| 193.47.62.149 | 9 |
| 193.47.62.153 | 9 |
| 2.57.121.112 | 8 |
| 27.150.188.148 | 8 |
| 34.142.110.144 | 8 |
| 36.66.16.233 | 8 |
| 40.117.97.0 | 8 |
| 45.61.187.220 | 8 |
| 45.156.129.170 | 8 |
| 45.232.73.84 | 8 |
| 50.6.198.171 | 8 |
| 50.6.200.19 | 8 |
| 50.6.205.197 | 8 |
| 50.6.207.146 | 8 |
| 64.62.197.77 | 8 |
| 66.132.172.214 | 8 |
| 66.132.195.38 | 8 |

### OpenPhish (live phishing URLs)
- https://dehoofdzaak.eu/images/jgdwfze/wdqsjit/hmqngzt/emailloader.html
- https://dorkelo-velzani-mavkori.pages.dev/
- https://dappsolmainnet.pages.dev/
- http://www.facebook-six-delta.vercel.app/
- https://p77so-kl6-glbu-fl2wb-06122026-aa.pages.dev/
- https://bravorzundralis-xelquendravex-morplazenthis-qelvath.pages.dev/
- https://qelplavexandrium-zunbravolenthis-morquazix-nexthor.pages.dev/
- https://www.instagram-clone-ivory-eight.vercel.app/
- http://hwqzqmeh.a2hosted.com/
- http://42c7-1c3e-coinbase-listing-solana.pages.dev/
- https://roblox.com.kz/share?privateServerLinkCode=61867596850972724755866116531582&type=Profile&source=ProfileShare&gameid=8619175784
- http://www.is.gd/yNzxRw/
- http://www.roblox.com.pt/users/133565866456/profile/
- https://loquacious-sprinkles-a03acc.netlify.app/
- https://www.sexy-whatsapp.blogspot.com/
- https://jj-facebook.blogspot.com/
- http://cgk02-070-mrzp-xnef3-12122026-aa.pages.dev/
- http://fpeoh-8qv-mv68-6fzis-12122026-aa.pages.dev/
- http://c92mc-p91-i1pd-jjogv-12122026-aa.pages.dev/
- https://00b8w-7z2-r33m-mve2x-12122026-aa.pages.dev/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 8.7 | https://netfllx-help-premium.com |
| 6.7 | https://decunl.com/fukuoku |
| 7 | https://dglingxiu.com/fukuoku |
| 6.7 | https://dlshebao.com/fukuoku |
| 4.3 | https://service.osc-fr1.scalingo.io/ |
| 6.7 | https://hhaaff.com/fukuoku |
| 8.7 | https://netfllx-help-premium.com/app |
| 6.7 | https://haizhiweisz.com/fukuoku |
| 8.2 | https://lnpoct.ba9kgc.icu/i/5gn1t/oferta/7360897148817664#product |
| 6 | https://bitfliyer.digital/app/ |
| 6.7 | https://mqthb.com/fukuoku |
| 7 | https://daaosport.com/fukuoku |
| 6.9 | https://netfllx-help-premium.com/ |
| 6.7 | https://fclyzyc.com/fukuoku |
| 7 | https://bryeet.com/fukuoku |
| 6.8 | https://cqgwrig.com/fukuoku |
| 8.3 | https://rogerscom.vercel.app/ |
| 8.9 | http://allegrolokalnie.o90439.sbs/oferta/palit-geforce-rtx-4070-ti-gamingpro-12-gb-gddr6x-dowod-zakupu/566427156 |
| 9.3 | https://olx.postop.top/google-pixel-9-pro-xl-256gb-stan/xmvh2gchazzg |
| 8.8 | http://orientethanol.com/htlm/linkedin.html |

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
- 1.1.176.212
- 1.1.220.166
- 1.117.204.155
- 1.12.252.163
- 1.13.174.12
- 1.13.2.15
- 1.13.79.149
- 1.14.14.45
- 1.14.43.237
- 1.14.60.125
- 1.15.24.14
- 1.15.64.129
- 1.162.241.239
- 1.179.247.18
- 1.197.169.48
- 1.209.148.143
- 1.212.225.99
- 1.214.214.114
- 1.215.138.43
- 1.215.233.74

### CINS Army (poorly-rated IPs)
- 1.0.224.174
- 1.14.3.170
- 1.189.41.213
- 1.192.129.106
- 1.192.216.192
- 1.193.57.92
- 1.193.63.125
- 1.193.63.148
- 1.193.63.233
- 1.193.63.41
- 1.20.151.114
- 1.213.214.233
- 1.221.38.205
- 1.225.194.172
- 1.233.158.9
- 1.24.16.103
- 1.24.16.104
- 1.24.16.109
- 1.24.16.111
- 1.24.16.112

## News (last ~36h, across outlets)
### The Hacker News
- [China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign Targeting Over 200](https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html)
- [Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)
- [HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains Offline](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)
- [NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)
- [Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)

### BleepingComputer
- [Cloudflare to stop its 1.1.1.1 DNS service in Belgium on January 2](https://www.bleepingcomputer.com/news/security/cloudflare-to-stop-its-1111-dns-service-in-belgium-on-january-2/)
- [EVE Online data breach exposes players' real-world identities](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)
- [AI-powered cyberattacks can be disrupted by Tetris, Breakout](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)
- [Mobile Apps Are on the Front Line of Financial Cybercrime](https://www.bleepingcomputer.com/news/security/mobile-apps-are-on-the-front-line-of-financial-cybercrime/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
_No new items / feed unavailable this run._

### SecurityWeek
- [AI-Assisted Hunting Pushes GitHub Bug Bounty Payouts Near $1 Million](https://www.securityweek.com/ai-assisted-hunting-pushes-github-bug-bounty-payouts-near-1-million/)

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
- [ArtexPot: Defensive Deception, (Sun, Dec 13th)](https://isc.sans.edu/diary/rss/33618)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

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