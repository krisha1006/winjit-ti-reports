# Winjit Daily TI Digest — 2026-12-10

_Auto-generated. Window: last ~24h. Fetched at 2026-12-10T17:53:24.847809+00:00Z_

**At a glance:** 9 new KEV · 199 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-136858 | JetBrains | TeamCity | JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-147577 | Fortinet | FortiAnalyzer and FortiManager | Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-0342 | Palo Alto Networks | PAN-OS | Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-23871 | Meta Platforms | WhatsApp | Meta Platforms WhatsApp Improper Input Validation Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-52910 | Linux | Kernel | Linux Kernel BPF Reuseport Race Condition Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-142748 | Microsoft | .NET Framework | Microsoft .NET Framework Code Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-145717 | F5 | BIG-IP APM | F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-144435 | F5 | AI Guardrails and Red Team | F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-131530 | Cisco | Secure Email Gateway | Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-148955 | 10.0 | 2.5% | A security flaw has been discovered in D-Link DIR-2150 1.06B01. This affects the function wfaStaCliCommand of the file /sbin/wfa_dut. Performing a manipulation results in os command injection. The att |
| CVE-2026-149307 | 10.0 | n/a | A vulnerability was found in D-Link DIR-868L 2.01b05/2.03b01/2.05/2.05WW/2.05b01. This issue affects some unknown processing of the file /etc/scripts/mydlink/MYDLINKMAIL.php of the component E-Mail Se |
| CVE-2026-149308 | 10.0 | n/a | A vulnerability was identified in D-Link DIR-868L 2.03b01. The affected element is an unknown function of the file /htdocs/cgibin of the component ssdpcgi. Such manipulation of the argument ST leads t |
| CVE-2026-149309 | 10.0 | n/a | A vulnerability was determined in D-Link DIR-868L 2.03b01. Impacted is the function SetMACFilters2 of the component HNAP. This manipulation of the argument MacAddress causes os command injection. It i |
| CVE-2026-148952 | 9.9 | 0.7% | A vulnerability was determined in D-Link DIR-685 1.01/2.02b02. The affected element is the function is_valid_DT_TIME of the file /usr/sbin/cm.cgi of the component CGI. This manipulation of the argumen |
| CVE-2026-148486 | 9.8 | 0.7% | The CI-T10 Auto-Tracking PTZ Conferencing Camera developed by AREC has an Initialization of a Resource with an Insecure Default vulnerability. An unauthenticated remote attacker can read and modify sy |
| CVE-2026-147791 | 9.8 | 2.0% | OpenL Studio before 7.0.0 contains an expression language injection vulnerability in TableEditorDispatcher that allows unauthenticated remote attackers to execute arbitrary code by sending a request t |
| CVE-2026-147792 | 9.8 | 2.2% | OpenL Studio from 5.26.0 before 7.0.0 contains a code injection vulnerability in the anonymous Excel comparison endpoint that allows unauthenticated remote attackers to execute arbitrary code by uploa |
| CVE-2026-149132 | 9.8 | 2.5% | OmniRoute before v3.8.52 contains an OS command injection vulnerability in the ACP registry's tokenizeVersionCommand function, which allows attackers to bypass the version-probe argument restriction b |
| CVE-2026-130636 | 9.8 | 1.1% | The Infocob CRM Forms plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 2.7.0 via the persistOneFile function. This is due to missing file-type validati |
| CVE-2026-129842 | 9.8 | 0.4% | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Signum Teknoloji Tanıtım ve Eğitim windesk.fm allows SQL Injection.

This issue affects windesk.fm |
| CVE-2026-94303 | 9.8 | 0.4% | The firmware update process checks a device-model identifier and an unkeyed MD5 checksum but does not verify a vendor signature. An unauthenticated  remote attacker who can deliver an image through th |
| CVE-2026-135497 | 9.8 | n/a | Xiaomi Mi Router 3 (R3), Mi Router Pro (R3P), Mi Router HD (R3D), and Mi Router 3C (R3L) contain a path traversal vulnerability in the sysapihttpd nginx configuration that allows unauthenticated attac |
| CVE-2026-149466 | 9.8 | n/a | Grav from 2.0.0 before 2.2.35 contains an authorization bypass vulnerability that allows page editors to overwrite or strip permissions from pages through front-end Flex pages forms. Attackers can res |
| CVE-2026-149483 | 9.8 | n/a | Reposilite from 3.0.0 before 3.6.7 contains an authentication bypass vulnerability in LdapAuthenticator.authenticate that allows unauthenticated attackers to log in by supplying an empty password. Att |
| CVE-2026-149667 | 9.8 | n/a | An Otter Wiki 2.2.0 before 2.27.0 contains an improper link resolution vulnerability in Wiki.upload_attachments that allows attackers with upload permission to write files into the repository's .git d |
| CVE-2026-149437 | 9.6 | n/a | SiYuan before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject markup through an unencoded database field identifier in calendar HTML attributes. Attackers ca |
| CVE-2026-149438 | 9.6 | n/a | SiYuan Desktop before 3.9.0 contains a stored cross-site scripting vulnerability that allows attackers to inject markup through an unencoded database view identifier rendered in view tabs. Attackers c |
| CVE-2026-148954 | 9.1 | 0.5% | A vulnerability was identified in D-Link DIR-816 1.01CNB04. The impacted element is the function check of the file /cgi-bin/upload.cgi of the component Firmware Upgrade Handler. Such manipulation lead |
| CVE-2026-142540 | 9.1 | 1.1% | The WP Database Backup – Unlimited Database & Files Backup by Backup for WP plugin for WordPress is vulnerable to Arbitrary File Write leading to Remote Code Execution in all versions up to, and inclu |
| CVE-2026-131840 | 9.1 | 0.7% | The ProfilePress – Paid Membership, Online Courses (LMS), Ecommerce, User Registration & Login Form, User Profile & Restrict Content plugin for WordPress is vulnerable to authorization bypass in all v |
| CVE-2026-149491 | 9.0 | n/a | OpenRemote core before 1.35.0 contains a stored cross-site scripting vulnerability that allows realm asset writers to inject markup by storing malicious direction or label values on located ThingAsset |
| CVE-2026-148140 | 8.8 | 1.4% | The HiPKI Local Sign Server of HiCOS PKI Smart Card developed by Chunghwa Telecom has an OS Command Injection vulnerability. Unauthenticated remote attackers can lure victims into visiting a malicious |
| CVE-2026-128822 | 8.8 | 2.2% | Improper neutralization of special elements used in an OS command ('OS command injection') vulnerability in Talentsoft Yazılım e-BAP allows OS Command Injection.

This issue affects e-BAP: before 4912 |
| CVE-2026-147801 | 8.8 | 1.3% | JumpServer from 3.0.0 before 5.1.0 contains a server-side template injection vulnerability in the Ansible automation inventory that allows authenticated users with database asset management permission |
| CVE-2026-148869 | 8.8 | 1.0% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in usergroup_admin.php that lets restricted administrators modify higher-privileged non-superuser accounts. Attackers with the admin |
| CVE-2026-148912 | 8.8 | 1.1% | OpenEMR before 8.6.0 contains an authorization bypass vulnerability in the patient portal GenericRouter that lets any authenticated staff user skip route-level ACL checks because bootstrap_pid is unse |
| CVE-2026-148923 | 8.8 | 1.4% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in eight endpoints, including find_patient_popup.php, multi_patients_finder_ajax.php, document_helpers.php, rule_setting.php, addlis |
| CVE-2026-148924 | 8.8 | 1.6% | OpenEMR before 8.6.0 contains an authorization bypass vulnerability in user_settings.php that allows authenticated backend users to override security-sensitive globals by using uppercase GLOBAL: setti |
| CVE-2026-149027 | 8.8 | 0.7% | Cursor through 3.9.8 contains a user interface misrepresentation vulnerability in the mcp/install deeplink handler that allows attackers to conceal malicious commands by padding arguments with tab cha |
| CVE-2026-149203 | 8.8 | 0.3% | Vendure 3.6.0 before 3.7.4 contains a missing authorization vulnerability in the rotateApiKey Admin API mutation that allows low-privileged administrators to escalate privileges. Administrators holdin |
| CVE-2026-149204 | 8.8 | 0.4% | LaraPaper before 0.46.0 contains a server-side template injection vulnerability that allows authenticated users to execute PHP code by supplying Blade markup compiled via Blade::render(). Attackers ca |
| CVE-2026-149205 | 8.8 | 0.5% | numcodecs 0.1.0 before 0.15.2, 0.16.0 before 0.16.6, and 0.17.0 before 0.17.1 contains a deserialization of untrusted data vulnerability in Pickle.decode that passes chunk bytes directly to pickle.loa |
| CVE-2026-149363 | 8.8 | n/a | The Privileged Access Management System developed by Dimerco Data System has a Remote Code Execution vulnerability. When a user browses a malicious website, an unauthenticated remote attacker can expl |
| CVE-2026-149364 | 8.8 | n/a | The Privileged Access Management System developed by Dimerco Data System has a Use of Hard-coded Cryptographic Key vulnerability. An authenticated remote attacker can exploit a specific API to obtain  |
| CVE-2026-149409 | 8.8 | n/a | Dockhand through 1.0.58 contains an authentication bypass vulnerability that allows non-admin users with settings:edit to disable authentication globally via PUT /api/auth/settings. Attackers can set  |
| CVE-2026-149410 | 8.8 | n/a | Dockhand through 1.0.58 contains a remote code execution vulnerability that allows users with stacks:view permission to inject reserved environment keys like PATH or LD_PRELOAD via the envVars map of  |
| CVE-2026-149473 | 8.8 | n/a | Admidio before 5.0.19 contains an improper privilege management vulnerability allowing group leaders and contact editors to change an Administrator's email address via profile_new.php. Attackers can a |
| CVE-2026-149508 | 8.8 | n/a | Astral uv 0.1.29 before 0.13.10 extracts ZIP members that use data descriptors to the end of their compressed data, ignoring smaller compressed sizes in the central directory, unlike Python's zipfile. |
| CVE-2026-130895 | 8.8 | n/a | A vulnerability was reported in Lenovo Smartdeu PC application, distributed exclusively in the Chinese market, where an improperly protected WebSocket service could allow an attacker on the local netw |
| CVE-2026-130897 | 8.8 | n/a | A vulnerability was reported in Lenovo Smartdeu PC application, distributed exclusively in the Chinese market, where insufficient authorization controls could allow an attacker on the local network to |
| CVE-2026-130898 | 8.8 | n/a | A vulnerability was reported in Lenovo Smartedu PC application, distributed exclusively in the Chinese market, where an improperly protected WebSocket service could allow an attacker on the local netw |
| CVE-2026-130900 | 8.8 | n/a | A vulnerability was reported in Lenovo Emulator Application, distributed exclusively in the Chinese market, where an insecure configuration could allow an unauthenticated attacker on the local network |
| CVE-2026-149682 | 8.8 | n/a | LocalAI 4.2.0 through 5.2.0 contains a server-side template injection vulnerability in the tinygrad backend that renders model chat_template values with an unsandboxed jinja2 Environment. Attackers su |
| CVE-2026-87049 | 8.7 | 0.6% | A flaw was found in operator-foundry. Untrusted external actors can exploit over-permissive GitHub access tokens and Google Cloud Platform (GCP) Workload Identity Federation credentials granted to a t |
| CVE-2026-149139 | 8.7 | 0.6% | AlchemyCMS 8.4.0 before 8.4.8 contains a stored cross-site scripting vulnerability that allows Editor or Author users to inject markup through unescaped attachment and page names in admin select compo |
| CVE-2026-147680 | 8.4 | 0.3% | LiteLLM proxy from 1.63.2 before 1.103.0 adds deployments built from client-supplied api_key, api_base, or base_url to the router's shared deployment list. Authenticated attackers can redirect other u |
| CVE-2026-104685 | 8.4 | n/a | Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in TÜBİTAK BİLGEM Yazılım Teknolojileri Araştırma Enstitüsü Pardus USB Formatter allows Path Traversal.

Th |
| CVE-2026-147846 | 8.3 | 0.6% | Wiredoor before 1.8.2 contains a mass assignment vulnerability that allows attackers holding any node personal access token to overwrite other nodes' services by supplying an id field to POST /api/cli |
| CVE-2026-147811 | 8.3 | 1.2% | CERN File Transfer Service (FTS3) REST API (fts-rest-flask) before 3.14.5 contains an argument injection vulnerability that allows authenticated attackers to add arbitrary command-line options to the  |
| CVE-2026-148897 | 8.3 | 1.0% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in the module ACL AclController ajaxAction that allows low-privileged users to modify module group ACLs without an admin check or CS |
| CVE-2026-138620 | 8.2 | 0.3% | A flaw was found in grub2. Negative width or height values from an unsigned theme file can be stored in unsigned viewport dimensions. Integer wrap in viewport clamping can leave an oversized viewport, |
| CVE-2026-147797 | 8.2 | 0.9% | context-mode before 2.0.0 contains a server-side request forgery vulnerability in the classifyIp guard used by the ctx_fetch_and_index tool that allows remote attackers to reach loopback services and  |
| CVE-2026-149068 | 8.2 | 0.7% | Algernon before 1.19.0 contains a permission bypass vulnerability in domain mode that allows unauthenticated attackers to escape per-site document roots by sending a dot-prefixed Host header. Attacker |
| CVE-2026-149399 | 8.2 | n/a | PictShare before 3.8.0 contains a use of less trusted source vulnerability in getUserIP() that trusts client-supplied CF-Connecting-IP, X-Forwarded-For, or Client-IP headers without verifying a truste |
| CVE-2026-147652 | 8.1 | 1.0% | Froxlor 2.2.0 before 2.3.17 contains a PHP code injection vulnerability in its installer, which writes the MySQL password unvalidated into a fixed EOT nowdoc in lib/userdata.inc.php. Unauthenticated a |
| CVE-2026-128112 | 8.1 | 1.1% | The Awesome Support – WordPress HelpDesk & Support Plugin plugin for WordPress is vulnerable to authorization bypass in all versions up to, and including, 6.4.2 This is due to the plugin not properly  |
| CVE-2026-123423 | 8.1 | 1.3% | OpenEMR before 8.6.0 contains an authentication bypass vulnerability that allows attackers with a user's password to skip TOTP or U2F verification in the OAuth2 authorization-code flow. Attackers can  |
| CVE-2026-147499 | 8.1 | 1.1% | Wazuh Manager from 4.14.6 before 4.14.10 contains a path traversal vulnerability in delete_diff() that allows authenticated non-administrator API users to delete the /var/ossec/queue directory by regi |
| CVE-2026-148854 | 8.1 | 0.7% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in the patient portal OnsiteDocument API that lets staff with only the patientportal/portal ACL access any patient's portal document |
| CVE-2026-148860 | 8.1 | 0.9% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in messages/save.php that allows authenticated staff users to bypass patient squad restrictions. Attackers can invoke the sms_search |
| CVE-2026-148873 | 8.1 | 0.9% | OpenEMR before 8.6.0 contains a stored cross-site scripting vulnerability in labdata.php, which renders procedure result codes into an unquoted HTML attribute where whitespace is not escaped. Authenti |
| CVE-2026-148881 | 8.1 | 1.0% | OpenEMR before 8.6.0 contains an insecure direct object reference in portal/lib/doc_lib.php whose audit_delete branch deletes portal documents and marks portal activity rows deleted using user-supplie |
| CVE-2026-148901 | 8.1 | 0.9% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Standard REST Document API that allows authenticated API clients to bypass patient squad restrictions. Attackers holding a be |
| CVE-2026-148910 | 8.1 | 0.9% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in multiple Zend modules that allows any authenticated user to reach controllers lacking ACL checks by direct URL. Low-privilege att |
| CVE-2026-148925 | 8.1 | 0.9% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in PortalPatientAccessGuard and portal document controllers that allows portal-enabled staff users to bypass patient squad restricti |
| CVE-2026-148929 | 8.1 | 0.9% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in sl_eob_patient_note.php that allows authenticated accounting users to access restricted patient billing notes by supplying an arb |
| CVE-2026-148933 | 8.1 | 0.5% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in create_portallogin.php that allows users with portal administration rights to create credentials for squad-restricted patients wi |
| CVE-2026-148947 | 8.1 | 1.0% | C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 contains an authentication bypass vulnerability that allows unauthenticated remote attackers to hijack administrator sessions because the w |
| CVE-2026-148949 | 8.1 | 0.3% | C-COM Satellite Systems iNetVu 7715 Firmware before 9.11.1.1 contains a cross-site request forgery vulnerability because its web management interface lacks anti-CSRF tokens on state-changing requests. |
| CVE-2026-149030 | 8.1 | 1.2% | D-Link DSL-224 firmware 2.5.0 through 3.0.10 contains a stack-based buffer overflow in the /sbin/tr069 Connection Request Digest authentication handler on TCP port 8999. Unauthenticated attackers can  |
| CVE-2026-149092 | 8.1 | 0.6% | DRYTRIX TimeTracker before 5.23.0 contains a password reset poisoning vulnerability that allows unauthenticated attackers to redirect reset links by injecting Host or X-Forwarded-Host headers. Attacke |
| CVE-2026-149207 | 8.1 | 0.3% | @platformatic/mcp 1.1.0 before 2.5.3 contains an open redirect vulnerability in its OAuth routes that allows unauthenticated attackers to steal access tokens via an unvalidated redirect_uri parameter. |
| CVE-2026-149212 | 8.1 | 0.3% | Taskview Community before 1.57.0 contains a permissive CORS vulnerability in api/src/middlewares/cors.ts that accepts the 'null' origin with credentials, allowing attackers to read refresh token respo |
| CVE-2026-149213 | 8.1 | 0.8% | Webmin before 2.680 and Usermin before 2.580 contain a CRLF injection vulnerability in validate_external_user in miniserv-lib.pl that allows unauthenticated remote attackers to log in as other users.  |
| CVE-2026-137276 | 8.1 | 0.6% | The WPCOM Member plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 1.8.3. This is due to `session_prefix()` deriving t |
| CVE-2026-147758 | 8.1 | 0.6% | The FakerPress plugin for WordPress is vulnerable to Media File Deletion in all versions up to, and including, 0.11.0 via the `meta` parameter of the `fakerpress/v1/attachments/generate` REST API endp |
| CVE-2026-105000 | 8.1 | 0.8% | The Mine CloudVod plugin for WordPress is vulnerable to Authentication Bypass in all versions up to, and including, 2.6.5 via the `mcv_login` function. This is due to the SMS verification-code check b |
| CVE-2026-121719 | 8.1 | 0.9% | The Shibboleth plugin for WordPress is vulnerable to Authentication Bypass via HTTP Header Spoofing in versions up to, and including, 2.5.4 The vulnerability exists because the `shibboleth_session_act |
| CVE-2026-137800 | 8.1 | n/a | An unauthenticated remote attacker in a man-in-the-middle position is able to read and modify OPC UA PubSub communication between the affected devices. |
| CVE-2026-142347 | 8.1 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the SMS management function that allows unauthenticated remote attackers to |
| CVE-2026-149411 | 8.1 | n/a | WWBN AVideo from 29.1.0 before 29.10.0 contains an incomplete fix in the Meet plugin's uploadRecordedVideo.json.php endpoint, which starts an HTTP session and assigns the user selected by the uploaded |
| CVE-2026-149428 | 8.1 | n/a | SiYuan before 3.9.0 fails to consistently identify JavaScript query embeds during clipboard sanitization, allowing attackers to persist executable content in documents. Attackers can lure users into p |
| CVE-2026-149451 | 8.1 | n/a | NocoDB before 2026.10.0 does not verify that attachment paths or URLs supplied to data-import preview and import operations belong to the caller's base or workspace. An authenticated user with the bas |
| CVE-2026-149676 | 8.1 | n/a | dnsmasq 2.93 contains a signal handler race condition that allows remote attackers to corrupt memory by interleaving PIPE_OP_KILLED messages with child-to-parent pipe data during DNSSEC TCP validation |
| CVE-2026-149469 | 8.0 | n/a | Grav 2.0.0 before 2.2.35 names the temporary folder for pending form uploads after the visitor's raw PHP session id, and the Form plugin writes that path into saved form entries. A publisher with page |
| CVE-2026-149078 | 7.8 | 0.4% | Atomica before 1.32.6 contains a code injection vulnerability in parse_function() in atomica/function_parser.py that allows attackers to escape the sandbox restricting parameter Function strings in fr |
| CVE-2026-149552 | 7.8 | n/a | tmuxinator from 0.10.0 before 3.4.3 contains an OS command injection vulnerability in new_project_with_session in lib/tmuxinator/cli.rb that writes unescaped pane_current_path values into 'cd' command |
| CVE-2026-149553 | 7.8 | n/a | tmuxinator from 0.10.0 before 3.4.3 contains a template injection vulnerability in new_project_with_session in lib/tmuxinator/cli.rb that writes captured session values without neutralizing ERB tags.  |
| CVE-2026-149554 | 7.8 | n/a | Tmuxinator from 0.10.0 before 3.4.3 contains a command injection vulnerability in the tmuxinator new <project> <session> command that copies unsanitized tmux format sequences. Attackers controlling a  |
| CVE-2026-149555 | 7.8 | n/a | tmuxinator from 0.10.0 before 3.4.3 contains a command injection vulnerability in the tmuxinator new command that copies captured tmux pane paths without rejecting control characters. Attackers contro |
| CVE-2026-74246 | 7.7 | 0.6% | A flaw was found in Red Hat Quay's custom build trigger handler. This vulnerability allows a user with organization repository administrative privileges and the FEATURE_BUILD_SUPPORT enabled to read a |
| CVE-2026-149463 | 7.7 | n/a | NocoDB before 2026.10.2 contains an information disclosure vulnerability that allows authenticated users to infer restricted column values by applying filter and sort parameters on nested link endpoin |
| CVE-2026-123428 | 7.6 | 0.8% | OpenEMR 8.2.0 before 8.6.0 contains a stored cross-site scripting vulnerability in portal/messaging/js/messages.js that renders entity-decoded message bodies via innerHTML without escaping. Authentica |
| CVE-2026-148888 | 7.6 | 0.8% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in library/ESign/Form/Controller.php that allows authenticated clinical users to bypass encounter sensitivity and patient squad chec |
| CVE-2026-147657 | 7.5 | 0.2% | The DNSSEC verifier in the hickory-net crate of Hickory DNS before 0.26.4 accepts negative responses for queries in signed zones when every authority-section record validates as insecure, without chec |
| CVE-2026-147661 | 7.5 | 0.6% | hickory-proto (Hickory DNS) before 0.26.4 pre-allocates the query vector during message decoding using the QDCOUNT value from the incoming message header as-is, without validating it against the actua |
| CVE-2026-147671 | 7.5 | 0.5% | Kerberos.io Agent before 3.14.4 contains a missing authentication vulnerability in the /ws WebSocket endpoint that allows unauthenticated attackers to access the live camera stream. Attackers can send |
| CVE-2026-147425 | 7.5 | 0.6% | Netty's MQTT codec trusts the attacker-declared Remaining Length of an inbound `SUBACK` or `UNSUBACK` packet. `MqttDecoder.decodeSubackPayload()` and `MqttDecoder.decodeUnsubAckPayload()` pass the val |
| CVE-2026-136678 | 7.5 | 0.3% | A flaw was found in grub2's XFS filesystem driver. When parsing a single-extent XFS directory, grub2 uses an untrusted on-disk leaf_count to compute the end of directory entries without adequate bound |
| CVE-2026-148718 | 7.5 | 1.2% | plist (npm) versions 5.0.1 through 5.1.1 contain a denial-of-service vulnerability in the binary property list parser where the offset table is validated for bounds but not for duplicate entries, allo |
| CVE-2026-112196 | 7.5 | 0.8% | The Stork REST API endpoint GET /sse?stream=message is exposed with no authentication required.
This issue affects Stork versions 0.1.0 through 2.6.0. |
| CVE-2026-147495 | 7.5 | 1.4% | Wazuh API from 4.9.0 before 4.14.10 contains a denial of service vulnerability in WazuhAccessLoggerMiddleware that allows unauthenticated attackers to stop wazuh-apid because request bodies are buffer |
| CVE-2026-147500 | 7.5 | 1.3% | Wazuh Manager from 4.2.0 before 4.14.10 contains a path traversal vulnerability in wazuh-analysisd doDiff() that allows remote unauthenticated attackers to write files outside the diff directory via c |
| CVE-2026-148942 | 7.5 | 0.8% | pdfminer.six through 20260107 contains an infinite loop vulnerability in resolve1() and resolve_all() in pdfminer/pdftypes.py, which follow indirect references without cycle detection. Attackers can s |
| CVE-2026-148946 | 7.5 | 0.9% | valkey-search 1.1.0 through 1.3.0 contains an algorithmic complexity vulnerability in Scanner::PopDouble() that copies remaining input before every strtod call, causing quadratic parsing time. Attacke |
| CVE-2026-149074 | 7.5 | 1.0% | Shairport Sync before 5.8 built with AirPlay 2 support contains an uninitialized pointer free in handle_get_info() in rtsp.c, allowing unauthenticated attackers to crash the daemon. Attackers can send |
| CVE-2026-149077 | 7.5 | 0.9% | NASA JPL ION-DTN before 4.2.1-a.1 contains a heap-based buffer overflow in the bputa CFDP receive adapter that copies bundle data without checking length. Remote unauthenticated DTN peers can deliver  |
| CVE-2026-149087 | 7.5 | 1.1% | Trafilatura 0.8.2 before 2.4.0 contains an inefficient regular expression vulnerability in SitemapObject.extract_sitemap_langlinks() that allows remote unauthenticated attackers to cause denial of ser |
| CVE-2026-149095 | 7.5 | 1.3% | YiShaAdmin through 3.1 contains an unauthenticated path traversal vulnerability in FileController.DeleteFile that allows remote attackers to delete arbitrary files by supplying '..' sequences in fileP |
| CVE-2026-149105 | 7.5 | 0.9% | Lakasir before 1.2.0 contains a missing authentication vulnerability that allows unauthenticated attackers to download shop reports via the /member/*-report/generate routes in routes/tenant.php. Attac |
| CVE-2026-149106 | 7.5 | 0.9% | SGLang through 1.0.0 contains a denial of service vulnerability that allows unauthenticated attackers to crash the server by submitting token IDs outside the model vocabulary. Attackers can send an in |
| CVE-2026-0342 | 7.5 | 0.4% | An improper validation vulnerability in the SAML authentication feature of Palo Alto Networks PAN-OS® software allows an unauthenticated user to cause a denial of service (DoS) by sending a specially  |
| CVE-2026-149140 | 7.5 | 1.1% | SGLang through 1.0.0 contains a denial of service vulnerability that allows unauthenticated remote attackers to crash the server by supplying unvalidated multi_item_delimiter_indices when multi-item s |
| CVE-2026-148951 | 7.5 | 1.0% | A vulnerability was found in D-Link DIR-830M and DWR-921 up to 20261118. Impacted is the function json_loads of the file /usr/sbin/anweb of the component JSON Request Parser. The manipulation results  |
| CVE-2026-147812 | 7.5 | 0.8% | OpenJPEG through 2.5.4 contains an infinite loop vulnerability in the OpenJPIP server's receive_stream() function in src/lib/openjpip/sock_manager.c that allows remote attackers to cause a denial of s |
| CVE-2026-149209 | 7.5 | 0.4% | KiwiFS 0.3.0 before 0.19.65 and 0.20.0 contains a missing authentication vulnerability because Server.setupRoutes applies authMiddleware only to the /api/kiwi route group, leaving /raw/*, /llms.txt an |
| CVE-2026-149211 | 7.5 | 0.4% | chatery_whatsapp before 2.1.0 contains a missing authentication vulnerability in its Socket.IO server and WebSocket stats endpoint that lets unauthenticated attackers receive other sessions' WhatsApp  |
| CVE-2026-149215 | 7.5 | 0.4% | ReportLab before 5.1.3 contains an excessive memory allocation vulnerability in the rl_safe_eval sandbox that leaves shift operators and integer multiplication unbounded. Attackers supplying expressio |
| CVE-2026-149219 | 7.5 | 1.1% | D-Link DIR-820L rev B1 firmware 2.02B04 through 2.03B01 contains a NULL pointer dereference vulnerability in the jjhttpd HNAP handler that allows unauthenticated attackers to crash the web server. Att |
| CVE-2026-125316 | 7.5 | 0.7% | The Abandoned Cart Lite for WooCommerce plugin for WordPress is vulnerable to Authentication Bypass via Cart Recovery Link Replay in all versions up to, and including, 6.9.0. This is due to `wcal_emai |
| CVE-2026-135623 | 7.5 | 0.3% | The GamiPress – Gamification plugin to reward points, badges & ranks in WordPress, now with AI plugin for WordPress is vulnerable to Information Exposure in all versions up to, and including, 8.1.8 vi |
| CVE-2026-100165 | 7.5 | 0.6% | The WPCargo Track & Trace plugin for WordPress is vulnerable to Insecure Direct Object Reference in all versions up to, and including, 8.0.5 via the 'shipmentID' parameter due to missing validation on |
| CVE-2026-110727 | 7.5 | 0.7% | The JAY Login & Register plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 2.6.10 This is due to an incomplete fix applied in response to CVE-2025-15100, |
| CVE-2026-121718 | 7.5 | 0.7% | The Shibboleth plugin for WordPress is vulnerable to Authentication Bypass by Alternate Channel in all versions up to, and including, 2.5.4 The plugin's "Disable Local Authentication" enforcement is i |
| CVE-2026-125057 | 7.5 | 1.4% | The Material Dashboard plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 1.4.13 via the '_avatar' parameter parameter. This makes it possible for unauthen |
| CVE-2026-130009 | 7.5 | 1.5% | The QRcdr – Frontend Generator for Custom and Dynamic QR Codes plugin for WordPress is vulnerable to Directory Traversal in all versions up to, and including, 1.2.5 via the 'style[optionlogo]' paramet |
| CVE-2026-149061 | 7.5 | 1.1% | The BuddyPress plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 14.5.2 via deserialization of untrusted input within the get_profile_field_unserialized_ |
| CVE-2026-146709 | 7.5 | 0.6% | A flaw was found in librelp. An attacker on the network can bypass peer authentication to inject forged log entries or intercept sensitive log data. This issue occurs when Transport Layer Security (TL |
| CVE-2026-117689 | 7.5 | n/a | The Autopay plugin for WordPress is vulnerable to Insecure Direct Object Reference in all versions up to, and including, 5.1.1 via the 'OrderID' parameter due to missing validation on a user controlle |
| CVE-2026-120041 | 7.5 | n/a | The Tiered Pricing Table for WooCommerce plugin for WordPress is vulnerable to Local File Inclusion in all versions up to, and including, 8.3.1 via the 'table_style' parameter parameter. This makes it |
| CVE-2026-15347 | 7.5 | n/a | The Easy Upload Files During Checkout plugin for WordPress is vulnerable to generic SQL Injection via the 'eufdc' parameter in all versions up to and including 3.0.3 due to insufficient escaping on th |
| CVE-2026-80468 | 7.5 | n/a | Improper neutralization of special elements used in an SQL command ('SQL injection') vulnerability in Talentsoft Yazılım e-BAP allows SQL Injection.

This issue affects e-BAP: before 49555. |
| CVE-2026-149414 | 7.5 | n/a | n8n before 2.49.2 and 3.x before 3.4.0 contains a sandbox escape vulnerability in workflow expression evaluation, where a flaw in how the bundled V8 engine internalizes certain strings lets a crafted  |
| CVE-2026-149443 | 7.5 | n/a | NocoDB before 2026.10.2 contains a race condition in registerNewUserIfAllowed that allows unauthenticated attackers to obtain the super-admin role by signing up concurrently on an instance with no use |
| CVE-2026-149452 | 7.5 | n/a | NocoDB before 2026.10.2 contains an information disclosure vulnerability in the public shared calendar endpoint that allows anonymous attackers to bypass column masks, row filters and row caps by inje |
| CVE-2026-149459 | 7.5 | n/a | NocoDB before 2026.10.2 contains a race condition vulnerability in signup that allows unauthenticated attackers to create duplicate accounts by sending concurrent registration requests for one email.  |
| CVE-2026-149460 | 7.5 | n/a | NocoDB before 2026.08.0 contains an information disclosure vulnerability that allows anonymous attackers to read hidden column values by abusing the public shared-view bulk read endpoint. Attackers ca |
| CVE-2026-149461 | 7.5 | n/a | NocoDB before 2026.08.0 contains an information disclosure vulnerability that allows unauthenticated attackers to read hidden linked table columns by supplying arbitrary fields entries to the public s |
| CVE-2026-149464 | 7.5 | n/a | Grav from 2.0.0 before 2.2.35 and the Grav Flex Objects plugin before 1.4.20 contain an authorization bypass in front-end Flex user-accounts forms: the create task does not reject existing objects, an |
| CVE-2026-149465 | 7.5 | n/a | Grav from 2.0.0 before 2.2.35 and the Grav API plugin before 1.1.26 contain an information disclosure vulnerability that allows users with api.access and admin.users.read to read plain-text passwords  |
| CVE-2026-149471 | 7.5 | n/a | Grav 2.0.0 before 2.2.35 contains a Twig sandbox bypass vulnerability that allows publishers to read restricted configuration by passing objects to allowlisted page metadata() and taxonomy() accessors |
| CVE-2026-149480 | 7.5 | n/a | markdown-exec from 0.1.0 before 1.14.1 contains a code injection vulnerability in the code_block() helper that wraps output in a fixed backtick fence without checking content for longer backtick runs. |
| CVE-2026-149497 | 7.5 | n/a | SvelteKit from 2.49.0 before 3.4.1 contains a memory exhaustion vulnerability that allows unauthenticated attackers to crash the server by submitting crafted remote form request bodies. Attackers can  |
| CVE-2026-149498 | 7.5 | n/a | SvelteKit (@sveltejs/kit) from 2.47.3 before 3.4.1 contains a denial of service vulnerability that allows unauthenticated attackers to exhaust CPU by triggering repeated validation issue processing du |
| CVE-2026-149499 | 7.5 | n/a | SvelteKit @sveltejs/kit from 3.0.0-next.11 before 3.4.1 contains a denial of service vulnerability that allows remote attackers to make the server read attacker-chosen files via error message text. At |
| CVE-2026-149502 | 7.5 | n/a | @sveltejs/kit from 3.0.0-next.25 before 3.4.1 attempts to add a header to responses with immutable headers, such as those from fetch or Response.redirect, outside its error handling when the reroute h |
| CVE-2026-149505 | 7.5 | n/a | SvelteKit @sveltejs/adapter-node from 6.0.0-next.12 before 6.0.6 contains a denial of service vulnerability that allows remote attackers to crash the server by triggering an invalid Location header. A |
| CVE-2026-149506 | 7.5 | n/a | SvelteKit (@sveltejs/kit) from 2.42.0 before 3.4.1 contains a denial of service vulnerability that allows unauthenticated attackers to create unbounded array lengths in parsed form data. Attackers can |
| CVE-2026-149681 | 7.5 | n/a | Transmission 3.00 and 4.0.0 before 4.1.5 contains an out-of-bounds read vulnerability in libtransmission block handling that fails to validate received piece indexes and offsets. Malicious BitTorrent  |
| CVE-2026-149693 | 7.5 | n/a | SGLang through 1.0.0 contains an improper input validation vulnerability that allows unauthenticated attackers to crash the server by sending malformed input_embeds to POST /generate. Attackers can su |
| CVE-2026-149415 | 7.4 | n/a | n8n before 2.49.0 and 3.x before 3.3.0 contains an improper authorization vulnerability in the Chroma Vector Store node, which accepts a Chroma Cloud credential with an empty API key and then falls ba |
| CVE-2026-147537 | 7.3 | 0.4% | A security flaw has been discovered in AnQiCMS up to 3.8.4. This issue affects some unknown processing of the file /search. Performing a manipulation of the argument q results in sql injection. It is  |
| CVE-2026-147543 | 7.3 | 0.5% | A flaw has been found in drylikov SupaNext CMS up to 74170af31eee24700232de9bc67ca5b6a398abb5. This affects an unknown function of the component Supabase Data Access Handler. This manipulation causes  |
| CVE-2026-148938 | 7.3 | 0.7% | A security flaw has been discovered in SourceCodester Online Job Portal 1.0. Affected is an unknown function of the file Admin/EditUser.php. The manipulation of the argument UserId results in missing  |
| CVE-2026-149201 | 7.2 | 0.3% | nopCommerce before 5.00.2 contains an incorrect authorization vulnerability in the CustomerController Edit and RemoveBindMFA actions that allows staff users to modify administrator accounts. Attackers |
| CVE-2026-87934 | 7.2 | 0.4% | The WP Ghost (Hide My WP Ghost) – Security & Firewall plugin for WordPress is vulnerable to Server-Side Request Forgery in all versions via the getRequest. This makes it possible for unauthenticated a |
| CVE-2026-142340 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the Portal configuration function that allows authenticated attackers with  |
| CVE-2026-142341 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the account unlock function that allows authenticated attackers with config |
| CVE-2026-142342 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DHCP pool configuration function that allows authenticated attackers wi |
| CVE-2026-142343 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the Inex configuration import function that allows authenticated attackers  |
| CVE-2026-142344 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DLS configuration function that allows authenticated attackers with con |
| CVE-2026-142345 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the cellular dial-up function that allows authenticated attackers with conf |
| CVE-2026-142346 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the OpenVPN configuration function that allows authenticated attackers with |
| CVE-2026-142348 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DHCP domain configuration function that allows authenticated attackers  |
| CVE-2026-142349 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the IPsec identity configuration function that allows authenticated attacke |
| CVE-2026-142350 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the modem driver upload function that allows authenticated attackers with c |
| CVE-2026-142351 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the serial number handling function that allows authenticated attackers wit |
| CVE-2026-142352 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the WDS configuration function that allows authenticated attackers with con |
| CVE-2026-142353 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the configuration backup import function that allows authenticated attacker |
| CVE-2026-142354 | 7.2 | n/a | InHand Networks IR302 prior to 3.5.120 and IR305 and IR315 prior to 1.0.130 contain an OS command injection vulnerability in the DDNS configuration function that allows authenticated attackers with co |
| CVE-2026-142356 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the Captive Portal deletion function that allows authenticated attackers to execute arbitrary commands as root.  |
| CVE-2026-142357 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the DDNS configuration function that allows authenticated attackers to execute arbitrary commands as root. Attac |
| CVE-2026-142358 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the L2TP VPN function that allows authenticated attackers to execute arbitrary programs as root. Attackers can e |
| CVE-2026-142359 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the PPPoE dial-up function that allows authenticated attackers to execute arbitrary programs as root. Attackers  |
| CVE-2026-142360 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the packet capture function that allows authenticated attackers to execute arbitrary commands as root. Attackers |
| CVE-2026-142361 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the link quality monitoring function that allows authenticated attackers to execute arbitrary commands as root.  |
| CVE-2026-142362 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the Captive Portal logo configuration function that allows authenticated attackers to execute arbitrary commands |
| CVE-2026-142363 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the VRRP configuration function that allows authenticated attackers to execute arbitrary commands as root. Attac |
| CVE-2026-142364 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the VXLAN configuration function that allows authenticated attackers to execute arbitrary commands as root. Atta |
| CVE-2026-142365 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the static routing function that allows authenticated attackers to execute arbitrary commands as root. Attackers |
| CVE-2026-142366 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the IPsec peer configuration function that allows authenticated attackers to execute arbitrary commands as root. |
| CVE-2026-142367 | 7.2 | n/a | InHand Networks ER805 prior to 2.0.30 contains an OS command injection vulnerability in the QoS configuration function that allows authenticated attackers to execute arbitrary commands as root. Attack |
| CVE-2026-149456 | 7.2 | n/a | NocoDB from 2026.05.1 before 2026.10.2 contains a path traversal vulnerability in validateSqliteFilename.ts that allows users able to create data sources to attach the internal metadata database by us |
| CVE-2026-149664 | 7.2 | n/a | Akaunting through 3.3.2 contains an authorization bypass vulnerability in app/Http/Controllers/Auth/Users.php that allows authenticated users to manage users outside their company by supplying arbitra |
| CVE-2026-148905 | 7.1 | 0.7% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in the Prior Authorization Manager public/index.php that lets authenticated users bypass patient squad restrictions. Attackers with  |
| CVE-2026-148907 | 7.1 | 0.7% | OpenEMR before 8.6.0 contains IDOR and missing authorization flaws in the Comlink Telehealth module, whose TeleconferenceRoomController trusts a user-supplied eid and whose moduleConfig.php lacks an A |
| CVE-2026-148909 | 7.1 | 0.7% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in library/ajax/upload.php that allows authenticated staff users to access other patients' DICOM viewer state by supplying a global  |
| CVE-2026-148921 | 7.1 | 0.7% | OpenEMR before 8.6.0 contains a missing authorization vulnerability in fee_sheet/new.php that allows authenticated users to save billing lines without patient squad checks. Attackers with fee-sheet wr |
| CVE-2026-149069 | 7.1 | 0.7% | Openship through 3.0 contains a missing authorization vulnerability in the Keystone User list that allows any signed-in user to delete other user accounts via the deleteUser and deleteUsers GraphQL mu |
| CVE-2026-149210 | 7.1 | 0.2% | Corteza before 2026.9.0 contains a missing authorization vulnerability in the Compose attachment Read and Delete handlers that allows any authenticated user to access attachments in unauthorized names |
| CVE-2026-149398 | 7.1 | n/a | MikoPBX Core before 2026.6.99 contains an absolute path traversal vulnerability in the DELETE /pbxcore/api/v3/files/{id} endpoint that allows authenticated users to delete arbitrary audio files. Attac |
| CVE-2026-149404 | 7.1 | n/a | Group-Office before 6.8.181, 25.0.116, and 26.0.58 contains an arbitrary file write vulnerability in MessageController::actionSaveToFile that lets authenticated users overwrite files within file_stora |
| CVE-2026-149467 | 7.1 | n/a | Grav 2.x before 2.2.35, with the API plugin before 1.1.26, contains a path traversal vulnerability because an unvalidated page language from frontmatter is used to build the file name when a page's te |
| CVE-2026-149492 | 7.1 | n/a | Budibase before 4.0.0 contains an incorrect authorization vulnerability that allows workspace-scoped creators to modify tenant-wide environment variables via the env variables endpoint. Attackers can  |
| CVE-2026-130896 | 7.1 | n/a | A vulnerability was reported in Lenovo Smartdeu PC application, distributed exclusively in the Chinese market, where an improperly protected WebSocket service could allow an attacker on the local netw |
| CVE-2026-120652 | 7.0 | n/a | An authentication bypass vulnerability was discovered in Lenovo Vantage, Lenovo Commercial Vantage, and Lenovo Baiying that could allow a local authenticated user to execute code with elevated privile |
| CVE-2026-148855 | 6.5 | 0.9% | OpenEMR before 8.6.0 contains path traversal vulnerabilities in QrdaReportController::downloadQrdaIAsZip and the Dorn module's ReceiveHl7Results::receiveSingleResults, which concatenate the report_mea |
| CVE-2026-148856 | 5.9 | 0.6% | OpenEMR before 8.6.0 contains an authorization bypass vulnerability in record_disclosure.php and disclosure_full.php that allows staff with disclosure-write permission to bypass sports-squad restricti |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-p7h8-8q22-ggx2 | CVE-2026-149555 | high | tmuxinator from 0.10.0 before 3.4.3 contains a command injection vulnerability in the tmuxinator... |
| GHSA-8m7g-6vr4-xpwh | CVE-2026-149553 | high | tmuxinator from 0.10.0 before 3.4.3 contains a template injection vulnerability in... |
| GHSA-w8gq-rvvv-77qh | CVE-2026-149554 | high | Tmuxinator from 0.10.0 before 3.4.3 contains a command injection vulnerability in the tmuxinator... |
| GHSA-3rmp-8v7c-wjq8 | CVE-2026-149552 | high | tmuxinator from 0.10.0 before 3.4.3 contains an OS command injection vulnerability in... |
| GHSA-8mx7-pvg9-3m5x | CVE-2026-149526 | unknown | Exposure of sensitive information in the variable management component in Devolutions PowerShell... |
| GHSA-p37v-x6x7-gh76 | CVE-2026-149527 | unknown | Improper authorization in the script job file upload component in Devolutions PowerShell... |
| GHSA-f3j6-5939-x46p | CVE-2026-149525 | unknown | Improper access control in the workflow job output component in Devolutions PowerShell Universal... |
| GHSA-6p67-67hw-rmr3 | CVE-2026-149509 | medium | Unifiedtransform through 2.0 contains a missing authorization vulnerability in MarkController... |
| GHSA-gj6x-pvvh-m4wx | CVE-2026-149523 | unknown | Improper authorization in the published folder management component in Devolutions PowerShell... |
| GHSA-c7rj-jx46-8xgp | CVE-2026-149524 | unknown | Improper access control in the workflow job output component in Devolutions PowerShell Universal... |
| GHSA-ch96-f2c3-vg2c | CVE-2026-149510 | medium | Multica 0.4.10 through 0.14.3 contains a server-side request forgery vulnerability that allows... |
| GHSA-mvvh-mxxm-hqq5 | CVE-2026-149506 | high | SvelteKit (@sveltejs/kit) from 2.42.0 before 3.4.1 contains a denial of service vulnerability... |
| GHSA-c5mc-243f-8x4q | CVE-2026-149508 | high | Astral uv 0.1.29 before 0.13.10 extracts ZIP members that use data descriptors to the end of... |
| GHSA-737q-9p2c-wcfc | CVE-2026-149507 | medium | League CommonMark before 2.10.9 contains a regular expression denial of service vulnerability... |
| GHSA-hf5f-prqg-q8wf | CVE-2026-149504 | high | SvelteKit before 3.4.1 contains a regular expression denial of service vulnerability in route... |
| GHSA-r92m-47hg-2wqf | CVE-2026-149505 | high | SvelteKit @sveltejs/adapter-node from 6.0.0-next.12 before 6.0.6 contains a denial of service... |
| GHSA-39f9-c36f-4c9r | CVE-2026-149501 | medium | SvelteKit from 2.61.0 before 3.4.1 contains an iterator collision flaw where private query.live... |
| GHSA-gpr3-fjmg-ff5f | CVE-2026-149500 | low | SvelteKit (@sveltejs/kit) before 3.4.1 contains a cross-site request forgery vulnerability that... |
| GHSA-6mwq-p76v-p7h8 | CVE-2026-149503 | medium | SvelteKit before 3.4.1 omits the Vary: Accept header on error responses and when apps set their... |
| GHSA-2r34-qj8c-xrm8 | CVE-2026-149502 | high | @sveltejs/kit from 3.0.0-next.25 before 3.4.1 attempts to add a header to responses with... |
| GHSA-qqxx-9p9c-4pw2 | CVE-2026-149498 | high | SvelteKit (@sveltejs/kit) from 2.47.3 before 3.4.1 contains a denial of service vulnerability... |
| GHSA-9f4r-7v5v-r3f5 | CVE-2026-149499 | high | SvelteKit @sveltejs/kit from 3.0.0-next.11 before 3.4.1 contains a denial of service... |
| GHSA-6g6h-xh7q-jpq5 | CVE-2026-149497 | high | SvelteKit from 2.49.0 before 3.4.1 contains a memory exhaustion vulnerability that allows... |
| GHSA-gcjx-3x8v-3qf5 | CVE-2026-149496 | medium | actix-http from 3.3.0 before 3.22.1 contains a denial of service vulnerability that allows... |
| GHSA-h6pw-cx4v-957x | CVE-2026-149493 | high | Axios 0.17.0 before 0.35.0 and 1.0.0 before 1.21.0 does not enforce proxy: false in its Node HTTP... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Port of Greater Baton Rouge | akira | US | 2026-12-10T12:29:14.120785+00:00 |
| networking-baden.ch | ven0m | CH | 2026-12-10T11:50:36.749960+00:00 |
| Baldegg | ven0m | CH | 2026-12-10T11:50:15.824397+00:00 |
| Bio-Senf | ven0m | CH | 2026-12-10T11:49:55.571135+00:00 |
| wuk.ch | ven0m | CH | 2026-12-10T11:49:35.327484+00:00 |
| sk-aesthetics.ch | ven0m | CH | 2026-12-10T11:49:16.192977+00:00 |
| Jaybee | ven0m | CH | 2026-12-10T11:48:55.842136+00:00 |
| Asivbsa | ven0m | CH | 2026-12-10T11:48:35.538632+00:00 |
| Sportagon Gmbh | ven0m | CH | 2026-12-10T11:48:15.301149+00:00 |
| Intmed | rhysida |  | 2026-12-10T11:12:28.058543+00:00 |
| Company #380 | N0n | IE | 2026-12-10T09:57:44.136865+00:00 |
| Company #379 | N0n | CA | 2026-12-10T09:57:09.603350+00:00 |
| Company #378 | N0n | US | 2026-12-10T09:56:34.448512+00:00 |
| Company #377 | N0n | CA | 2026-12-10T09:55:58.507367+00:00 |
| Company #376 | N0n | US | 2026-12-10T09:55:22.470344+00:00 |
| Company #375 | N0n | US | 2026-12-10T09:54:42.757774+00:00 |
| Company #374 | N0n | US | 2026-12-10T09:54:07.653909+00:00 |
| Company #373 | N0n | US | 2026-12-10T09:53:30.946198+00:00 |
| Company #372 | N0n | US | 2026-12-10T09:52:55.127378+00:00 |
| Company #371 | N0n | US | 2026-12-10T09:01:41.595529+00:00 |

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
| 50.84.211.204 | 9 |
| 167.71.8.90 | 9 |
| 167.94.146.58 | 9 |
| 193.47.62.148 | 9 |
| 193.47.62.153 | 9 |
| 2.57.121.112 | 8 |
| 5.89.75.194 | 8 |
| 34.142.110.144 | 8 |
| 35.237.94.18 | 8 |
| 36.64.131.68 | 8 |
| 40.117.97.0 | 8 |
| 45.121.25.115 | 8 |
| 45.194.92.46 | 8 |
| 45.232.73.84 | 8 |
| 49.0.87.123 | 8 |
| 50.6.206.120 | 8 |
| 50.6.206.236 | 8 |
| 51.254.103.32 | 8 |

### OpenPhish (live phishing URLs)
- https://tghbvdfs.eu.cc/
- https://notflix-azure.vercel.app/
- http://www.notflix-azure.vercel.app/
- https://meta-business-center-appeal-1410.vercel.app/
- http://a2fg4-10.sarinajefferyunc408s3s3.workers.dev/
- http://myjunoupdatemail.weeblysite.com/
- https://pinjem.topup-diamonds.com/
- https://id3117.business-hub-agency.com/
- https://suretyy.amplify.app/
- https://admin6.business-partner-page.com/
- https://weetran-sfer-0456ec.netlify.app/
- https://instagram-login-account.vercel.app/
- http://vaskmarn-biz-plendvost-flurqar.pages.dev/
- https://leyyaeom2b-1712cb4013.vercel.app/
- http://www.instagram-login-account.vercel.app/
- http://www.messenger-clone-rho.vercel.app/
- https://lucky-sfogliatella-8dd0d5.netlify.app/
- https://crkappraisals.amplify.app/
- http://www.messenger-clone-pi.vercel.app/
- http://messenger-clone-rho.vercel.app/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.2 | https://bienvenidos-internacional.site/ |
| 8 | https://ptttwrdzz.click/h/oferta/g1fe8sya0#jar7 |
| 7.8 | https://myjunoupdatemail.weeblysite.com/ |
| 7.2 | https://allegrolokalnie.pl-qq.top/nikon-coolpix-p900-z-oryginalnym/1uacry94lvzo |
| 9.6 | https://allegrolokalnie.8245x129n9.top/logowanie?next=%2Fwiadomosci%2Fadc4d1d3c37705de09526486d07983b3 |
| 8.2 | https://b-0auth.com/cgi-sys/suspendedpage.cgi |
| 7.6 | https://ggweb-108938.weeblysite.com/ |
| 6.1 | https://www.brt-exz.eu.cc/it/ |
| 8.2 | https://mesaccesstreaming.com/captcha |
| 7.8 | https://s4jwrd.sbs/o/ob8hd/oferta/7360070985109760#product |
| 8.8 | https://allegrolokalnie.8245x129n9.top/wiadomosci/9f37eb92637907d3ad0b27a390c10784 |
| 7 | https://bolpremiopago.lat/ |
| 8.2 | https://mesaccesstreaming.com/ |
| 7.3 | https://dpd.top.us.cc/it/ |
| 9.6 | https://allegrolokalnie.8245x129n9.top/logowanie?next=%2Fwiadomosci%2Fe07ecf978d91a1a6fece86db3ea44349 |
| 3 | https://lentesinternacional.dreamhosters.com/ |
| 9.6 | https://allegrolokalnie.8245x129n9.top/logowanie?next=%2Fwiadomosci%2F06139943bb9e5777983e56af2bb4cc2c |
| 7.5 | https://requisito.webexclusive-plataformadigital.click/ |
| 7.7 | https://allegrolokalnie.posttoffer.lat/ |
| 9.6 | https://allegrolokalnie.8245x129n9.top/logowanie?next=%2Fwiadomosci%2F9a558cfabdbc15e99fb74efb23df5395 |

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
- 1.10.227.225
- 1.116.125.33
- 1.12.252.163
- 1.12.55.80
- 1.14.174.234
- 1.14.43.237
- 1.14.60.125
- 1.141.32.230
- 1.15.111.11
- 1.15.179.115
- 1.15.231.179
- 1.161.128.218
- 1.162.241.239
- 1.179.232.194
- 1.179.247.18
- 1.187.165.20
- 1.2.185.158
- 1.20.156.42
- 1.209.148.143

### CINS Army (poorly-rated IPs)
- 1.14.97.198
- 1.157.30.117
- 1.160.195.76
- 1.189.170.70
- 1.192.216.192
- 1.193.63.148
- 1.193.63.196
- 1.193.63.233
- 1.193.63.41
- 1.20.104.18
- 1.20.93.148
- 1.205.48.23
- 1.225.194.172
- 1.24.16.102
- 1.24.16.108
- 1.24.16.11
- 1.24.16.110
- 1.24.16.112
- 1.24.16.113
- 1.24.16.116

## News (last ~36h, across outlets)
### The Hacker News
- [Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace](https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html)
- [Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)
- [The Hacker's Toolkit Is Already on Your Endpoints — This Webinar Shows How to Spot It](https://thehackernews.com/2026/12/the-hackers-toolkit-is-already-on-your.html)
- [Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs](https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html)
- [Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups](https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html)
- [Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html)
- [F5 Warns of Two Actively Exploited Flaws, Including Critical BIG-IP RCE Vulnerability](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)
- [Hackers Exploit Cisco Secure Email Gateway Flaw That Can Grant Full Root Access](https://thehackernews.com/2026/12/hackers-exploit-cisco-secure-email.html)
- [Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign](https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html)
- [26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html)
- [New TURNTAG Malware Alters Alarm and Safety Settings on Internet-Exposed Rockwell PLCs](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html)
- [Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html)
- [The Top 5 Predictions for AI Penetration Testing in 2027](https://thehackernews.com/2026/12/the-top-5-predictions-for-ai.html)
- [Critical ASP.NET NemesIIS Flaw Draws Exploitation Attempts Just Hours After Disclosure](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)
- [Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)

### BleepingComputer
- [Threat hunting with Wazuh: Finding threats that evade detection](https://www.bleepingcomputer.com/news/security/threat-hunting-with-wazuh-finding-threats-that-evade-detection/)
- [Fortinet warns of critical FortiManager flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/)
- [Nestlé confirms cyberattack impacting customer, partner data](https://www.bleepingcomputer.com/news/security/nestl-confirms-cyberattack-impacting-customer-partner-data/)
- [ChatGPT web and Codex are experiencing outages, OpenAI is rolling out a fix](https://www.bleepingcomputer.com/news/artificial-intelligence/chatgpt-web-and-codex-are-experiencing-outages-openai-is-rolling-out-a-fix/)
- [Microsoft fixes printing issues triggered by security updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-printing-issues-caused-by-november-windows-security-updates/)
- [Cisco warns of new Secure Email Gateway zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks/)
- [Microsoft confirms Bluetooth issues after December Windows updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-confirms-bluetooth-calling-issues-after-december-updates/)
- [Texas, Maryland confirm cyber incidents as unemployment sites go dark](https://www.bleepingcomputer.com/news/security/texas-maryland-confirm-cyber-incidents-as-unemployment-sites-go-dark/)
- [Critical NemesIIS Microsoft flaw now widely exploited in attacks](https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/)
- [HashiCorp confirms Terraform cloud breach, suspends services](https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/)
- [Bare metal host Latitude.sh breach led to customer server hacks](https://www.bleepingcomputer.com/news/security/bare-metal-host-latitudesh-breach-led-to-customer-server-hacks/)
- [ClickFix attacks install OpenCode AI agent to steal victim’s data](https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/)
- [Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)
- [What Social Engineering Attacks in 2026 Taught Us About Identity Security](https://www.bleepingcomputer.com/news/security/what-social-engineering-attacks-in-2026-taught-us-about-identity-security/)
- [Microsoft resolves SQL Server issues caused by Windows updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-resolves-sql-server-issues-caused-by-windows-updates/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Emperador Ransomware Attack Spills From One Company to Another](https://www.darkreading.com/cyberattacks-data-breaches/emperador-ransomware-attack-one-company-another)
- [Glucose Monitor Bugs Could Open Door to Fatal Overdoses](https://www.darkreading.com/vulnerabilities-threats/glucose-monitor-bugs-fatal-overdoses)
- [Critical Microsoft 'NemesIIS' Flaw Under Active Exploitation](https://www.darkreading.com/vulnerabilities-threats/critical-microsoft-nemesiis-flaw-active-exploitation)
- [Fortra Confirms Cobalt Strike Disruption Was a Cyberattack](https://www.darkreading.com/cyberattacks-data-breaches/fortra-confirms-cobalt-strike-disruption-cyberattack)
- ['Dolos' AI Attack Hides Malicious Instructions Inside Images](https://www.darkreading.com/cyberattacks-data-breaches/dolos-ai-attack-malicious-instructions-images)
- [Linux Bug Enables Sandbox Escape in Claude Cowork](https://www.darkreading.com/vulnerabilities-threats/linux-bug-sandbox-escape-claude-cowork)

### SecurityWeek
- [Exploitation of NemesIIS .NET Framework Flaw Surges](https://www.securityweek.com/exploitation-of-nemesiis-net-framework-flaw-surges/)
- [Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV](https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/)
- [Nestle Confirms Hackers Accessed Employee and Consumer Data](https://www.securityweek.com/nestle-confirms-hackers-accessed-employee-and-consumer-data/)
- [AI Attacks Hit at Least 17 States’ Unemployment Systems and 7 Take Portals Offline, AP Source Says](https://www.securityweek.com/ai-attacks-hit-at-least-17-states-unemployment-systems-and-7-take-portals-offline-ap-source-says/)
- [10th Known ICS Malware ‘Turntag’ Hit Hundreds of PLCs](https://www.securityweek.com/10th-known-ics-malware-turntag-hit-hundreds-of-plcs/)
- [Fortinet Warns of Exploited FortiManager Vulnerability](https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/)
- [2027 Prediction: The Agentic AI Pendulum Swings Back Toward Human Control](https://www.securityweek.com/2027-prediction-the-agentic-ai-pendulum-swings-back-toward-human-control/)
- [F5 Patches Exploited BIG-IP APM, AI Security Vulnerabilities](https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/)
- [Xage Security Raises $65 Million to Expand Zero Trust Platform](https://www.securityweek.com/xage-security-raises-65-million-to-expand-zero-trust-platform/)
- [Cisco Warns of Another Exploited Secure Email Gateway Vulnerability](https://www.securityweek.com/cisco-warns-of-another-exploited-secure-email-gateway-vulnerability/)

### The Record
- [Raskin demands answers from FBI director over hacks that compromised sensitive data](https://therecord.media/raskin-demands-answers-from-fbi-patel-over-data-breaches)
- [Nestlé confirms data breach after two hacking groups claim responsibility](https://therecord.media/nestle-data-breach-two-groups-claim-hack)
- [Major Australian grocery chain takes down online platforms following cyber incident](https://therecord.media/major-australian-grocery-chain-takes-down-online-platforms)
- [GCHQ’s recruitment problem is getting worse, watchdog figures show](https://therecord.media/gchq-recruitment-problem-getting-worse)
- [German police dismantle Chaos ransomware network, four arrested in Ukraine](https://therecord.media/germany-ransomware-blacksuit-chaos)

### Infosecurity Magazine
- [Phishing Campaign Uses New Nvalt Tool to Drop PureHVNC Malware](https://www.infosecurity-magazine.com/news/nvalt-rmm-tool-purehvnc-phishing/)
- [Data Breaches Drive Price Hikes at 44% of Small Businesses](https://www.infosecurity-magazine.com/news/twofifths-smbs-pass-breach-costs/)
- [HashiCorp Halts HCP Terraform Over Unauthorized Access](https://www.infosecurity-magazine.com/news/hashicorp-hcp-terraform-suspended/)
- [Ransomware Attacks Up 60%, Despite Sharp Drop in Payments](https://www.infosecurity-magazine.com/news/ransomware-attacks-up-sharp-drop/)
- [Nestlé Confirms Cyber Incident Affecting Employee and Consumer Information](https://www.infosecurity-magazine.com/news/nestl-confirms-cyber-incident/)
- [NCSC Issues Warning as Critical NemesIIS Flaw Exploited En Masse](https://www.infosecurity-magazine.com/news/ncsc-warning-critical-nemesiis/)
- [Kong MCP Flaw Let Attackers Steal Secrets via AI Coding Tools](https://www.infosecurity-magazine.com/news/kong-mcp-flaw-ai-coding-secrets/)
- [Cobalt Strike Returns Online After AI-Driven Cyber Incident](https://www.infosecurity-magazine.com/news/cobalt-strike-returns-online-ai/)
- [StormStealer Infostealer Hides Payload Inside Playable MP4 Video](https://www.infosecurity-magazine.com/news/stormstealer-malware-mp4/)
- [UK Government Unveils National Cyber Action Plan with Urgent Call to Action](https://www.infosecurity-magazine.com/news/government-unveils-national-cyber/)
- [Microsoft Ends Year with Patches for 1541 CVEs Including Four Zero Days](https://www.infosecurity-magazine.com/news/microsoft-ends-year-patches-1541/)

### CyberScoop
- [Top House Dem accuses FBI director of cover-up in NCIC breach, demands testimony](https://cyberscoop.com/jamie-raskin-accuses-kash-patel-fbi-ncic-breach-cover-up/)
- [Advocates press Congress to include Stop CSAM Act in defense bill](https://cyberscoop.com/stop-csam-act-ndaa-encryption-section-230-hawley-durbin/)
- [NemesIIS is living up to its name: Hackers are scanning servers for latest Microsoft vulnerability](https://cyberscoop.com/nemesiis-cve-2026-142748-microsoft-aspnet-vulnerability-exploited/)
- [Congress races to act on CISA 2015 extension, defense cyber provisions, surveillance powers](https://cyberscoop.com/fisa-section-702-reauthorization-congress-jay-clayton-trump/)
- [Emerging ransomware gang uses custom tool to take out security software](https://cyberscoop.com/systemkiller-byovd-tool-emperador-ransomware-symantec/)
- [Post-quantum cryptography is not the finish line](https://cyberscoop.com/post-quantum-cryptography-crypto-agility-virtru-op-ed/)

### Cisco Talos
- [CVE-2026-142748 (NemesIIS) and CVE-2026-145705 (IIS2Bleed)](https://blog.talosintelligence.com/cve-2026-142748-nemesiis-exploitation/)

### Unit 42 (Palo Alto)
- [NemesIIS: Critical Unauthenticated Vulnerability in Microsoft IIS ASP.NET Actively Exploited](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/)
- [How Agentic AI Is Changing the Healthcare Cyberthreat Landscape](https://unit42.paloaltonetworks.com/agentic-ai-healthcare-landscape/)

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Thursday, December 10th, 2026 https://isc.sans.edu/podcastdetail/10212, (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33598)
- [NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)](https://isc.sans.edu/diary/rss/33592)
- [Threat Hunting With Cloudflare's GraphQL Analytics API, (Wed, Dec 9th)](https://isc.sans.edu/diary/rss/33594)

### Securelist (Kaspersky)
- [Critical RCE vulnerability in Microsoft IIS ASP.NET (CVE-2026-142748)](https://securelist.com/tr/cve-2026-142748-nemesiis/122238/)

### CrowdStrike Blog
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)
- [CrowdStrike Advances Open Standards for AI Agent Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-advances-open-standards-ai-agent-security/)
- [December 2026 Patch Tuesday: 1,314 CVEs Include Four Zero-Days, 105 Critical Vulnerabilities](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/)
- [LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)
- [CrowdStrike Integrates SGNL into Falcon to Advance Continuous Identity](https://www.crowdstrike.com/en-us/blog/crowdstrike-integrates-sgnl-into-falcon/)
- [Falcon Exposure Management Introduces Compensating Control Awareness](https://www.crowdstrike.com/en-us/blog/falcon-exposure-management-compensating-control-awareness/)

### FortiGuard Threat Signal
- [NemesIIS & iis2bleed- Critical IIS / ASP.NET RCE Chain in Microsoft Windows](https://fortiguard.fortinet.com/threat-signal-report/6691)
- [NSA Post-Quantum Cryptography Advisory](https://fortiguard.fortinet.com/threat-signal-report/6690)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal