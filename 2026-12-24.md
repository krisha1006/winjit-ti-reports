# Winjit Daily TI Digest — 2026-12-24

_Auto-generated. Window: last ~24h. Fetched at 2026-12-24T09:58:47.044603+00:00Z_

**At a glance:** 4 new KEV · 119 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-156442 | Quantum | CatDV | Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-156441 | Quantum | CatDV | Quantum CatDV Server Missing Authentication for Critical Function Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-125615 | Six Apart | Movable Type | Six Apart Movable Type OS Command Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-144980 | Six Apart | Movable Type | Six Apart Movable Type Observable Discrepancy Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-158535 | 10.0 | n/a | A weakness has been identified in TOTOLINK N350RT 9.3.5u.6466_B20250825/9.3.5u.6468_84ad6c0_B20250827. Impacted is an unknown function of the file cstecgi.cgi. Executing a manipulation of the argument |
| CVE-2026-158537 | 10.0 | n/a | A vulnerability was detected in Tenda FH1201 1.2.0.19(946). The impacted element is the function getwebuserpwd of the file /bin/httpd of the component Web Server. The manipulation of the argument mitP |
| CVE-2026-158539 | 10.0 | n/a | A vulnerability has been found in D-Link DIR-823X 250416. This impacts an unknown function of the file /usr/sbin/goahead. Such manipulation of the argument sessionid leads to missing authentication. T |
| CVE-2026-158540 | 10.0 | n/a | A vulnerability was found in Tenda AC8 02.03.01.90_multi. Affected is an unknown function of the file /goform/setWizard. Performing a manipulation of the argument wifiSSID/wifiPwd results in stack-bas |
| CVE-2026-159152 | 10.0 | n/a | facileManager before 6.0.11 contains a missing authentication vulnerability in the client-installer branch of admin-servers.php that allows unauthenticated attackers to retrieve stored ssh_* options.  |
| CVE-2026-158145 | 9.9 | 3.2% | A vulnerability was identified in Panabit Smart Application Gateway TANGr7p10. Affected by this vulnerability is an unknown functionality of the file admin/cgi-bin/system/ajax_terminal. The manipulati |
| CVE-2026-158533 | 9.9 | n/a | A vulnerability was identified in TOTOLINK N350RT 9.3.5u.6466_B20250825. This vulnerability affects the function setPasswordCfg of the file cstecgi.cgi. Such manipulation of the argument admpass leads |
| CVE-2026-158534 | 9.9 | n/a | A security flaw has been discovered in TOTOLINK N350RT 9.3.5u.6466_B20250825. This issue affects the function getNtpCfg of the file /cgi-bin/cstecgi.cgi of the component NTP Configuration. Performing  |
| CVE-2026-158779 | 9.8 | n/a | Smart Gateways Smart Meter Gateway firmware through 2026120201 contains a default credentials vulnerability that allows unauthenticated remote attackers to gain administrative access through the web i |
| CVE-2026-158813 | 9.8 | n/a | Milvus 2.6.16 before 2.6.25 and 3.0.0 before 3.0.3 contains a missing authentication vulnerability in HandleAlterConfig() that allows unauthenticated attackers to write arbitrary etcd configuration ke |
| CVE-2026-158897 | 9.8 | n/a | tick-stock-panel before 0.1.86 contains a code injection vulnerability that allows unauthenticated attackers to bypass strategy code safety checks by sending a client-controlled strict flag set to fal |
| CVE-2026-158987 | 9.8 | n/a | goshs 2.0.0 before 2.1.9 contains a missing authentication vulnerability in the Check() startup guard that allows unauthenticated attackers to reach command execution and catcher modes when basic auth |
| CVE-2026-155818 | 9.8 | n/a | Zbtlink WG3526 firmware 26.08.08 and Zbtlink Z8103AX firmware 26.08.06 contain an unauthenticated OS command injection in the set_wifi_client operation of the /cgi-bin/webapi CGI interface. The handle |
| CVE-2026-155832 | 9.8 | n/a | NocoBase @nocobase/plugin-block-template from 1.7.0 prior to 2.2.59 contains a privilege escalation vulnerability in the blockTemplates:link action, which any signed-in user may call because the plugi |
| CVE-2026-159153 | 9.8 | n/a | Platypush before 1.4.2 contains a path traversal vulnerability in the unauthenticated GET /resources/<path> route that allows attackers to read files by bypassing an unnormalized startswith() check. A |
| CVE-2026-159174 | 9.8 | n/a | Tanq16 local-content-share through 37 contains a path traversal vulnerability in the /raw/, /download/, /delete/, /edit/ and /rename/ handlers in main.go. Unauthenticated remote attackers can send enc |
| CVE-2026-158545 | 9.6 | n/a | A vulnerability was identified in TOTOLINK A950RG up to 4.1.2cu.5268_B20221104. This affects the function parse_upgserver_info of the file /bin/cloudupdate_check of the component Cloud Updater. The ma |
| CVE-2026-158339 | 9.1 | 0.7% | NASA F Prime 4.3.0 through 4.4.2 contains a path traversal vulnerability in the Svc::Ccsds::CfdpManager receive path that allows attackers to write files outside intended directories by supplying craf |
| CVE-2026-144413 | 9.1 | 0.4% | The WooCommerce Multiple Email Recipients plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 1.2.16 This is due to the `add_multiple_ |
| CVE-2026-158879 | 9.1 | n/a | InsForge through 2.3.5 contains an authentication bypass vulnerability in findOrCreateThirdPartyUser() that links OAuth identities to existing accounts by unverified provider email. Unauthenticated at |
| CVE-2026-13261 | 9.1 | n/a | IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 in certain configurations may provide weaker than expected cryptog |
| CVE-2026-155723 | 9.1 | n/a | IBM Cloud Pak for Data 5.4.0 is vulnerable to code injection and enables an advisory with platform admin privilege to achieve complete compromise of the Cloud Pak for Data platform through multiple at |
| CVE-2026-159138 | 9.1 | n/a | Kirschbaum-development eloquent-power-joins before 4.4.0 contains an sql injection vulnerability that allows attackers to inject SQL by supplying a crafted aggregation argument to orderByPowerJoins(). |
| CVE-2026-159159 | 9.1 | n/a | libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability in ValidateHttpRequest path matching because the radix tree lookupRecursive() compares escaped path segments without  |
| CVE-2026-159160 | 9.1 | n/a | Pb33f libopenapi-validator before 0.16.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to evade security requirements by exploiting segment-unaware server base  |
| CVE-2026-118520 | 8.8 | 1.0% | The Bookster – Appointment Booking Management System plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.3.0 via the '<any JSON key with sanitize_callba |
| CVE-2026-158774 | 8.8 | n/a | D-Link DIR-819 firmware 1.06B05 through 1.06B06 contains a missing authentication vulnerability in the /start_telnet endpoint that allows unauthenticated attackers to enable telnet by removing the ipt |
| CVE-2026-158825 | 8.8 | n/a | TanStack devtools-vite through 0.8.8 contains a cross-site request forgery vulnerability in the ServerEventBus that accepts unauthenticated POST requests to /__devtools/send without Host or Origin che |
| CVE-2026-158888 | 8.8 | n/a | Mirage before 0.0.2 contains an origin validation error in its local daemon that allows remote attackers to access the daemon API by exploiting missing Host header checks, CORS policy, and server-side |
| CVE-2026-158891 | 8.8 | n/a | Atlas before alpha-0.3.1 contains a cross-site scripting vulnerability in the reader view because sanitize_html in knowledge.rs strips script elements but keeps on* event-handler attributes. Attackers |
| CVE-2026-158901 | 8.8 | n/a | DeepTutor through 1.7.7 contains a permissive CORS policy vulnerability that allows any origin with credentials when authentication is disabled by default, while require_admin() treats every caller as |
| CVE-2026-158196 | 8.8 | n/a | A flaw was found in the OpenPERouter operator. Due to improper authorization controls in Custom Resource Definitions (CRDs) aggregated by the Operator Lifecycle Manager (OLM), namespace-level users ar |
| CVE-2026-158942 | 8.8 | n/a | wterm (@wterm/dom) before 0.1.9 contains a command injection vulnerability in handlePaste() that fails to strip ESC bytes from pasted text in bracketed paste mode. Attackers controlling clipboard cont |
| CVE-2026-158983 | 8.8 | n/a | Webmin through 2.680 contains an incorrect authorization vulnerability in miniserv that allows local Unix users without sudo rights to obtain a root Webmin session by bypassing the sudo-rights check.  |
| CVE-2026-159139 | 8.8 | n/a | Dagu before 2.29.0 contains an OS command injection vulnerability in internal/cmn/value/pipeline.go that allows operator-role attackers to execute commands by supplying command substitutions in expand |
| CVE-2026-159162 | 8.8 | n/a | openDCIM 26.01 before 26.02 contains an sql injection vulnerability in PowerDistribution::UpdatePDU() that allows authenticated users with write access to inject SQL through the unquoted PanelPole2 pr |
| CVE-2026-159182 | 8.8 | n/a | Heimdall 2.7.0 before 2.8.8 contains a missing authorization vulnerability in roles mode that allows users without the admin role to access admin routes in routes/web.php. Attackers can directly reque |
| CVE-2026-158933 | 8.7 | n/a | Gravitee API Management 4.4.0 before 4.10.44, 4.11.0 before 4.11.41, 4.12.0 before 4.12.35, 4.13.0 before 4.13.13, and 4.14.0 before 4.14.3 contains a stored cross-site scripting vulnerability in the  |
| CVE-2026-17127 | 8.5 | n/a | IBM API Connect 12.1.0.0 through 12.1.1.4 could allow a remote authenticated attacker to obtain sensitive information from internal network services due to improper validation of user-supplied URLs. |
| CVE-2026-127068 | 8.5 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to bypass security restrictions due to missing authorization. |
| CVE-2026-159141 | 8.3 | n/a | FileGator 8.0.0-rc1 before 8.1.3 contains an authentication bypass vulnerability in Provider.fetch() that caches SQL user lookups under lowercased usernames without verifying the requested name. On ca |
| CVE-2026-159155 | 8.3 | n/a | Netmaker 0.26.0 before 1.8.0 contains an authorization bypass vulnerability that allows authenticated users to access other networks' hosts by supplying a network query parameter copied into the NET_I |
| CVE-2026-158941 | 8.2 | n/a | Janus WebRTC Server before 0.16.6 and 1.0.0 before 1.4.6 contains a heap-based buffer overflow in janus_audiobridge_participant_denoise() in the AudioBridge plugin when built with RNNoise. Remote part |
| CVE-2026-133123 | 8.2 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.2 could allow an authenticated user to invoke another tenant's private A2A agent with that tenant's stored credential, caused by a missing authorization  |
| CVE-2026-149704 | 8.1 | 0.2% | The Easy PayPal Events & Tickets plugin for WordPress is vulnerable to Cross-Site Request Forgery in all versions up to, and including, 1.4.3. This is due to missing or incorrect nonce validation on t |
| CVE-2026-147727 | 8.1 | 0.7% | The Modula Image Gallery – Photo Grid & Video Gallery plugin for WordPress is vulnerable to unauthorized file deletion in all versions up to, and including, 3.0.22 The vulnerability exists because the |
| CVE-2026-149718 | 8.1 | 1.1% | The Activity Logs, User Activity Tracking, Multisite Activity Log from PublishPress plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 3.3.15 via deserial |
| CVE-2026-158819 | 8.1 | n/a | W (wcms) before 3.21.0 contains a missing authorization vulnerability in Controllerpage::upload() that allows unauthenticated attackers to import pages by uploading JSON files to the POST /upload rout |
| CVE-2026-11924 | 8.1 | n/a | IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 contains a input validation vulnerability in the management interf |
| CVE-2025-71506 | 8.1 | n/a | AI Hedge Fund before 2.1.0, including v2026.5.9 through v2026.7.10, contains a path traversal vulnerability in save_json_file() that allows unauthenticated attackers to write files outside the outputs |
| CVE-2026-158943 | 8.1 | n/a | agentmemory before 0.9.18 contains an origin validation error in the viewer server that allows remote attackers to reach the authenticated REST API proxy by never validating the Host header. Attackers |
| CVE-2026-158947 | 8.1 | n/a | CocoIndex 1.0.0-alpha.7 before 1.0.4 contains an sql injection vulnerability in its Postgres and SQLite target connectors, which quote table, schema and column identifiers without escaping embedded do |
| CVE-2026-158951 | 8.1 | n/a | Odysseus through 1.0.3 contains an incorrect authorization vulnerability in the legacy /api/email/* routes that allows API token holders to bypass scope restrictions because require_owner() and requir |
| CVE-2026-128880 | 8.1 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.2 could allow an authenticated user holding a team-scoped API token to modify, disable, or delete an A2A agent belonging to another team, caused by impro |
| CVE-2026-128883 | 8.1 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote authenticated attacker to obtain sensitive information due to improper authorization. |
| CVE-2026-159132 | 8.1 | n/a | GoClaw 3.15.0-beta.44 through 3.15.0-beta.362 contains an authorization bypass vulnerability that allows paired browser holders to impersonate users by supplying arbitrary user IDs. Attackers can send |
| CVE-2026-159133 | 8.1 | n/a | GoClaw 3.15.0-beta.44 through 3.15.0-beta.362 contains an improper privilege management vulnerability in RoleFromTenantRole() that maps tenant owners to deployment-wide RoleOwner. Attackers owning one |
| CVE-2026-159157 | 8.1 | n/a | SonicJS through 3.0.1 contains a password reset poisoning vulnerability in the POST /auth/request-password-reset handler that builds reset links from the unvalidated Origin header. Unauthenticated att |
| CVE-2026-159168 | 8.1 | n/a | Directus 11.7.0 before 12.8.0 contains an incorrect authorization vulnerability in the apply-query filter logic that silently drops permission rules whose _some or _none sub-filters contain _and or _o |
| CVE-2026-158944 | 8.0 | n/a | Mercury Agent before 1.1.11 contains an OS command injection vulnerability in PermissionManager.checkShellCommand() that allows attackers to bypass approval checks by chaining shell segments. Attacker |
| CVE-2026-118361 | 8.0 | n/a | IBM Power Systems Firemware FW1120.00 through FW1120.02, FW1110.00 through FW1110.32, and FW1060.00 through FW1060.82  is affected by a vulnerability in the partition firmware's Linux image verificati |
| CVE-2026-158952 | 7.8 | n/a | Bufbuild protoc-gen-validate before 1.3.4 contains a code injection vulnerability in its Java code generator that fails to safely quote string rule values and Any type URLs as Java string literals. At |
| CVE-2026-158953 | 7.8 | n/a | protoc-gen-validate before 1.3.4 contains a code injection vulnerability in its Python runtime validator that allows attackers to execute Python code via unquoted schema rule values passed to exec().  |
| CVE-2026-158641 | 7.8 | n/a | A flaw was found in insights-core due to an incomplete fix for CVE-2026-85041. The validation of executable paths derived from running processes relies on file ownership and permission information tha |
| CVE-2026-158974 | 7.7 | n/a | Coraza WAF before 3.9.0 contains an expected behavior violation vulnerability in its multipart/form-data body processor, which inserts uploaded-file data into the FILES, FILES_NAMES, FILES_SIZES and F |
| CVE-2026-159184 | 7.7 | n/a | Filestash before commit efb6752 contains a server-side request forgery vulnerability in OnlyOfficeEventHandler() that allows attackers holding a document key to make the server fetch arbitrary URLs. A |
| CVE-2026-115511 | 7.5 | 0.8% | The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to generic SQL Injection via the '_pods_id[sql]' parameter in all versions up to, and including, 3.3.9.2 due to insufficie |
| CVE-2026-97021 | 7.5 | 0.6% | The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to time-based SQL Injection via the 'author_id' parameter in all versions up to, and including, 3.3.9.2 due to insufficien |
| CVE-2026-158150 | 7.5 | 0.8% | A vulnerability was found in Netcore POWER 8L 3.0.8.904. The impacted element is the function plugin_local_debug_set_cgi of the file plugin_local_debug_set.cgi of the component CGI Action Handler. The |
| CVE-2026-158151 | 7.5 | 0.8% | A vulnerability was determined in Netcore POWER 8L 3.0.8.904. This affects the function detect_connect_type/nc_uiname2if of the file get_wan_type.cgi of the component Get WAN Type CGI Action Handler.  |
| CVE-2026-158876 | 7.5 | n/a | Goccy go-json 0.10.0 before 0.12.0 contains a NULL pointer dereference vulnerability in the JSON Path Get methods in internal/decoder/path.go that allows attackers to crash applications. Attackers can |
| CVE-2026-158885 | 7.5 | n/a | Osmocom libosmo-sigtran through 2.3.0 contains a denial of service vulnerability in xua_to_msg() that allocates a fixed 2048-octet buffer and appends parameters without checking tailroom. Remote attac |
| CVE-2026-158538 | 7.5 | n/a | A flaw has been found in Intelbras iMX C, iM4 C, iM5 SC, iME 360 C and iM7+ FC R.260610. This affects an unknown function of the file /firmwareUpgrade_service/Demo of the component Firmware Upgrade En |
| CVE-2026-158543 | 7.5 | n/a | A vulnerability was found in TOTOLINK X6000R 9.4.0cu.1360_B20241207. The affected element is the function setLanguageCfg of the component shttpd. Performing a manipulation of the argument lang results |
| CVE-2026-158948 | 7.5 | n/a | Rowboat before 0.7.0 contains an incomplete denylist vulnerability in extractCommandNames() in command-executor.ts that allows attackers to bypass the command allowlist using a single & separator. Att |
| CVE-2026-158949 | 7.5 | n/a | daily_stock_analysis before 3.14.2 contains a path traversal vulnerability in the serve_spa handler for the /{full_path:path} route in api/app.py that allows unauthenticated attackers to read files ou |
| CVE-2026-158950 | 7.5 | n/a | smallvec 1.15.0 before 1.16.7 with the impl_bincode feature contains an excessive memory allocation vulnerability in SmallVec Decode::decode and BorrowDecode::borrow_decode implementations. Attackers  |
| CVE-2026-158553 | 7.5 | n/a | A vulnerability was found in Open5GS 2.6.6/2.7.7/2.8.0. This issue affects the function ogs_pfcp_parse_msg of the file lib/pfcp/message.c of the component PFCP Message Parser. The manipulation results |
| CVE-2026-155829 | 7.5 | n/a | homelab-diagram prior to 0.6.1 contains a missing authentication vulnerability in the /ws/lifetime WebSocket endpoint, which exists for the local-mode auto-stop feature but is also mapped in hosted mo |
| CVE-2026-6054 | 7.5 | n/a | IBM Concert 1.0 through 3.0.0 constructs all or part of a code segment using externally-influenced input from an upstream component, but it does not neutralize or incorrectly neutralizes special eleme |
| CVE-2025-13517 | 7.5 | n/a | IBM CPDS 2.0.0.0 through 2.0.2.1 Interim Fix 003 IBM Cloud Pak for Data System could allow an attacker to brute-force or compromise sensitive credentials due to a predictable salt being used as part o |
| CVE-2026-159134 | 7.5 | n/a | pdf-reader through 2.17.0 contains an inefficient algorithmic complexity vulnerability in text extraction that allows attackers to exhaust CPU by supplying nested form XObjects. Attackers can craft a  |
| CVE-2026-159146 | 7.5 | n/a | PsiTransfer 2.4.4 before 2.4.7 contains an uncaught exception vulnerability in the bucket archive download handler in lib/endpoints.js that allows unauthenticated attackers to crash the server. Attack |
| CVE-2026-159169 | 7.5 | n/a | Directus before 12.8.0 contains a denial of service vulnerability in convertWildcards() that allows attackers with collection read access to exhaust memory by supplying a wildcard alias key. Attackers |
| CVE-2026-159177 | 7.5 | n/a | GoDoxy 0.19.0 before 0.36.0 contains an authentication bypass vulnerability in middleware bypass rules that allows unauthenticated attackers to skip authentication by abusing semicolon path parameters |
| CVE-2026-158336 | 7.4 | 0.6% | Twenty before 2.74.0 contains an improper authentication vulnerability in workspace invitation handling that allows unauthenticated attackers to claim pending invitations by registering the invitee's  |
| CVE-2026-13255 | 7.4 | n/a | IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 in certain configurations may provide weaker than expected cryptog |
| CVE-2026-158986 | 7.4 | n/a | goshs 2.0.0 before 2.1.9 contains an authentication bypass vulnerability that allows unauthenticated attackers to log in by supplying the stored bcrypt hash as the password. Attackers who obtain the h |
| CVE-2026-128882 | 7.4 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow an authenticated attacker with a pre-existing session token to maintain unauthorized access after a password reset. Due to insufficient ses |
| CVE-2026-130570 | 7.4 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 IBM ContextForge MCP Gateway could allow an attacker to forge or replay user identity and privilege claims sent to upstream servers, caused by an incom |
| CVE-2026-130564 | 7.4 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 could allow a remote attacker to take over an existing user account due to improper authentication. |
| CVE-2026-157167 | 7.3 | 0.5% | A security flaw has been discovered in WeEngine up to 2.9.13. This issue affects some unknown processing of the file web/source/site/entry.ctrl.php of the component Site Module Entry Controller. Perfo |
| CVE-2026-157171 | 7.3 | 0.5% | A flaw has been found in NASA CryptoLib up to 1.5.1. This affects the function Crypto_AOS_ProcessSecurity of the file src/core/crypto_aos.c. This manipulation causes integer underflow. Remote exploita |
| CVE-2026-158532 | 7.3 | n/a | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.3. This affects an unknown part of the file packages/dbgpt-app/src/dbgpt_app/openapi/api_v1/editor/api_editor_v1.py of the component Edi |
| CVE-2026-158960 | 7.3 | n/a | Pinry before 2.1.17 contains a stored cross-site scripting vulnerability in the niceLinks() helper that fails to escape double quotes in pin description URLs rendered with v-html. Authenticated users, |
| CVE-2026-158961 | 7.3 | n/a | Pinry before 2.1.17 contains a stored cross-site scripting vulnerability in ImageManager.create_for_url() that allows authenticated users to store HTML files by naming fetched images after the URL pat |
| CVE-2026-158552 | 7.3 | n/a | A vulnerability has been found in Xorux LPAR2RRD up to 8.07. This vulnerability affects unknown code of the file /lpar2rrd-cgi/upgrade.sh of the component Upgrade Handler. The manipulation of the argu |
| CVE-2026-158554 | 7.3 | n/a | A vulnerability was determined in code-projects Car Rental 1.0. Impacted is an unknown function of the file /includes/forgotpassword.php. This manipulation causes weak password recovery. The attack ma |
| CVE-2026-154976 | 7.3 | n/a | IBM Db2 Developer Extension 1.1.2 is impacted by Stored XSS in IBM Db2 Developer Extension Schema Tables view via unescaped table name. |
| CVE-2026-158560 | 7.3 | n/a | A vulnerability was found in Infisical up to 0.161.0. This affects the function oauth2Login of the file backend/src/services/auth/auth-login-service.ts of the component SSO/OAuth. Performing a manipul |
| CVE-2026-158636 | 7.3 | n/a | A security vulnerability has been detected in whcmark laravel-angular-cms up to f19d4c3732c4557c84400ef4b5ec6ed174359267. This vulnerability affects unknown code of the file api/config/jwt.php of the  |
| CVE-2026-16698 | 7.2 | n/a | IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote attacker to bypass security restric |
| CVE-2026-130559 | 7.2 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 IBM ContextForge MCP Gateway could allow an authenticated user with team-scoped user management permission to gain platform administrator privileges, c |
| CVE-2026-155833 | 7.2 | n/a | NocoBase @nocobase/plugin-collection-fdw 2.0.3 through 2.2.64 contains a code execution vulnerability in the databaseServers:testConnection action, which spreads the request values unfiltered into the |
| CVE-2026-159131 | 7.2 | n/a | Reva 2.40.0 before 2.46.9 and 2.47.0 before 2.52.0 contains an unauthenticated server-side request forgery vulnerability in wayfHandler.DiscoverProvider() via the domain field of POST /sciencemesh/dis |
| CVE-2026-159154 | 7.2 | n/a | Webmin before 2.680 contains an incorrect authorization vulnerability in useradmin/save_user.cgi that allows delegated Webmin users to assign UIDs outside their permitted uedit range. Attackers restri |
| CVE-2026-159173 | 7.2 | n/a | evcc 0.310.0 before 0.319.0 contains an incorrect authorization vulnerability in configHasCriticalPlugin() that lets authenticated attackers bypass the admin password check by injecting YAML into temp |
| CVE-2026-159176 | 7.2 | n/a | Akaunting 1.3.0 before 3.3.0 contains a CRLF injection vulnerability in SettingController::oneCompany() and Installer::updateEnv() that allows authenticated users to inject arbitrary .env keys. Attack |
| CVE-2026-158193 | 7.1 | n/a | After the operator is installed a project administrator or editor can inherit write access to hawt.io custom resources through role aggregation. This grants the ability to create or delete a hawt.io c |
| CVE-2026-13274 | 7.1 | n/a | IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 is vulnerable to an XML external entity injection (XXE) attack whe |
| CVE-2026-19497 | 7.1 | n/a | IBM Security Verify Access 10.0 through 10.0.9.4 Interim Fix 001 and IBM Verify Identity Access 11.0 through 11.0.3.2 Interim Fix 001 Appliance could allow a remote authenticated attacker to obtain se |
| CVE-2026-158945 | 7.1 | n/a | 9router before 0.4.30 contains an origin validation error in src/app/callback/page.js that sends OAuth code and state to window.opener via postMessage with a wildcard target origin. Attackers can open |
| CVE-2026-158946 | 7.1 | n/a | RuView wifi-densepose-sensing-server before 0.3.1 contains an origin validation error that allows remote attackers to perform DNS rebinding because HTTP and WebSocket routers lack Host header validati |
| CVE-2026-155945 | 7.1 | n/a | A flaw was found in the Cryostat Operator. When a Cryostat custom resource is reconciled, a tenant-supplied externalHost value can be written into an OpenShift Route using the operator’s routes/custom |
| CVE-2026-81752 | 7.1 | n/a | ZITADEL 4.0.0 prior to 4.23.0 contains an improper neutralization of wildcards vulnerability in the organization domain claim, where the query in internal/query/user.go and user_claimed_user_ids.sql m |
| CVE-2026-130558 | 7.1 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.2 could allow an authenticated user with gateway management permission to use a TLS client certificate stored on the gateway host to access certificate-p |
| CVE-2026-130568 | 7.1 | n/a | IBM ContextForge MCP Gateway 1.0.0 through 1.1.1 IBM ContextForge MCP Gateway could allow an authenticated user to impersonate other users, including the platform administrator, on virtual server endp |
| CVE-2026-159170 | 7.1 | n/a | Locust through 2.48.0 contains a cross-site request forgery vulnerability in the web UI's POST /swarm route that allows attackers to override the target host by submitting a cross-site form. Attackers |
| CVE-2026-159172 | 7.1 | n/a | Workout-tracker before 3.1.0 contains a path traversal vulnerability that allows authenticated low-privileged users to import files from arbitrary directories by setting the auto_import_directory prof |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-9pxg-f378-24xm | CVE-2026-159308 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-rcjm-xvwm-9973 | CVE-2026-159304 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-jv89-8x9r-hh7g | CVE-2026-159278 | critical | PlaywrightCapture, a browser-based capture library used by Lookyloo, contains an improper access... |
| GHSA-633x-5mfr-55h7 | CVE-2026-159302 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-j7w5-f8mp-54jj | CVE-2026-159306 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-wj38-x86r-m78h | CVE-2026-159276 | medium | Lookyloo's anonymous "pull from another instance" feature (website/web/__init__.py,... |
| GHSA-f7xx-8vvr-mjrc | CVE-2026-159301 | medium | Missing Authorization vulnerability in WPFactory Helpdesk Support Ticket System for WooCommerce... |
| GHSA-m887-w6r8-487g | CVE-2026-159268 | medium | Lookyloo is a web application for monitoring and analyzing web captures. In versions prior to 1... |
| GHSA-gjxq-6pw9-m795 | CVE-2026-158980 | medium | Missing Authorization vulnerability in WP Sunshine Sunshine Photo Cart sunshine-photo-cart allows... |
| GHSA-9fqf-7v4c-g82f | CVE-2026-159024 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-qr5v-59fm-jrc3 | CVE-2026-159103 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-8qj3-pxv2-qv7x | CVE-2026-159112 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-rmv3-jj9j-452m | CVE-2026-158773 | medium | Missing Authorization vulnerability in AtlasAiDev Text To Speech TTS Accessibility text-to-audio... |
| GHSA-h9c8-84qv-hh6v | CVE-2026-159200 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-59f2-wg22-2x9w | CVE-2026-158758 | medium | Missing Authorization vulnerability in Asgaros Asgaros Forum asgaros-forum allows Exploiting... |
| GHSA-hxpf-8hfx-7xm8 | CVE-2026-158677 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-q475-h463-w8j9 | CVE-2026-158678 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-m93x-9gj7-f7q5 | CVE-2026-158675 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-478v-9v5q-8h8v | CVE-2026-157157 | medium | Missing Authorization vulnerability in ThemeGrill Masteriyo - LMS learning-management-system... |
| GHSA-vqvw-crg5-9xhh | CVE-2026-152551 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-3m59-23fg-pjq4 | CVE-2026-152552 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-45q9-mgxq-9hxj | CVE-2026-158500 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in HT... |
| GHSA-8r5j-fx2j-j34j | CVE-2026-152523 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-6f92-g72m-jr2f | CVE-2026-158478 | medium | Missing Authorization vulnerability in yalla ya! Simple Payment simple-payment allows Exploiting... |
| GHSA-q3qr-29wx-7mr3 | CVE-2026-152424 | medium | Missing Authorization vulnerability in ThemeGrill Masteriyo - LMS learning-management-system... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Lancer Insurance | everest |  | 2026-12-24T03:35:28.302195+00:00 |
| Bordas & Bordas | everest |  | 2026-12-24T01:45:52.656483+00:00 |
| Reddy Neumann Brown PC | everest |  | 2026-12-24T01:45:16.803561+00:00 |
| Pacific Coast Title Company | everest |  | 2026-12-24T01:44:39.447539+00:00 |
| Southern Oak Insurance | everest |  | 2026-12-24T01:44:02.407920+00:00 |
| Column Case Management | everest |  | 2026-12-24T01:43:24.796033+00:00 |
| Answering Legal | everest |  | 2026-12-24T01:42:48.784194+00:00 |
| Benincasa Law Firm | everest |  | 2026-12-24T01:42:11.658746+00:00 |
| Hankins Eastup Deaton Tonn Seay & Scarborough | everest |  | 2026-12-24T01:41:34.804633+00:00 |
| Esquire Deposition Solutions | everest | US | 2026-12-24T01:40:58.570521+00:00 |
| Biomedical Equipment | everest |  | 2026-12-24T01:40:21.635183+00:00 |
| Raines Feldman Littrell LLP | everest |  | 2026-12-24T01:39:43.998150+00:00 |
| Department of Environmental Protection | everest |  | 2026-12-24T03:34:52.842617+00:00 |
| CNC Catastrophe & National Claims | everest |  | 2026-12-24T01:47:42.909345+00:00 |
| COMPEX | everest |  | 2026-12-24T01:47:06.174309+00:00 |
| MCMC | everest | MY | 2026-12-24T01:46:29.118586+00:00 |
| ISCC / JAROUDI GROUP | Sanguis |  | 2026-12-23T22:56:03.317518+00:00 |
| Audio-Digest Foundation | direwolf | US | 2026-12-23T21:36:03.411214+00:00 |
| Ivandafish | play | CA | 2026-12-23T20:31:33.697673+00:00 |
| Green Newton Jamison | play | GB | 2026-12-23T20:30:59.828340+00:00 |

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
| 193.47.62.152 | 10 |
| 66.132.159.166 | 9 |
| 66.132.186.186 | 9 |
| 66.132.195.88 | 9 |
| 66.132.195.92 | 9 |
| 71.6.199.23 | 9 |
| 85.217.140.36 | 9 |
| 85.217.149.35 | 9 |
| 93.123.109.181 | 9 |
| 167.94.146.52 | 9 |
| 167.94.146.58 | 9 |
| 167.94.146.61 | 9 |
| 193.47.62.148 | 9 |
| 193.47.62.153 | 9 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 3.129.187.38 | 8 |
| 18.116.101.220 | 8 |
| 35.206.138.137 | 8 |

### OpenPhish (live phishing URLs)
- https://misty-tweak-646487.framer.app/
- http://reproduction-proportion-0dfb.s2485176.workers.dev/
- https://kucuoimlogxn.gitbook.io/
- http://checkpoins-8.masonlailad1z419ocd1.workers.dev/
- https://mkskm-ledger-pro.pages.dev/
- https://u.to/roblox-com-users-45122223-profile-ynsuig/wQjkIg
- https://cc-binance.hl.cn/zh-cn/cn/site/download.html
- https://roblox.mw/NewLogin8603
- https://www.nbogtrt.freehosting.dev/
- https://wordpress-5rnp.frb.io/sant/auth/index.php
- https://e.vg/lNTGrEWcm
- https://www.roblox.com.ss/games/130998040525296/Very-weird-game-UPDATE?privateServerLinkCode=44971076919986586143681178530162#!/game-instances
- https://www.roblox.com.ss/games/18439170565/Roblox-Untitled-Sword-Fights?privateServerLinkCode=44971076919986586143681178530162
- https://u.gy/Sreogk
- https://buzia.app/buzon/wps.portal
- https://www.webmail-orpin.vercel.app/
- https://www.roblox.ly/games/127888232241302/Anime-Pixel-Legends?privateServerLinkCode=21877825088140617590800882504389
- https://kavzari-mavluko-zermdoro.pages.dev/
- https://pemenangundianshopee89.blogspot.com/
- https://billing.detail-edqa9iu8nhqa8iw9d.74-163-88-173.cpanel.site/signin?reff=dbf8a291fd78

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.1 | https://scanned.page/deactivate?pricing=https%3A%2F%2Fonline-qr-generator.com%2Fplans-and-prices%3Freferral_key%3Dfb37c2c45e8236eca0742ad18a10b214%26from%3Ddeactivate&lang=fr |
| 7.4 | https://mastr.artworx.at/dk/ |
| 8.2 | https://ninanesrandfar.com/P1.html |
| 6.6 | https://dfghfdagghtgna.eu.cc/ |
| 7.2 | https://dfdhas3dasg3.eu.cc/ |
| 7.2 | https://dfdhas3dasg.eu.cc/ |
| 7.1 | https://sdvvfcda3234.eu.cc/ |
| 4.6 | https://mapcount.amicusindia.in/epkhtxq/qecsobm/xntaumh/zak/ |
| 7 | https://1wmdkd.life/uk/?gaid=&bnm_cid=dcl2f0r7mlec73dupra0&afp1=dcl2f0r7mlec73dupra0&skak=01a29caa-5e83-7af4-8d7a-600231d4edea&sub_id_10=01 |
| 6.3 | https://worewin.com/ |
| 7.2 | https://68-210-145-64.cprapid.com/pl/rewards.php |
| 5.1 | https://1wmdkd.life/uk/?gaid=&bnm_cid=dcl2f0r7mlec73dupra0&afp1=dcl2f0r7mlec73dupra0&skak=01a29caa-5e83-7af4-8d7a-600231d4edea&sub_id_10=01a29caa-5e83-7af4-8d7a-600231d4edea&p=p7rf&sub1=dcl2f0r7mlec73dupra0 |
| 7.9 | https://cart-registration-payment-4466147350.asarico21.com/ |
| 7.8 | https://cart-registration-payment-6002414878.asarico21.com/ |
| 7.8 | https://cart-registration-payment-5016648403.asarico21.com/ |
| 8.8 | https://secportal.cyou/ |
| 8.8 | https://admin.secportal.cyou/ |
| 7 | https://www.secportal.cyou/ |
| 6.6 | https://1eckps7a7h6x3ogy.s3.ap-northeast-1.amazonaws.com/dai-ichi-life.apk |
| 6 | https://ynyihexinyong.com |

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
- 1.13.79.149
- 1.13.92.219
- 1.14.43.237
- 1.14.97.49
- 1.15.135.116
- 1.15.245.10
- 1.162.235.56
- 1.179.247.18
- 1.187.164.8
- 1.2.252.192
- 1.20.178.157
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.226.84.248
- 1.234.172.80
- 1.234.53.65

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.121.220.64
- 1.14.3.170
- 1.183.225.6
- 1.192.129.106
- 1.193.56.150
- 1.208.108.242
- 1.213.214.233
- 1.221.65.174
- 1.223.11.69
- 1.24.16.103
- 1.24.16.107
- 1.24.16.117
- 1.24.16.119
- 1.24.16.127
- 1.24.16.130
- 1.24.16.131
- 1.24.16.138
- 1.24.16.142
- 1.24.16.143

## News (last ~36h, across outlets)
### The Hacker News
- [Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure](https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html)
- [Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html)
- [Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html)
- [Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html)
- [Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html)
- [New WA Sync Malware Steals WhatsApp Web Sessions, Browser Cookies, and Saved Passwords](https://thehackernews.com/2026/12/new-wa-sync-malware-steals-whatsapp-web.html)
- [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html)
- [Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code](https://thehackernews.com/2026/12/grafana-patches-critical-sql.html)
- [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html)
- [DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html)
- [548 Linux Kernel CVEs Land in One Day, Led by 14-Year-Old Local Kernel Memory Read Vulnerability](https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html)
- [Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach](https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html)
- [Why Helpdesk Verification Has to Work Both Ways](https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html)
- [Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html)
- [Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html)

### BleepingComputer
- [MongoDB warns of critical flaw enabling admin password resets](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/)
- [Casio says Yotpo breach exposed 1.35 million customer records](https://www.bleepingcomputer.com/news/security/casio-says-yotpo-breach-exposed-135-million-customer-records/)
- [Australian agencies pause online services over holidays to thwart hackers](https://www.bleepingcomputer.com/news/security/australian-agencies-pause-online-services-over-holidays-to-thwart-hackers/)
- [W3C resets all account passwords after hackers breach its systems](https://www.bleepingcomputer.com/news/security/w3c-resets-all-account-passwords-after-hackers-breach-its-systems/)
- [DigiCert, Barnes & Noble sites compromised to steal credit cards](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/)
- [InfraTrust warns of exploited network device flaws, AI-powered attacks](https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-network-device-flaws-ai-powered-attacks/)
- [Game marketplace itch.io discloses data breach affecting early users](https://www.bleepingcomputer.com/news/security/game-marketplace-itchio-discloses-data-breach-affecting-early-users/)
- [Financial services giant Voya discloses data breach affecting advisors](https://www.bleepingcomputer.com/news/security/voya-financial-discloses-data-breach-exposing-financial-advisors-info/)
- [ServiceNow warns of AI Platform zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)
- [Man pleads guilty to laundering crypto stolen in $190 million heist](https://www.bleepingcomputer.com/news/security/man-pleads-guilty-to-laundering-crypto-stolen-in-190-million-heist/)
- [Insurance giant Sompo warns of breach exposing 27.6 million records](https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Carnegie Mellon, Duke Face AI-Assisted Cyberattacks](https://www.darkreading.com/cyberattacks-data-breaches/carnegie-mellon-duke-ai-assisted-cyberattacks)
- ['SyncPress' Campaign Kicks Off WordPress Attackapalooza](https://www.darkreading.com/application-security/syncpress-campaign-wordpress-attackapalooza)
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)
- [Alleged ShinyHunters Members, BreachForums Founders Indicted](https://www.darkreading.com/cyberattacks-data-breaches/alleged-shinyhunters-hackers-breachforums-founders-indicted)

### SecurityWeek
- [Palo Alto Networks to Acquire Terra Security in Reported $500 Million Deal](https://www.securityweek.com/palo-alto-networks-to-acquire-terra-security-in-reported-500-million-deal/)
- [Open Source Projects Fix 21,000 Issues Reported by Anthropic’s AI Scanner](https://www.securityweek.com/open-source-projects-fix-21000-issues-reported-by-anthropics-ai-scanner/)
- [AI-Assisted Campaign Targets Aerospace and Defense Firms in US, Europe](https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/)
- [Vendor Breach Puts Up to 27.57 Million Sompo Records at Risk](https://www.securityweek.com/vendor-breach-puts-up-to-27-57-million-sompo-records-at-risk/)
- [CISA Calls for Urgent Patching of ServiceNow Flaw Exploited as Zero-Day](https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/)
- [Voya Financial Discloses Data Breach Impacting Thousands](https://www.securityweek.com/voya-financial-discloses-data-breach-impacting-thousands/)
- [Critical Trellix Vulnerabilities Linked to Zero-Day Attacks](https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks/)

### The Record
- [SpaceX confirms it imposed speed limit that cut off Ukrainian drones, two months after Musk pointed to Washington](https://therecord.media/spacex-confirms-it-imposed-ukraine-starlink-limits)
- [MoneyGram agrees to $5 million settlement after 2024 cyberattack](https://therecord.media/moneygram-new-york-state-5-million-settlement)
- [City of Omaha confirms ransomware attack as states declare cyber emergencies](https://therecord.media/omaha-cyberattack-ransomware-nebraska)
- [Fidelity becomes latest UK investment platform to report data breach](https://therecord.media/fidelity-uk-investment-platform-data-breach)
- [Suspected scam compound boss extradited to US from Japan](https://therecord.media/alleged-scam-compound-boss-su-yuanmiao-extradited-to-us)

### Infosecurity Magazine
- [Demon Cookies Kit Fakes Adobe Sign to Target Microsoft 365](https://www.infosecurity-magazine.com/news/demon-cookies-fake-adobe-sign/)
- [MOTT Botnet Targets Exposed Android Devices in 83 Countries](https://www.infosecurity-magazine.com/news/mott-botnet-android-phones-tv-boxes/)
- [CISA Sets Christmas Day Deadline For ServiceNow Zero-Day Fix](https://www.infosecurity-magazine.com/news/cisa-christmas-deadline-servicenow/)
- [Ivanti Takes ITSM Service Offline After ARTEX Attack](https://www.infosecurity-magazine.com/news/ivanti-takes-itsm-service-offline/)
- [Duke University and CMU Restrict Online Access After AI Attacks](https://www.infosecurity-magazine.com/news/duke-university-cmu-restrict/)

### CyberScoop
- [House leaders press financial industry on quantum-era encryption](https://cyberscoop.com/house-leaders-press-financial-industry-on-quantum-era-encryption/)
- [Palo Alto Networks to buy offensive AI security startup Terra Security](https://cyberscoop.com/palo-alto-networks-to-acquire-terra-security-agentic-offensive-ai/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [2026 Wrapped: Unit 42 Insights Edition](https://unit42.paloaltonetworks.com/2026-insights-wrapped/)
- [A Valid Signature in the Wrong Zone: DNSSEC Insights From ACM CCS 2026, DNS-OARC 47 and IETF 127](https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/)

### Microsoft Security Blog
- [Behind the prompts: What agentic attackers’ own conversations reveal](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)
- [Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/)
- [Defending against a critical JSON.parse vulnerability in Node.js](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [Wireshark's Process Metadata Capture, (Wed, Dec 23rd)](https://isc.sans.edu/diary/rss/33650)
- [ISC Stormcast For Wednesday, December 23rd, 2026 https://isc.sans.edu/podcastdetail/10230, (Wed, Dec 23rd)](https://isc.sans.edu/diary/rss/33652)

### Securelist (Kaspersky)
- [Detecting OS vulnerabilities: the problems we faced and how we solved them in Kaspersky VM](https://securelist.com/operation-system-vulnerability-management/122477/)
- [The signed checkpoint that told two different stories: the Verus-Ethereum incident](https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/)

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