# Winjit Daily TI Digest — 2026-12-12

_Auto-generated. Window: last ~24h. Fetched at 2026-12-12T17:53:21.218425+00:00Z_

**At a glance:** 1 new KEV · 93 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-140097 | Vite | Vite | Vite Improper Encoding or Escaping of Output Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-150421 | 10.0 | n/a | A vulnerability was found in WAVLINK WL-WN570HA1-B and WL-WN570HA2 M_V260622. This impacts an unknown function of the file /protocol.csp of the component Login Handler. The manipulation results in mis |
| CVE-2026-150314 | 9.9 | 0.8% | Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted clients, incus-user local users, or OCI image authors to execute code as host root by injecting environment vari |
| CVE-2026-150320 | 9.9 | 0.7% | Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted project users to read and write host devices by opening device nodes through the root file transfer helper. Atta |
| CVE-2026-150336 | 9.9 | 0.7% | Incus before 7.7.0 contains a file API and SFTP helper that enters an instance's root filesystem before the C library finishes initializing, so locale and name service modules are loaded from instance |
| CVE-2026-150340 | 9.9 | 0.9% | Incus before 7.7.0 contains a path traversal and symlink-following vulnerability that allows project-scoped clients to read and write arbitrary host files as root through backups, image publishing, st |
| CVE-2026-150346 | 9.9 | 0.7% | Incus before 7.7.0 fails to enforce the block.create_options restriction on instance root volumes, allowing restricted project users to pass arguments to a root-run filesystem formatter. Attackers can |
| CVE-2026-150350 | 9.9 | 0.6% | Incus before 7.7.0 contains an authorization bypass vulnerability that allows restricted clients to create custom volumes in the default project by importing instance backups declaring dependent disk  |
| CVE-2026-150683 | 9.9 | n/a | Incus before 7.7.0 contains an authentication bypass vulnerability that allows restricted TLS certificate holders to impersonate other users by supplying X-Incus-forwarded-* headers on forwarded clust |
| CVE-2026-150684 | 9.9 | n/a | Incus before 7.7.0 contains a privilege escalation vulnerability that allows restricted CA-issued clients to bypass project restrictions when core.trust_ca_certificates is enabled. Attackers can delet |
| CVE-2026-144346 | 9.8 | 1.4% | The JetAppointment (jet-appointments-booking) plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 2.5.3 via deserialization of untrusted input in the appoi |
| CVE-2026-150443 | 9.8 | 0.7% | tedious from 1.3.0 before 20.4.2 contains an SQL injection vulnerability that allows attackers to inject T-SQL by supplying column names containing unescaped closing brackets to BulkLoad.addColumn().  |
| CVE-2025-8387 | 9.8 | 0.9% | The Zombify plugin for WordPress is vulnerable to arbitrary file uploads due to missing file type validation in the zf_createFileFromChunks function in all versions up to, and including, 1.7.5. This m |
| CVE-2026-150649 | 9.8 | n/a | Letta through 0.16.8 contains an insecure default configuration in compose.yaml that exposes the letta_db PostgreSQL superuser on port 5432 with default letta/letta credentials. Remote unauthenticated |
| CVE-2026-150514 | 9.6 | 0.4% | Wollomatic socket-proxy 1.8.0 before 1.13.0 contains an incorrect authorization vulnerability that allows permitted clients to bypass the -allowbindmountfrom restriction because checkBindMountRestrict |
| CVE-2026-149991 | 9.1 | 1.2% | Ocelot through 25.0.3 contains an incorrect comparison vulnerability in IPSecurityPolicy.Security that allows unauthenticated remote attackers to bypass route IPBlockedList restrictions by connecting  |
| CVE-2026-150330 | 9.1 | 0.4% | Incus before 7.7.0 contains improper restriction checks on NICs, networks, zones and ACLs that allow restricted project clients and instance root users to manipulate host interfaces and other projects |
| CVE-2026-150206 | 8.8 | 0.7% | Seafile Seafevents through 13.0.32 and 14.0.0 through 14.0.12 contains an SQL injection vulnerability in create_fileuuidmap_by_uuid() that allows authenticated users to read arbitrary database values  |
| CVE-2026-72002 | 8.8 | 0.3% | Homarr from 1.65.0 prior to 2.5.0 contains a cross-site request forgery vulnerability in the MCP OAuth authorization endpoint that allows unauthenticated attackers to obtain a persistent API key bound |
| CVE-2026-150304 | 8.8 | 2.6% | AzuraCast through 0.24.1 contains a command injection vulnerability where a media file name with a line break is written verbatim into the Liquidsoap playlist file. A station user with only Manage Sta |
| CVE-2026-150337 | 8.8 | 0.2% | Incus before 7.7.0 contains multiple flaws in incusd where root-run code trusts user-controlled resources, including unverified rsync transfer socket peers, path-based proxy socket ownership, attacker |
| CVE-2026-150357 | 8.8 | 0.7% | 53AIHub through 0.5.5 contains a missing authorization vulnerability that allows authenticated common users to call administrator-only tenant user-management endpoints under /api/users. Attackers can  |
| CVE-2026-150494 | 8.8 | 0.9% | Source review identified potential unauthorized OAuthClient lifecycle operations in the reviewed RHODS/OpenDataHub Operator. An annotated Secret in a tenant namespace can cause its SecretGenerator to  |
| CVE-2026-150496 | 8.8 | 0.9% | Source review identified potential privilege escalation through the AgenticRun API bundled with Lightspeed Operator. Its schema permits Secret references, skills images and MCP endpoints that may be p |
| CVE-2026-150505 | 8.8 | 0.7% | Cockpit CMS before 2.14.2 contains an unrestricted file upload vulnerability in modules/Assets/bootstrap.php that allows users with assets/upload permission to store executable PHP files. Attackers ca |
| CVE-2026-150511 | 8.8 | 0.7% | Wiki.js 3.0.0 before 3.3.1 contains a link following vulnerability in the Git storage module that allows attackers with repository write access to write files inside the .git directory. Attackers can  |
| CVE-2026-9020 | 8.8 | n/a | The Simple User Registration plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 6.8 This is due to a missing role validation on the wp_field array before  |
| CVE-2026-150669 | 8.8 | n/a | Nezha Dashboard from 2.1.0 before 2.6.0 contains an incorrect authorization vulnerability in createCron and updateCron that allows personal access token holders to schedule commands without the nezha: |
| CVE-2026-150332 | 8.5 | 0.3% | Incus before 7.7.0 contains an improper authorization vulnerability that allows restricted project clients to read, replace and destroy other projects' images by abusing fingerprint-based image sharin |
| CVE-2026-150333 | 8.5 | 0.5% | Incus before 7.7.0 contains multiple authorization bypass vulnerabilities that allow restricted clients to perform instance, snapshot and image operations without the required permissions. Attackers c |
| CVE-2026-150334 | 8.5 | 0.5% | Incus before 7.7.0 contains an authorization bypass vulnerability in storage volume, backup and bucket API paths that skip project restrictions or match objects by non-unique names. Restricted or per- |
| CVE-2026-150681 | 8.5 | n/a | Incus before 7.7.0 contains a project restriction bypass vulnerability in AllowProfileUpdate and allowInstanceUpdate that allows restricted project users to store blocked configuration by exploiting a |
| CVE-2026-150682 | 8.5 | n/a | Incus from 7.3.0 before 7.7.0 contains an authorization bypass vulnerability in Router.isRestrictedTLS that treats client certificate fingerprints missing from the certificate cache as unrestricted. C |
| CVE-2026-150344 | 8.4 | 0.5% | Incus before 7.7.0 miscomputes device numbers for the container tpm resource manager node (pathrm), allowing containers to access another TPM's resource manager. Clients able to add tpm devices in res |
| CVE-2026-149959 | 8.3 | 0.4% | Kite before 0.19.0 contains a cross-site WebSocket hijacking vulnerability because the shared upgrader in pkg/wsutil/wsutil.go accepts every request origin. Attackers controlling a same-site page can  |
| CVE-2026-150680 | 8.3 | n/a | OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Comlink Telehealth module's moduleConfig.php that allows any authenticated user to overwrite telehealth configuration. Attack |
| CVE-2026-150321 | 8.2 | 0.6% | Incus before 7.7.0 contains a path traversal vulnerability that allows project-confined users to delete other projects' instance snapshots by importing a backup containing a snapshot named '..'. On di |
| CVE-2026-56106 | 8.1 | 0.6% | Iocharger firmware before 20261027 contains a missing authentication vulnerability in the ctrl202 driver board control service, which accepts checksum-only UDP messages on all interfaces. Attackers on |
| CVE-2026-150318 | 8.1 | 0.4% | Incus before 7.7.0 contains a MAC filtering bypass because the host bridge records a spoofed source MAC against the sending port before security.mac_filtering drops the frame. An attacker with root in |
| CVE-2026-150322 | 8.1 | 0.8% | Incus before 7.7.0 contains a path traversal vulnerability that allows restricted project users to write outside their project by importing a btrfs optimized backup containing a symlink. Attackers can |
| CVE-2026-150341 | 8.1 | 0.9% | Incus before 7.7.0 contains an authentication bypass vulnerability that allows remote attackers to access the API by presenting any JWT signed by the configured OIDC issuer when oidc.audience is unset |
| CVE-2026-150139 | 8.1 | 0.8% | An integer overflow flaw was found in GStreamer's IIR equalizer plugins (gst-plugins-good before 1.28.10). Processing audio with an extremely large number of channels leads to an out-of-bounds write t |
| CVE-2026-150504 | 8.1 | 1.1% | Wizarr 2025.7.5 before 2026.12.0 contains an authentication bypass vulnerability that allows attackers knowing an admin password to skip the passkey second factor via /complete-2fa. Attackers can subm |
| CVE-2026-150513 | 8.1 | 0.4% | Luzifer nginx-sso before 0.27.8 contains an incorrect authorization vulnerability that allows authenticated users to bypass ACL group deny rules depending on group ordering. Because checkAccess in acl |
| CVE-2026-150515 | 8.1 | 0.5% | Hacdias WebDAV before 5.14.2 contains an authorization bypass vulnerability that allows users to evade path rules because newRequest and Rule.Matches evaluate unresolved request paths. Attackers can s |
| CVE-2026-150516 | 8.1 | 0.5% | Hacdias WebDAV 5.14.2 before 5.15.1 contains an incorrect authorization vulnerability in UserPermissions.allowedAt in lib/permissions.go that applies broader path rules to bare collection requests. At |
| CVE-2026-148824 | 8.1 | 1.3% | The AliNext – AliExpress Dropshipping Plugin for WooCommerce plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 3.7.6 via the 'controller' parameter param |
| CVE-2026-121654 | 8.1 | n/a | The Complianz | GDPR/CCPA Cookie Consent plugin for WordPress is vulnerable to unauthenticated Arbitrary File Read in versions up to, and including, 7.5.8 The cookie-blocker output filter scans render |
| CVE-2026-150644 | 8.1 | n/a | Hanko before 3.2.2 contains a use of default cryptographic key vulnerability that allows unauthenticated attackers to take over accounts on deployments that do not set secret_keys. Attackers can forge |
| CVE-2026-150001 | 8.0 | 0.6% | vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a stored cross-site scripting vulnerability in video posts because getVideoFromUrl() lacks an end anchor and  |
| CVE-2026-22670 | 8.0 | 0.5% | Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth LE users to run code as root by uploading unsigned update archives. Attackers with |
| CVE-2026-150663 | 7.8 | n/a | PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability because JsonConverter.json2object passes stored JSON 'data' fields to eval(). |
| CVE-2026-150664 | 7.8 | n/a | PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains an insecure deserialization vulnerability in load_layout_state() that uses pickle.load() on dock layout file |
| CVE-2026-150665 | 7.8 | n/a | PyMoDAQ before 4.4.13, before 5.1.15, 5.2.0 before 5.2.14, and 5.3.0 before 5.3.10 contains a code execution vulnerability in the XML settings reader, which passes parameter attributes to eval() in el |
| CVE-2026-150316 | 7.7 | 0.7% | Incus from 6.0.0 before 6.0.8 contains an argument injection vulnerability that allows restricted clients to read arbitrary host files by crafting smbios11.<key> configuration key names containing arg |
| CVE-2026-150325 | 7.7 | 0.5% | Incus before 7.7.0 allows arbitrary file writes in incus file pull -r and incus storage volume file pull -r on case-insensitive client file systems, because symlink tracking compares path strings case |
| CVE-2026-149978 | 7.5 | 0.8% | Bastillion before 6.0.5 contains an insufficient session expiration vulnerability in the /admin/terms.ws terminal WebSocket because SecureShellWS checks authentication only in onOpen(). Users with an  |
| CVE-2026-149986 | 7.5 | 1.0% | Mailu before 2024.06.74 contains an incorrect authorization vulnerability in its Nginx configuration that allows unauthenticated attackers to bypass the /internal route restriction via the unanchored  |
| CVE-2026-16795 | 7.5 | 0.6% | The Quiz Maker Business, Developer, and Agency plugins for WordPress is vulnerable to SQL Injection via the 'user_id' parameter in all versions up to, and including, 8.8.6 (Business), up to, and inclu |
| CVE-2026-150135 | 7.5 | 1.3% | Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulnerability in sudo_logsrvd that allows unauthenticated remote attackers to crash the log server. Attackers can send an AlertMessage f |
| CVE-2026-150310 | 7.5 | 0.8% | pypdf before 7.2.0 does not limit the size of lookup tables built for images using the /Indexed color space, leading to excessive memory consumption. Attackers can craft a PDF containing /Indexed imag |
| CVE-2026-150312 | 7.5 | 0.8% | pypdf before 7.2.0 contains an uncontrolled resource consumption vulnerability that allows attackers to cause large memory usage through crafted CMap entries in PDF files. Attackers can supply a PDF w |
| CVE-2026-150324 | 7.5 | 0.2% | Incus before 7.7.0 contains an information exposure vulnerability in incus webui that allows local users to read the proxy access token from process command lines. Attackers can read the token and por |
| CVE-2026-150360 | 7.5 | 0.9% | TurboGears tg2 through 2.5.1 contains a path traversal vulnerability in StaticsMiddleware that allows unauthenticated attackers to read arbitrary files on Windows hosts. Attackers can send GET request |
| CVE-2026-150447 | 7.5 | 1.0% | parse-nested-form-data from 1.0.0 before 1.1.0 contains an inefficient algorithmic complexity vulnerability in parseFormData that allows unauthenticated remote attackers to block the Node.js event loo |
| CVE-2026-150285 | 7.5 | 0.6% | A weakness has been identified in Imou LC-TA4D 3.010.0000000.1.R.250704. Affected is an unknown function of the component RTSP Request Header Handler. Executing a manipulation can lead to resource con |
| CVE-2026-149593 | 7.5 | 1.1% | The Location Weather – WordPress Weather Forecast, Air Quality & Weather Widget plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 3.1.2 via the 'attribut |
| CVE-2026-150287 | 7.5 | 0.6% | A vulnerability was detected in Imou LC-TA4D 3.010.0000000.1.R.250704. Affected by this issue is some unknown functionality of the component RTSP OPTIONS Header Handler. The manipulation results in re |
| CVE-2026-150288 | 7.5 | n/a | A flaw has been found in Imou LC-TA4D 3.010.0000000.1.R.250704. This affects an unknown part of the component RTSP OPTIONS Header Handler. This manipulation causes allocation of resources. The attack  |
| CVE-2026-92614 | 7.5 | 0.6% | The Events Manager – Calendar, Bookings, Tickets, and more! plugin for WordPress is vulnerable to Missing Authorization leading to Account Takeover in all versions up to, and including, 7.4.3 The vuln |
| CVE-2026-132253 | 7.5 | n/a | The wpDataTables – WordPress Data Table, Dynamic Tables & Table Charts Plugin plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 6.6.1.2 via the excelBas |
| CVE-2026-150420 | 7.5 | n/a | A vulnerability has been found in Wavlink WL-WN570HA1B, WL-WN570HA2 and WL-WN575A3-B M_V260622/A3_V260724. This affects an unknown function of the file /cgi-bin/upload_settings.cgi of the component Up |
| CVE-2026-150640 | 7.5 | n/a | Soul before 0.14.3 contains an uncaught exception vulnerability that allows unauthenticated remote attackers to terminate the server process with one malformed WebSocket frame. Attackers can send a pr |
| CVE-2026-150650 | 7.5 | n/a | openIMIS before 26.10.2 and 1.8.1 contains a path traversal vulnerability in the reportbro/preview endpoint, letting attackers read arbitrary files through an unvalidated key parameter. Attackers can  |
| CVE-2026-150652 | 7.5 | n/a | league/commonmark from 0.6.0 before 2.9.1 contains a regular expression denial of service vulnerability in the FencedCodeStartParser backtick fence pattern that allows unauthenticated attackers to exh |
| CVE-2026-150653 | 7.5 | n/a | League CommonMark from 2.6.0 before 2.9.1 contains a denial of service vulnerability in DelimiterStack::processDelimiters because delimiter processor cache keys embed raw run lengths, leaving the key  |
| CVE-2026-150671 | 7.5 | n/a | Nezha Dashboard before 2.6.0 contains a memory exhaustion vulnerability in ServeNAT that allows unauthenticated attackers to crash the process by sending oversized NAT request bodies. Attackers can se |
| CVE-2026-150677 | 7.5 | n/a | PdfPig through 0.1.16 contains an uncontrolled recursion vulnerability in Page.GetOptionalContentsRecursively that allows attackers to crash applications by supplying deeply nested marked content. Att |
| CVE-2026-150685 | 7.5 | n/a | Incus before 7.7.0 contains an improper certificate revocation vulnerability that allows revoked or removed client and cluster certificates to retain access through flawed CRL, trust store, and token  |
| CVE-2026-150674 | 7.4 | n/a | better-auth 1.3.7 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability in the emailOTP plugin that allows unauthenticated attackers to reset victims' pass |
| CVE-2026-150675 | 7.4 | n/a | @better-auth/electron 1.5.0-beta.12 before 1.7.16 and 1.8.0-beta.0 before 1.8.0-beta.5 contains an authentication bypass vulnerability that lets attackers skip two-factor authentication using desktop  |
| CVE-2026-150507 | 7.3 | 0.2% | Leafmap 0.17.1 before 0.64.8 contains an insecure deserialization vulnerability in maxar_items() in leafmap/stac.py that allows local attackers to execute code as another user. Attackers can pre-creat |
| CVE-2026-150085 | 7.2 | 1.2% | XOOPS Tad Assignment developed by the Information Center, Bureau of Education, Tainan City Government has a Code Injection vulnerability. Privileged remote attackers can inject PHP code to execute arb |
| CVE-2026-150086 | 7.2 | 1.5% | XOOPS Tad Evaluation developed by the Information Center, Bureau of Education, Tainan City Government has an OS Command Injection vulnerability. Privileged remote attackers can inject OS commands to e |
| CVE-2026-137118 | 7.2 | 0.6% | The Easy SwipeBox plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (an <a href>) submitted via wp-comments-post.php' parameter in all versions up to, and including, 1 |
| CVE-2026-147720 | 7.2 | 0.5% | The Error Log Viewer by BestWebSoft plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'log line' parameter in all versions up to, and including, 1.1.8 due to insufficient input |
| CVE-2026-149866 | 7.2 | 0.7% | The Custom Checkout Fields for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'order_alg_wc_checkout_field_1' parameter in all versions up to, and including, 1.9 |
| CVE-2026-144398 | 7.2 | 0.5% | The 워드프레스 결제 심플페이 – 우커머스 결제 플러그인 plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'refund_bank_account' parameter in all versions up to, and including, 5.7.3 due to insufficie |
| CVE-2026-150313 | 7.1 | 0.4% | Incus before 7.7.0 contains an authorization flaw in the guest API that allows a caller inside an instance to be answered as another instance by exploiting pid reuse. Attackers can hold connections fr |
| CVE-2026-150638 | 7.1 | n/a | changedetection.io before 0.60.3 contains a cross-site request forgery vulnerability because state-changing actions such as /delete, /settings/reset-api-key and /tags/delete_all are registered as GET  |
| CVE-2026-150648 | 7.1 | n/a | SGLang 0.5.9 through 1.0.0 with the Mori disaggregation backend contains a missing authentication vulnerability in MoriKVManager's bootstrap worker, which accepts REGISTER and TRANSFER messages from a |
| CVE-2026-149759 | 7.0 | 0.3% | A flaw was found in the DVI backend of Evince. When decoding packed glyphs from a PK font, attacker-controlled run counts can overflow a signed integer and cause a heap out-of-bounds write. Opening a  |
| CVE-2026-150297 | 7.0 | 0.3% | SiYuan before 3.9.0 contains a cross-site scripting vulnerability that allows attackers to execute scripts by embedding event-handler attributes in document attributes carried into PDF and image expor |
| CVE-2026-150678 | 7.0 | n/a | Gitoxide gix before 0.91.0 contains a trust bypass vulnerability in ThreadSafeRepository::open_from_paths that keeps repository-local config at full trust after worktree-induced trust demotion. Attack |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-xmm2-2v7h-vf94 | CVE-2026-9020 | high | The Simple User Registration plugin for WordPress is vulnerable to Privilege Escalation in all... |
| GHSA-8gwr-wqg2-q3wq | CVE-2026-76575 | medium | The Jetpack – WP Security, Backup, Speed, & Growth plugin for WordPress is vulnerable to Stored... |
| GHSA-vxqr-6xvq-986p | CVE-2026-150420 | high | A vulnerability has been found in Wavlink WL-WN570HA1B, WL-WN570HA2 and WL-WN575A3-B M_V260622... |
| GHSA-fjxq-8q4p-73xv | CVE-2026-150419 | medium | A flaw has been found in WireMock up to 3.13.2/4.0.0-beta.44. The impacted element is the... |
| GHSA-h868-cr9g-qmhj | CVE-2026-150417 | low | A security vulnerability has been detected in MinIO up to RELEASE.2025-10-15T17-29-55Z. Impacted... |
| GHSA-j2hf-gf7w-2rmw | CVE-2026-150418 | medium | A vulnerability was detected in WPManageNinja FluentSnippets Plugin up to 10.58 on WordPress. The... |
| GHSA-86wv-jm4f-4hmm | CVE-2026-150116 | low | A flaw was found in Red Hat OpenShift, where a TemplateInstance with a username-only requester... |
| GHSA-xwrg-354r-r28r | CVE-2026-132253 | high | The wpDataTables – WordPress Data Table, Dynamic Tables & Table Charts Plugin plugin for... |
| GHSA-9gmm-89w6-6cw4 | CVE-2026-148820 | high | Cross-Site Request Forgery (CSRF) vulnerability in Extend Themes Kubio AI Page Builder kubio... |
| GHSA-vr3c-935q-gf97 | CVE-2026-121654 | high | The Complianz | GDPR/CCPA Cookie Consent plugin for WordPress is vulnerable to unauthenticated... |
| GHSA-vgxh-w3h2-p4rp | CVE-2026-148727 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-r4p6-m4mr-fcr8 | CVE-2025-11982 | low | The Export All URLs plugin for WordPress is vulnerable to CSV Injection in all versions up to,... |
| GHSA-52ch-8hpj-xvhm | CVE-2026-148733 | high | Cross-Site Request Forgery (CSRF) vulnerability in WebAppick Discount Rules for WooCommerce –... |
| GHSA-66cx-4wv4-mv6f | CVE-2026-148645 | high | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-5q3p-94q9-f5r4 | CVE-2026-148723 | high | Cross-Site Request Forgery (CSRF) vulnerability in WP ManageNinja LLC Fluent Booking fluent... |
| GHSA-qrr6-h686-phfv | CVE-2026-92614 | high | The Events Manager – Calendar, Bookings, Tickets, and more! plugin for WordPress is vulnerable to... |
| GHSA-r53h-x88h-44h9 | CVE-2026-150570 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-gfcq-x4c4-3m63 | CVE-2026-150569 | medium | Missing Authorization vulnerability in RomanCode MapSVG mapsvg-lite-interactive-vector-maps... |
| GHSA-q959-28cq-89wc | CVE-2026-150561 | high | Cross-Site Request Forgery (CSRF) vulnerability in E-goi Smart Marketing SMS and Newsletters... |
| GHSA-r3p9-5582-qvv9 | CVE-2026-150568 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-9r8w-p76q-rg8x | CVE-2026-150556 | medium | Insertion of Sensitive Information Into Sent Data vulnerability in Podlove org Podlove Podcast... |
| GHSA-jjwq-pgwr-fjwg | CVE-2026-150415 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-rg9m-87jx-489w | CVE-2026-150553 | medium | Missing Authorization vulnerability in DigitalME eRoom eroom-zoom-meetings-webinar allows... |
| GHSA-7x7w-8px2-v5qw | CVE-2026-150555 | medium | Missing Authorization vulnerability in Podlove org Podlove Podcast Publisher podlove-podcasting... |
| GHSA-g6hc-hx83-c5p9 | CVE-2026-150288 | high | A flaw has been found in Imou LC-TA4D 3.010.0000000.1.R.250704. This affects an unknown part of... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Donor Alliance | rhysida | US | 2026-12-12T10:50:32.800858+00:00 |
| OCR | rhysida |  | 2026-12-12T10:49:36.464159+00:00 |
| aafaq.ae | lockbit5 | AE | 2026-12-12T08:15:22.540307+00:00 |
| Hunton Andrews Kurth | SilentRansomGroup | US | 2026-12-12T08:00:22.740010+00:00 |
| Industries of the Blind | Shard | US | 2026-12-12T07:00:28.856759+00:00 |
| Madrone Environmental Services | Shard | CA | 2026-12-12T06:59:49.519156+00:00 |
| City of Moraine | Shard | US | 2026-12-12T06:59:12.287270+00:00 |
| Supply Chain Services International | Shard | US | 2026-12-12T06:58:34.607632+00:00 |
| Circuit Tech Inc | Shard | CA | 2026-12-12T06:57:57.661250+00:00 |
| American Global Logistics | Shard | US | 2026-12-12T06:57:07.311164+00:00 |
| Santa Clara Pueblo | Shard | US | 2026-12-12T06:56:20.030346+00:00 |
| CONSPEC Controls | Shard | US | 2026-12-12T06:55:35.277895+00:00 |
| CommunityHealth | Shard | US | 2026-12-12T06:54:57.938431+00:00 |
| Tennsco | Wallstreet | US | 2026-12-12T04:28:32.130574+00:00 |
| Pizza Hut, LLC | Inception | US | 2026-12-12T03:22:23.378794+00:00 |
| Fallon County Federal Credit Union | akira | US | 2026-12-12T08:59:08.387377+00:00 |
| Bob Rogers Travel, Inc | akira | US | 2026-12-12T08:58:48.577737+00:00 |
| First Stop Health | Redwire | US | 2026-12-12T07:59:58.656235+00:00 |
| Wellnite | Redwire | US | 2026-12-12T07:59:21.933116+00:00 |
| busykid.com | Kotik | US | 2026-12-12T04:22:05.098155+00:00 |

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
| 103.48.192.48 | 9 |
| 167.71.8.90 | 9 |
| 193.47.62.149 | 9 |
| 193.47.62.153 | 9 |
| 27.150.188.148 | 8 |
| 45.17.39.120 | 8 |
| 45.61.187.220 | 8 |
| 50.84.211.204 | 8 |
| 64.62.197.137 | 8 |
| 66.132.172.186 | 8 |
| 74.225.156.91 | 8 |
| 77.87.40.114 | 8 |
| 77.239.124.212 | 8 |
| 91.92.199.36 | 8 |
| 93.123.109.183 | 8 |
| 95.58.255.251 | 8 |
| 96.78.175.36 | 8 |
| 102.220.45.186 | 8 |
| 103.53.158.121 | 8 |

