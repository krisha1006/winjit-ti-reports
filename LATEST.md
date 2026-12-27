# Winjit Daily TI Digest — 2026-12-27

_Auto-generated. Window: last ~24h. Fetched at 2026-12-27T09:57:50.279340+00:00Z_

**At a glance:** 0 new KEV · 89 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-160131 | 9.8 | 2.3% | @smenikdov/libreoffice-convert before 1.0.6 contains an OS command injection vulnerability in convertWordFiles() that allows attackers to execute commands via unquoted outputDir and weakly validated e |
| CVE-2026-160191 | 9.8 | n/a | Use of hard-coded cryptographic key vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02. |
| CVE-2026-160205 | 9.8 | n/a | dots.ocr through commit 36d7248 contains a code injection vulnerability in demo/demo_gradio_batch.py that allows unauthenticated attackers to run Python via the advanced script panel passed to exec(). |
| CVE-2026-160222 | 9.8 | n/a | Kotori through 0.29.1 contains an eval injection vulnerability in get_timedelta() that allows unauthenticated attackers to execute Python by supplying non-date from or to query parameters. Attackers c |
| CVE-2026-160227 | 9.8 | n/a | PGYER CodeFever before commit 21078db contains an improper restriction of excessive authentication attempts vulnerability in the resetPassword() action of application/controllers/user.php. Unauthentic |
| CVE-2026-160235 | 9.8 | n/a | Ycode 1.8.0 before 1.43.0 contains an authentication bypass vulnerability in verifyApiAuth() in proxy.ts that fails open when getSupabaseEnvConfig() returns null. Unauthenticated attackers can call pr |
| CVE-2026-160415 | 9.8 | n/a | Volumio before 4.264 contains an OS command injection vulnerability that allows unauthenticated attackers to invoke plugin methods through the Socket.IO callMethod event handler. Attackers reaching po |
| CVE-2026-160190 | 9.4 | n/a | Missing authentication for critical function vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02. |
| CVE-2026-160086 | 9.1 | 0.8% | authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in the proxy outpost's nginx forward-auth handler that lets requests skip session checks. Unauthe |
| CVE-2026-160090 | 9.1 | 0.7% | OCO-Server before 1.3.0 contains an incorrect authorization vulnerability in CoreLogic::createDeploymentRule() and editDeploymentRule() that checks only group write permission, not per-computer deploy |
| CVE-2026-160189 | 9.1 | n/a | Improper verification of cryptographic signature vulnerability in PruvaSoft Apinizer API GW allows Authentication Bypass.

This issue affects Apinizer API GW: before 2027.01.02. |
| CVE-2026-160414 | 9.1 | n/a | OpenSign through 3.3.3 contains an authentication bypass vulnerability that allows unauthenticated attackers to log in as contacts by using the contact's email address as both username and password. A |
| CVE-2026-160117 | 8.8 | 0.4% | Cloud Commander 19.20.2 before 19.23.2 contains a path traversal vulnerability in onPUT() of server/rest/index.js because the names array is not validated for parent segments. Authenticated attackers  |
| CVE-2026-160127 | 8.8 | 0.5% | wvp-GB28181-pro through v2.7.4-20260107 contains a missing authorization vulnerability in UserApiKeyController that allows authenticated non-administrators to mint or read API keys. Attackers can call |
| CVE-2026-160203 | 8.8 | n/a | The Indie Stone Project Zomboid before Build 42.23 contains a path traversal vulnerability in ServerSettings.saveSpawnPointsFile that allows malicious Lua mods to write files outside the server settin |
| CVE-2026-160206 | 8.8 | n/a | Kener 4.0.23 before 4.3.2 contains an incorrect authorization vulnerability that allows users with users.write permission to change any user's password or roles via the manualUpdate dashboard API acti |
| CVE-2026-160239 | 8.8 | n/a | rustguac 0.2.0 before 1.15.5 contains a privilege escalation vulnerability in the create_my_token handler that lets capped API token holders bypass max_role limits. Attackers can omit max_role and exp |
| CVE-2026-160087 | 8.7 | 0.8% | authentik before 2026.5.9 and 2026.8.0 before 2026.8.7 contains an authentication bypass vulnerability in OAuth2 federated JWT handling that matches users only by username. Attackers who get a federat |
| CVE-2026-160207 | 8.5 | n/a | Jarvis Registry asc0.3.0 before asc0.6.0 contains a path traversal vulnerability in http_json_proxy() that appends unnormalised http_json_path values to agent base URLs. Authenticated users with a2a-p |
| CVE-2026-160085 | 8.3 | 0.3% | Portainer 2.18.4 before 2.45.5 and 3.0.0 before 3.2.0 contains a missing authorization vulnerability in the container recreate handler that skips container resource control checks. Authenticated non-a |
| CVE-2026-160333 | 8.3 | n/a | Dozzle before 11.6.0 contains a cross-site request forgery vulnerability that allows remote attackers to create webhook dispatchers and notification rules by sending text/plain no-cors POSTs. Attacker |
| CVE-2026-160412 | 8.3 | n/a | Kan before 0.9.0 contains an authorization bypass vulnerability that allows workspace members to hijack other memberships by supplying a memberPublicId in an invite magic-link callbackURL. Attackers c |
| CVE-2026-160231 | 8.2 | n/a | Ryot 7.4.0 before 10.7.1 contains an incorrect authorization vulnerability that treats public profile and shared access link sessions as the account owner's session. Attackers can query userIntegratio |
| CVE-2026-160237 | 8.2 | n/a | PwnDrop through 1.0.1 contains a missing authorization vulnerability in Server.ServeHTTP() that routes requests with a Translate: f header or WebDAV User-Agent to the WebDAV handler without the secret |
| CVE-2026-160445 | 8.2 | n/a | Mouthful 1.1.1 through 1.2.0 contains an authentication bypass vulnerability in Router.Login() that ignores the disablePasswordLogin setting on OAuth-only instances. Unauthenticated attackers can send |
| CVE-2026-160088 | 8.1 | 0.7% | Teable before 2026-11-26T23-38-15Z.4093 contains an improper authentication vulnerability in AppleStrategy.readProfile() that trusts the unsigned user email field in the Apple callback. Unauthenticate |
| CVE-2026-160098 | 8.1 | 0.3% | FastSchema before 0.15.2 contains an incorrect authorization vulnerability in AuthService.GetPermission() that returns the first matching role permission in database order instead of the most specific |
| CVE-2026-160101 | 8.1 | 0.4% | Komodo before 2.4.0 contains a path traversal vulnerability in write_sync_file_contents_on_host() that allows authenticated users to write files outside the sync directory. Users with Write permission |
| CVE-2026-160105 | 8.1 | 0.3% | Waline @waline/vercel before 1.43.7 contains a host header poisoning vulnerability in requestPasswordReset() that allows unauthenticated attackers to redirect password reset links by supplying a malic |
| CVE-2026-160413 | 8.1 | n/a | Spug 4.0.0 through 4.1.2 contains a path traversal vulnerability in handle_data_upload() that allows authenticated users to write files outside TRANSFER_DIR. Attackers holding only the pipeline.pipeli |
| CVE-2026-160204 | 7.8 | n/a | Muse Group MuseHub for Windows before 3.4.0 (2335) contains a local privilege escalation vulnerability in MuseHubUpdaterService via an unauthenticated named pipe. Low-privileged attackers can send Upd |
| CVE-2026-160221 | 7.8 | n/a | mdfreader through 4.8.1 contains a code injection vulnerability that allows attackers to execute Python by embedding malicious conversion formulas in MDF files. Formula text in crafted MDF3 or MDF4 fi |
| CVE-2026-160224 | 7.8 | n/a | AeroSandbox before 4.3.0 contains a deserialization of untrusted data vulnerability in load() in aerosandbox/common.py that passes .asb files to dill.load() without checks. Attackers can supply a craf |
| CVE-2026-160225 | 7.8 | n/a | NDlib 6.0.0 through 6.0.1 contains a code injection vulnerability in _safe_eval() that allows attackers to escape an emptied __builtins__ sandbox via attribute traversal. Attackers can supply crafted  |
| CVE-2026-160226 | 7.8 | n/a | pyOpenRiverCam through 0.9.10 contains an eval injection vulnerability in the ORCBase xarray accessor in pyorc/api/orcbase.py that passes the camera_shape dataset attribute to eval() with full builtin |
| CVE-2026-160106 | 7.7 | 0.2% | OpenStatus before commit d847ea6 contains a server-side request forgery vulnerability in the HTTP monitor checker because assertSafeUrl() never resolves DNS or checks redirect targets. Authenticated u |
| CVE-2026-160219 | 7.7 | n/a | ScadaBR through 1.2.0 contains a server-side request forgery vulnerability that allows any authenticated user to make the server issue HTTP GET requests by supplying a url to testHttpRetrieverValuePar |
| CVE-2026-160390 | 7.7 | n/a | APITable before 1.14.0-beta.1 contains a server-side request forgery vulnerability in the automation 'Send web request' action that passes user-supplied URLs to fetch() without host validation. Authen |
| CVE-2026-160449 | 7.7 | n/a | Portabase 1.38.0 before 1.39.3 contains an incorrect authorization vulnerability in restoreKeyFor() that allows organization managers to obtain the instance master key by restoring legacy encrypted ba |
| CVE-2026-160083 | 7.5 | 0.2% | Moyasar Payments before 8.4.4 contains a payment verification bypass in handle_callback() that marks WooCommerce orders as paid without checking payment amount, currency, or reuse. Unauthenticated sho |
| CVE-2026-160089 | 7.5 | 0.4% | CharLS 1.0 before 2.4.6 contains a heap buffer over-read in jls_codec_factory::create_codec() that selects a single-component codec for sample-interleaved scans with non-default RESET values. Remote a |
| CVE-2026-160094 | 7.5 | 0.4% | Node-Media-Server before 4.4.8 contains a null pointer dereference vulnerability in WebSocket-FLV handling that allows unauthenticated remote attackers to crash the server by requesting an invalid str |
| CVE-2026-160095 | 7.5 | 0.4% | Node-Media-Server before 4.4.8 contains an uncaught exception vulnerability in RTMP command parsing that allows unauthenticated attackers to crash the server process. Attackers can complete the RTMP h |
| CVE-2026-160121 | 7.5 | 0.5% | Mockoon @mockoon/commons-server 5.1.0 before 9.12.0 contains a file descriptor leak vulnerability in MockoonServer file serving that allows unauthenticated attackers to exhaust descriptors via Range h |
| CVE-2026-160125 | 7.5 | 0.4% | @inverz/shield 0.2.0 before 0.4.1 contains an inefficient regular expression complexity vulnerability in the CRLF header injection signature in src/detectors/payload.js. Remote unauthenticated attacke |
| CVE-2026-160126 | 7.5 | 0.4% | @inverz/shield 0.2.0 before 0.4.1 contains an inefficient regular expression complexity vulnerability in the ENTITY check of the libxmljs hook in src/hooks/xml.js. Remote unauthenticated attackers can |
| CVE-2026-160128 | 7.5 | 0.6% | llm-d-router 0.4.0 through 1.1.0 contains an allocation of resources without limits vulnerability in pd-sidecar that allows unauthenticated attackers to exhaust memory via unbounded prefill response b |
| CVE-2026-160211 | 7.5 | n/a | Engine.IO before 3.6.3 and 4.0.0 through 6.6.13 contains an uncaught exception vulnerability in Server.handleUpgrade() because no error listener is attached during asynchronous upgrade verification. R |
| CVE-2026-160214 | 7.5 | n/a | @inverz/shield 0.3.0 before 0.4.2 contains an inefficient algorithmic complexity vulnerability in setNested() in src/body.js that allows remote unauthenticated attackers to cause denial of service via |
| CVE-2026-160220 | 7.5 | n/a | Jaal before 0.2.0 contains a code injection vulnerability that allows remote attackers to execute code by passing dashboard filter text from _callback_filter_nodes() and _callback_filter_edges() to pa |
| CVE-2026-160238 | 7.5 | n/a | fused-render before 0.9.62 contains an origin validation error in its local server that allows remote attackers to execute commands because it never validates the Host header. Attackers can lure users |
| CVE-2026-160332 | 7.5 | n/a | Dozzle before 11.6.0 fails to validate the Host header, allowing remote attackers to reach the container exec websocket through DNS rebinding in no-authentication mode. A victim visiting a malicious p |
| CVE-2026-160392 | 7.5 | n/a | Sdcb Chats before 1.17.1.811 contains a default cryptographic key vulnerability that allows unauthenticated attackers to forge signed file links because appsettings.json ships a public placeholder ENC |
| CVE-2026-160397 | 7.5 | n/a | Expr before 1.18.2 contains an allocation of resources without limits vulnerability in the toJSON, string and flatten builtins that allows attackers to bypass the VM memory budget. Attackers can submi |
| CVE-2026-160420 | 7.5 | n/a | SoapyRemote before 0.5.5 contains an integer underflow vulnerability in the SoapyStreamEndpoint constructor that allows unauthenticated remote attackers to corrupt memory by supplying an unchecked rem |
| CVE-2026-160421 | 7.5 | n/a | SoapyRemote before 0.5.5 contains a divide by zero vulnerability in the SoapyStreamEndpoint constructor that allows unauthenticated remote attackers to crash the server via empty channel lists. Attack |
| CVE-2026-160446 | 7.5 | n/a | L-Shop 1.0.0-beta2 contains an insufficient verification of data authenticity vulnerability that allows unauthenticated attackers to forge payment callbacks via /payment/result/{payer}. Attackers can  |
| CVE-2026-160082 | 7.4 | 0.4% | jackc pgx 5.0.0 before 5.14.0 contains an improper certificate host validation vulnerability in configTLS() in pgconn/config.go when sslmode=verify-ca is used without a root certificate. Network attac |
| CVE-2023-54430 | 7.4 | n/a | eventsource 1.0.0 before 3.0.0 contains an improper certificate validation vulnerability in the EventSource constructor that disables TLS verification when eventSourceInitDict omits rejectUnauthorized |
| CVE-2026-160212 | 7.4 | n/a | MySqlConnector 2.4.0 before 3.1.0 contains an improper certificate validation vulnerability in ServerSession that accepts any TLS certificate before authentication with SslMode=VerifyCA or VerifyFull. |
| CVE-2026-160417 | 7.4 | n/a | xmlseclibs before 3.2.1 and 4.0.0 before 5.0.3 contains an improper signature verification vulnerability in XMLSecurityKey::verifySignature() that accepts empty or unset HMAC-SHA1 keys. Unauthenticate |
| CVE-2026-160120 | 7.3 | 0.4% | Xiu before 0.15.0 contains a missing authentication vulnerability that allows remote unauthenticated attackers to access the HTTP management API bound to all interfaces on port 8000 by default. Attack |
| CVE-2026-160075 | 7.3 | n/a | A vulnerability was detected in ThinkCMF up to 8.0.1. Affected by this vulnerability is the function userInfo of the file cmf-api/src/user/controller/ProfileController.php of the component cmf-api Use |
| CVE-2026-160076 | 7.3 | n/a | A flaw has been found in ThinkCMF up to 5.1.5/6.0.8/8.0.2. Affected by this issue is the function sp_create_db_config of the file src/install/common.php of the component cmf-install. Executing a manip |
| CVE-2026-160078 | 7.3 | n/a | A vulnerability was found in Lautaro Angelico WebEngine CMS up to 1.2.7. This vulnerability affects the function changeEmailVerificationProcess/generateAccountRecoveryCode/passwordRecoveryVerification |
| CVE-2026-160393 | 7.3 | n/a | Sdcb Chats before 1.17.1.811 contains a stored cross-site scripting vulnerability in FileController.cs that allows authenticated basic-role users to serve malicious HTML via client-supplied Content-Ty |
| CVE-2026-160136 | 7.3 | n/a | A vulnerability was found in heshengtao super-agent-party up to 0.4.3. Affected by this issue is some unknown functionality of the file py/extensions.py of the component Extension Management API. The  |
| CVE-2026-160145 | 7.3 | n/a | A vulnerability has been found in doramart DoraCMS up to 1.1.1. This impacts the function updateOneByID of the file routes/users.js of the component Users Route. Such manipulation of the argument uid  |
| CVE-2026-160147 | 7.3 | n/a | A flaw has been found in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. The affected element is an unknown function of the file profileParentProcess.p |
| CVE-2026-160149 | 7.3 | n/a | A vulnerability was found in Baiyuetribe kamiFaka up to 1.8. This affects an unknown function of the file service/api/db.py of the component JWT Signing Key Handler. The manipulation results in use of |
| CVE-2026-160150 | 7.3 | n/a | A vulnerability was determined in benavlabs FastAPI-boilerplate up to 0.17.0. This impacts an unknown function of the file src/app/core/config.py of the component Config Handler. This manipulation of  |
| CVE-2026-160151 | 7.3 | n/a | A vulnerability was identified in jimmy201602 WebTerminal up to 0.9.6.1. Affected is an unknown function of the file webterminal/settings.py of the component JWT Authentication. Such manipulation lead |
| CVE-2026-160152 | 7.3 | n/a | A security flaw has been discovered in lsgwr spring-boot-online-exam up to 0.9. Affected by this vulnerability is an unknown functionality of the file backend/src/main/java/lsgwr/exam/utils/JwtUtils.j |
| CVE-2026-160153 | 7.3 | n/a | A weakness has been identified in gothinkster spring-boot-realworld-example-app up to ee17e31aafe733d98c4853c8b9a74d7f2f6c924a. Affected by this issue is some unknown functionality of the file src/mai |
| CVE-2026-160154 | 7.3 | n/a | A security vulnerability has been detected in stick-i scblogs 0.3.0-beta/0.4.0-beta-last-jdk8. This affects an unknown part of the file document/nacos_config/DEFAULT_GROUP/public-security.yaml of the  |
| CVE-2026-160155 | 7.3 | n/a | A vulnerability was detected in GACWR OpenUBA 0.0.2-r1. This vulnerability affects unknown code of the file core/auth.py. The manipulation results in use of hard-coded cryptographic key . The attack  |
| CVE-2026-160156 | 7.3 | n/a | A flaw has been found in daydreamdev MeetingFilm up to 0bd94431756726c5b01cd252cdb33165b24ab276. This issue affects some unknown processing of the file code/guns-gateway/src/main/resources/application |
| CVE-2026-160157 | 7.3 | n/a | A vulnerability has been found in C-176 LeoBlog up to ba880b63b3b58c841a5da804be7c716cab1e2960. Impacted is an unknown function of the file src/main/java/com/chen/LeoBlog/utils/JWTUtil.java of the com |
| CVE-2026-160158 | 7.3 | n/a | A vulnerability was found in Caoyongqi912 case_auto_hub up to 561ea0f9fbed47108ba7191e799085cd81ed495f. The affected element is an unknown function of the file config.py of the component JWT Authentic |
| CVE-2026-160159 | 7.3 | n/a | A vulnerability was determined in BrodyGaudel bank up to 7998b9b18c4be74fb1058eb545cbbec4893158a1. The impacted element is an unknown function of the file customer-service/src/main/resources/applicati |
| CVE-2026-160160 | 7.3 | n/a | A vulnerability was identified in geekape geek-navigation up to f5b0bcbe1d8f3ff12e454f7e5858554999a203c7. This affects an unknown function of the file geekape-nav-server/config/config.default.ts of th |
| CVE-2026-160161 | 7.3 | n/a | A security flaw has been discovered in DJWOMS blog_FastAPI up to f584634a2cd410904df6a7d9478044d269737a91. This impacts an unknown function of the file core/config.py of the component Configuration Ha |
| CVE-2026-160162 | 7.3 | n/a | A weakness has been identified in DJWOMS useful up to 051e1c0b676e241d143d1b17ab119b916ca00384. Affected is an unknown function of the file src/config/settings.py of the component auth. This manipulat |
| CVE-2026-160230 | 7.2 | n/a | Schmitech ORBIT 2.3.1 before 2.3.7 contains an SQL injection vulnerability in QASSQLRetriever that allows authenticated operator users to inject SQL through an unvalidated adapter config.table value.  |
| CVE-2026-160240 | 7.2 | n/a | rustguac 1.14.0 before 1.15.5 contains an incorrect authorization vulnerability in the admin_create_user_token handler that allows users with admin.users permission to mint administrator tokens. Attac |
| CVE-2026-160395 | 7.2 | n/a | Cronicle through 0.9.150 contains an improper link resolution vulnerability in job log handling in lib/engine.js and lib/job.js that allows users running Run as User plugins to escalate privileges via |
| CVE-2026-160330 | 7.1 | n/a | Halo before 2.27.2 contains a path traversal vulnerability in spec.template handling that allows post authors to render uploaded attachments as Thymeleaf templates. Attackers can set spec.template to  |
| CVE-2026-160391 | 7.1 | n/a | asdf before 0.20.3 contains a path traversal vulnerability in toolversions.FormatForFS() that allows attackers to escape the plugin install directory by supplying traversal sequences in version string |
| CVE-2026-160396 | 7.0 | n/a | Charmbracelet Crush before 1.2.0 contains an argument injection vulnerability in the bash tool auto-approval logic in internal/agent/tools/safe.go that checks git grep flags before shell glob expansio |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-j87h-wj8r-xw64 | CVE-2026-160161 | medium | A security flaw has been discovered in DJWOMS blog_FastAPI up to... |
| GHSA-j4cv-287p-g32h | CVE-2026-160156 | medium | A flaw has been found in daydreamdev MeetingFilm up to 0bd94431756726c5b01cd252cdb33165b24ab276.... |
| GHSA-3vxf-94j5-c2w2 | CVE-2026-160162 | medium | A weakness has been identified in DJWOMS useful up to 051e1c0b676e241d143d1b17ab119b916ca00384.... |
| GHSA-qjcc-mfhw-rjw5 | CVE-2026-160160 | medium | A vulnerability was identified in geekape geek-navigation up to... |
| GHSA-crff-mc32-pj8h | CVE-2026-160158 | medium | A vulnerability was found in Caoyongqi912 case_auto_hub up to... |
| GHSA-jgvg-c92h-6rrj | CVE-2026-160159 | medium | A vulnerability was determined in BrodyGaudel bank up to 7998b9b18c4be74fb1058eb545cbbec4893158a1... |
| GHSA-329m-xwqr-8x6q | CVE-2026-160157 | medium | A vulnerability has been found in C-176 LeoBlog up to ba880b63b3b58c841a5da804be7c716cab1e2960.... |
| GHSA-rxwx-978h-5pq9 | CVE-2026-160155 | medium | A vulnerability was detected in GACWR OpenUBA 0.0.2-r1. This vulnerability affects unknown code... |
| GHSA-84rw-8q5m-3mv6 | CVE-2026-159405 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-f939-42hr-2vpw | CVE-2026-159754 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-f9gj-jw5x-49wc | CVE-2026-159753 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-hj52-mhfx-jhx4 | CVE-2026-159667 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-69f8-5fhm-5jvg | CVE-2026-152549 | high | Cross-Site Request Forgery (CSRF) vulnerability in tychesoftwares Order Delivery Date for... |
| GHSA-mh54-pxc2-4pwp | CVE-2026-160153 | medium | A weakness has been identified in gothinkster spring-boot-realworld-example-app up to... |
| GHSA-xx63-xwg9-x48r | CVE-2026-160154 | medium | A security vulnerability has been detected in stick-i scblogs 0.3.0-beta/0.4.0-beta-last-jdk8.... |
| GHSA-wf42-4q5r-972j | CVE-2026-160152 | medium | A security flaw has been discovered in lsgwr spring-boot-online-exam up to 0.9. Affected by this... |
| GHSA-jg7v-p4rq-vxfg | CVE-2026-150896 | medium | Missing Authorization vulnerability in Mehul Gohil Aculect AI Companion aculect-ai-companion... |
| GHSA-xxx6-r5j8-rw45 | CVE-2026-159412 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-5vrg-49pp-8449 | CVE-2026-159407 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-8h87-8xv2-g32m | CVE-2026-159403 | medium | Missing Authorization vulnerability in wappointment Wappointment wappointment allows Exploiting... |
| GHSA-5c4q-gv7c-295w | CVE-2026-55821 | medium | MinIO AIStor from RELEASE.2022-10-02T19-29-29Z and before RELEASE.2026-08-07T18-34-35Z evaluates... |
| GHSA-9gv6-rrqc-p9vm | CVE-2026-55820 | medium | MinIO AIStor from RELEASE.2017-09-29T19-16-56Z and before RELEASE.2026-06-06T02-44-06Z evaluates... |
| GHSA-6jh8-qg67-gc94 | CVE-2026-55819 | medium | MinIO AIStor from RELEASE.2019-08-29T00-25-01Z and before RELEASE.2026-05-28T20-50-32Z allows... |
| GHSA-gq5p-jhv7-j3v7 | CVE-2026-160150 | medium | A vulnerability was determined in benavlabs FastAPI-boilerplate up to 0.17.0. This impacts an... |
| GHSA-r455-8fm9-jpm2 | CVE-2026-55817 | medium | MinIO AIStor from RELEASE.2021-06-14T01-29-23Z and before RELEASE.2026-05-28T20-50-32Z, when a... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| T** G**** | Paradox |  | 2026-12-27T04:56:32.249476+00:00 |
| Dentons Sirote | RX00RX | US | 2026-12-27T01:50:13.334604+00:00 |
| 굿닥 | EXFS | KR | 2026-12-27T01:40:46.985013+00:00 |
| 법무법인(유한) 현 | EXFS | KR | 2026-12-27T01:40:15.554770+00:00 |
| 신영 | EXFS | KR | 2026-12-27T01:39:44.157412+00:00 |
| ORIX Asia Capital Limited | Team13 | HK | 2026-12-27T01:14:53.595374+00:00 |
| Shanghai EZI Information System | Team13 | CN | 2026-12-27T01:14:16.671000+00:00 |
| HBN | Team13 | CN | 2026-12-27T01:13:38.391936+00:00 |
| ChemPartner | Team13 | CN | 2026-12-27T01:13:03.972275+00:00 |
| Blue Cross Blue Shield of North Dakota | Redwire | US | 2026-12-26T20:29:19.072191+00:00 |
| Eating Recovery Center | Redwire | US | 2026-12-26T20:28:43.937650+00:00 |
| Blue KC | Redwire | US | 2026-12-26T20:28:08.132390+00:00 |
| FIBONA GmbH | payload | DE | 2026-12-26T17:47:55.059162+00:00 |
| RKM-Arens Anlagenbau GmbH + Uhlig Wel-Cor GmbH | payload | DE | 2026-12-26T17:47:04.452337+00:00 |
| Lahntechnik GmbH | payload | DE | 2026-12-26T17:46:13.934407+00:00 |
| Cognex Corporation | takahashi | US | 2026-12-26T11:12:24.521028+00:00 |
| Rheem Manufacturing Company | takahashi | US | 2026-12-26T11:11:48.477940+00:00 |
| Bệnh viện Đa khoa Khánh Hòa | HYFLOCK | VN | 2026-12-26T09:54:05.474592+00:00 |
| arkade.in | blackout | IN | 2026-12-26T08:46:52.395684+00:00 |
| durq.com.tw | lockbit5 | TW | 2026-12-26T08:58:43.024549+00:00 |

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
| 193.47.62.153 | 11 |
| 193.47.62.149 | 10 |
| 193.47.62.152 | 10 |
| 66.132.172.128 | 9 |
| 66.132.172.129 | 9 |
| 66.132.195.104 | 9 |
| 80.94.92.69 | 9 |
| 92.118.39.14 | 9 |
| 93.174.95.106 | 9 |
| 185.226.197.12 | 9 |
| 193.32.162.159 | 9 |
| 195.182.16.194 | 9 |
| 2.26.145.136 | 8 |
| 2.57.122.165 | 8 |
| 31.14.32.4 | 8 |
| 35.206.140.186 | 8 |
| 35.210.11.252 | 8 |
| 45.156.128.61 | 8 |
| 45.156.128.66 | 8 |
| 45.156.129.75 | 8 |

### OpenPhish (live phishing URLs)
- https://aramex.track-ek.com/
- https://www.roblox.com.et/games/135402310967020/Slap-to-AI-Mimi?privateServerLinkCode=29776265187243320540779985243582
- https://689058004836-eux0ep3-5vu5smred3g-gobrezjke.pages.dev/
- https://www.roblox.com.ss/games/92738420105158/DONT-JOIN-THIS-GAME?privateServerLinkCode=55722960761532806119397310219152
- https://u.gy/www-roblox-com-users-59332582505-profile
- https://exchange-pairs.live/routerd?routerd=419&code=1000
- https://boa.mwananatz.co.tz/error.html
- https://page-timegtbv73.pages.dev/gp/video/detail/B0HSK246CV
- https://roblox.com.ss/communities/5951972065/Robloxplays
- https://ledgerlive-ladgerlive.pages.dev/
- https://magav1-self.vercel.app/home
- https://appsupportledger-live-logincdnus.vercel.app/ledger%20form/verify.html
- https://v0-trezor-suite-website.vercel.app/features
- https://www.roblox.com.pt/NewLogin6349
- https://f.digitalmaillane.com/igit/4/c44val3y16h930hs82yltjyp0kzec2yid7y54wyfsy8y1
- https://astonishing-bienenstitch-ce63b9.netlify.app/
- https://verication-casefb281826.vercel.app/careers.html
- https://sp30ct-qevul-biz-marek-zonix.pages.dev/
- https://4nk-0pwp6y-1o0-km0-ypl0kb.pages.dev/
- https://main--magenta-zuccutto-e578bf.netlify.app/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6 | https://bankofguam.loanwebcenter.com/Home/Deactivated |
| 5.8 | https://52.nu/67U |
| 4.4 | https://oss.lawbal.com/202612/fbbf2e20b9754d8c8b2ac69435e1f284.html?f=TURBd01EQXdNREF3TUlXem1wcUMwdHpi&ref=guide&phost=17.7636954.iuakbtej.cn&ext=17742 |
| 7.6 | https://mtnshop.abundish.info/1e051add#redacted@abuse.ionos.com |
| 3.8 | https://www.miricanvas.com/v2/ko/design2/v/7b3e4e6a-9873-4800-a19e-4f118f3f09e8 |
| 3.2 | https://www.messenger.com/t/61552983840671 |
| 1.7 | https://www.airbridge.io/en |
| 6.2 | https://www.hakgojae.com/cn/page/1-3-view.php?exhibition_num=%22%2F%3E%3Cimg%20src%3D%22https%3A%2F%2Fgoogle.com%2FAGBEuYVB2dAgq.jpg%22%20onerror%3D%22window.location%3DdecodeURIComponent%28atob%28%27Njg3NDc0NzA3MzNhMmYyZjczNzQ2YjZlNzA2ZTY3NmY3MjZkMmU3MzcwNjE3MjZiNjE3MzczNjUyZTZjNmY2Yw%3D%3D%27%29.replace%28%2F%28..%29%2Fg%2C%20%27%25%241%27%29%29%3B%22%3E |
| 2.3 | https://www.bk.mufg.jp/ |
| 7.1 | https://scan.page/deactivate?pricing=https%3A%2F%2Fqr-code.io%2Fplans-and-prices%3Freferral_key%3D183ce97c1b8aeaa97324403065744a7c%26from%3Ddeactivate&lang=en |
| 3.7 | https://www.miricanvas.com/v2/en/design2/v/c91bf114-fd9a-4944-ad00-9c5c2a70b7ca |
| 7.4 | http://ww1.fairsealines.com |
| 2.9 | https://stanford.edu.ec/desarrollo-infantil/ |
| 6 | https://www.automagazin.rs/sport.php?tip=%22%2F%3E%3Cimg%20src%3D%22https%3A%2F%2Fgoogle.com%2FfnOVzfsDxVZEf.jpg%22%20onerror%3D%22window.location%3DdecodeURIComponent%28atob%28%27Njg3NDc0NzA3MzNhMmYyZjc2Njk2ZjcxNzcyZTczNzA2MTcyNmI2MTczNzM2NTJlNzc2NTYyNzM2OTc0NjU%3D%27%29.replace%28%2F%28..%29%2Fg%2C%20%27%25%241%27%29%29%3B%22%3E |
| 8.8 | https://mibc-fr-02.mailinblack.com/protect/securelink?url=https://tinyurl.com&key=eyJsYW5nIjoiRlIiLCJ1cmwiOiJodHRwczovL3Rpbnl1cmwuY29tLzRuczJiMjhiI2Zsb3JpYW5lLnJpZXVAbGF0YWJsZWRlY2FuYS1tYXJzZWlsbGUuY29tIiwidG9rZW4iOiJnQUFBQUFCcVQxWkdRLU9oQ2s5LUFOLVR0ajdndmZtbjVMeF9vSWV4VG1ySVVIUDBQRkJ0aV9TZklQOE9PZVo1MjRrSWc1aDZyUU1hOWp3QWg3eWk1RDBkMlhWVlROSWVyM0M4MDJEbjBhYUNHR1RrQ3dZbXA2SUd3cHlsNGM3NkFvb2FQZlltMWZvR1Z0RzYyLU5ZekNaQ0I2R1ZfdktTaUc2VWFENlhMQjdSbDFFVG1Ca09udEJWb2J1NllZRjM1VFo0bFNoWDgxYW1ONUVLOVRHaXdNZG1sWnBkT0VGM21RX0FJT0psUlIxLUMzTnBiNmhWVnpWdGdqVTk0TG1EMk8xOEVPOUdnb0hZR0d3SVMxamdtU2U3dmpfT2xBODhncHVGN3VodUxmcFdJRFdmeEJzZkNfbGtYdmdGMFBuSjFMWHBjWjlJa3lXYSJ9 |
| 3.1 | https://www.messenger.com/t/118511174670993 |
| 6.2 | https://safari-immobilier.com/ |
| 6.3 | https://rangiistudio.com/oa |
| 4.6 | https://view.page/no-data |
| 7.6 | https://anelegantaffair.com.au/wp-login.php |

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
- 1.10.185.91
- 1.117.221.10
- 1.12.55.42
- 1.14.1.5
- 1.15.179.199
- 1.15.86.179
- 1.179.247.18
- 1.2.252.192
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.220.90.182
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.234.2.108
- 1.234.53.65
- 1.235.183.146
- 1.235.192.130

### CINS Army (poorly-rated IPs)
- 1.0.230.12
- 1.117.58.78
- 1.14.3.170
- 1.15.14.29
- 1.168.173.248
- 1.183.225.6
- 1.192.129.106
- 1.193.63.32
- 1.208.108.242
- 1.221.65.174
- 1.24.16.102
- 1.24.16.104
- 1.24.16.11
- 1.24.16.113
- 1.24.16.115
- 1.24.16.117
- 1.24.16.119
- 1.24.16.122
- 1.24.16.128
- 1.24.16.137

## News (last ~36h, across outlets)
### The Hacker News
- [Nexi Breach Exposes Card Data From About 42,000 Transactions, Including Some CVVs](https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html)
- [WebRTC Skimmer May Have Stolen 32,000+ Supré Customers’ Credit Card Data](https://thehackernews.com/2026/12/webrtc-skimmer-may-have-stolen-32000.html)
- [INTERPOL-Led Cyber Fraud Operation Seizes $142 Million, Identifies 5,760 Suspects](https://thehackernews.com/2026/12/interpol-led-cyber-fraud-operation.html)

### BleepingComputer
- [Orlando Health confirms disruption caused by AI-powered ARTEX cyberattack](https://www.bleepingcomputer.com/news/security/orlando-health-confirms-ai-powered-artex-cyberattack/)
- [Coinbase confirms Christmas Day exploit after $80 million in crypto withdrawals](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals/)
- [Kali Linux 2026.4 released with 5 new tools, GNOME 51](https://www.bleepingcomputer.com/news/security/kali-linux-20264-released-with-5-new-tools-gnome-51/)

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
- [Wireshark 5.0.1 Released, (Sun, Dec 27th)](https://isc.sans.edu/diary/rss/33656)

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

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