# Winjit Daily TI Digest — 2026-12-11

_Auto-generated. Window: last ~24h. Fetched at 2026-12-11T19:12:11.152462+00:00Z_

**At a glance:** 4 new KEV · 95 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-136858 | JetBrains | TeamCity | JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-147577 | Fortinet | FortiAnalyzer and FortiManager | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-0342 | Palo Alto Networks | PAN-OS | Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-105519 | Microsoft | Windows | Microsoft Windows Improper Resolution of Path Equivalence Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-149307 | 10.0 | 3.3% | A vulnerability was found in D-Link DIR-868L 2.01b05/2.03b01/2.05/2.05WW/2.05b01. This issue affects some unknown processing of the file /etc/scripts/mydlink/MYDLINKMAIL.php of the component E-Mail Se |
| CVE-2026-149309 | 10.0 | 2.6% | A vulnerability was determined in D-Link DIR-868L 2.03b01. Impacted is the function SetMACFilters2 of the component HNAP. This manipulation of the argument MacAddress causes os command injection. It i |
| CVE-2026-28333 | 9.9 | 2.3% | SolarWinds Web Help Desk was found to be affected by a remote code execution vulnerability when an injected malicious payload is processed by the application. User authentication is required. |
| CVE-2026-80468 | 9.8 | 0.7% | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Talentsoft Yazılım e-BAP allows SQL Injection.

This issue affects e-BAP: before 49555. |
| CVE-2026-127238 | 9.8 | 1.4% | SolarWinds Web Help Desk was found to be affected by a broken access control vulnerability that may allow an authenticated user to escalate privileges to that of an administrator. |
| CVE-2026-144346 | 9.8 | 1.4% | The JetAppointment (jet-appointments-booking) plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 2.5.3 via deserialization of untrusted input in the appoi |
| CVE-2026-149437 | 9.6 | 0.4% | SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject markup through an unencoded database field identifier in calendar HTML attributes. Attackers ca |
| CVE-2026-149967 | 9.6 | 0.7% | Pangolin before 1.27.0 contains an incorrect authorization vulnerability in createTarget() and updateTarget() that fails to verify the supplied site belongs to the resource's organization. Attackers h |
| CVE-2026-139933 | 9.1 | 0.9% | Improper verification of cryptographic signature in Microsoft Teams SDK allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-149991 | 9.1 | 1.1% | Ocelot through 25.0.3 contains an incorrect comparison vulnerability in IPSecurityPolicy.Security that allows unauthenticated remote attackers to bypass route IPBlockedList restrictions by connecting  |
| CVE-2026-121840 | 9.1 | n/a | A flaw was found in the Quarkus HTTP security component, which is used to manage access controls for web applications. The issue occurs when the system incorrectly merges different security policies f |
| CVE-2026-121844 | 9.1 | n/a | A flaw was found in the Quarkus HTTP security component, which is used to protect web applications and services. The issue occurs because the security layer and the web router handle special character |
| CVE-2026-149205 | 8.8 | 0.5% | numcodecs 0.1.0 before 0.15.2, 0.16.0 before 0.16.6, and 0.17.0 before 0.17.1 contains a deserialization of untrusted data vulnerability in Pickle.decode that passes chunk bytes directly to pickle.loa |
| CVE-2026-149409 | 8.8 | 1.1% | Dockhand through 1.0.58 contains an authentication bypass vulnerability that allows non-admin users with settings:edit to disable authentication globally via PUT /api/auth/settings. Attackers can set  |
| CVE-2026-149473 | 8.8 | 0.7% | Admidio before 5.0.19 contains an improper privilege management vulnerability allowing group leaders and contact editors to change an Administrator's email address via profile_new.php. Attackers can a |
| CVE-2026-149682 | 8.8 | 0.6% | LocalAI 4.2.0 through 5.2.0 contains a server-side template injection vulnerability in the tinygrad backend that renders model chat_template values with an unsandboxed jinja2 Environment. Attackers su |
| CVE-2026-110538 | 8.8 | 0.8% | A **missing authorization check** flaw has been found in the extended_base_callback() function in extended_dn_in.c of the AD LDAP directory module in the **Samba** package. The directory resolves a WK |
| CVE-2026-150206 | 8.8 | n/a | Seafile Seafevents through 13.0.32 and 14.0.0 through 14.0.12 contains an SQL injection vulnerability in create_fileuuidmap_by_uuid() that allows authenticated users to read arbitrary database values  |
| CVE-2026-149798 | 8.3 | 0.5% | Sharry 1.9.0 through 1.17.0 contains an authorization bypass vulnerability that allows authenticated attackers to modify other accounts' alias members via POST /api/v2/sec/alias/{id}. Attackers who kn |
| CVE-2026-149959 | 8.3 | 0.3% | Kite before 0.19.0 contains a cross-site WebSocket hijacking vulnerability because the shared upgrader in pkg/wsutil/wsutil.go accepts every request origin. Attackers controlling a same-site page can  |
| CVE-2026-120972 | 8.3 | n/a | A **missing check** of the session user during SMB reauthentication has been found in the smbd_smb2_reauth_generic_return() function in smb2_sesssetup.c of the SMB file server in the **Samba** package |
| CVE-2026-150208 | 8.2 | n/a | NASA-AMMOS BSL main-branch commits 40d6ee6 before 8fab038 contain a heap out-of-bounds write vulnerability in BSLX_CoseSc_ExtractIV() that allows unauthenticated remote attackers to corrupt heap memor |
| CVE-2026-142347 | 8.1 | 1.4% | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the SMS management function that allows unauthenticated remote attackers to |
| CVE-2026-149428 | 8.1 | 0.6% | SiYuan before 3.9.0 fails to consistently identify JavaScript query embeds during clipboard sanitization, allowing attackers to persist executable content in documents. Attackers can lure users into p |
| CVE-2026-149451 | 8.1 | 0.5% | NocoDB before 2026.10.0 does not verify that attachment paths or URLs supplied to data-import preview and import operations belong to the caller's base or workspace. An authenticated user with the bas |
| CVE-2026-119082 | 8.1 | 1.1% | The OTP Authenticator plugin for WordPress is vulnerable to Authentication Bypass in versions up to, and including, 1.1 This is due to the plugin's passwordless-login API handler returning the generat |
| CVE-2026-147825 | 8.1 | 1.4% | The WP Directory Kit plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 1.6.5 via the 'field_type' parameter parameter. This makes it possible for unauthe |
| CVE-2026-147820 | 8.1 | n/a | chibisafe from 6.3.0 prior to 7.0.0 contains a missing authorization vulnerability in the bulk file delete endpoint that allows authenticated users to delete files belonging to other users. The POST / |
| CVE-2026-56106 | 8.1 | n/a | Iocharger firmware before 20261027 contains a missing authentication vulnerability in the ctrl202 driver board control service, which accepts checksum-only UDP messages on all interfaces. Attackers on |
| CVE-2026-149469 | 8.0 | 0.6% | Grav 2.0.0 before 2.2.35 names the temporary folder for pending form uploads after the visitor's raw PHP session id, and the Form plugin writes that path into saved form entries. A publisher with page |
| CVE-2026-150001 | 8.0 | n/a | vBulletin before 6.2.2 Patch Level 2, 6.2.3 Patch Level 2 and 6.2.4 Patch Level 2 contains a stored cross-site scripting vulnerability in video posts because getVideoFromUrl() lacks an end anchor and  |
| CVE-2026-22668 | 8.0 | n/a | Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth LE users to run commands as root via an exposed remote management function. Attack |
| CVE-2026-22670 | 8.0 | n/a | Iocharger firmware before 20261027 contains a remote code execution vulnerability that allows authenticated Bluetooth LE users to run code as root by uploading unsigned update archives. Attackers with |
| CVE-2026-35017 | 8.0 | n/a | Iocharger firmware before 20261027 contains an OS command injection vulnerability that allows authenticated users to execute commands as root by submitting crafted input to the embedded web management |
| CVE-2026-149552 | 7.8 | 1.0% | tmuxinator from 0.10.0 before 3.4.3 contains an OS command injection vulnerability in new_project_with_session in lib/tmuxinator/cli.rb that writes unescaped pane_current_path values into 'cd' command |
| CVE-2026-149801 | 7.8 | 1.3% | TUXEDO Control Center 2.1.8 before 3.0.10 contains an OS command injection vulnerability in the root tccd daemon that allows local unprivileged users to execute commands as root via harvested environm |
| CVE-2026-149831 | 7.8 | 0.2% | PyMeasure 0.8.0 through 0.16.0 contains an eval injection vulnerability in SequenceHandler.eval_string() that allows attackers to escape the restricted eval namespace via the exposed sorted builtin. A |
| CVE-2026-149835 | 7.8 | 0.2% | ScopeFoundry through 2.4.0 contains a code injection vulnerability in generate_loaders() that writes unescaped HDF5 dataset names into the generated h5_data_loaders.py file. Attackers who place a craf |
| CVE-2026-149836 | 7.8 | 0.2% | DSI through 1.2.8 contains an eval injection vulnerability in Sqlite.find_cell() that allows attackers to execute Python code by crafting SQLite column names containing unescaped double quotes. Attack |
| CVE-2026-149838 | 7.8 | 0.2% | CellProfiler through 4.2.9 contains an eval injection vulnerability in Joiner.parse() that allows attackers to execute code via crafted pipeline or project settings. Attackers can craft .cppipe or .cp |
| CVE-2026-149840 | 7.8 | 0.2% | OCELOT through 26.6.1 contains a code injection vulnerability in the MAD-X lattice importer that allows attackers to execute code by supplying crafted sequence files. The madx2ocelot() function rewrit |
| CVE-2026-150005 | 7.8 | n/a | ITK itk-ioscanco 1.0.1 before 1.0.3 contains a heap-based buffer overflow in AIMHeaderIO::ReadHeader() that copies an unchecked m_ImgStructSize length from the AIM pre-header into fixed-size structure |
| CVE-2026-148951 | 7.5 | 1.0% | A vulnerability was found in D-Link DIR-830M and DWR-921 up to 20261118. Impacted is the function json_loads of the file /usr/sbin/anweb of the component JSON Request Parser. The manipulation results  |
| CVE-2026-147812 | 7.5 | 0.8% | OpenJPEG through 2.5.4 contains an infinite loop vulnerability in the OpenJPIP server's receive_stream() function in src/lib/openjpip/sock_manager.c that allows remote attackers to cause a denial of s |
| CVE-2026-149209 | 7.5 | 0.4% | KiwiFS 0.3.0 before 0.19.65 and 0.20.0 contains a missing authentication vulnerability because Server.setupRoutes applies authMiddleware only to the /api/kiwi route group, leaving /raw/*, /llms.txt an |
| CVE-2026-135623 | 7.5 | 0.3% | The GamiPress – Gamification plugin to reward points, badges & ranks in WordPress, now with AI plugin for WordPress is vulnerable to Information Exposure in all versions up to, and including, 8.1.8 vi |
| CVE-2026-100165 | 7.5 | 0.6% | The WPCargo Track & Trace plugin for WordPress is vulnerable to Insecure Direct Object Reference in all versions up to, and including, 8.0.5 via the 'shipmentID' parameter due to missing validation on |
| CVE-2026-125057 | 7.5 | 1.7% | The Material Dashboard plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 1.4.13 via the '_avatar' parameter parameter. This makes it possible for unauthen |
| CVE-2026-149414 | 7.5 | 0.7% | n8n before 2.49.2 and 3.x before 3.4.0 contains a sandbox escape vulnerability in workflow expression evaluation, where a flaw in how the bundled V8 engine internalizes certain strings lets a crafted  |
| CVE-2026-149459 | 7.5 | 0.4% | NocoDB before 2026.10.2 contains a race condition vulnerability in signup that allows unauthenticated attackers to create duplicate accounts by sending concurrent registration requests for one email.  |
| CVE-2026-149460 | 7.5 | 0.6% | NocoDB before 2026.08.0 contains an information disclosure vulnerability that allows anonymous attackers to read hidden column values by abusing the public shared-view bulk read endpoint. Attackers ca |
| CVE-2026-149464 | 7.5 | 0.6% | Grav from 2.0.0 before 2.2.35 and the Grav Flex Objects plugin before 1.4.20 contain an authorization bypass in front-end Flex user-accounts forms: the create task does not reject existing objects, an |
| CVE-2026-149480 | 7.5 | 0.6% | markdown-exec from 0.1.0 before 1.14.1 contains a code injection vulnerability in the code_block() helper that wraps output in a fixed backtick fence without checking content for longer backtick runs. |
| CVE-2026-149497 | 7.5 | 0.6% | SvelteKit from 2.49.0 before 3.4.1 contains a memory exhaustion vulnerability that allows unauthenticated attackers to crash the server by submitting crafted remote form request bodies. Attackers can  |
| CVE-2026-149502 | 7.5 | 0.7% | @sveltejs/kit from 3.0.0-next.25 before 3.4.1 attempts to add a header to responses with immutable headers, such as those from fetch or Response.redirect, outside its error handling when the reroute h |
| CVE-2026-149506 | 7.5 | 0.6% | SvelteKit (@sveltejs/kit) from 2.42.0 before 3.4.1 contains a denial of service vulnerability that allows unauthenticated attackers to create unbounded array lengths in parsed form data. Attackers can |
| CVE-2026-149693 | 7.5 | 0.7% | SGLang through 1.0.0 contains an improper input validation vulnerability that allows unauthenticated attackers to crash the server by sending malformed input_embeds to POST /generate. Attackers can su |
| CVE-2026-149763 | 7.5 | 1.1% | Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulnerability in sudo_logsrvd that allows unauthenticated remote attackers to crash the log server via a RestartMessage. Attackers can o |
| CVE-2026-149833 | 7.5 | 0.5% | gptme before 0.39.0 contains an incomplete disallowed input check in the shell tool's auto-approval hook that lets attackers bypass confirmation via bash ${var@P} parameter transformations. Attackers  |
| CVE-2026-149957 | 7.5 | 0.9% | VoidAuth 1.18.1 before 1.19.2 contains an infinite loop vulnerability in its optional LDAP server where readLength() decodes four-byte BER lengths into negative values. Unauthenticated attackers can s |
| CVE-2026-149978 | 7.5 | 0.7% | Bastillion before 6.0.5 contains an insufficient session expiration vulnerability in the /admin/terms.ws terminal WebSocket because SecureShellWS checks authentication only in onOpen(). Users with an  |
| CVE-2026-149986 | 7.5 | 0.9% | Mailu before 2024.06.74 contains an incorrect authorization vulnerability in its Nginx configuration that allows unauthenticated attackers to bypass the /internal route restriction via the unanchored  |
| CVE-2026-16795 | 7.5 | 0.6% | The Quiz Maker Business, Developer, and Agency plugins for WordPress is vulnerable to SQL Injection via the 'user_id' parameter in all versions up to, and including, 8.8.6 (Business), up to, and inclu |
| CVE-2026-136525 | 7.5 | 1.1% | The Support Genix – Helpdesk, AI Chatbot, Knowledge Base & Customer Support Ticketing System plugin for WordPress is vulnerable to time-based SQL Injection via the 'payload' parameter in all versions  |
| CVE-2026-3420 | 7.5 | 1.6% | The Advanced Access Manager – Access Governance for WordPress plugin for WordPress is vulnerable to Local PHP File Inclusion in all versions up to, and including, 7.0.11 via the 'aam-post-list' shortc |
| CVE-2026-149121 | 7.5 | 1.0% | The GamiPress – Gamification plugin to reward points, badges & ranks in WordPress, now with AI plugin for WordPress is vulnerable to generic SQL Injection via the 'filter[date_query][before][relation] |
| CVE-2026-150135 | 7.5 | n/a | Sudo 1.9.8 through 1.9.17p2 contains a NULL pointer dereference vulnerability in sudo_logsrvd that allows unauthenticated remote attackers to crash the log server. Attackers can send an AlertMessage f |
| CVE-2026-150207 | 7.5 | n/a | Strawberry GraphQL 0.78.0 before 0.343.3 contains an inefficient algorithmic complexity vulnerability in the QueryDepthLimiter and MaxAliasesLimiter extensions that re-walk fragment bodies on every sp |
| CVE-2026-150264 | 7.5 | n/a | OpenSpout 3.4.0 before 5.15.5 contains a memory allocation with excessive size value vulnerability in the ODS reader's RowIterator that allows attackers to exhaust memory by supplying unbounded table: |
| CVE-2026-150265 | 7.5 | n/a | OpenSpout 3.4.0 before 5.15.5 contains an excessive iteration vulnerability in the ODS reader's RowIterator::processRowEndingNode() due to an unbounded table:number-rows-repeated attribute. Attackers  |
| CVE-2026-96517 | 7.3 | n/a | A flaw was found in scap-security-guide (ComplianceAsCode/content). The Ansible remediation playbooks for the accounts_users_home_files_ownership and accounts_users_home_files_groupownership rules use |
| CVE-2026-149201 | 7.2 | 0.3% | nopCommerce before 5.00.2 contains an incorrect authorization vulnerability in the CustomerController Edit and RemoveBindMFA actions that allows staff users to modify administrator accounts. Attackers |
| CVE-2026-142342 | 7.2 | 1.8% | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DHCP pool configuration function that allows authenticated attackers wi |
| CVE-2026-142343 | 7.2 | 1.8% | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the Inex configuration import function that allows authenticated attackers  |
| CVE-2026-142351 | 7.2 | 1.8% | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the serial number handling function that allows authenticated attackers wit |
| CVE-2026-142352 | 7.2 | 4.0% | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the WDS configuration function that allows authenticated attackers with con |
| CVE-2026-142356 | 7.2 | 3.4% | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the Captive Portal deletion function that allows authenticated attackers to execute arbitrary commands as root.  |
| CVE-2026-142357 | 7.2 | 3.4% | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the DDNS configuration function that allows authenticated attackers to execute arbitrary commands as root. Attac |
| CVE-2026-142360 | 7.2 | 4.1% | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the packet capture function that allows authenticated attackers to execute arbitrary commands as root. Attackers |
| CVE-2026-142361 | 7.2 | 3.4% | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the link quality monitoring function that allows authenticated attackers to execute arbitrary commands as root.  |
| CVE-2026-142364 | 7.2 | 4.1% | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the VXLAN configuration function that allows authenticated attackers to execute arbitrary commands as root. Atta |
| CVE-2026-142365 | 7.2 | 3.4% | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the static routing function that allows authenticated attackers to execute arbitrary commands as root. Attackers |
| CVE-2026-142366 | 7.2 | 3.4% | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the IPsec peer configuration function that allows authenticated attackers to execute arbitrary commands as root. |
| CVE-2026-149664 | 7.2 | 0.6% | Akaunting through 3.3.2 contains an authorization bypass vulnerability in app/Http/Controllers/Auth/Users.php that allows authenticated users to manage users outside their company by supplying arbitra |
| CVE-2026-149782 | 7.2 | 0.8% | APScheduler 3.0.0 through 3.11.3 contains an unsafe deserialization vulnerability that allows attackers to execute code by tampering with persistent job store records. The _reconstitute_job() methods  |
| CVE-2026-150085 | 7.2 | 0.9% | XOOPS Tad Assignment developed by the Information Center, Bureau of Education, Tainan City Government has a Code Injection vulnerability. Privileged remote attackers can inject PHP code to execute arb |
| CVE-2026-150086 | 7.2 | 1.5% | XOOPS Tad Evaluation developed by the Information Center, Bureau of Education, Tainan City Government has an OS Command Injection vulnerability. Privileged remote attackers can inject OS commands to e |
| CVE-2026-116547 | 7.2 | n/a | The NEX-Forms – Ultimate Forms Plugin for WordPress plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'page' parameter in all versions up to, and including, 9.3.3 due to insuff |
| CVE-2026-149210 | 7.1 | 0.2% | Corteza before 2026.9.0 contains a missing authorization vulnerability in the Compose attachment Read and Delete handlers that allows any authenticated user to access attachments in unauthorized names |
| CVE-2026-149398 | 7.1 | 0.7% | MikoPBX Core before 2026.6.99 contains an absolute path traversal vulnerability in the DELETE /pbxcore/api/v3/files/{id} endpoint that allows authenticated users to delete arbitrary audio files. Attac |
| CVE-2026-149492 | 7.1 | 0.5% | Budibase before 4.0.0 contains an incorrect authorization vulnerability that allows workspace-scoped creators to modify tenant-wide environment variables via the env variables endpoint. Attackers can  |
| CVE-2026-147818 | 7.1 | 0.7% | Open-Generative-AI desktop (Electron) through build 2.1.0, prior to commit 33a4c53, contains a DOM-based cross-site scripting vulnerability that allows an attacker controlling or intercepting the conf |
| CVE-2026-149954 | 7.1 | 0.3% | smolvm before 1.36.0 contains a link following vulnerability in safe_unpack_skipping() that allows attackers to escape the extraction root via symlinks planted in earlier layers of multi-layer .smolma |
| CVE-2026-127338 | 7.1 | n/a | The Tutor LMS Pro plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 4.2.0 via deserialization of untrusted input . This makes it possible for authenticat |
| CVE-2026-149759 | 7.0 | 0.3% | A flaw was found in the DVI backend of Evince. When decoding packed glyphs from a PK font, attacker-controlled run counts can overflow a signed integer and cause a heap out-of-bounds write. Opening a  |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-jfj6-9j8r-wpp2 | CVE-2026-136496 | medium | PostgreSQL Anonymizer contains a vulnerability that exposes the statistics of masked columns and... |
| GHSA-j2h7-j8fp-9rrr | CVE-2026-136498 | critical | PostgreSQL Anonymizer provides SECURITY DEFINER functions, owned by the role that installed the... |
| GHSA-5qv2-76hr-74wr | CVE-2026-148129 | high | Cross-Site Request Forgery (CSRF) vulnerability in tychesoftwares Order Delivery Date for... |
| GHSA-34vg-g6gj-987h | CVE-2026-144168 | high | Incorrect Privilege Assignment vulnerability in axew3.com WP w3all phpBB wp-w3all-phpbb... |
| GHSA-fp86-72w9-j2g8 | CVE-2026-148128 | high | Cross-Site Request Forgery (CSRF) vulnerability in Josh Kohlbach SaveTo Wishlist Lite saveto... |
| GHSA-969v-7f3g-g43m | CVE-2026-136495 | medium | PostgreSQL Anonymizer contains a vulnerability that allows masked roles to run RESTRICTED... |
| GHSA-crfx-vrw5-pqvj | CVE-2026-136493 | medium | PostgreSQL Anonymizer contains a vulnerability that allows a user who owns a table, or a database... |
| GHSA-vw9m-8g97-jgmc | CVE-2026-136492 | medium | PostgreSQL Anonymizer contains a vulnerability that allows a masked role to read the authentic... |
| GHSA-fvrq-f9c6-vgmv | CVE-2026-136494 | critical | PostgreSQL Anonymizer contains a vulnerability that allows any login role to execute arbitrary... |
| GHSA-g3w7-76px-w8vh | CVE-2026-126927 | high | Dynon SkyView includes a privileged local command service that executes commands without... |
| GHSA-572g-cqfw-mwcc | CVE-2026-126929 | high | Dynon SkyView runs a network file service that is enabled by default and performs no... |
| GHSA-52xx-gvq7-5x83 | CVE-2026-126930 | high | Dynon SkyView applies no software interlock on the autopilot servo command path, which could... |
| GHSA-p2qm-86w6-7hg5 | CVE-2026-125938 | critical | In Sungrow Logger1000A, the password recovery mechanism relies on hardcoded cryptographic... |
| GHSA-gq2w-x6wc-f95p | CVE-2026-126928 | high | Dynon SkyView exposes a network console that executes input through a scripting interpreter... |
| GHSA-pv7r-v3xm-2qgm | CVE-2026-73521 | high | gopcua opcua before 0.9.4 contains an uncontrolled recursion vulnerability in ReadStruct in ua... |
| GHSA-qjjh-jvc6-6gm3 | CVE-2026-125937 | critical | In Sungrow Logger1000A, an authenticated attacker may be able to upload and install a malicious... |
| GHSA-c4mx-vr33-g5p3 | CVE-2026-91031 | critical | The affected product is vulnerable to command injection as root through a vulnerable Common... |
| GHSA-x627-w26m-rwx9 | CVE-2026-125936 | critical | In Sungrow Logger1000A, a privileged service account uses a predictable password-generation... |
| GHSA-h438-543m-7jvw | CVE-2026-96517 | high | A flaw was found in scap-security-guide (ComplianceAsCode/content). The Ansible remediation... |
| GHSA-gp8j-xwq9-fcvm | CVE-2026-150266 | high | Bruno 3.3.0 before 4.4.0 contains an insufficiently protected credentials vulnerability in the... |
| GHSA-rcjm-3wh8-6vxq | CVE-2026-150262 | medium | Stoatchat before 0.16.6 contains an incorrect authorization vulnerability in the... |
| GHSA-27wp-6g5h-wxc8 | CVE-2026-93553 | unknown | Rejected reason: This CVE ID is a duplicate of CVE-2026-149638. All references and descriptions... |
| GHSA-373x-9w9m-7cv5 | CVE-2026-24424 | high | sane-airscan through 0.99.38 contains an out-of-bounds write vulnerability in... |
| GHSA-m478-q229-c52r | CVE-2026-73520 | medium | SDL_image 3.4.0 through 3.4.10 contains an uninitialized memory use vulnerability in the ANI... |
| GHSA-6wr9-ghqp-2phq | CVE-2026-150265 | high | OpenSpout 3.4.0 before 5.15.5 contains an excessive iteration vulnerability in the ODS reader's... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Fromuth Tennis | rhysida | US | 2026-12-11T14:26:15.203763+00:00 |
| Spokeo | Whitearmor | US | 2026-12-11T14:57:51.748080+00:00 |
| Builders Corp., Inc. | Barracuda |  | 2026-12-11T13:50:41.844210+00:00 |
| ABF Custom Manufacturing Ltd. | rhysida |  | 2026-12-11T12:53:37.792413+00:00 |
| Wallenpaupack Area School District | Barracuda | PA | 2026-12-11T11:51:17.556466+00:00 |
| Markel | everest | US | 2026-12-11T02:03:56.252410+00:00 |
| McCready Law | 2027 Dataleaks | US | 2026-12-11T00:53:03.699132+00:00 |
| Wolfsdorf Rosenthal | 2027 Dataleaks | DE | 2026-12-11T00:52:31.315557+00:00 |
| Florida Financial Advisors | 2027 Dataleaks | US | 2026-12-11T00:51:59.152721+00:00 |
| AP Dermatology | 2027 Dataleaks | US | 2026-12-11T00:51:26.638694+00:00 |
| Ziegler | 2027 Dataleaks | CH | 2026-12-11T00:50:54.042021+00:00 |
| Sellers Dorsey | 2027 Dataleaks |  | 2026-12-11T00:50:32.794547+00:00 |
| Lendistry | 2027 Dataleaks | US | 2026-12-11T00:50:10.974715+00:00 |
| The Schiettinger | qilin | DE | 2026-12-11T12:52:36.703569+00:00 |
| villiers.ai | Kotik | GB | 2026-12-11T06:52:14.753507+00:00 |
| Fnatic | TheCabal | GB | 2026-12-11T04:57:55.244341+00:00 |
| NMCV Business | incransom | US | 2026-12-11T01:11:31.904655+00:00 |
| Labcorp Holdings Inc. | Inception | US | 2026-12-10T23:22:10.259740+00:00 |
| LBB Treuhand | bravox | DE | 2026-12-10T21:36:27.362610+00:00 |
| tr*****h.com | everstake |  | 2026-12-10T19:57:39.708519+00:00 |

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
| 193.47.62.149 | 9 |
| 193.47.62.152 | 9 |
| 193.47.62.153 | 9 |
| 74.225.156.91 | 8 |
| 81.192.46.45 | 8 |
| 93.123.109.181 | 8 |
| 95.58.255.251 | 8 |
| 167.71.8.90 | 8 |
| 193.47.62.148 | 8 |
| 197.221.232.44 | 8 |
| 220.80.223.144 | 8 |
| 2.57.121.25 | 7 |
| 2.57.122.164 | 7 |
| 2.57.122.165 | 7 |
| 2.57.122.166 | 7 |
| 3.130.168.2 | 7 |
| 4.150.201.26 | 7 |
| 5.182.83.231 | 7 |
| 14.55.199.214 | 7 |
| 14.194.125.58 | 7 |

### OpenPhish (live phishing URLs)
- https://facebook-login0.blogspot.com/
- https://www.facebook-login0.blogspot.com/
- https://check-poins-19.daphneyemmaed9359zmd1.workers.dev/
- http://www.projeto-facebook.vercel.app/
- http://www.instagram-seven-xi.vercel.app/
- https://morquexalenthis-drelzavolarium-plunvexorith-bravandral.pages.dev/
- http://www.facebook-three-xi.vercel.app/
- http://instagram-seven-xi.vercel.app/
- http://www.facebook-seven-xi.vercel.app/
- https://instagram-three-xi.vercel.app/
- http://www.instagram-three-xi.vercel.app/
- http://www.leyyaeom2b-1712cb4013.vercel.app/
- https://facebookmail-facebook.blogspot.com/
- https://www.facebookmail-facebook.blogspot.com/
- https://www.instagram-open.blogspot.com/
- https://www.instagramlogin08.blogspot.com/
- http://www.xfinityteamlogin.weebly.com/
- http://www.xfinityteamhelper.weebly.com/
- http://updatedmailingonanotherlevel.weebly.com/
- https://welcome-ledger-to-com-strt-cdn.typedream.app/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6.7 | https://allegrolokalnie.pl11122026.shop/ |
| 7.8 | https://allegro.pl111226.shop/ |
| 8 | https://lnternacionalhome.online/ |
| 8.3 | https://sbc-verifier-sign-in-b01ac6.webflow.io/ |
| 7.4 | https://web.creditodigitalbcp2026.online/ |
| 7.9 | https://bolpremiopago.sbs/ |
| 6.7 | https://allegrolokalnie.pl111226.shop/ |
| 5.5 | https://www.brt-eca.eu.cc/it/ |
| 7.8 | https://loud-breakfast-633565.framer.app/ |
| 6.9 | https://sipprestamo.co/ |
| 6.3 | https://avanza.ampliatudigital.app/ |
| 8.6 | https://olx.pl-oferta748294820.shop/laptop-apple-macbook-pro-14-m4-p/y2p5ck2mwk2m |
| 9.2 | https://allegrolokalnie.pl-oferta748294820.shop/laptop-apple-macbook-pro-14-m4-p/y2p5ck2mwk2m |
| 7.3 | https://khlom41.shop/h/oferta/4tqty0txt#jar7 |
| 8 | https://b3v7q5n.yachts/h/oferta/4tqty0txt#jar7 |
| 8 | https://q9v2c7z.pics/h/oferta/4tqty0txt#jar7 |
| 8 | https://n7m3z5v.yachts/h/oferta/4tqty0txt#jar7 |
| 8 | https://w6z2r8t.pics/h/oferta/4tqty0txt#jar7 |
| 8 | https://k9c1x6m.pics/h/oferta/4tqty0txt#jar7 |
| 7.8 | https://att-mail-107819.weeblysite.com/ |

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
- 1.116.125.33
- 1.12.252.163
- 1.12.55.80
- 1.13.79.149
- 1.14.11.138
- 1.14.43.237
- 1.14.60.125
- 1.141.32.230
- 1.15.179.115
- 1.15.24.14
- 1.15.64.129
- 1.161.128.218
- 1.162.241.239
- 1.179.232.194
- 1.179.247.18
- 1.187.165.20
- 1.197.169.48
- 1.20.156.42
- 1.209.148.143

### CINS Army (poorly-rated IPs)
- 1.14.97.198
- 1.145.6.181
- 1.15.14.29
- 1.189.41.213
- 1.193.63.125
- 1.193.63.196
- 1.193.63.233
- 1.193.63.41
- 1.20.151.114
- 1.205.48.23
- 1.213.214.233
- 1.221.38.205
- 1.223.11.69
- 1.225.194.172
- 1.233.158.9
- 1.24.16.100
- 1.24.16.102
- 1.24.16.112
- 1.24.16.113
- 1.24.16.114

## News (last ~36h, across outlets)
### The Hacker News
- [Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html)
- [Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)
- [Inside Pentera Apps: How an AI Agent Reasons Through an Attack](https://thehackernews.com/2026/12/inside-pentera-apps-how-ai-agent.html)
- [GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)
- [SharePoint 0-Day Exploited 2 Months Pre-Patch, NetScaler Hit With Firmware-Resistant Bootkit](https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html)
- [GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)
- [Thai Opposition Leader's iPhone Hacked With Spyware Built to Survive Reboots and iOS Updates](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)
- [Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html)
- [Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html)
- [Microsoft Issues Emergency Patch for Another Actively Exploited IIS RCE Vulnerability](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html)
- [Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html)
- [Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html)
- [ThreatsDay: NVIDIA Zero-Click RCE, Linux Backdoor Returns, Antivirus-Killing Driver + 18 More Stories](https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html)
- [Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html)
- [Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace](https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html)

### BleepingComputer
- [Czech government shuts down IT systems to contain cyberattack](https://www.bleepingcomputer.com/news/security/czech-government-shuts-down-it-systems-to-contain-cyberattack/)
- [Unpatched critical orjson Python library flaws allow code execution](https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/)
- [FL Studio tells users 'please update' to fix code execution flaw](https://www.bleepingcomputer.com/news/security/fl-studio-tells-users-please-update-to-fix-code-execution-flaw/)
- [Police seize Chaos ransomware sites, confirm link to BlackSuit](https://www.bleepingcomputer.com/news/security/police-seize-chaos-ransomware-sites-confirm-link-to-blacksuit/)
- [Telecom is a Production System: Closing the Enterprise Security Blind Spot](https://www.bleepingcomputer.com/news/security/telecom-is-a-production-system-closing-the-enterprise-security-blind-spot/)
- [GitHub says hackers breached 4,300 internal repos in May incident](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/)
- [F5 warns of BIG-IP APM, AI security zero-days exploited in attacks](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days/)
- [Microsoft confirms Windows Hello issues after December updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-confirms-windows-hello-issues-after-december-updates/)
- [Hackers reportedly breach US Cyber Command, target Pentagon](https://www.bleepingcomputer.com/news/security/hackers-reportedly-breach-us-cyber-command-target-pentagon/)
- [Exposed ransomware server reveals 238 compromised FortiGate firewalls](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/)
- [New Palo Alto Networks PAN-OS flaw actively targeted in attacks](https://www.bleepingcomputer.com/news/security/new-palo-alto-networks-pan-os-flaw-actively-targeted-in-attacks/)
- [New TurnTag ICS malware changed settings in attacks on water utilities](https://www.bleepingcomputer.com/news/security/new-turntag-ics-malware-changed-settings-in-attacks-on-water-utilities/)
- [Microsoft releases emergency patch for new IIS zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/)
- [ShinyHunters FBI breach exposed sensitive data of at least 100,000 people](https://www.bleepingcomputer.com/news/security/shinyhunters-fbi-breach-exposed-sensitive-data-of-at-least-100-000-people/)
- [Threat hunting with Wazuh: Finding threats that evade detection](https://www.bleepingcomputer.com/news/security/threat-hunting-with-wazuh-finding-threats-that-evade-detection/)

### Krebs on Security
- [Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model](https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/)

### Dark Reading
- [NemesIIS Exploitation Surges as Attackers Hunt for ASP.NET Keys](https://www.darkreading.com/vulnerabilities-threats/nemesiis-exploitation-surges-attackers-asp-net-keys)
- [Researchers Trick Offensive AI Agents Into Playing Video Games](https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games)
- [Who Knew DNA Could Secure Data Storage?](https://www.darkreading.com/endpoint-security/who-knew-dna-good-secure-data-storage)
- [Sharing Isn't Caring: Break One System, Chill a Whole Industry](https://www.darkreading.com/cyber-risk/sector-shared-systems-driving-risk)
- [Emperador Ransomware Attack Spills From One Company to Another](https://www.darkreading.com/cyberattacks-data-breaches/emperador-ransomware-attack-one-company-another)
- [Glucose Monitor Bugs Could Open Door to Fatal Overdoses](https://www.darkreading.com/vulnerabilities-threats/glucose-monitor-bugs-fatal-overdoses)

### SecurityWeek
- [In Other News: Cyber Command Hack, Celebrity Passports Exposed, Chinese Car Ban](https://www.securityweek.com/in-other-news-cyber-command-hack-celebrity-passports-exposed-chinese-car-ban/)
- [Your Board Knows the Cybersecurity Budget. Does It Know the Recovery Time?](https://www.securityweek.com/your-board-knows-the-cybersecurity-budget-does-it-know-the-recovery-time/)
- [IBM Eyes $30 Billion Quantum Business as Pressure Mounts to Modernize Encryption](https://www.securityweek.com/ibm-eyes-30-billion-quantum-business-as-pressure-mounts-to-modernize-encryption/)
- [GitHub Confirms Customer Data Stolen in May Cyberattack](https://www.securityweek.com/github-confirms-customer-data-stolen-in-may-cyberattack/)
- [Authorities Dismantle Chaos Ransomware Infrastructure](https://www.securityweek.com/authorities-dismantle-chaos-ransomware-infrastructure/)
- [Avant Data Breach Impacts Close to 11 Million People](https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/)
- [Palo Alto Firewalls Targeted via Newly Patched SAML Vulnerability](https://www.securityweek.com/palo-alto-firewalls-targeted-via-newly-patched-saml-vulnerability/)
- [Intel’s Etherscape Attack Turns Network Cards Into a VM Escape Route](https://www.securityweek.com/intels-etherscape-attack-turns-network-cards-into-a-vm-escape-route/)
- [Microsoft Ships Out-of-Band Fix for Another Exploited IIS Flaw](https://www.securityweek.com/microsoft-ships-out-of-band-fix-for-another-exploited-iis-flaw/)
- [Hack of FBI Jobs Portal Compromised Personal Information on at Least 100,000 People, Lawmaker Says](https://www.securityweek.com/hack-of-fbi-jobs-portal-compromised-personal-information-on-at-least-100000-people-lawmaker-says/)

### The Record
- [US Labor Department coordinating with states after cyberattacks on unemployment systems](https://therecord.media/dept-of-labor-coordinating-with-states-unemployment-incident)
- [Vulnerabilities in six countries’ immigration systems allow broad access to passports](https://therecord.media/passport-systems-breached-hacked-researcher-eaton-zveare)
- [Key cyber nominees clear Senate panel but face hurdles to confirmation](https://therecord.media/key-cyber-nominees-clear-senate-panel)
- [Consumer gift card balances are vanishing amid a wave of cyberattacks](https://therecord.media/runa-britain-gift-card-cyberattacks)
- [Cyberattack on Czech Interior Ministry disrupts public services nationwide](https://therecord.media/cyberattack-hits-czech-interior-ministry)

### Infosecurity Magazine
- [China-Linked Hackers Exploit Microsoft SharePoint Bug Two Months Before Patch](https://www.infosecurity-magazine.com/news/china-hackers-exploit-microsoft/)
- [Microsoft Warns of Active Exploitation of a Second Critical ISS Flaw](https://www.infosecurity-magazine.com/news/microsoft-exploitation-critical-iss/)
- [AI Adoption Contributes to Cybersecurity Job Cuts, ISC2 Finds](https://www.infosecurity-magazine.com/news/ai-cybersecurity-job-cuts-isc2/)
- [Phishing Campaign Uses New Nvalt Tool to Drop PureHVNC Malware](https://www.infosecurity-magazine.com/news/nvalt-rmm-tool-purehvnc-phishing/)
- [Data Breaches Drive Price Hikes at 44% of Small Businesses](https://www.infosecurity-magazine.com/news/twofifths-smbs-pass-breach-costs/)
- [HashiCorp Halts HCP Terraform Over Unauthorized Access](https://www.infosecurity-magazine.com/news/hashicorp-hcp-terraform-suspended/)
- [Ransomware Attacks Up 60%, Despite Sharp Drop in Payments](https://www.infosecurity-magazine.com/news/ransomware-attacks-up-sharp-drop/)
- [Nestlé Confirms Cyber Incident Affecting Employee and Consumer Information](https://www.infosecurity-magazine.com/news/nestl-confirms-cyber-incident/)
- [NCSC Issues Warning as Critical NemesIIS Flaw Exploited En Masse](https://www.infosecurity-magazine.com/news/ncsc-warning-critical-nemesiis/)

### CyberScoop
- [Inspector General validates USPS whistleblower allegations on mail ballots](https://cyberscoop.com/usps-inspector-general-report-mail-in-ballot-rejection-rules/)
- [National Cyber Director, CISA nominees pass Senate committee](https://cyberscoop.com/senate-homeland-security-approves-kirsten-davies-michael-losapio/)
- [Cyber experts, Democrats accuse feds of being asleep at the wheel on AI hacks](https://cyberscoop.com/house-homeland-security-hearing-ai-enabled-hacking-cisa-critical-infrastructure/)
- [Microsoft issues an emergency IIS patch two days after Patch Tuesday](https://cyberscoop.com/microsoft-emergency-out-of-band-iis-patch-cve-2026-105519/)
- [Senators grill national cyber director nominee on post-quantum cryptography, conflicts of interest, federal staffing levels](https://cyberscoop.com/kirsten-davies-confirmation-hearing-stock-trades-cmmc-pause/)
- [At least 7 state unemployment systems remain offline after cyberattacks leveraged by AI](https://statescoop.com/at-least-7-state-unemployment-systems-remain-offline-after-cyberattacks-leveraged-by-ai/)
- [Top House Dem accuses FBI director of cover-up in NCIC breach, demands testimony](https://cyberscoop.com/jamie-raskin-accuses-kash-patel-fbi-ncic-breach-cover-up/)

### Cisco Talos
- [Microsoft Releases Update to Address CVE-2026-105519](https://blog.talosintelligence.com/microsoft-oob-cve-2026-105519/)
- [Planning for the holidays, and your next cybersecurity event](https://blog.talosintelligence.com/planning-for-the-holidays-and-your-next-cybersecurity-event/)

### Unit 42 (Palo Alto)
- [NemesIIS: Critical Unauthenticated Vulnerabilities in Microsoft IIS, ASP.NET Actively Exploited (Updated Dec 11)](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/)

### Microsoft Security Blog
- [ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard’s .NET arsenal](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)
- [From first alert to verified outcome: How to operationalize Microsoft Perception](https://techcommunity.microsoft.com/blog/perception-blog/from-first-alert-to-verified-outcome-how-to-operationalize-microsoft-perception/4580424)

### Google Cloud Threat Intel
- [From Edge Appliances to Fileless Windows Residency: PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework/)

### SANS Internet Storm Center
- [NemesIIS Exploits Using Cmd-X Headers For Command Execution - Moving back to Infocon "Green", (Fri, Dec 11th)](https://isc.sans.edu/diary/rss/33616)
- [The Best Gift You Can Give This Holiday Season: A Secure Network, (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33604)
- [A Hat Tip to Dr. Johannes Ullrich, (Fri, Dec 11th)](https://isc.sans.edu/diary/rss/33608)
- [ISC Stormcast For Friday, December 11th, 2026 https://isc.sans.edu/podcastdetail/10214, (Fri, Dec 11th)](https://isc.sans.edu/diary/rss/33606)
- [NemesiIIS Malware Upload, (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33602)
- [NemesIIS Update: What are our honeypots seeing so far (CVE-2026-142748), (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33600)
- [ISC Stormcast For Thursday, December 10th, 2026 https://isc.sans.edu/podcastdetail/10212, (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33598)

### Securelist (Kaspersky)
- [How we use ML tools to detect lateral movement](https://securelist.com/ml-algorithm-for-detecting-lateral-movement/122219/)
- [Critical RCE vulnerability in Microsoft IIS ASP.NET (CVE-2026-142748)](https://securelist.com/tr/cve-2026-142748-nemesiis/122238/)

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
- [NemesIIS & iis2bleed- Critical IIS / ASP.NET RCE Chain in Microsoft Windows](https://fortiguard.fortinet.com/threat-signal-report/6691)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal