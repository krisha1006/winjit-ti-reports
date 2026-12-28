# Winjit Daily TI Digest — 2026-12-28

_Auto-generated. Window: last ~24h. Fetched at 2026-12-28T11:00:40.889397+00:00Z_

**At a glance:** 0 new KEV · 109 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-160176 | 10.0 | n/a | A vulnerability was found in D-Link DCS-6501LH 3.03.02. This affects the function mydlink_set_hostname of the component aoni_ipc. Performing a manipulation results in os command injection. It is possi |
| CVE-2026-160180 | 10.0 | n/a | A security vulnerability has been detected in Linksys E5600 1.1.0.26. The impacted element is an unknown function of the component mod_session. Such manipulation leads to improper authentication. The  |
| CVE-2026-160317 | 10.0 | n/a | A vulnerability was detected in Tektronix Series DPO up to 2.24.4/2.26.13/2.28.19. Affected is an unknown function of the component SetSFPAdapterInfo daemon. Performing a manipulation results in os co |
| CVE-2026-160651 | 10.0 | n/a | sshpiper before 1.6.4 contains an authentication bypass vulnerability in the kubernetes and yaml plugins, whose TestPassword() functions return true without configured htpasswd or authorized_keys. Una |
| CVE-2026-160487 | 10.0 | n/a | A security vulnerability has been detected in TRENDnet TEW-632BRP 1.10B32. Impacted is the function httpd_main of the file /sbin/httpd of the component HNAP Handler. Such manipulation leads to missing |
| CVE-2026-160185 | 9.9 | n/a | A vulnerability was determined in HestiaCP up to 1.10.5. Affected by this issue is some unknown functionality of the file /bin/v-change-web-domain-ftp-path. This manipulation of the argument ftp_path  |
| CVE-2026-160307 | 9.9 | n/a | A flaw has been found in Easypanel up to 2.30.0. This affects an unknown part of the file /ws/containerShell of the component Container Shell. This manipulation causes missing authorization. The attac |
| CVE-2026-160308 | 9.9 | n/a | A vulnerability has been found in Easypanel up to 2.32.0. This vulnerability affects the function projects.getDockerContainers of the component tRPC Endpoint. Such manipulation leads to missing author |
| CVE-2026-160309 | 9.9 | n/a | A vulnerability was found in Easypanel up to 2.32.0. This issue affects some unknown processing of the file /ws/serviceLogs of the component serviceLogs WebSocket Endpoint. Performing a manipulation o |
| CVE-2026-160310 | 9.9 | n/a | A vulnerability was determined in Easypanel up to 2.32.0. Impacted is an unknown function of the file /api/upload-code of the component Source Code Upload API Endpoint. Executing a manipulation of the |
| CVE-2026-160325 | 9.9 | n/a | A vulnerability was identified in Easypanel up to 2.32.0. This issue affects the function services.wordpress.activatePlugin/services.wordpress.createUser/services.wordpress.optionAdd/services.wordpres |
| CVE-2026-160464 | 9.9 | n/a | A security flaw has been discovered in GL.iNet AR150, SF1200, S1300 and USB150 3.216/3.218. Impacted is an unknown function of the file /api/internet/ping of the component Ping/Traceroute. Performing  |
| CVE-2026-160551 | 9.8 | n/a | SadFile through 2.0 contains an execution after redirect vulnerability in islogin() in function/function.php that allows unauthenticated attackers to bypass authentication because execution continues  |
| CVE-2026-160555 | 9.8 | n/a | brook-web through 1.1 contains an OS command injection vulnerability in the AddPort resource that allows unauthenticated attackers to execute commands via /api/addport. Attackers can inject shell meta |
| CVE-2026-160657 | 9.8 | n/a | Papercut SMTP 8.0.0 before 8.1.1 contains a missing authentication vulnerability in the PUT /api/rules handler that allows unauthenticated attackers to store Invoke Process rules. Attackers can set Pr |
| CVE-2026-160675 | 9.8 | n/a | Magic before 24.5.19 contains an unverified password change vulnerability in the magic.auth.change-password slot that allows attackers to reset passwords without the old password or role verification. |
| CVE-2026-160196 | 9.6 | n/a | A vulnerability was found in OrchestratorInc agent-orchestrator up to 0.14.5. This impacts the function terminalMuxHandler of the file backend/internal/httpd/terminal_mux.go of the component Terminal  |
| CVE-2026-160242 | 9.6 | n/a | A security vulnerability has been detected in GoYourLife GOLiFE CARE X 2.02.05. Affected is an unknown function of the component BLE Firmware Command Handler. Such manipulation leads to out-of-bounds  |
| CVE-2026-160556 | 9.1 | n/a | omxremote through 0.2.0 contains a path traversal vulnerability in httpRemoveFile() that allows unauthenticated attackers to delete files outside the media directory by injecting ../ sequences. Attack |
| CVE-2026-160567 | 9.1 | n/a | OpenCOOP opencode-plugin before 1.15.0 contains a missing authentication vulnerability in host mode that allows remote attackers to dispatch MCP tool calls on /mcp, /sse and /messages without authenti |
| CVE-2026-160465 | 9.1 | n/a | A weakness has been identified in GL.iNet GL-AR150, GL-S1300, GL-SF1200 and GL-USB150 3.216/3.218. The affected element is an unknown function of the file /www/api of the component DNS Set Handler. Ex |
| CVE-2026-160639 | 9.0 | n/a | Radar 1.4.4 before 1.21.5 contains a remote code execution vulnerability that allows users who can edit Secrets to run commands via untrusted kubeconfig exec plugins in handleCAPIClusterConnect(). Att |
| CVE-2023-54431 | 8.8 | n/a | Spug through 4.1.2 contains an OS command injection vulnerability in do_upload() that allows authenticated users to execute commands by supplying a crafted deploy_id field. Attackers holding the deplo |
| CVE-2026-160560 | 8.8 | n/a | iot-master 0.7.0 contains a missing authorization vulnerability in the userPassword handler that allows authenticated low-privilege users to reset any account's password via POST /api/password/:id. At |
| CVE-2026-160569 | 8.8 | n/a | ESPnet before 202609.post2 contains an unsafe deserialization vulnerability in ParallelWaveGANPretrainedVocoder, which parses vocoder config.yml with yaml.load() and the full yaml.Loader. Attackers ca |
| CVE-2026-160577 | 8.8 | n/a | Lektor through 3.3.14 and 3.4.0b15 contains a path traversal vulnerability that allows unauthenticated attackers to write files outside the output directory via '..' segments in child slugs. Attackers |
| CVE-2026-160581 | 8.8 | n/a | LimeSurvey 4.4.0 before 7.16.0 contains an incorrect authorization vulnerability that allows authenticated users with survey settings permission to reassign a survey's group (gsid). Attackers who can  |
| CVE-2026-160184 | 8.8 | n/a | A vulnerability was found in HestiaCP up to 1.10.5. Affected by this vulnerability is an unknown functionality of the file /bin/v-delete-user-ssh-key of the component SSH Key Deletion Handler. The man |
| CVE-2026-160320 | 8.8 | n/a | A flaw has been found in QiYou iYouInstaller 7.2.0.187. Affected by this vulnerability is the function sub_140001754 in the library JYWinRing0.sys of the component Kernel-Mode Driver. Executing a mani |
| CVE-2026-160635 | 8.8 | n/a | facileManager before 6.0.11 contains an incorrect authorization vulnerability in fm_users::editUser() that allows authenticated non-admin users to modify authorization columns like user_group and acco |
| CVE-2026-160666 | 8.8 | n/a | Magic before 24.5.19 contains an insufficient session expiration vulnerability in the refresh-ticket endpoint that allows users to renew tokens without database validation. Attackers with revoked role |
| CVE-2026-160672 | 8.8 | n/a | Magic before 24.5.19 contains a credential disclosure vulnerability that allows sandboxed Hyperlambda to set arbitrary response headers through the response.headers.set slot in SetHeader.cs. Remote at |
| CVE-2026-160625 | 8.3 | n/a | Aegra-cli before 0.14.1 contains an insecure default configuration vulnerability in the aegra dev command that binds to 0.0.0.0 with AUTH_TYPE=noop by copying .env.example. Attackers on the same netwo |
| CVE-2026-160445 | 8.2 | 0.5% | Mouthful 1.1.1 through 1.2.0 contains an authentication bypass vulnerability in Router.Login() that ignores the disablePasswordLogin setting on OAuth-only instances. Unauthenticated attackers can send |
| CVE-2026-160553 | 8.2 | n/a | Gossa through 1.1.2 contains an improper path equivalence resolution vulnerability in enforcePath() that allows unauthenticated attackers to bypass hidden-file restrictions by omitting the leading sla |
| CVE-2026-160575 | 8.2 | n/a | istanbul-middleware-ts before 1.1.5 contains a path traversal vulnerability that allows unauthenticated remote attackers to read and write files by supplying unvalidated coverage file paths to the POS |
| CVE-2026-160578 | 8.2 | n/a | NASA CryptoLib through 1.5.2 contains an out-of-bounds read vulnerability in Crypto_TC_ProcessSecurity_Cam() that copies IV, sequence number and pad length fields without validating frame length. Atta |
| CVE-2026-160673 | 8.2 | n/a | Magic through 24.5.19 contains a cross-site scripting vulnerability in the dashboard because oidcAuthorizeUrl() in oidc.ts builds sign-in addresses from OpenID provider URLs without scheme validation. |
| CVE-2026-160674 | 8.2 | n/a | The Magic Cloud OAuth module before 1.0.1 contains a cross-site scripting and open redirect vulnerability in authorize.get.hl that serves the consent page without validating redirect_uri when client_i |
| CVE-2026-160628 | 8.1 | n/a | pH7Builder 1.4.0 before 18.5.0 contains an authentication bypass vulnerability in VerificationCodeFormProcess that trusts the account type from the URL during two-factor verification. Self-registered  |
| CVE-2026-160658 | 8.1 | n/a | PegaProx before 1.6.0 contains an authorization bypass vulnerability in update_vm_config_api() and the cdrom route that allows authenticated users to access foreign guest disks by naming other guests' |
| CVE-2026-160663 | 8.1 | n/a | Magic before 24.5.19 contains a path traversal vulnerability in the HTTP client slots that allows authenticated users to reach unauthorized upstream API operations by injecting dot segments into path  |
| CVE-2026-160676 | 8.1 | n/a | The Magic Cloud MCP module before 1.0.1 contains a missing authorization vulnerability in tools.hl that allows authenticated users to bypass interceptor.hl role checks by executing endpoint files dire |
| CVE-2026-160656 | 8.0 | n/a | Dromara Warm-Flow 1.8.6 before 2.1.2 contains an expression language injection vulnerability in SpelHelper.parseExpression() that allows attackers to bypass the SpEL sandbox through a BeanFactoryResol |
| CVE-2026-160654 | 7.8 | n/a | Semantic Notes Vault MCP (obsidian-mcp-plugin) before 0.13.4 contains a code injection vulnerability in ExpressionEvaluator.evaluate() that allows attackers to bypass assertNoForbiddenAccess() using n |
| CVE-2026-160449 | 7.7 | 0.5% | Portabase 1.38.0 before 1.39.3 contains an incorrect authorization vulnerability in restoreKeyFor() that allows organization managers to obtain the instance master key by restoring legacy encrypted ba |
| CVE-2026-160659 | 7.7 | n/a | RustFS 1.0.5 before 1.1.0-preview.1 contains a stored cross-site scripting vulnerability in the Console PDF preview caused by a time-of-check time-of-use race between the ContentType check and the uns |
| CVE-2026-160667 | 7.7 | n/a | Magic before 24.5.19 contains an insufficiently protected credentials vulnerability in the mail plugin helpers that allows sandboxed users to leak configured mail credentials via empty server override |
| CVE-2026-160583 | 7.6 | n/a | CyberPanel through 3.0.22 contains an authorization bypass vulnerability in IncBackups/views.py handlers that allows authenticated users to manipulate other accounts' backup schedules by submitting ar |
| CVE-2026-160446 | 7.5 | 0.3% | L-Shop 1.0.0-beta2 contains an insufficient verification of data authenticity vulnerability that allows unauthenticated attackers to forge payment callbacks via /payment/result/{payer}. Attackers can  |
| CVE-2026-160550 | 7.5 | n/a | Conquest DICOM Server before 1.5.0h contains a path traversal vulnerability in the Ladle webserver that allows unauthenticated attackers to read files outside the webroot. Attackers can request '../'  |
| CVE-2026-160552 | 7.5 | n/a | canSnippet through 2.0.0 contains an sql injection vulnerability in tags.php that allows unauthenticated attackers to manipulate queries via the tag GET parameter. Attackers can inject SQL into the un |
| CVE-2026-160554 | 7.5 | n/a | ZanborPanel through 2.5 contains an sql injection vulnerability in api/callback_zarinpal.php that allows unauthenticated attackers to inject SQL via the code GET parameter. Attackers can request the c |
| CVE-2026-160558 | 7.5 | n/a | OSHMI through 6.32 contains a validate-before-canonicalize flaw in htdocs/proxy.php that allows unauthenticated attackers to read local files by double-encoding the URL parameter. Attackers can send a |
| CVE-2026-160570 | 7.5 | n/a | GoDoxy 0.30.1 before 0.36.1 contains an authentication bypass vulnerability in parseOnAtom() that allows unauthenticated attackers to skip middleware by sending non-canonical paths. Attackers can use  |
| CVE-2026-160573 | 7.5 | n/a | Solon before 3.10.4 contains a deserialization of untrusted data vulnerability in the javabin serializer used by solon-cache-jedis and solon-sessionstate-jedis, which calls ObjectInputStreamEx.readObj |
| CVE-2026-160574 | 7.5 | n/a | Seroval before 1.5.6 contains an uncontrolled recursion vulnerability in parseAsync() that lacks the depthLimit check applied on synchronous serialization paths. Attackers can supply deeply nested dat |
| CVE-2026-160584 | 7.5 | n/a | ECC (ecc-universal) 1.10.0 before 2.2.2 contains an OS command injection vulnerability in scripts/hooks/mcp-health-check.js that allows attackers to run shell commands via unsanitized MCP server names |
| CVE-2026-160653 | 7.5 | n/a | go-libp2p 0.42.0 before 0.54.0 contains a resource limit bypass in the WebTransport listener httpHandler that releases connection scopes on failed requests without verifying ownership. Unauthenticated |
| CVE-2026-160660 | 7.5 | n/a | Etherpad before 3.3.22 on Windows contains a path traversal vulnerability in sanitizeRoot() that allows unauthenticated attackers to read files by supplying drive-relative pathnames that bypass absolu |
| CVE-2026-160665 | 7.5 | n/a | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in Node.Clone() that allows unauthenticated attackers to crash the backend by cloning a node whose value is itself. Attackers can  |
| CVE-2026-160668 | 7.5 | n/a | Magic before 24.5.19 contains a memory allocation with excessive size value vulnerability in the [format] slot that allows unauthenticated attackers to exhaust memory by supplying unbounded format wid |
| CVE-2026-160669 | 7.5 | n/a | Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the [html2lambda] and [html2markdown] slots that allows unauthenticated attackers to exhaust CPU by submitting deep |
| CVE-2026-160677 | 7.5 | n/a | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in the [apply] slot, where Transform() in Apply.cs recurses into template children without any depth limit. Unauthenticated attack |
| CVE-2026-160678 | 7.5 | n/a | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in the [or] and [and] slots that allows unauthenticated attackers to crash the server by bypassing execution depth limits. Attacke |
| CVE-2026-160679 | 7.5 | n/a | Magic before 24.5.19 contains an uncontrolled recursion vulnerability in lambda expression evaluation that allows unauthenticated attackers to crash the server by chaining unlimited iterators. Attacke |
| CVE-2026-160680 | 7.5 | n/a | Magic before 24.5.19 contains an infinite loop vulnerability in the [validators.default] slot that allows unauthenticated attackers to exhaust server processors by targeting a ** descendants expressio |
| CVE-2026-160681 | 7.5 | n/a | Magic before 24.5.19 contains an inefficient algorithmic complexity vulnerability in the ** and ! expression iterators, where AllDescendants() in Iterator.cs returns duplicate descendants. Unauthentic |
| CVE-2026-160682 | 7.5 | n/a | Magic before 24.5.19 contains an allocation of resources without limits vulnerability in the JSON request handler in RequestHandlers.cs that parses entire request bodies before authentication. Unauthe |
| CVE-2026-160684 | 7.5 | n/a | Magic before 24.5.19 contains an infinite loop vulnerability in the [yield] slot that allows unauthenticated attackers to exhaust resources by supplying self-referencing expressions. Attackers can ret |
| CVE-2026-160579 | 7.4 | n/a | NASA CryptoLib through 1.5.2 contains a key/nonce reuse vulnerability in Crypto_increment() that silently resets an overflowing Security Association IV counter to zero and returns success. Attackers o |
| CVE-2026-160136 | 7.3 | 0.4% | A vulnerability was found in heshengtao super-agent-party up to 0.4.3. Affected by this issue is some unknown functionality of the file py/extensions.py of the component Extension Management API. The  |
| CVE-2026-160145 | 7.3 | 0.4% | A vulnerability has been found in doramart DoraCMS up to 1.1.1. This impacts the function updateOneByID of the file routes/users.js of the component Users Route. Such manipulation of the argument uid  |
| CVE-2026-160147 | 7.3 | 0.3% | A flaw has been found in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. The affected element is an unknown function of the file profileParentProcess.p |
| CVE-2026-160149 | 7.3 | 0.4% | A vulnerability was found in Baiyuetribe kamiFaka up to 1.8. This affects an unknown function of the file service/api/db.py of the component JWT Signing Key Handler. The manipulation results in use of |
| CVE-2026-160150 | 7.3 | 0.4% | A vulnerability was determined in benavlabs FastAPI-boilerplate up to 0.17.0. This impacts an unknown function of the file src/app/core/config.py of the component Config Handler. This manipulation of  |
| CVE-2026-160151 | 7.3 | 0.6% | A vulnerability was identified in jimmy201602 WebTerminal up to 0.9.6.1. Affected is an unknown function of the file webterminal/settings.py of the component JWT Authentication. Such manipulation lead |
| CVE-2026-160152 | 7.3 | 0.5% | A security flaw has been discovered in lsgwr spring-boot-online-exam up to 0.9. Affected by this vulnerability is an unknown functionality of the file backend/src/main/java/lsgwr/exam/utils/JwtUtils.j |
| CVE-2026-160153 | 7.3 | 0.3% | A weakness has been identified in gothinkster spring-boot-realworld-example-app up to ee17e31aafe733d98c4853c8b9a74d7f2f6c924a. Affected by this issue is some unknown functionality of the file src/mai |
| CVE-2026-160154 | 7.3 | 0.4% | A security vulnerability has been detected in stick-i scblogs 0.3.0-beta/0.4.0-beta-last-jdk8. This affects an unknown part of the file document/nacos_config/DEFAULT_GROUP/public-security.yaml of the  |
| CVE-2026-160155 | 7.3 | 0.4% | A vulnerability was detected in GACWR OpenUBA 0.0.2-r1. This vulnerability affects unknown code of the file core/auth.py. The manipulation results in use of hard-coded cryptographic key . The attack  |
| CVE-2026-160156 | 7.3 | 0.4% | A flaw has been found in daydreamdev MeetingFilm up to 0bd94431756726c5b01cd252cdb33165b24ab276. This issue affects some unknown processing of the file code/guns-gateway/src/main/resources/application |
| CVE-2026-160157 | 7.3 | 0.3% | A vulnerability has been found in C-176 LeoBlog up to ba880b63b3b58c841a5da804be7c716cab1e2960. Impacted is an unknown function of the file src/main/java/com/chen/LeoBlog/utils/JWTUtil.java of the com |
| CVE-2026-160158 | 7.3 | 0.5% | A vulnerability was found in Caoyongqi912 case_auto_hub up to 561ea0f9fbed47108ba7191e799085cd81ed495f. The affected element is an unknown function of the file config.py of the component JWT Authentic |
| CVE-2026-160159 | 7.3 | 0.5% | A vulnerability was determined in BrodyGaudel bank up to 7998b9b18c4be74fb1058eb545cbbec4893158a1. The impacted element is an unknown function of the file customer-service/src/main/resources/applicati |
| CVE-2026-160160 | 7.3 | 0.6% | A vulnerability was identified in geekape geek-navigation up to f5b0bcbe1d8f3ff12e454f7e5858554999a203c7. This affects an unknown function of the file geekape-nav-server/config/config.default.ts of th |
| CVE-2026-160161 | 7.3 | 0.3% | A security flaw has been discovered in DJWOMS blog_FastAPI up to f584634a2cd410904df6a7d9478044d269737a91. This impacts an unknown function of the file core/config.py of the component Configuration Ha |
| CVE-2026-160162 | 7.3 | 0.4% | A weakness has been identified in DJWOMS useful up to 051e1c0b676e241d143d1b17ab119b916ca00384. Affected is an unknown function of the file src/config/settings.py of the component auth. This manipulat |
| CVE-2026-160163 | 7.3 | 0.5% | A security vulnerability has been detected in DEENUU1 property-aggregator up to 87f67c9ed9572bad3a58fb6153fa890b25856416. Affected by this vulnerability is an unknown functionality of the file .env_ex |
| CVE-2026-160164 | 7.3 | 0.7% | A vulnerability was detected in go-eagle eagle up to b1301b093ebe53e2e12040e1c83f3a65e5b1ab4a. Affected by this issue is the function ParseRequest of the file config/local/app.yaml of the component Jw |
| CVE-2026-160165 | 7.3 | 0.7% | A flaw has been found in fantasticit think up to d620a02623d6d3ae39ee9ee7295f8c10dad9a3e2. This affects an unknown part of the file config/dev.yaml of the component JWT Authentication. Executing a man |
| CVE-2026-160166 | 7.3 | 0.9% | A vulnerability has been found in blackholll loonflow up to 3.2.3. This vulnerability affects unknown code of the file backend/settings/config.py.sample of the component Jwt Authentication Middleware. |
| CVE-2026-160167 | 7.3 | n/a | A vulnerability was found in TastSong CrazyCar up to 9.6.0. This issue affects some unknown processing of the file CrazyCarServer/src/main/java/com/tastsong/crazycar/utils/Util.java of the component S |
| CVE-2026-160168 | 7.3 | n/a | A vulnerability was determined in lfb nodejs-koa-blog up to da843d1e6a8fbb741f559884dc19d6b293d3fc64. Impacted is an unknown function of the file .env.production of the component JWT Authentication. T |
| CVE-2026-160177 | 7.3 | n/a | A vulnerability was determined in NASA Trick 25.1.1/25.2.0. This vulnerability affects the function execute_as_slave of the file MonteCarlo_slave.cpp of the component Monte Carlo Slave TCP Dispatch Li |
| CVE-2026-160179 | 7.3 | n/a | A weakness has been identified in NASA Trick 25.0.0/25.1.0/25.2.0. The affected element is the function stageValue of the file trick_source/sim_services/VariableServer/VariableReference.cpp of the com |
| CVE-2026-160183 | 7.3 | n/a | A vulnerability has been found in StacklokLabs model-context-shell up to 0.0.8. Affected is the function validate_command of the file shell_engine.py. The manipulation leads to os command injection. T |
| CVE-2026-160188 | 7.3 | n/a | A weakness has been identified in appleboy Gorush up to 1.23.0. This issue affects the function routerEngine of the file router/server.go. Executing a manipulation can lead to missing authentication.  |
| CVE-2026-160246 | 7.3 | n/a | A vulnerability was determined in arajajyothibabu College-Management-System up to b6a5f5876ae3009648bd3c3a87773ad43fc4c2b4. This issue affects some unknown processing of the file studentlogin.php of t |
| CVE-2026-160247 | 7.3 | n/a | A security flaw has been discovered in arajajyothibabu College-Management-System up to b6a5f5876ae3009648bd3c3a87773ad43fc4c2b4. The affected element is an unknown function of the file viewletter.php  |
| CVE-2026-160314 | 7.3 | n/a | A security flaw has been discovered in SourceCodester Internet Cafe Management System 1.0. The impacted element is the function require_admin of the file app/login.php of the component Login Page. The |
| CVE-2026-160661 | 7.3 | n/a | TREK 5.0.0 before 5.2.0 contains an authentication bypass vulnerability because the email_self_asserted backfill migration skips admin-created accounts, letting the OIDC login guard link SSO identitie |
| CVE-2026-160494 | 7.3 | n/a | A security flaw has been discovered in EricLBuehler mistral.rs up to 0.8.17. Affected by this issue is the function parse_image_url of the file mistralrs-server-core/src/util.rs of the component Media |
| CVE-2026-160600 | 7.3 | n/a | A security flaw has been discovered in OpenBMB ChatDev 0.1.0. Affected by this vulnerability is the function create_local_tool of the file server/routes/tools.py of the component Local Tool Installati |
| CVE-2026-160662 | 7.2 | n/a | Atlantis 0.30.0 before 0.50.0 contains an OS command injection vulnerability in buildCommandString() that allows attackers to execute commands by embedding shell metacharacters in repository names. At |
| CVE-2026-160562 | 7.1 | n/a | SiYuan through 3.9.1 contains a stored cross-site scripting vulnerability that allows attackers to inject script by placing unescaped rollup block ids into data-id attributes rendered by renderRollup( |
| CVE-2026-160630 | 7.1 | n/a | pH7Builder 14.3.6 before 18.6.0 contains a web cache poisoning vulnerability that allows unauthenticated attackers to store attacker-controlled URLs by forging the HTTP Host header. Attackers can send |
| CVE-2026-160636 | 7.1 | n/a | BorgBackup Server before 2.102.5 contains a protection mechanism failure that allows a compromised backup client to permanently delete its backups because borg serve --append-only in bin/bbs-ssh-gate  |
| CVE-2026-160650 | 7.1 | n/a | jupyter-mcp-server 0.22.1 before 2.2.6 contains a missing authorization vulnerability in the connect_to_jupyter MCP tool that lets callers repoint backend Jupyter configuration. Attackers able to invo |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-gf2p-v67q-g935 | CVE-2027-20603 | unknown | In wlan, there is a possible system crash due to improper input validation. This could lead to... |
| GHSA-6j8w-qfx6-6842 | CVE-2027-20604 | unknown | In wlan, there is a possible permission bypass due to a missing permission check. This could lead... |
| GHSA-m439-r4xm-x4r2 | CVE-2026-160040 | low | A vulnerability was detected in jamebal jmal-cloud-server up to 2.16.10. This affects an unknown... |
| GHSA-w9w8-pr8w-mghj | CVE-2027-20602 | unknown | In wlan, there is a possible permission bypass due to a logic error. This could lead to remote ... |
| GHSA-rf8v-36wx-h4c8 | CVE-2026-159792 | medium | Missing Authorization vulnerability in Wasiliy Strecker Contest Gallery contest-gallery allows... |
| GHSA-6jwf-3c6q-r56h | CVE-2026-159791 | medium | Missing Authorization vulnerability in Motov.net Ebook Store ebook-store allows Exploiting... |
| GHSA-f49w-78fg-jxw2 | CVE-2026-159790 | medium | Missing Authorization vulnerability in HashThemes Smart Blocks smart-blocks allows Exploiting... |
| GHSA-rmwv-32wg-xfgc | CVE-2026-159719 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-q547-6gj2-g647 | CVE-2026-159789 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-387c-q32m-5px7 | CVE-2026-158492 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-x8hp-w6mc-grmc | CVE-2026-159744 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-9hp9-gpw4-7xxw | CVE-2026-153957 | medium | The Capture File Properties dialog in 5.0.0 and 4.6.0 to 4.6.10 could leak NTLM credentials on... |
| GHSA-95fw-v8cx-3876 | CVE-2026-152843 | medium | Multiple protocol dissector crashes in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-pm58-2v2x-8pjg | CVE-2026-152845 | medium | XMPP protocol dissector memory leak in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-32rr-v37m-q5p6 | CVE-2026-152844 | medium | TCPCL protocol dissector crash in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-6rxr-58f2-jq5j | CVE-2026-152839 | medium | Multiple protocol dissector crashes in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-8p94-vrrf-j43v | CVE-2026-152842 | medium | Multiple protocol dissector hangs and memory leaks in 5.0.0 and 4.6.0 to 4.6.10 allows denial of... |
| GHSA-2mfv-qhh2-9qfp | CVE-2026-152838 | medium | Multiple protocol dissector crashes and infinite loops in 5.0.0 and 4.6.0 to 4.6.10 allows denial... |
| GHSA-9wh5-fvwm-r5x7 | CVE-2026-152841 | medium | TTL file parser memory exhaustion in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-v62v-5x72-cgx6 | CVE-2026-152837 | medium | Multiple protocol dissector crashes in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-qpwv-vpwm-w7v9 | CVE-2026-152840 | medium | Multiple protocol dissector crashes in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-5vjh-pr7r-hgx2 | CVE-2026-152834 | medium | ESP protocol dissector crash in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-g688-v8r7-464f | CVE-2026-152836 | medium | Multiple protocol dissector memory leaks and exhaustion in 5.0.0 and 4.6.0 to 4.6.10 allows... |
| GHSA-vqww-86jv-m5hw | CVE-2026-152835 | medium | Multiple protocol dissector infinite loops in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |
| GHSA-qgw5-fjx5-j5q8 | CVE-2026-152833 | medium | SPDY and IMF protocol dissector crashes in 5.0.0 and 4.6.0 to 4.6.10 allows denial of service |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| St. Elizabeth Healthcare | N0n | US | 2026-12-28T01:29:37.457806+00:00 |
| Med Center Health | N0n | US | 2026-12-28T01:28:59.200823+00:00 |
| CentraState Healthcare System | N0n | US | 2026-12-28T01:28:21.416519+00:00 |
| Antidote Health Plan of Arizona | N0n | US | 2026-12-28T01:27:43.224334+00:00 |
| Abbott Northwestern Hospital | N0n | US | 2026-12-28T01:27:05.535296+00:00 |
| AvMed | N0n | US | 2026-12-28T01:26:25.057678+00:00 |
| Alliant Health Plans | N0n | US | 2026-12-28T01:25:47.331998+00:00 |
| GC Biopharma | incransom | KR | 2026-12-28T02:06:37.787172+00:00 |
| All K Dental Group of Menifee | bravox | US | 2026-12-27T18:45:00.817977+00:00 |
| Bedford Swan Hotel and Thermal Spa | rhysida | GB | 2026-12-27T16:13:24.326181+00:00 |
| DBESL | emperador | NG | 2026-12-27T15:21:40.916227+00:00 |
| aeonsemi.com | m3rx | US | 2026-12-27T14:08:10.397244+00:00 |
| Carlisle High School | rhysida | US | 2026-12-27T13:19:47.826502+00:00 |
| aliribio.com | everstake |  | 2026-12-27T11:36:59.732345+00:00 |
| Ventura Securities Limited | Ammit | IN | 2026-12-27T11:17:26.503197+00:00 |
| Careernet | gunra | KR | 2026-12-27T10:57:25.991738+00:00 |
| Lucinova | gunra | KR | 2026-12-27T10:57:28.426306+00:00 |
| Winnitex | gunra | HK | 2026-12-27T10:57:19.749918+00:00 |
| Uknowbooks | gunra | KR | 2026-12-27T10:57:18.330308+00:00 |
| Teuto Bauelemente GmbH | gunra | DE | 2026-12-27T10:56:58.924071+00:00 |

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
| 35.206.140.186 | 9 |
| 66.132.172.214 | 9 |
| 71.6.199.23 | 9 |
| 85.217.140.0 | 9 |
| 85.217.149.30 | 9 |
| 85.217.149.41 | 9 |
| 85.217.149.61 | 9 |
| 85.217.149.66 | 9 |
| 167.94.146.56 | 9 |
| 167.94.146.58 | 9 |
| 193.47.62.152 | 9 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 2.57.122.165 | 8 |
| 31.14.32.8 | 8 |
| 35.206.147.18 | 8 |
| 35.210.19.110 | 8 |
| 35.210.36.43 | 8 |
| 35.210.185.128 | 8 |

### OpenPhish (live phishing URLs)
- https://webkgi.weebly.com/
- https://remspectrum.weebly.com/
- https://g5.lu/gk9gk
- https://www.roblox.com.pt/users/772612524948/profile
- https://76977.com/wap1
- https://md5dev.online/style.html
- https://www.roblox.com.et/users/9798061238/profile
- https://bn3e-1.karlyramo544307gwh9bpfk.workers.dev/
- https://books-facebook.blogspot.com/
- https://www.books-facebook.blogspot.com/
- https://www.roblox.com.pt/users/629877522606/profile
- https://g5.lu/kt5g6
- https://netflix-login.blogspot.com/
- https://www.roblox.com.pt/games/1537690962/Bee-Swarm-Simulator?privateServerLinkCode=67284499144863651152154472308951
- https://gemixni-exchaxnge.gitbook.io/
- https://jo-facebook.blogspot.com/
- https://midasbuy-top-up-global-event.cc.cd/
- https://www.roblox.com.in/users/936770717/profile
- https://www.roblox.com.in/games/16732694052/FischFISCHMAS?privateServerLinkCode=65666848821546748344170712602358
- https://www.roblox.com.in/share?code=6a7f4cb5e327d436f9cdd119bad6eba9&type=Server

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 8.7 | https://vinted.oferta73289.click/sony-alpha-6400-statyw-64-gb/obrmamgz0rae |
| 7.8 | https://prestamo-personal-enlineaa.vercel.app/ |
| 7.6 | https://santanderuk.replit.app/ |
| 7.7 | http://allegrolokalnie.oferta9302612387.cfd/oferta/id-slfg0k1oe-steam-deck-lcd-1tb |
| 8.7 | https://olx.oferta73289.click/jura-e8-ekspres-do-kawy-jak-nowy/bityil9u3ies |
| 7.2 | https://elster-datenverwaltung.cc/ |
| 8.8 | https://allegro.oferta73289.click/jura-e8-ekspres-do-kawy-jak-nowy/bityil9u3ies |
| 8.8 | https://vinted.oferta73289.click/jura-e8-ekspres-do-kawy-jak-nowy/bityil9u3ies |
| 8.4 | https://flutterkin.vercel.app/login/ |
| 8 | https://allegrolokalne.rarerose108.sbs/2x8vvt44zs |
| 8.7 | https://allegro.oferta73289.click/sony-alpha-6400-statyw-64-gb/obrmamgz0rae |
| 8.8 | https://allegrolokalnie.oferta73289.click/sony-alpha-6400-statyw-64-gb/obrmamgz0rae |
| 6.8 | https://allegrolokalnie.sd-offer43608.sbs/ |
| 7.8 | https://flutterkin.vercel.app/ |
| 6.2 | http://allegro.approvedfuture.sbs/v1gu4q |
| 8 | http://allegrolokalne.rarerose108.sbs/4pz2t4 |
| 8.7 | https://olx.oferta73289.click/sony-alpha-6400-statyw-64-gb/obrmamgz0rae |
| 3.7 | https://vh482.timeweb.ru/parking/?ref=cr304708.tw1.ru |
| 6.8 | http://allegrolokalne.rarerose108.sbs/o69vlze91t |
| 7.5 | https://allegrolokalnie.oferta73289.click/jura-e8-ekspres-do-kawy-jak-nowy/bityil9u3ies |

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
- 1.13.79.144
- 1.14.1.5
- 1.15.135.116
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
- 1.234.27.159
- 1.234.53.65
- 1.235.183.146
- 1.235.192.130
- 1.235.192.131
- 1.235.192.214

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.15.14.29
- 1.168.173.248
- 1.183.225.6
- 1.192.129.106
- 1.193.63.233
- 1.193.63.234
- 1.197.253.101
- 1.204.32.226
- 1.213.214.233
- 1.233.158.9
- 1.24.16.102
- 1.24.16.11
- 1.24.16.110
- 1.24.16.114
- 1.24.16.117
- 1.24.16.121
- 1.24.16.123
- 1.24.16.125
- 1.24.16.127

## News (last ~36h, across outlets)
### The Hacker News
- [Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html)
- [Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html)
- [Critical Apache ActiveMQ Flaw Allows Unauthenticated RCE on Brokers with WebSockets Enabled](https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html)
- [Halo Takes Its Entire Hosted PSA Platform Offline After a No-Login Exploit for HaloPSA Goes Public](https://thehackernews.com/2026/12/halo-takes-its-entire-hosted-psa.html)
- [Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks](https://thehackernews.com/2026/12/vim-flaw-can-run-commands-when-users.html)

### BleepingComputer
- [Vodafone data breach exposes banking details of some UK customers](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/)
- [Rogers warns of data breach impacting internet and TV customers](https://www.bleepingcomputer.com/news/security/rogers-warns-of-data-breach-impacting-internet-and-tv-customers/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [[VIRTUAL EVENT] Know Your Attack Surface: Getting Ahead of Cyber Threats](https://www.darkreading.com/events/virtual-event-know-your-attack-surface-getting-ahead-of-cyber-threats)

### SecurityWeek
- [UK Telecommunications Company Vodafone Says Digital Business Hit by a Cyberattack](https://www.securityweek.com/uk-telecommunications-company-vodafone-says-digital-business-hit-by-a-cyberattack/)
- [Blackboard Breach Triggers Global Learning Platform Outage](https://www.securityweek.com/blackboard-breach-triggers-global-learning-platform-outage/)
- [Dutch Court Bans Sales of Meta Glasses in the Netherlands Over Privacy Concerns](https://www.securityweek.com/dutch-court-bans-sales-of-meta-glasses-in-the-netherlands-over-privacy-concerns/)
- [PaperCut NG/MF Zero-Days Exploited in AI-Assisted Attacks](https://www.securityweek.com/papercut-ng-mf-zero-days-exploited-in-ai-assisted-attacks/)
- [Canadian Telecom Giant Rogers Discloses Second Data Breach of 2026](https://www.securityweek.com/canadian-telecom-giant-rogers-discloses-second-data-breach-of-2026/)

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