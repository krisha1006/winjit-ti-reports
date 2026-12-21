# Winjit Daily TI Digest — 2026-12-21

_Auto-generated. Window: last ~24h. Fetched at 2026-12-21T10:16:52.717736+00:00Z_

**At a glance:** 0 new KEV · 129 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-155980 | 10.0 | 2.6% | A vulnerability was determined in TRENDnet TEW-921DAP 2.13B02/2.18B03. Affected is the function handle_request of the file /www/json/ezmesh_connect.lua. This manipulation of the argument dpp_info caus |
| CVE-2026-155981 | 10.0 | 2.8% | A vulnerability was identified in TRENDnet TEW-921DAP up to 2.13B02. Affected by this vulnerability is the function download_pic of the file /www/json/get_func.lua. Such manipulation of the argument u |
| CVE-2026-155983 | 10.0 | 1.3% | A weakness has been identified in TRENDnet TEW-921DAP up to 2.18B03. This affects the function cloud_user_list_add of the file /www/json/get_func.lua of the component JSON Dispatcher. Executing a mani |
| CVE-2026-155984 | 10.0 | 1.2% | A security vulnerability has been detected in TRENDnet TEW-921DAP 2.18B03. This vulnerability affects unknown code of the file /www/cgi/ssi. The manipulation leads to missing authentication. The attac |
| CVE-2026-155989 | 10.0 | 3.0% | A vulnerability was identified in Linksys MR6350 1.1.3.216612/1.1.3.216943. This impacts an unknown function of the file /usr/sbin/sct_server. The manipulation leads to os command injection. The attac |
| CVE-2026-155991 | 10.0 | 0.5% | A weakness has been identified in Linksys MR6350 up to 1.1.3.216943. Affected by this vulnerability is the function verify_linksys_header of the file /usr/sbin/fwcc of the component Firmware Update. T |
| CVE-2026-156190 | 10.0 | n/a | A vulnerability was determined in Symetrix Edge Audio DSP 1.26. This affects an unknown part of the component arc_mix_cgi. Executing a manipulation can lead to os command injection. The attack can be  |
| CVE-2026-156191 | 10.0 | n/a | A vulnerability was identified in Symetrix Edge Audio DSP 1.26. This vulnerability affects the function IsUserAuthenticated of the component arc_mix_cgi. The manipulation of the argument Instance lead |
| CVE-2026-156192 | 10.0 | n/a | A security flaw has been discovered in Symetrix Edge Audio DSP 1.26. This issue affects the function IsUserAuthenticated of the component arc_mix_cgi/arc_web_cgi/dialer_cgi. The manipulation results i |
| CVE-2026-156196 | 10.0 | n/a | A security vulnerability has been detected in TOTOLINK A720R 4.1.5cu.532_B20210610. The affected element is the function UploadCustomModule of the file /cgi-bin/cstecgi.cgi. Such manipulation of the a |
| CVE-2026-156211 | 10.0 | n/a | A vulnerability has been found in TOTOLINK X5000R 9.1.0cu.2350_B20230313/9.1.0cu.2415_B20250515. Affected by this vulnerability is an unknown functionality of the file /cgi-bin/cstecgi.cgi. Such manip |
| CVE-2026-156212 | 10.0 | n/a | A vulnerability was found in TOTOLINK A7100RU up to 7.4cu.2313_B20191024. Affected by this issue is the function setDiagnosisCfg of the file /cgi-bin/cstecgi.cgi. Performing a manipulation of the argu |
| CVE-2026-156226 | 10.0 | n/a | A flaw has been found in Netis NC63 3.0.0.3327. The affected element is the function FUN_00402f84 of the file netis.cgi. This manipulation causes stack-based buffer overflow. Remote exploitation of th |
| CVE-2026-156245 | 10.0 | n/a | A flaw has been found in TRENDnet TEW-921DAP 2.13B02/2.18B03. This affects an unknown part of the file /www/cgi/ssi of the component Action Dispatcher. This manipulation causes missing authentication. |
| CVE-2026-155969 | 9.9 | 3.1% | A vulnerability has been found in DrayTek Vigor2960 1.5.1.6. Affected is the function setSWMOption of the file /cgi-bin/mainfunction.cgi of the component Switch Management. Such manipulation of the ar |
| CVE-2026-155970 | 9.9 | 3.1% | A vulnerability was found in MitraStar GPT-2741GNAC ES_g8.10_110WVI0b47. Affected by this vulnerability is an unknown functionality of the file mhs_diagnose.cgi of the component minihttpd_root. Perfor |
| CVE-2026-155988 | 9.9 | 3.7% | A vulnerability was determined in Linksys MR6350 1.1.3.216612/1.1.3.216943. This affects an unknown function of the file /usr/sbin/offline-notifier.cron. Executing a manipulation can lead to os comman |
| CVE-2026-156197 | 9.9 | n/a | A vulnerability was detected in TOTOLINK N600R 4.3.0cu.7866_B20220506. The impacted element is the function setDiagnosisCfg of the component Validity_check. Performing a manipulation of the argument i |
| CVE-2026-156215 | 9.9 | n/a | A security flaw has been discovered in D-Link DIR-1260 up to 4.5.2. This issue affects the function action_ping/action_traceroute of the component anweb. The manipulation of the argument I/s results i |
| CVE-2026-156216 | 9.9 | n/a | A weakness has been identified in D-Link DAP-2310 1.00_o772. Impacted is the function ExeShell of the file /sbin/atp of the component Web Backend. This manipulation of the argument exeshell causes os  |
| CVE-2026-156218 | 9.9 | n/a | A vulnerability was detected in Linksys WRT320N 1.0.05.002. The impacted element is the function get_merge_ipaddr of the component httpd. Performing a manipulation results in stack-based buffer overfl |
| CVE-2026-108370 | 9.8 | 0.8% | IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote unauthenticated attacker to execute arbitrary code on the system due to the deserialization of untrusted data. |
| CVE-2026-127465 | 9.8 | 0.5% | Vulnerability in the OpenGrok product of Oracle Open Source Projects.   The supported version that is affected is 1.15.0. Easily exploitable vulnerability allows unauthenticated attacker with network  |
| CVE-2026-156125 | 9.8 | 1.0% | Grokability Snipe-IT before 8.8.1 contains an authentication bypass vulnerability in LoginController::loginViaRemoteUser that allows unauthenticated attackers to log in as any user by spoofing HTTP he |
| CVE-2026-91974 | 9.8 | 0.8% | xoa-updater before 0.53.0, the Xen Orchestra Appliance update service, lacks authentication on the /api/updater WebSocket endpoint because xo-server's setUpProxies() forwards WebSocket upgrades withou |
| CVE-2026-156232 | 9.8 | n/a | A weakness has been identified in TOTOLINK A3700R 6322. Affected by this issue is the function UploadCustomModule of the file /www/cgi-bin/cstecgi.cgi of the component Custom Module Upload. This manip |
| CVE-2026-156301 | 9.8 | n/a | HeadlessX before 2.2.0 contains a default credentials vulnerability where its Docker Compose stack exposes PostgreSQL and Redis on all interfaces with weak or no authentication. Unauthenticated networ |
| CVE-2026-156316 | 9.8 | n/a | Floci 1.5.10 before 2.7.0 contains an improper privilege management vulnerability in CodeBuild emulation that allows unauthenticated attackers to take over the Docker host. Attackers can set privilege |
| CVE-2026-156317 | 9.8 | n/a | Floci 1.5.8 before 2.7.0 contains an external control of file path vulnerability in Lambda hot-reload that allows unauthenticated attackers to access the Docker host filesystem. Attackers can call Cre |
| CVE-2026-156238 | 9.6 | n/a | A vulnerability was found in Linksys Velop LN1100 1.0.9.216616. The affected element is the function Ol_SetSmartConnectServer in the library libolympus_api.so of the component SmartConnect. The manipu |
| CVE-2026-156043 | 9.3 | 0.4% | AVideo before 29.11.0 contains a cross-site scripting vulnerability where socket-callback escaping sanitizers fail to handle arrays and double quotes. Unauthenticated attackers obtain anonymous socket |
| CVE-2026-156044 | 9.3 | 0.8% | AVideo before 29.11.0 contains a cross-site scripting vulnerability where anonymous socket clients relay forged socketLiveONCallback messages whose html reaches jQuery's element constructor. Attackers |
| CVE-2026-156112 | 9.3 | 0.4% | ToolJet before 4.0.6-LTS contains a server-side request forgery denylist bypass in validateUrlForSSRF that allows attackers to reach internal addresses using bracketed IPv6 literals. Data-source autho |
| CVE-2026-18088 | 9.3 | 0.5% | IBM Financial Transaction Manager (FTM) 4.0.6.0 - 4.0.6.0 iFix6, 4.0.7.0, 4.0.8.0, 4.0.9.0, 4.0.10.0, and 4.0.11.0 - 4.0.11.2 could allow a remote attacker to obtain sensitive information and perform  |
| CVE-2026-155966 | 9.1 | 3.4% | A security vulnerability has been detected in DrayTek Vigor2960 up to 1.5.1.6. The impacted element is the function set_ap_map_config of the file mainfunction.cgi. The manipulation of the argument map |
| CVE-2026-155967 | 9.1 | 3.4% | A vulnerability was detected in DrayTek Vigor2960 1.5.1.6. This affects the function delete_map_profile of the file mainfunction.cgi of the component AP Map Deletion Handler. The manipulation of the a |
| CVE-2026-155968 | 9.1 | 3.4% | A flaw has been found in DrayTek Vigor2960 1.5.1.6. This impacts the function delete_wlan_profile of the file mainfunction.cgi. This manipulation of the argument profile_number/previous_number causes  |
| CVE-2026-155990 | 9.1 | 3.7% | A security flaw has been discovered in Linksys MR6350 1.1.3.216943. Affected is the function BTRequestGetSmartConnectStatus of the component JNAP btsmartconnect. The manipulation of the argument pin r |
| CVE-2026-156015 | 9.1 | 0.6% | Wallos before 5.11.3 contains an information disclosure vulnerability that allows unauthenticated attackers to download the SQLite database stored at db/wallos.db inside the web root on Apache deploym |
| CVE-2026-156219 | 9.1 | n/a | A flaw has been found in Linksys WRT320N 1.0.05.002. This affects the function validate_forward_single of the file apply.cgi of the component Single Port Forwarding Validator. Executing a manipulation |
| CVE-2026-156239 | 9.1 | n/a | A vulnerability was determined in Linksys Velop LN1100 1.0.9.216616. The impacted element is the function BTRequestGetSmartConnectStatus of the file /etc/init.d/run_central.sh of the component JNAP Ac |
| CVE-2026-156240 | 9.1 | n/a | A vulnerability was identified in Linksys Velop LN1100 1.0.9.216616. This affects the function BTRequestStartSmartConnectClient of the file /etc/init.d/run_central.sh of the component JNAP Action Hand |
| CVE-2026-156241 | 9.1 | n/a | A security flaw has been discovered in Linksys Velop LN1100 1.0.9.216616. This impacts the function BTRequestGetSmartConnectStatus of the file /etc/init.d/run_central.sh of the component JNAP Action H |
| CVE-2026-107374 | 8.8 | 0.7% | IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote authenticated attacker to read and write arbitrary files due to improper limitation of a pathname to a restricted directory. |
| CVE-2026-127586 | 8.8 | 0.4% | Vulnerability in the Oracle OCI CLI product of Oracle Open Source Projects.   The supported version that is affected is 3.94.1. Easily exploitable vulnerability allows unauthenticated attacker with ne |
| CVE-2026-156004 | 8.8 | 0.9% | PinePods before 0.9.3 contains an improper authentication vulnerability in the OIDC login callback in rust-api/src/handlers/auth.rs that matches accounts by unverified email without checking email_ver |
| CVE-2026-156008 | 8.8 | 0.7% | Dolibarr ERP CRM through 24.0.4 contains a code injection vulnerability in the updatesource and updatecontent actions of htdocs/website/index.php that allows authenticated users to bypass PHP code che |
| CVE-2026-156016 | 8.8 | 0.8% | rConfig Core 8.0.0 before 8.3.6 contains a missing authorization vulnerability in the PATCH /api/settings/email/{id} endpoint that allows any authenticated user to change the SMTP server. Attackers ca |
| CVE-2026-156017 | 8.8 | 1.0% | rConfig Core 8.2.4 before 8.3.6 contains a CRLF injection vulnerability in the PUT /api/settings/timezone/{id} endpoint that lets any authenticated user write unvalidated values into the .env file. At |
| CVE-2026-156018 | 8.8 | 0.8% | rConfig Core 8.0.0 before 8.3.6 and Pro 8.0.0 before 8.5.1 contain a password reset poisoning vulnerability because ForgotPasswordController builds reset links from the Host header with TrustHosts dis |
| CVE-2026-156079 | 8.8 | 0.5% | SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML by embedding malicious stored calculation output in database footers. Attackers can distri |
| CVE-2026-156181 | 8.8 | 0.4% | BerriAI LiteLLM 1.87.0 before 1.108.25, 1.109.0 before 1.112.2, and 1.113.0.dev1 before 1.113.0rc2 contains a server-side request forgery vulnerability because the Gemini managed agents /v1beta/agents |
| CVE-2026-91975 | 8.8 | 0.5% | xoa-updater before 0.53.0 in Xen Orchestra Appliance uses the vm-data/system-account-xoa-password XenStore entry to set the xoa SSH password, leaving it in cleartext in XenStore, which is accessible o |
| CVE-2026-156310 | 8.8 | n/a | Hyvor Blogs before 2.0.32 contains a server-side template injection vulnerability that allows authenticated users with POSTS_WRITE scope to execute OS commands via the post code_head field. Attackers  |
| CVE-2026-156325 | 8.8 | n/a | Hashview through 0.8.2 contains an OS command injection vulnerability that allows authenticated non-administrative users to execute commands by injecting shell metacharacters into task mask, j_rule, o |
| CVE-2026-102575 | 8.7 | 0.4% | IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling File Gateway 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2 could allow a remote authenticated at |
| CVE-2026-156054 | 8.7 | 0.4% | WWBN AVideo before 29.11.0 contains a stored cross-site scripting vulnerability in the Live plugin restream-logs admin view that allows authenticated streamers to inject scripts via the unescaped logF |
| CVE-2026-156144 | 8.7 | 0.5% | Snipe-IT before 8.8.1 contains a CSS sanitizer bypass vulnerability in show_custom_css() that allows authenticated superusers to load external resources via unsanitized image-set() and image() functio |
| CVE-2026-85462 | 8.7 | 0.8% | A flaw was found in quay-operator. When the operator is installed in AllNamespaces mode, its permissions are elevated to a ClusterRole, granting excessive cluster-wide wildcard verbs on various resour |
| CVE-2026-156302 | 8.7 | n/a | Securo 0.15.0 before 0.19.0 contains a stored cross-site scripting vulnerability because _validate_file in attachment_service.py checks only extension and size, trusting uploader-supplied Content-Type |
| CVE-2026-156080 | 8.6 | 0.2% | SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML through number formatting text in database fields. Attackers can distribute crafted notebo |
| CVE-2026-85472 | 8.6 | 0.7% | A flaw was found in Quay. The proxy-cache client and repository mirror worker do not properly validate the WWW-Authenticate realm Uniform Resource Locator (URL) provided by an upstream registry. A rem |
| CVE-2026-156298 | 8.6 | n/a | Maxun 0.0.28 before 0.1.1 contains a missing authentication vulnerability in browser/server.ts that exposes an unauthenticated Playwright launchServer WebSocket endpoint through the /health and / rout |
| CVE-2026-156225 | 8.4 | n/a | A vulnerability was detected in Edimax BR-6208AC up to 1.03. Impacted is the function formPPPoESetup of the file /www/form/form_wan.cgi of the component PPPoE Configuration Handler. The manipulation o |
| CVE-2026-156020 | 8.3 | 0.6% | Birkly CMS before 0.0.3 contains an incorrect authorization vulnerability in the MCP cms_admin_action tool that lets read-only connections perform write and administrative actions. Attackers holding a |
| CVE-2026-156109 | 8.3 | 0.6% | OpenTofu before 1.12.13 and 1.13.0 before 1.13.11 does not enforce the configured bastion_host_key in its SSH communicator, because the bastion SSH client configuration is built with the target's host |
| CVE-2026-156038 | 8.2 | 0.6% | The TSMF dynamic virtual channel in the FreeRDP client before 3.34.0 has a use-after-free because tsmf_on_close stops only the stream matching callback->stream_id, then frees the channel callback whil |
| CVE-2026-118130 | 8.1 | 1.2% | The Gravity Forms plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 3.2.2 via the upload_tmp_file function. This is due to insufficient file extension v |
| CVE-2026-125930 | 8.1 | 0.5% | A flaw was found in the legacy v1 API of Red Hat Quay. A signed grant issued by the v1 API carries the full rights of the account named in it, regardless of the scope of the credential used to obtain  |
| CVE-2026-125931 | 8.1 | 0.5% | A flaw was found in Red Hat Quay. The OAuth application authorization endpoint does not compare the scope requested for a new token with the scopes of the credential used to authorize the application. |
| CVE-2026-156009 | 8.1 | 0.6% | Dolibarr ERP CRM through 24.0.4 contains a missing authorization vulnerability in htdocs/dav/fileserver.php that lets internal users access ECM documents without ECM permissions. Authenticated users l |
| CVE-2026-156094 | 8.1 | 0.5% | JupyterLab 3.0.0 before 4.6.7 and 4.7.0 pre-releases before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6, contain a cross-site scripting vulnerability because the placeholder text of the Contextu |
| CVE-2026-156098 | 8.1 | 0.5% | JupyterLab 4.0.0a25 before 4.6.7 and 4.7.0a0 before 4.7.0b3, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0b3, contain a cross-site scripting vulnerability because table of contents  |
| CVE-2026-156100 | 8.1 | 0.8% | The Settings Editor import in JupyterLab 4.4.0 before 4.6.7 and 4.7.0 pre-releases before 4.7.0rc0, and in Notebook 7.4.0 before 7.6.6, lists only section names, pre-ticks every section, and imports u |
| CVE-2026-156101 | 8.1 | 0.5% | JupyterLab 4.5.7 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, as bundled in Notebook 7, skips the "Run Command?" prompt for Markdown-cell command links once all code cells are trusted, which saving, clea |
| CVE-2026-156102 | 8.1 | 0.5% | JupyterLab 0.25.0 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0rc0, contain a cross-site scripting vulnerability because the Vega renderer  |
| CVE-2026-156103 | 8.1 | 0.8% | JupyterLab 0.24.0 before 4.6.7 and 4.7.0a0 before 4.7.0rc0, and Jupyter Notebook 7.0.0 before 7.6.6 and 7.7.0a0 before 7.7.0rc0, render saved update_display_data outputs as trusted although Jupyter Se |
| CVE-2026-156111 | 8.1 | 0.6% | http4k-format-fory from 6.58.0.0 before 6.65.0.0-ee contains an insecure deserialization vulnerability because its standardConfig() disables Fory class registration, allowing unauthenticated attackers |
| CVE-2026-156161 | 8.1 | 0.6% | Coder before 2.29.30, 2.30.0 before 2.34.22, 2.35.0 before 2.37.15, 2.38.0 before 2.38.11, and 2.39.0 before 2.39.5 contains a race condition in first-user setup, which checks the user count without a |
| CVE-2026-91976 | 8.1 | 0.6% | Xen Orchestra xo-server-auth-ldap before 0.10.14 contains an authentication bypass vulnerability that allows remote attackers to sign in as any LDAP user by passing a null password to session.signIn.  |
| CVE-2026-156092 | 8.0 | 0.8% | OpenRemote or-dashboard-builder before 1.35.1, as used in OpenRemote Manager, renders the dashboard screenPresets displayName through Lit's unsafeHTML without encoding, causing stored cross-site scrip |
| CVE-2026-156319 | 7.8 | n/a | Overwolf for Windows before 0.314.1.1 contains an insufficient verification of data authenticity vulnerability in the Overwolf Updater service running with SYSTEM privileges. Local non-administrator u |
| CVE-2026-156026 | 7.7 | 0.3% | Portabase before 1.38.0 contains an information disclosure vulnerability in createAgentAction that allows authenticated organization managers to obtain the instance-wide master encryption key embedded |
| CVE-2026-95681 | 7.7 | 0.3% | IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling File Gateway 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2 are vulnerable to server-side request |
| CVE-2026-156022 | 7.6 | 0.5% | Mission Control before 2.4.1 contains an authorization bypass vulnerability that allows operator-scoped agent API keys to read and modify other agents by omitting self-access checks. Attackers can ove |
| CVE-2026-156127 | 7.6 | 0.5% | Snipe-IT before 8.8.1 contains an unrestricted file upload vulnerability that allows authenticated users with asset-audit permission to bypass extension validation by submitting files through the lega |
| CVE-2026-156138 | 7.6 | 0.4% | Snipe-IT before 8.8.1 contains a race condition vulnerability in POST /api/v1/imports that allows authenticated users with import permission to overwrite other users' uploaded CSV files via colliding  |
| CVE-2026-85463 | 7.6 | 0.7% | A flaw was found in the quay-operator. A low-privileged user, by creating a QuayRegistry, can manipulate the operator to claim or contest a network route's hostname. This bypasses security mechanisms  |
| CVE-2026-108369 | 7.5 | 0.6% | IBM TRIRIGA Application Platform 5.0.0 through 5.0.10 could allow a remote attacker to obtain sensitive information due to improper authentication. |
| CVE-2026-127503 | 7.5 | 0.4% | Vulnerability in the OpenGrok product of Oracle Open Source Projects.  Supported versions that are affected are 1.3.9 - 1.14.19. Easily exploitable vulnerability allows unauthenticated attacker with n |
| CVE-2026-155971 | 7.5 | 0.7% | A vulnerability was determined in EIPStackGroup OpENer 2.1.0/2.2.0/2.2.1/2.3. Affected by this issue is the function CloseClass3ConnectionBasedOnSession/CloseSessionBySessionHandle/RemoveSocketTimerFr |
| CVE-2026-156006 | 7.5 | 0.6% | openGraphScraper through 6.14.1 contains an allocation of resources without limits vulnerability in requestAndResultsFormatter() in lib/request.ts that buffers entire fetched response bodies without s |
| CVE-2026-156024 | 7.5 | 0.6% | svgpath before 2.7.3 contains a regular expression denial of service vulnerability in the CMD_SPLIT_RE pattern of lib/transform_parse.js, reached through SvgPath.prototype.transform(). Attackers can s |
| CVE-2026-156059 | 7.5 | 0.5% | Parse Server from 9.12.0-alpha.9 before 9.12.0-alpha.10 contains an inefficient algorithmic complexity flaw in query condition processing, which records every searched object and array and becomes ver |
| CVE-2026-156062 | 7.5 | 0.8% | Craft CMS from 5.0.0 before 5.12.0 contains an improper authorization vulnerability that allows unauthenticated attackers to modify inactive user accounts by submitting public registration requests wi |
| CVE-2026-156091 | 7.5 | 0.4% | Grav API plugin before 1.1.31 contains a privilege escalation vulnerability that allows non-super-admin user managers to read pending invitation acceptance tokens via GET /api/v1/invitations. Attacker |
| CVE-2026-156171 | 7.5 | 0.5% | Wasmtime before 36.0.24, 37.0.0 before 48.0.11, 49.0.0 before 50.0.4, and 51.0.0 before 51.0.1 has a fuel accounting flaw where Cranelift's loop-invariant code motion hoists expensive computation out  |
| CVE-2026-156175 | 7.5 | 0.4% | Wasmtime before 36.0.24, 37.0.0 before 48.0.11, 49.0.0 before 50.0.4, and 51.0.0 before 51.0.1 lacks Spectre bounds-check guards for the bulk memory operations memory.copy and memory.fill when explici |
| CVE-2026-85461 | 7.5 | 0.9% | A flaw was found in quay-builder where a registration JSON Web Token (JWT), used for authenticating the builder, is logged at an informational level during startup. This sensitive token is printed ver |
| CVE-2026-156142 | 7.5 | n/a | Laminar before 0.3.5 contains an incorrect authorization vulnerability that allows unauthenticated attackers to run client-supplied SQL fragments through the public shared evaluation endpoints. Attack |
| CVE-2026-156183 | 7.5 | n/a | pypdf through 7.4.2 contains an allocation without limits vulnerability that allows attackers to exhaust memory by caching decoded object streams, /ToUnicode CMaps and Type1 font programs in decoded_s |
| CVE-2026-156184 | 7.5 | n/a | Unstract before 0.207.0 uses a default INTERNAL_SERVICE_API_KEY that allows unauthenticated attackers to bypass authentication on internal API paths. Attackers can send the default bearer token with a |
| CVE-2026-156189 | 7.5 | n/a | ComfyUI-Manager 2.48.1 before 3.43.2 and 4.0 before 4.4.2 contains a missing authentication vulnerability in share_3rdparty.py routes that return saved sharing credentials. Unauthenticated attackers r |
| CVE-2026-156193 | 7.5 | n/a | A weakness has been identified in Symetrix Edge Audio DSP 1.79. Impacted is the function IsUserAuthenticated of the component dialer_cgi. This manipulation of the argument File causes out-of-bounds wr |
| CVE-2026-156203 | 7.5 | n/a | A flaw has been found in jorisvink kore up to 4.3.0. The affected element is the function worker_unlock of the file src/worker.c of the component Worker Process Management. This manipulation causes nu |
| CVE-2026-156244 | 7.5 | n/a | A vulnerability was detected in TRENDnet TEW-921DAP 2.18B03. Affected by this issue is some unknown functionality of the file /www/cgi/ssi. The manipulation of the argument action results in missing a |
| CVE-2026-156309 | 7.5 | n/a | OPC UA .NET Standard Stack before 1.5.378.210 contains an allocation of resources without limits vulnerability in SessionManager.CreateSessionAsync that allows unauthenticated attackers to exhaust the |
| CVE-2026-156320 | 7.5 | n/a | Portkey AI Gateway 1.8.3 through 1.15.2 contains a missing authentication vulnerability that allows unauthenticated attackers to access the /log/stream server-sent events route in default mode. Attack |
| CVE-2026-125929 | 7.3 | 0.5% | A flaw was found in the upstream proxy of Red Hat Quay. When proxy cache is enabled, the proxy forwards the browsing user's cookies, including the session cookie, to the upstream configured by an orga |
| CVE-2026-125962 | 7.3 | 0.5% | A flaw was found in the OAuth consent page of Red Hat Quay. Application names are rendered into a page that bootstraps AngularJS without being marked non-bindable, so a crafted application name is eva |
| CVE-2026-155963 | 7.3 | 0.4% | A vulnerability was identified in DataLinkDC dinky up to 1.2.5. This issue affects the function onOpen of the file SqlGateway.java of the component WebSocket Endpoint. Such manipulation of the argumen |
| CVE-2026-155979 | 7.3 | 0.4% | A vulnerability was found in open-hand hzero up to 1.5.6. This impacts the function renderView of the file hzero-service/hzero-oauth/src/main/java/org/hzero/oauth/domain/service/impl/OauthPageServiceI |
| CVE-2026-155982 | 7.3 | 0.4% | A security flaw has been discovered in TRENDnet TEW-921DAP 2.13B02/2.18B03. Affected by this issue is the function do_putquerystring_env of the file /www/cgi/ssi of the component ICP. Performing a man |
| CVE-2026-155985 | 7.3 | 0.4% | A vulnerability was detected in Siping Jiuzhou Yitong Technology CmsEasy 7.7.7/7.7.8.0. This issue affects the function listscreening_action of the file lib/default/archive_act.php of the component Ar |
| CVE-2026-155992 | 7.3 | 0.5% | A security vulnerability has been detected in Linksys MR6350 1.1.3.216943. Affected by this issue is some unknown functionality of the file usr/sbin/smcdb_auth of the component Credential Registration |
| CVE-2026-155993 | 7.3 | 1.9% | A vulnerability was detected in ExpressLRS ExpressLRS-Configurator up to 1.8.3. This affects the function build of the file src/api/src/library/Platformio/index.ts of the component API Server. Perform |
| CVE-2026-155996 | 7.3 | n/a | A vulnerability was found in ExpressLRS ExpressLRS-Configurator 1.8.3. Impacted is the function connectToSerialDevice of the file src/api/src/graphql/resolvers/SerialMonitor.resolver.ts of the compone |
| CVE-2026-156221 | 7.3 | n/a | A vulnerability was found in code-projects Shoes Store In PHP 1.0. Affected is the function getInfoById of the file storeClass.php. The manipulation of the argument storeId results in sql injection. T |
| CVE-2026-156222 | 7.3 | n/a | A security flaw has been discovered in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. This affects the function check_booking_contact of the |
| CVE-2026-156223 | 7.3 | n/a | A weakness has been identified in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. This vulnerability affects the function add_menu_items of t |
| CVE-2026-156235 | 7.3 | n/a | A flaw has been found in Seiko Epson L6490 up to 20261121. This issue affects some unknown processing of the component Web Config. Executing a manipulation can lead to use of default credentials. The  |
| CVE-2026-156242 | 7.3 | n/a | A weakness has been identified in GPAC up to 26.07.0. Affected is the function gf_m2ts_decode_ait of the file media_tools/ait.c of the component AIT Parser. Executing a manipulation can lead to out-of |
| CVE-2026-105462 | 7.2 | 0.3% | IBM Sterling File Gateway 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2, and IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.2_1 and 6.2.2.0 through 6.2.2.2 are vulnerable to persistent cros |
| CVE-2026-156010 | 7.2 | 0.5% | Daptin before 0.13.76 contains an SQL injection vulnerability in the world remove_column action that allows administrative attackers to execute arbitrary SQL by supplying unvalidated identifiers. Atta |
| CVE-2026-156025 | 7.2 | 0.6% | Portabase 1.33.0 before 1.38.0 contains a privilege escalation vulnerability in the enforceRoleHierarchy() guard that checks only the top-level role while persisting data.role. Authenticated administr |
| CVE-2026-125928 | 7.1 | 0.6% | A flaw was found in the legacy v1 API of Red Hat Quay. Image identifiers supplied in a request body are resolved to a manifest without checking that the manifest belongs to the repository named in the |
| CVE-2026-156078 | 7.1 | 0.3% | SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject HTML by embedding malicious date display values in database rollups. Attackers can distribute c |
| CVE-2026-85470 | 7.1 | 0.3% | A flaw was found in quay/quay-builder-qemu. The entrypoint script incorrectly enables shell xtrace (`set -x`), which causes sensitive user data, including SSH keys and registry pull secrets, to be wri |
| CVE-2026-156291 | 7.1 | n/a | Webclaw 0.4.0 before 0.7.4 contains a permissive cross-origin policy vulnerability in webclaw-server that allows any origin to access its local API in open mode without validating Origin or Host heade |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-xrhv-qwpm-j95v | CVE-2026-95681 | high | IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling... |
| GHSA-qg67-c8g5-wr97 | CVE-2026-95677 | medium | IBM Sterling B2B Integrator 6.2.1.0 through 6.2.1.3 and 6.2.2.0 through 6.2.2.2, and IBM Sterling... |
| GHSA-prxw-743v-94fc | CVE-2026-92292 | unknown | Net::SSLeay::Handle versions before 2.00 for Perl allow CRLF injection into the proxy CONNECT... |
| GHSA-5rx4-wwhv-fvfm | CVE-2026-91978 | medium | FreeRDP 3.0.0 before 3.34.0 contains a heap-based buffer overflow in freerdp_dsp_encode_ima_adpcm... |
| GHSA-c3jq-r96h-x75m | CVE-2026-85470 | high | A flaw was found in quay/quay-builder-qemu. The entrypoint script incorrectly enables shell... |
| GHSA-x8p2-hqvx-vp9g | CVE-2026-91977 | high | ZeroClaw through 0.9.0 contains a path traversal vulnerability in the shell tool's path check ... |
| GHSA-rqqc-2x3p-fqf4 | CVE-2026-91976 | critical | Xen Orchestra xo-server-auth-ldap before 0.10.14 contains an authentication bypass vulnerability... |
| GHSA-jvhx-8xxf-pvwr | CVE-2026-85463 | high | A flaw was found in the quay-operator. A low-privileged user, by creating a QuayRegistry, can... |
| GHSA-f9x9-w8v7-jr5c | CVE-2026-91975 | high | xoa-updater before 0.53.0 in Xen Orchestra Appliance uses the vm-data/system-account-xoa-password... |
| GHSA-hqmr-rcjq-4qh3 | CVE-2026-85472 | high | A flaw was found in Quay. The proxy-cache client and repository mirror worker do not properly... |
| GHSA-53gp-qxj6-7cvg | CVE-2026-85462 | high | A flaw was found in quay-operator. When the operator is installed in AllNamespaces mode, its... |
| GHSA-xqg6-r8ph-6gj7 | CVE-2026-85461 | high | A flaw was found in quay-builder where a registration JSON Web Token (JWT), used for... |
| GHSA-7qfq-hcwq-pmcj | CVE-2026-91974 | critical | xoa-updater before 0.53.0, the Xen Orchestra Appliance update service, lacks authentication on... |
| GHSA-pmqr-cr6g-xmmc | CVE-2026-21216 | medium | Improper input validation in Samsung Wallet prior to version 6.1.16 allows local attackers to... |
| GHSA-7mw7-xr94-9ghp | CVE-2026-21217 | medium | Improper access control in Samsung Email prior to version 6.2.16.5 allows local attackers to... |
| GHSA-2wqc-wfp8-vcm7 | CVE-2026-21215 | medium | Improper export of android application components in Reminder prior to version 12.5.06.1 in... |
| GHSA-25cj-j76c-9878 | CVE-2026-21206 | medium | Improper access control in KnoxSpace prior to version 3.3.0.5 allows local privileged attackers... |
| GHSA-73h8-xchj-ccw6 | CVE-2026-21204 | high | Improper privilege management in Bootloader prior to SMR Dec-2026 Release 1 allows physical... |
| GHSA-87w7-m568-rxj9 | CVE-2026-21210 | medium | Improper access control in Auth Framework prior to version 5.2.10 allows local attackers to... |
| GHSA-64qf-88pw-j682 | CVE-2026-21209 | medium | Improper authorization in Bixby prior to Chinese version 4.1.20 allows physical attackers to... |
| GHSA-p2g4-p4r9-cwr6 | CVE-2026-21208 | medium | Improper privilege management in Samsung Email prior to version 6.2.16.5 allows remote attackers... |
| GHSA-fv33-h4p3-9936 | CVE-2026-21211 | medium | Improper authorization in Galaxy Buds Manager prior to version 9.0.00.2704 allows local attackers... |
| GHSA-5446-728m-mv4m | CVE-2026-21214 | medium | Improper authorization in KnoxPluginUEM prior to version 1.5.74 allows local attackers to modify... |
| GHSA-r8fg-m8h2-9f42 | CVE-2026-21213 | medium | Improper export of android application components in Samsung Cloud prior to version 5.7.09.5... |
| GHSA-9rhp-g6g4-vj58 | CVE-2026-21203 | medium | Improper input validation in Settings prior to SMR Dec-2026 Release 1 allows local privileged... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| MDCARE Vision Infonet | Spirals | US | 2026-12-21T01:12:14.187777+00:00 |
| Company #424 | N0n | US | 2026-12-21T01:08:45.236415+00:00 |
| Company #423 | N0n | US | 2026-12-21T01:08:09.206766+00:00 |
| Company #422 | N0n | VN | 2026-12-21T01:07:33.175842+00:00 |
| Company #421 | N0n | ZA | 2026-12-21T01:06:44.624744+00:00 |
| Company #420 | N0n | BR | 2026-12-21T01:06:08.220300+00:00 |
| Company #419 | N0n | BE | 2026-12-21T01:05:32.130251+00:00 |
| Company #418 | N0n | DE | 2026-12-21T01:04:51.293363+00:00 |
| Company #417 | N0n | AR | 2026-12-21T01:04:13.189193+00:00 |
| Company #416 | N0n | US | 2026-12-21T01:03:19.311496+00:00 |
| Company #415 | N0n | US | 2026-12-21T01:02:42.144453+00:00 |
| Company #414 | N0n | US | 2026-12-21T01:01:26.895615+00:00 |
| Company #413 | N0n | US | 2026-12-21T01:00:42.828527+00:00 |
| Company #412 | N0n | US | 2026-12-21T00:59:29.862231+00:00 |
| Company #411 | N0n | US | 2026-12-21T00:58:47.430598+00:00 |
| Company #410 | N0n | US | 2026-12-21T00:58:03.282624+00:00 |
| Company #409 | N0n | US | 2026-12-21T00:57:23.406859+00:00 |
| Company #408 | N0n | US | 2026-12-21T00:56:44.553404+00:00 |
| Company #407 | N0n | US | 2026-12-21T00:56:08.125389+00:00 |
| Company #406 | N0n | US | 2026-12-21T00:55:31.389260+00:00 |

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
| 35.210.93.49 | 9 |
| 66.132.172.140 | 9 |
| 66.132.172.186 | 9 |
| 85.217.140.36 | 9 |
| 85.217.149.36 | 9 |
| 85.217.149.61 | 9 |
| 125.134.167.124 | 9 |
| 151.243.11.39 | 9 |
| 151.243.11.40 | 9 |
| 193.47.62.149 | 9 |
| 193.47.62.152 | 9 |
| 193.47.62.153 | 9 |
| 14.55.199.214 | 8 |
| 31.14.32.4 | 8 |
| 35.206.140.186 | 8 |
| 35.206.143.91 | 8 |
| 35.206.163.251 | 8 |
| 35.210.63.11 | 8 |
| 35.210.71.149 | 8 |
| 35.210.99.13 | 8 |

### OpenPhish (live phishing URLs)
- https://www.roblox.com.ss/users/7052906203/profile
- https://support-wallet-ledger-live-login-cd-five.vercel.app/ledger%20form/index.html
- https://tetes-air.pages.dev/product-reviews/B0DG4WZZPV/ref=acr_dp_hist_5?ie=UTF8&filterByStar=five_star&reviewerType=all_reviews/
- https://tetes-air.pages.dev/dp/B0CP31QS6R?ref=MarsFS_KINDLE_rs/
- https://tetes-air.pages.dev/dp/B085Q2ZF1X?ref=MarsFS_eero_ccc/
- https://1561airway.com/~aplceukc
- https://from.bride-whatsapp.com.cn/
- https://www.roblox.com.ss/users/5169171171/profile
- https://srv133457.seohost.com.pl/net/app/
- https://s.team-kf.cc/p/sst-cgj/hweqtsbl
- http://bet365361.vip/
- https://suivienlignech.info/lkco2e6xj9
- http://du4gsgbfjyzpa.cloudfront.net/
- http://url4084.muncha.com/ls/click?upn=u001.kU0tSZc1CWFpvSz3XQgXTyVvfHDBYdg0tfISzOe2JhI-2F1CLNw6-2BSdDBS2mEhg4VU-VtB_qCGpc9Zk9Yvb0x6Swq3ez84EHCm94kdzS4-2FQQOkKtEDfK7dhx6uFDj0MIGbRXsKRBZ15iuyHoOpz00zpvR4ploIakLeyTIl5fJOwYzyZW0d8SOpthrLcE-2BwFhdAaumNzwRmKXBTss-2FeJLS0FB5FOzAQM3Auqr3kPzUtCFAYRcURcBChEaaUrEsobzeZG3sUvWhgkT-2BrAXpYEfAEw1Q3AJA-3D-3D
- http://xfinity-signin-page-102500.weeblysite.com/
- http://www.pasffg.weebly.com/
- https://www.register-facebook.blogspot.com/
- https://www.roblox.com.pt/users/666301220246/profile
- http://new-web-netcoins.square.site/
- https://www.i-instagram.pl/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.4 | http://mail.verification-amaz0n-u8aw2.162-222-205-219.cpanel.site/ |
| 7.2 | https://letschange.ru-exchange.cfd/ |
| 6.8 | https://tikok.cfd/ |
| 5.6 | https://dronespray.cl/ |
| 6.5 | https://siefoong.com/wp-content/con/roundcube/ |
| 7.7 | https://pl.japantrk.com/web/login |
| 8.1 | https://investclub.otiohuli.com.br/wp-content/uploads/2026/04/pages/home/cdn/ |
| 7 | https://app.wap-bianance.cn/ |
| 7 | https://ferma1.top/ |
| 7.8 | https://sagawa-expaqpus.club/ |
| 7.8 | https://sagawa-expxkbcj.club/ |
| 7.8 | https://sagawa-expf2far.club/ |
| 7.8 | https://allegrolokalnie.dk-offert345676.sbs/ |
| 7.8 | https://sagawa-expawy99.club/ |
| 7.8 | https://sagawa-exp1jj7m.club/ |
| 8.1 | https://allegro.kategoria-43556.cfd/yanosik-gtr-s-clusive-urzadzenie/mtj7ny53d4dk |
| 7.8 | https://sagawa-expe9jbh.club/ |
| 7.8 | https://sagawa-exp8whpr.club/ |
| 6 | https://allegrolokalnie.pl20122026.shop/ |
| 7 | http://allegrolokalnie.giant-karma.sbs/y7oxyr72oadd |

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
- 1.1.183.70
- 1.1.220.166
- 1.10.146.23
- 1.117.221.10
- 1.12.55.80
- 1.13.79.149
- 1.13.92.219
- 1.14.180.89
- 1.14.43.237
- 1.14.60.125
- 1.162.235.56
- 1.165.67.107
- 1.179.185.170
- 1.179.247.18
- 1.187.169.22
- 1.20.178.157
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.13.79.252
- 1.14.3.170
- 1.189.115.127
- 1.192.129.106
- 1.193.63.41
- 1.199.73.34
- 1.208.108.242
- 1.213.214.233
- 1.220.119.115
- 1.221.65.174
- 1.233.158.9
- 1.24.16.10
- 1.24.16.109
- 1.24.16.111
- 1.24.16.113
- 1.24.16.114
- 1.24.16.123
- 1.24.16.124
- 1.24.16.129

## News (last ~36h, across outlets)
### The Hacker News
- [FBI Exposes North Korea-Linked Fake Blockchain Firm Linked to $6.3 Billion Binance Heist](https://thehackernews.com/2026/12/fbi-exposes-north-korea-linked-fake.html)

### BleepingComputer
- [Critical Keycloak flaw reportedly exploited to hijack accounts](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts/)
- [Hacker sentenced for Russian-backed attacks on U.S. energy sector](https://www.bleepingcomputer.com/news/security/hacker-sentenced-for-russian-backed-attacks-on-us-energy-sector/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
_No new items / feed unavailable this run._

### SecurityWeek
- [Guitar Center Data Breach Hits Nearly 4.4 Million People](https://www.securityweek.com/guitar-center-data-breach-hits-nearly-4-4-million-people/)
- [Congress Rushes to Tighten AI Export Controls in Aftermath of Nvidia Investigations](https://www.securityweek.com/congress-rushes-to-tighten-ai-export-controls-in-aftermath-of-nvidia-investigations/)
- [Konami Data Breach May Affect 2.2 Million Records](https://www.securityweek.com/konami-data-breach-may-affect-2-2-million-records/)
- [Mitel Details Eight Exploited MiCollab Flaws as CISA Sounds Alarm](https://www.securityweek.com/mitel-details-eight-exploited-micollab-flaws-as-cisa-sounds-alarm/)

### The Record
- [Senate approves FISA renewal, sending it to Trump](https://therecord.media/senate-approves-fisa-renewal-sending-it-to-trump)
- [Cyber czar nominee in jeopardy as lawmakers adjourn for the year](https://therecord.media/cyber-czar-nominee-in-jeopardy-as-congress-adjourns)

### Infosecurity Magazine
- [Japanese Gaming Giant Konami Reveals Theft of Over Eight Million Records](https://www.infosecurity-magazine.com/news/japanese-game-konami-theft-eight/)
- [ICO Warns of Record Year for Cyber-Related Data Breaches](https://www.infosecurity-magazine.com/news/ico-record-year-cyberrelated-data/)
- [VulnCheck Flags Sharp Rise in Exploited Bugs, Exceeding CISA Figures](https://www.infosecurity-magazine.com/news/vulncheck-rise-kev-cve-2026-cisa/)

### CyberScoop
- [Senate GOP signals Davies’ nomination for national cyber director is dead](https://cyberscoop.com/senate-adjourns-without-vote-kirsten-davies-national-cyber-director/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Monday, December 21st, 2026 https://isc.sans.edu/podcastdetail/10226, (Mon, Dec 21st)](https://isc.sans.edu/diary/rss/33642)

### Securelist (Kaspersky)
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