### OpenPhish (live phishing URLs)
- https://www.instagramfollowers7894.blogspot.com/
- http://teuku.gamerstored.com/
- http://id3204.business-hub-agency.com/
- https://www.facebookverifyyouraccount.blogspot.com/
- https://pt-instagram.blogspot.com/
- https://www.pt-instagram.blogspot.com/
- https://verify-instagram-account.vercel.app/
- http://www.verify-instagram-account.vercel.app/
- http://finfo1-65tw.bolt.host/
- https://www.hadiahpemenang547.blogspot.com/
- http://traction-thermal-desorption-bioreme.vercel.app/
- http://id3202.business-hub-agency.com/
- http://4054152-12194947-291865730-94uhv69.pages.dev/
- http://zavluko-ravmari-kelmelo-bzu.pages.dev/
- https://instagram-clone-ivory-eight.vercel.app/
- https://app-facebook.vercel.app/
- https://8llah-9mi-bz89-wp4n8-11122026-aa.pages.dev/
- http://teke3aoeqxh-bczztjfkped-50d20ytszr3-fwchxhc.pages.dev/
- https://g9yq4fe-4kwtnot-yveyasz-xknr09e.pages.dev/
- http://63n1z-lp6-g5ly-3ogrx-11122026-aa.pages.dev/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.2 | https://www.gbtrustedsit.com/nozynx0o0gcv.php |
| 8.1 | https://evergreenbuildingsolutionscrownconstruction.vercel.app/?email=example%40example.example |
| 6.3 | https://www.lexaustralisabogados.cl/wp-includes/aav327.php |
| 6.5 | https://potvrdenie-emailu.click/uzivatel |
| 7 | http://allegro.offer82885.shop/ |
| 8.1 | https://site-isakejlow.godaddysites.com/ |
| 7.2 | http://allegro.hotspringleaf.sbs/j03g3lmm1yg |
| 7.2 | http://allegro.hotspringleaf.sbs/ |
| 7.2 | http://allegro.borderproven75.sbs/emktxlopsm0mn |
| 7.2 | http://allegro.borderproven75.sbs/ |
| 7.8 | https://sdfgete.eu.cc/ |
| 8.1 | https://att-103161-109671.square.site/ |
| 8 | https://xaman-wallt-extension.square.site/ |
| 7.8 | https://intellectual-expectations-212329.framer.app/ |
| 7 | https://localauthoritymethod.com/wp-includes/ID3/mailboxmt/ |
| 7 | https://localauthoritymethod.com/wp-includes/ID3/mailboxmt/ |
| 8.1 | https://www.customernew.pivotino.com/a/pages/login-phone.php/ |
| 4 | https://saribasambiental.com.br/active/ |
| 8 | http://allegro.napeager.sbs/ |
| 6.8 | https://allegro.napeager.sbs/de4nq0gx |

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
- 1.116.125.33
- 1.117.204.155
- 1.12.252.163
- 1.13.174.12
- 1.13.2.15
- 1.13.79.149
- 1.14.11.138
- 1.14.14.45
- 1.14.43.237
- 1.14.60.125
- 1.141.32.230
- 1.15.24.14
- 1.15.64.129
- 1.162.241.239
- 1.179.247.18
- 1.197.169.48
- 1.209.148.143
- 1.212.225.99

### CINS Army (poorly-rated IPs)
- 1.117.232.51
- 1.14.3.170
- 1.14.97.198
- 1.145.6.181
- 1.177.162.2
- 1.189.41.213
- 1.192.216.192
- 1.193.63.125
- 1.193.63.233
- 1.193.63.41
- 1.199.73.6
- 1.213.214.233
- 1.221.38.205
- 1.221.65.174
- 1.225.194.172
- 1.233.158.9
- 1.24.16.10
- 1.24.16.101
- 1.24.16.102
- 1.24.16.104

## News (last ~36h, across outlets)
### The Hacker News
- [Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)
- [HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains Offline](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)
- [NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)
- [Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)
- [Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html)
- [Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)
- [Inside Pentera Apps: How an AI Agent Reasons Through an Attack](https://thehackernews.com/2026/12/inside-pentera-apps-how-ai-agent.html)
- [GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)
- [SharePoint 0-Day Exploited 2 Months Pre-Patch, NetScaler Hit With Firmware-Resistant Bootkit](https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html)
- [GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)
- [Thai Opposition Leader's iPhone Hacked With Spyware Built to Survive Reboots and iOS Updates](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)
- [Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html)
- [Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html)

### BleepingComputer
- [EVE Online data breach exposes players' real-world identities](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)
- [AI-powered cyberattacks can be disrupted by Tetris, Breakout](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/)
- [Mobile Apps Are on the Front Line of Financial Cybercrime](https://www.bleepingcomputer.com/news/security/mobile-apps-are-on-the-front-line-of-financial-cybercrime/)
- [Ryanair data breach at payment provider impacts 500,000 passengers](https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/)
- [Logitech Harmony cloud outage leaves TV remotes unusable for days](https://www.bleepingcomputer.com/news/technology/logitech-harmony-cloud-outage-leaves-tv-remotes-unusable-for-days/)
- [Czech government shuts down IT systems to contain cyberattack](https://www.bleepingcomputer.com/news/security/czech-government-shuts-down-it-systems-to-contain-cyberattack/)
- [Unpatched critical orjson Python library flaws allow code execution](https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/)
- [FL Studio tells users 'please update' to fix code execution flaw](https://www.bleepingcomputer.com/news/security/fl-studio-tells-users-please-update-to-fix-code-execution-flaw/)
- [Police seize Chaos ransomware sites, confirm link to BlackSuit](https://www.bleepingcomputer.com/news/security/police-seize-chaos-ransomware-sites-confirm-link-to-blacksuit/)
- [Telecom is a Production System: Closing the Enterprise Security Blind Spot](https://www.bleepingcomputer.com/news/security/telecom-is-a-production-system-closing-the-enterprise-security-blind-spot/)
- [GitHub says hackers breached 4,300 internal repos in May incident](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/)
- [F5 warns of BIG-IP APM, AI security zero-days exploited in attacks](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days/)
- [Microsoft confirms Windows Hello issues after December updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-confirms-windows-hello-issues-after-december-updates/)
- [Hackers reportedly breach US Cyber Command, target Pentagon](https://www.bleepingcomputer.com/news/security/hackers-reportedly-breach-us-cyber-command-target-pentagon/)

### Krebs on Security
- [Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model](https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/)

### Dark Reading
- [International Police Take Down Chaos Ransomware, Arrest 4](https://www.darkreading.com/threat-intelligence/police-take-down-chaos-ransomware-arrest-4)
- [NemesIIS Exploitation Surges as Attackers Hunt for ASP.NET Keys](https://www.darkreading.com/vulnerabilities-threats/nemesiis-exploitation-surges-attackers-asp-net-keys)
- [GitHub Tightens Security For Development Workflows, But Threats Persist](https://www.darkreading.com/application-security/github-tightens-development-workflows-threats-persist)

### SecurityWeek
- [AI-Assisted Hunting Pushes GitHub Bug Bounty Payouts Near $1 Million](https://www.securityweek.com/ai-assisted-hunting-pushes-github-bug-bounty-payouts-near-1-million/)
- [In Other News: Cyber Command Hack, Celebrity Passports Exposed, Chinese Car Ban](https://www.securityweek.com/in-other-news-cyber-command-hack-celebrity-passports-exposed-chinese-car-ban/)
- [Your Board Knows the Cybersecurity Budget. Does It Know the Recovery Time?](https://www.securityweek.com/your-board-knows-the-cybersecurity-budget-does-it-know-the-recovery-time/)
- [IBM Eyes $30 Billion Quantum Business as Pressure Mounts to Modernize Encryption](https://www.securityweek.com/ibm-eyes-30-billion-quantum-business-as-pressure-mounts-to-modernize-encryption/)
- [GitHub Confirms Customer Data Stolen in May Cyberattack](https://www.securityweek.com/github-confirms-customer-data-stolen-in-may-cyberattack/)
- [Authorities Dismantle Chaos Ransomware Infrastructure](https://www.securityweek.com/authorities-dismantle-chaos-ransomware-infrastructure/)
- [Avant Data Breach Impacts Close to 11 Million People](https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/)
- [Palo Alto Firewalls Targeted via Newly Patched SAML Vulnerability](https://www.securityweek.com/palo-alto-firewalls-targeted-via-newly-patched-saml-vulnerability/)
- [Intel’s Etherscape Attack Turns Network Cards Into a VM Escape Route](https://www.securityweek.com/intels-etherscape-attack-turns-network-cards-into-a-vm-escape-route/)
- [Microsoft Ships Out-of-Band Fix for Another Exploited IIS Flaw](https://www.securityweek.com/microsoft-ships-out-of-band-fix-for-another-exploited-iis-flaw/)

### The Record
- [CISA failed to test cyber tools deployed to nearly 100 federal agencies, DHS watchdog says](https://therecord.media/cisa-failed-to-test-cyber-tools-deployed-to-100-federal-agencies)
- [Cyberattack on investment giant Principal bars millions from accessing retirement accounts](https://therecord.media/principal-investments-cyberattack-disruption-for-customers)
- [Think tank rejects idea of Cyber Force, saying it would ‘create new seams’](https://therecord.media/nasem-report-rejects-idea-cyber-force)
- [US Labor Department coordinating with states after cyberattacks on unemployment systems](https://therecord.media/dept-of-labor-coordinating-with-states-unemployment-incident)
- [Vulnerabilities in six countries’ immigration systems allow broad access to passports](https://therecord.media/passport-systems-breached-hacked-researcher-eaton-zveare)

### Infosecurity Magazine
- [China-Linked Hackers Exploit Microsoft SharePoint Bug Two Months Before Patch](https://www.infosecurity-magazine.com/news/china-hackers-exploit-microsoft/)
- [Microsoft Warns of Active Exploitation of a Second Critical ISS Flaw](https://www.infosecurity-magazine.com/news/microsoft-exploitation-critical-iss/)
- [AI Adoption Contributes to Cybersecurity Job Cuts, ISC2 Finds](https://www.infosecurity-magazine.com/news/ai-cybersecurity-job-cuts-isc2/)

### CyberScoop
- [Trump memo directs agencies to improve security with AI ‘wherever possible’](https://fedscoop.com/trump-memo-agency-ai-security-threats-si/)
- [CISA approved cyber tools for agencies without proper testing, watchdog finds](https://fedscoop.com/cisa-cyber-testing-fail-inspector-general-report/)
- [Inspector General validates USPS whistleblower allegations on mail ballots](https://cyberscoop.com/usps-inspector-general-report-mail-in-ballot-rejection-rules/)
- [National Cyber Director, CISA nominees pass Senate committee](https://cyberscoop.com/senate-homeland-security-approves-kirsten-davies-michael-losapio/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [NemesIIS: Critical Unauthenticated Vulnerabilities in Microsoft IIS, ASP.NET Actively Exploited (Updated Dec 11)](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/)

### Microsoft Security Blog
- [Beyond patching: Protecting your business against AI-enabled attacks like ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/)
- [Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)
- [ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard’s .NET arsenal](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [NemesIIS Exploits Using Cmd-X Headers For Command Execution - Moving back to Infocon "Green", (Fri, Dec 11th)](https://isc.sans.edu/diary/rss/33616)
- [The Best Gift You Can Give This Holiday Season: A Secure Network, (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33604)
- [A Hat Tip to Dr. Johannes Ullrich, (Fri, Dec 11th)](https://isc.sans.edu/diary/rss/33608)

### Securelist (Kaspersky)
- [How we use ML tools to detect lateral movement](https://securelist.com/ml-algorithm-for-detecting-lateral-movement/122219/)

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
- [Microsoft IIS Remote Code Execution Zero-Day](https://fortiguard.fortinet.com/threat-signal-report/6713)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal