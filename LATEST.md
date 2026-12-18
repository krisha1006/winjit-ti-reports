# Winjit Daily TI Digest — 2026-12-18

_Auto-generated. Window: last ~24h. Fetched at 2026-12-18T09:18:15.826030+00:00Z_

**At a glance:** 3 new KEV · 78 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-151754 | Barracuda Networks | Email Security Gateway (ESG) | Barracuda Email Security Gateway OS Command Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-154269 | Drupal | Core | Drupal Core Missing Authorization Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-133146 | Ping Identity | PingAM | Ping Identity PingAM Incomplete List of Disallowed Inputs Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-154860 | 10.0 | n/a | A vulnerability was found in BiJetSoft BIOS Report 6.1 B20240815/7.0 B20260212. Impacted is an unknown function of the file bios/platform/common/f/u.class of the component Authentication Remember-Me C |
| CVE-2026-155217 | 10.0 | n/a | A security vulnerability has been detected in Tenda HG9 and HG10 3.3.0-250113. This affects the function generic_ate of the file /bin/ate of the component ATE Factory Service. The manipulation leads t |
| CVE-2026-155178 | 9.9 | n/a | A vulnerability was found in DrayTek Vigor2960 1.5.1.6. This vulnerability affects the function app_guest_export of the file /cgi-bin/mainfunction.cgi. Performing a manipulation of the argument filena |
| CVE-2026-155181 | 9.9 | n/a | A vulnerability was identified in DrayTek Vigor2960 1.5.1.6. Impacted is the function doAPMUpload of the file mainfunction.cgi of the component apmupload Handler. The manipulation leads to command inj |
| CVE-2026-155182 | 9.9 | n/a | A security flaw has been discovered in DrayTek Vigor2960 1.5.1.6. The affected element is an unknown function of the file mainfunction.cgi of the component cvmupload. The manipulation results in os co |
| CVE-2026-154719 | 9.8 | 0.8% | @remix-run/data-table before 1.1.0 contains a sql injection vulnerability in the sql tagged-template helper that treats any object with text and values properties as a trusted SQL fragment. Unauthenti |
| CVE-2026-154822 | 9.8 | 0.7% | MintHCM before 4.3.6 contains a weak password recovery vulnerability in AuthController::resetForgetPassword() that allows unauthenticated attackers to reset any account password by supplying an unrela |
| CVE-2026-154827 | 9.8 | 0.8% | Monoscope before 0.6.32 contains an SQL injection vulnerability in the unauthenticated GET /chart_data_shot endpoint that allows remote attackers to run arbitrary SQL via the query_sql parameter. Atta |
| CVE-2022-51036 | 9.8 | n/a | Landray OA contains an unauthenticated remote code execution vulnerability in the /data/sys-common/treexml.tmpl endpoint. The endpoint accepts an s_bean parameter that selects a server-side bean witho |
| CVE-2026-125148 | 9.8 | n/a | Authentication bypass by spoofing in Microsoft Purview allows an unauthorized attacker to elevate privileges over a network. |
| CVE-2026-122186 | 9.3 | n/a | Improper neutralization of special elements used in an sql command ('sql injection') in Microsoft Dataverse allows an unauthorized attacker to elevate privileges over a network. |
| CVE-2026-137380 | 9.1 | n/a | IBM WebSphere Extreme Scale 8.6.1.0 through 8.6.2.2 could allow a remote authenticated attacker to obtain sensitive information due to exposure of sensitive information to an unauthorized actor. |
| CVE-2026-155183 | 9.1 | n/a | A weakness has been identified in DrayTek Vigor2960 up to 1.5.1.6. The impacted element is the function sub_14914 of the file /cgi-bin/mainfunction.cgi. This manipulation of the argument mac_addr caus |
| CVE-2026-155219 | 9.1 | n/a | A flaw has been found in Linksys LN1400, MBE7000 and MX6200 1.0.14. Affected is the function stopBlinkingNodeLed of the file setup.lua of the component JNAP StopBlinkingNodeLed. This manipulation of t |
| CVE-2026-155218 | 9.0 | n/a | A vulnerability was detected in Tenda HG9 and HG10 56.1.1.11. This impacts the function formImportOMCIShell of the component Boa. The manipulation of the argument File results in os command injection. |
| CVE-2026-127014 | 8.8 | n/a | A flaw was found in GStreamer. By convincing a user to open, play, or generate a thumbnail for a specially crafted MOV or MP4 media file, a remote attacker can trigger a type confusion vulnerability i |
| CVE-2026-132171 | 8.8 | n/a | IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to execute arbitrary code due to improper neutralization of special elements used in code ('code injection'), resultin |
| CVE-2026-155170 | 8.8 | n/a | pgsql-deparser before 13.20.1, 14.2.1, 15.2.1, 16.2.2, 17.19.1 and 18.5.10 contains an SQL injection vulnerability because the ListenStmt, NotifyStmt, PrepareStmt, ExecuteStmt and CommonTableExpr hand |
| CVE-2026-155366 | 8.8 | n/a | nonebot-plugin-calc24 before 1.3.15 contains an eval injection vulnerability in xj_calc24.calc_b_main() that allows chat users to execute Python code by submitting crafted 24-points answers. Attackers |
| CVE-2026-152148 | 8.8 | n/a | The EasyFlow .NET developed by DigiWin has an Arbitrary File Upload vulnerability. Authenticated remote attackers can upload and execute web shell backdoors, thereby enabling arbitrary code execution  |
| CVE-2026-132164 | 8.6 | n/a | IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote attacker to obtain sensitive information due to a server-side request forgery (SSRF) vulnerability. |
| CVE-2026-116716 | 8.6 | n/a | Missing authorization in Azure AI Foundry allows an unauthorized attacker to disclose information over a network. |
| CVE-2026-124115 | 8.6 | n/a | Improper neutralization of special elements in M365 Copilot allows an unauthorized attacker to disclose information over a network. |
| CVE-2026-155021 | 8.3 | n/a | Edrys through commit 9aae4c8 contains a prototype pollution vulnerability in the /data/updateLiveClass/:class_id handler that allows authenticated teachers to write onto Object.prototype via unvalidat |
| CVE-2026-128873 | 8.3 | n/a | IBM Langflow OSS 1.0.0 through 1.13.1 could allow a remote authenticated attacker to obtain sensitive information due to a server-side request forgery (SSRF) vulnerability. |
| CVE-2026-136239 | 8.3 | n/a | IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote authenticated attacker to bypass security restrictions due to improper access control. |
| CVE-2026-124132 | 8.2 | n/a | Improper neutralization of special elements used in a command ('command injection') in M365 Copilot allows an unauthorized attacker to disclose information over a network. |
| CVE-2026-127175 | 8.1 | n/a | IBM SDK, Java Technology Edition 7.1.5.33 and 8.0.8.75 may allow an attacker to induce out of bounds reads and writes due to flaw in the hardware accelerated encryption/decryption implementation. |
| CVE-2026-132193 | 8.1 | n/a | IBM Langflow OSS 1.0.0 through 1.13.1 could allow an unauthenticated remote attacker to execute unauthorized workflow actions under certain conditions due to missing authentication on webhook endpoint |
| CVE-2026-150239 | 8.1 | n/a | rsyncwrapper versions prior to 4.0.0 contain an OS command injection vulnerability in lib/rsyncwrapper.js. The library always assembles the rsync invocation as a single command string and executes it  |
| CVE-2026-82831 | 8.1 | n/a | IBM Guardium Data Protection 12.2 could allow a remote attacker to execute arbitrary commands due to improper neutralization of special elements used in an OS command. |
| CVE-2026-109489 | 8.1 | n/a | Reliance on untrusted inputs in a security decision in Microsoft Entra ID allows an authorized attacker to elevate privileges over a network. |
| CVE-2026-125457 | 8.1 | n/a | Exposure of sensitive information to an unauthorized actor in M365 Copilot allows an unauthorized attacker to disclose information over a network. |
| CVE-2026-155354 | 8.1 | n/a | Stump before 0.1.15 contains an open redirect vulnerability in the OIDC login flow that allows unauthenticated attackers to steal tokens via unvalidated redirect_uri parameters. Attackers can send vic |
| CVE-2026-151236 | 8.1 | n/a | A **numeric truncation error** has been found in the _talloc_realloc_array function in talloc.c of the array allocator in the **libtalloc** library package. The element count is stored in a 32-bit val |
| CVE-2023-54428 | 7.8 | n/a | Graphviz before 16.1.1 contains a use-after-free vulnerability in flat_reorder in lib/dotgen/mincross.c that installs an incomplete rank order when clustered flat edges constrain nodes. Attackers can  |
| CVE-2025-71490 | 7.8 | n/a | Graphviz before 14.1.4 contains a use-after-free vulnerability in dot_position in lib/dotgen/position.c that ignores dot_concentrate failures and continues positioning with inconsistent rank lists. At |
| CVE-2025-71496 | 7.8 | n/a | Graphviz before 16.1.1 contains a heap buffer overflow vulnerability in deriveClusters in lib/pack/ccomps.c that reuses an ordinary node when a cluster shares its name. Attackers can supply a crafted  |
| CVE-2025-71499 | 7.8 | n/a | Graphviz before 16.1.1 contains a heap-based buffer overflow vulnerability in the dot layout engine because make_aux_edge in lib/dotgen/position.c clamps overlong auxiliary edge lengths instead of fai |
| CVE-2025-71500 | 7.8 | n/a | Graphviz before 16.1.1 contains a heap-based buffer overflow in the ortho edge router, where make_new_monotone_poly writes past fixed four-element vnext and vpos arrays. Attackers can supply a crafted |
| CVE-2026-154723 | 7.8 | 0.4% | PeakRDL-python 2.0.0 before 4.0.1 contains a code injection vulnerability in the field_enums.py.jinja template, which writes SystemRDL enum entry desc values unescaped into generated Python comments.  |
| CVE-2026-154832 | 7.8 | 0.2% | libmpeg3 through 1.8 contains a heap-based buffer overflow in get_program_payload() in mpeg3demux.c that appends PES payloads to fixed 1 MiB demuxer buffers without bounds checks. Attackers can craft  |
| CVE-2026-155362 | 7.8 | n/a | PyBioNetGen before 0.8.8 contains a code injection vulnerability in the SBML-to-BNGL atomizer that allows attackers to execute Python code by passing MathML <ci> identifier text to sympy.sympify(). At |
| CVE-2026-155363 | 7.8 | n/a | kafe2 through 2.11.0 contains an incomplete denylist vulnerability in _parse_function() in yaml_drepr.py that allows attackers to execute code through crafted fit file model functions. Attackers can a |
| CVE-2026-155364 | 7.8 | n/a | Ethoscopy before 3.0.1 contains a code injection vulnerability in load_ethoscope_metadata() and load_ethoscope_light_schedule() that passes METADATA table strings to eval() with full builtins. Attacke |
| CVE-2026-155365 | 7.8 | n/a | ComfyUI-Apt_Preset before 9.2.11 contains an eval injection vulnerability in the math_calculate node, which passes the custom preset expression to eval() in NodeBasic/C_math.py. Attackers can distribu |
| CVE-2026-155367 | 7.8 | n/a | EleutherAI lm-evaluation-harness 0.4.7 through 0.4.13 contains a code injection vulnerability in the SCORE math grader, which passes model boxed answers to sympy parse_expr(). Attackers controlling mo |
| CVE-2026-136658 | 7.7 | n/a | IBM WebSphere Application Server - Liberty 17.0.0.3 through 26.0.0.11 could allow a remote authenticated attacker to obtain sensitive information due to generation of error message containing sensitiv |
| CVE-2026-155368 | 7.6 | n/a | Prowler 5.8.0 through 5.55.0 contains a missing authorization vulnerability in Lighthouse AI viewsets that declare no required_permissions, allowing any authenticated tenant member access. Attackers w |
| CVE-2026-145198 | 7.5 | 1.0% | A flaw was found in GStreamer's MIKEY security policy handling within SDP key management attributes. Crafted MIKEY data with zero-length security policy parameters can lead to a NULL pointer dereferen |
| CVE-2021-48030 | 7.5 | n/a | http-server-spa 1.0.0 through 1.3.0 contains a path traversal vulnerability in the server.js request handler that allows unauthenticated remote attackers to read files outside the served root. Attacke |
| CVE-2026-136646 | 7.5 | n/a | IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote attacker to obtain sensitive information due to improper access control. |
| CVE-2026-155165 | 7.5 | n/a | Html2Markdown 8.0.0.21 before 8.1.5.39 contains an uncontrolled recursion vulnerability in MarkdownRenderer that allows attackers to crash applications by supplying deeply nested HTML. Attackers can s |
| CVE-2026-119538 | 7.5 | n/a | IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to improper control of generation of code. |
| CVE-2026-123143 | 7.5 | n/a | IBM Content Cortex 26.0.0.0 and 26.0.1.0 could allow a remote authenticated attacker to execute arbitrary code due to use of externally-controlled input to select classes or code. |
| CVE-2026-139928 | 7.5 | n/a | Insufficient verification of data authenticity in Microsoft Exchange Online allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-155359 | 7.5 | n/a | OpenGist before 1.16.0 contains an incorrect authorization vulnerability in the GitHttp handler that allows unauthenticated attackers to write to gists by mismatching the service parameter. Attackers  |
| CVE-2026-152143 | 7.5 | n/a | The EasyFlow .NET developed by DigiWin has an Arbitrary File Read vulnerability. Unauthenticated remote attackers can exploit Absolute Path Traversal to download arbitrary system files. |
| CVE-2026-152144 | 7.5 | n/a | The EasyFlow .NET developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents. |
| CVE-2026-152145 | 7.5 | n/a | The EasyFlow .NET developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents. |
| CVE-2026-152146 | 7.5 | n/a | The EasyFlow .NET developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents. |
| CVE-2026-152150 | 7.5 | n/a | The EasyFlow GP developed by DigiWin has a SQL Injection vulnerability. Unauthenticated remote attackers can inject arbitrary SQL commands to read, modify, and delete database contents. |
| CVE-2026-126688 | 7.5 | n/a | Missing Authorization vulnerability in Monofor Yazılım A.Ş. Monofor Identity Client allows Authentication Bypass.

This issue affects Monofor Identity Client: before 2.4.29. |
| CVE-2026-135900 | 7.4 | n/a | IBM Langflow OSS 1.0.0 through 1.13.3 could allow a remote attacker to bypass security restrictions due to improper authentication. |
| CVE-2026-136560 | 7.4 | n/a | Improper neutralization of input during web page generation ('cross-site scripting') in Azure Synapse allows an unauthorized attacker to perform spoofing over a network. |
| CVE-2026-154620 | 7.3 | 0.6% | A vulnerability was determined in arthajonar voucher-management-system up to 91e6685736e876356f55bb427669fa022bf70799. This impacts an unknown function of the file database/factories/UserFactory.php.  |
| CVE-2026-154861 | 7.3 | n/a | A vulnerability was determined in Siping Jiuzhou Yitong Technology CmsEasy 7.7.7. The affected element is the function search_action of the file lib/default/archive_act.php of the component Front End  |
| CVE-2026-155190 | 7.3 | n/a | A vulnerability was identified in Hippyll StaffManagementSystem up to e86f42664ccfff9bcc515503ae68de28d811b74f. This vulnerability affects the function recvPDU of the file public/smsProtocal.c of the  |
| CVE-2026-155272 | 7.3 | n/a | A security flaw has been discovered in fox1t qs-to-mongo up to 4.0.1. Impacted is the function convertToMongoOperators of the file src/convert/mongo-operators.ts of the component Query Criteria Conver |
| CVE-2026-124075 | 7.2 | 0.4% | The Country and State Selection Addon for Gravity Forms plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'input_<id>.1 and input_<id>.2' parameter in all versions up to, and i |
| CVE-2026-131860 | 7.2 | 0.6% | The PeproDev Ultimate Invoice plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_email' parameter in all versions up to, and including, 3.2.50 due to insufficient input |
| CVE-2026-132205 | 7.2 | 0.7% | The YITH WooCommerce Subscription plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name / billing_address.last_name' parameter in all versions up to, an |
| CVE-2026-141422 | 7.2 | 0.4% | The Product Delivery Date for WooCommerce – Lite plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'delivery_calender_lite' parameter in all versions up to, and including, 4.0. |
| CVE-2026-151956 | 7.2 | 0.4% | The Responsive Thumbnail Slider plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'url' parameter in all versions up to, and including, 1.1.55 due to insufficient input sanitiz |
| CVE-2026-155357 | 7.2 | n/a | Shelfmark 1.1.0 before 1.7.1 contains an insufficient session expiration vulnerability that allows demoted administrators to retain admin access through a cached is_admin session flag. Demoted users c |
| CVE-2026-155360 | 7.1 | n/a | Floci 1.5.5 before 2.7.0 contains an authorization bypass vulnerability in disk-backed S3 storage that allows authenticated users to evade prefix-restricted bucket policies via dot-segment object keys |
| CVE-2026-155369 | 7.1 | n/a | Rocket.Chat before 9.0.0 contains a NoSQL injection vulnerability that allows authenticated users with manage-own integrations permissions to modify other users' integrations by passing MongoDB operat |
| CVE-2026-155156 | 7.0 | n/a | chrome-php/chrome before 1.17.1 contains an insecure temporary file vulnerability in BrowserProcess::createTempDir() that allows local attackers to supply the browser profile directory by exploiting a |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-c87j-2wpj-288f | CVE-2026-155211 | low | A vulnerability has been found in YosysHQ Yosys up to 0.71. Affected by this issue is some... |
| GHSA-jpqp-4j5g-f6qc | CVE-2026-155452 | medium | Invicton-Labs terraform-external-shell-data ("Invicton-Labs/shell-data/exernal" on the Terraform... |
| GHSA-qm9x-35hr-fhgf | CVE-2026-155206 | low | A vulnerability was detected in RT-Thread 5.2.2/5.3.0. Affected is the function _can_sendmsg... |
| GHSA-34xw-3p84-7v68 | CVE-2026-155205 | low | A security vulnerability has been detected in RT-Thread 5.3.0. This impacts the function... |
| GHSA-fw3h-wm36-vgwc | CVE-2026-155454 | medium | Invicton-Labs terraform-external-shell-data (Invicton-Labs/shell-data/external on the Terraform... |
| GHSA-xw6j-pf2q-r5vp | CVE-2026-155204 | low | A weakness has been identified in RT-Thread up to 5.3.0. This affects the function... |
| GHSA-39jw-gp5r-666v | CVE-2026-3365 | medium | The LuckyWP Table of Contents plugin for WordPress is vulnerable to Stored Cross-Site Scripting... |
| GHSA-5pxx-mfjq-vrfc | CVE-2026-155456 | low | A flaw was found in the Admin Event logging component of Keycloak. When the representation... |
| GHSA-4mhj-4rg4-wxcq | CVE-2026-151236 | high | A **numeric truncation error** has been found in the _talloc_realloc_array function in talloc.c... |
| GHSA-qvx5-9frj-m6mv | CVE-2026-106635 | medium | Incorrect Implementation of Authentication Algorithm Vulnerability in Hitachi Virtual Storage... |
| GHSA-w46m-q45v-hgrq | CVE-2026-55282 | unknown | Rejected reason: This CVE ID has been rejected or withdrawn by its CVE Numbering Authority... |
| GHSA-vvxc-v26h-6252 | CVE-2026-155448 | high | The serde_yaml crate through 0.9.34 for Rust has excessive memory consumption when deserializing... |
| GHSA-j72j-mx4r-5cmr | CVE-2026-155201 | medium | A vulnerability was identified in jorisvink kore up to 4.3.0. The affected element is the... |
| GHSA-wc55-fgfh-7mrq | CVE-2026-155440 | high | In HAProxy 3.4 before 3.4.10 and 3.5 before 3.5.1, the HTTP/2 multiplexer (mux-h2) does not... |
| GHSA-mqg5-6mgp-fw4h | CVE-2026-155438 | high | DOMPurify through 3.5.1, when SAFE_FOR_TEMPLATES is used and the browser supports declarative... |
| GHSA-vmx3-w3w5-fh4q | CVE-2026-155439 | high | In HAProxy 3.2 before 3.2.29, 3.3 before 3.3.20, 3.4 before 3.4.10 and 3.5 before 3.5.1, the QUIC... |
| GHSA-6rjr-53c7-v7rv | CVE-2026-155202 | low | A security flaw has been discovered in RT-Thread up to 5.3.0. The impacted element is the... |
| GHSA-j5hf-x6jh-fpfh | CVE-2026-155198 | low | A vulnerability has been found in ThingsBoard up to 4.4.2. This vulnerability affects the... |
| GHSA-2fxg-cvhx-pvx3 | CVE-2026-155199 | low | A vulnerability was found in OSGeo GDAL up to 3.13.3. This issue affects the function... |
| GHSA-8gw6-f938-r8jq | CVE-2026-155200 | medium | A vulnerability was determined in Arsenal21 simple-download-monitor up to 4.1.4. Impacted is an... |
| GHSA-gq6h-x9pm-25wr | CVE-2026-2989 | medium | The Master Slider – Responsive Touch Slider plugin for WordPress is vulnerable to Stored Cross... |
| GHSA-2p42-888g-jc73 | CVE-2026-155194 | low | A vulnerability was detected in Hippyll StaffManagementSystem up to... |
| GHSA-mpph-9gpx-cw3x | CVE-2026-155195 | medium | A flaw has been found in Hippyll StaffManagementSystem up to... |
| GHSA-jq92-9fhq-9979 | CVE-2026-148252 | medium | A vulnerability has been identified in LINE for Windows prior to version 26.7.0.4035, where... |
| GHSA-vvcg-2cmr-r644 | CVE-2026-155193 | low | A security vulnerability has been detected in Hippyll StaffManagementSystem up to... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| bajagac | medusalocker |  | 2026-12-18T03:13:04.333199+00:00 |
| AECID = Spanish Agency for International Development Cooperation (AECID) El Salvador Offic... | HYFLOCK | ES | 2026-12-18T02:22:01.172692+00:00 |
| Wi_____ Law Firm | Sub-Rosa |  | 2026-12-18T01:27:22.843416+00:00 |
| Pepsi-Cola Products Philippines, Inc. (PCPPI) | SoulGroup | PH | 2026-12-18T01:26:59.677575+00:00 |
| Hom Master Equipamentos De Seguranca Ltda | medusalocker | BR | 2026-12-18T01:10:47.081561+00:00 |
| Iti | medusalocker |  | 2026-12-18T01:10:16.157451+00:00 |
| bacamak | medusalocker |  | 2026-12-17T22:44:17.388174+00:00 |
| bakazac | medusalocker |  | 2026-12-17T22:14:08.107892+00:00 |
| Brasbol Alto Da Gloria | medusalocker | BR | 2026-12-17T22:13:37.104922+00:00 |
| eToro | emperador | CY | 2026-12-17T22:23:24.262388+00:00 |
| Chainstack | emperador | SG | 2026-12-17T22:22:47.826954+00:00 |
| Bain Capital | emperador | US | 2026-12-17T22:22:09.952277+00:00 |
| Blackstone | emperador | US | 2026-12-17T22:24:00.154758+00:00 |
| MTW Solutions | play | DE | 2026-12-17T20:49:25.503485+00:00 |
| Tridus | play |  | 2026-12-17T20:48:52.072639+00:00 |
| eGain | play | US | 2026-12-17T20:48:18.248050+00:00 |
| SLM Facilities | play | GB | 2026-12-17T20:47:44.452889+00:00 |
| U*** F*** | netrunner | IN | 2026-12-17T20:46:52.887714+00:00 |
| baiayag | medusalocker |  | 2026-12-17T20:46:13.686423+00:00 |
| Goods And Services Network Gstn | medusalocker | IN | 2026-12-17T18:48:45.736414+00:00 |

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
| 193.47.62.152 | 12 |
| 193.47.62.153 | 12 |
| 85.217.140.36 | 10 |
| 193.47.62.148 | 10 |
| 193.47.62.149 | 10 |
| 35.210.99.13 | 9 |
| 45.156.129.90 | 9 |
| 64.62.197.77 | 9 |
| 66.132.172.214 | 9 |
| 66.132.195.95 | 9 |
| 85.217.149.0 | 9 |
| 85.217.149.30 | 9 |
| 85.217.149.66 | 9 |
| 85.217.149.69 | 9 |
| 93.123.109.181 | 9 |
| 103.248.120.6 | 9 |
| 220.80.223.144 | 9 |
| 2.57.121.25 | 8 |
| 18.218.118.203 | 8 |
| 35.206.143.91 | 8 |

### OpenPhish (live phishing URLs)
- http://www.hepislot88.co/
- https://4sytelending.uk/feder.php
- http://kervmari-rulvuko-cu12.pages.dev/
- http://sign-in-to-xfinity-7653.weebly.com/
- https://achadinhosdablack.shop/produto/produto-82d07514b323/?utm_sourc
- https://gemiminngolig.gitbook.io/
- https://crowdergulf.399202.com/67ea5wb0AxNzRkYTZmMwAQAKYozreYuPqM1HuI8wne95484mMwAQAKYozreYuPqM1ZmMwAQAKYozra
- https://www.pemenangshopee8.blogspot.com/
- http://ceratops.click/
- https://orbitdreamer.mobiletierphysiotherapie-lualhati.de/
- https://cersop.click/
- https://support-wallet-ledger-live-logincdn.vercel.app/
- https://dazlori-rulmuko-zavkelo-cu.pages.dev/
- https://1stsaviourfinance.uk/feder.php
- https://8ufwi-ofa-0qpz-2gzm6-13122026-aa.pages.dev/
- https://newsletter-info-a897.63061796.workers.dev/overview_library
- https://reminders-collection-6b18.63186967-1f6.workers.dev/overview_library
- http://airadio.399202.com/
- http://62mo9-4ug-njsc-v65yr-6vr.pages.dev/
- http://velmorquazenthis-brundralexorium-qelplaventhis-zunxavor.pages.dev/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6.9 | https://apple.621uou-kaiyun.cyou/OQlZJoLK/ |
| 7.7 | https://yvkmrdz.cfd/trade/#/index |
| 7.1 | https://monespacesvideos.com/captcha |
| 7.1 | https://monespacesvideos.com/ |
| 7.1 | https://monespacesvideos.com/api |
| 7.5 | https://oasis.621vow-kaiyun.cyou/xpvlbDwy/ |
| 4.7 | https://airconalgarve.com/ftx/ |
| 7.8 | http://mail-fbr-gov-pk.surge.sh/ |
| 8.5 | http://login.pral-com-pk-483.workers.dev/api/login |
| 7.4 | http://exchange-pral-pk.b-cdn.net/ |
| 6 | https://whisperingjessie.com/ftx/ |
| 5.6 | https://amepiequipamentos.com.br/ftx/ |
| 7.7 | https://mncacompany.com/ftx/ |
| 6.7 | https://pisangagkawi.com/ |
| 7.8 | https://eghgferr.eu.cc/ |
| 7.2 | https://starbucksfans.lol/ |
| 3.7 | https://optonline50.screenconnect.com/Bin/ScreenConnect.ClientSetup.msi |
| 6.5 | https://gigarush.com/ftx/ |
| 7.9 | https://verify.szmagnate.com/ |
| 7.5 | https://fracct.ro/easy-app |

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
- 1.14.60.125
- 1.15.231.179
- 1.162.221.138
- 1.174.164.9
- 1.179.247.18
- 1.183.197.233
- 1.194.219.250
- 1.20.176.112
- 1.209.148.143
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.234.27.159
- 1.234.53.65
- 1.235.183.146
- 1.235.192.214

### CINS Army (poorly-rated IPs)
- 1.14.3.170
- 1.14.97.198
- 1.145.6.181
- 1.192.129.106
- 1.193.63.125
- 1.193.63.131
- 1.199.73.34
- 1.213.214.233
- 1.221.65.174
- 1.233.158.9
- 1.24.16.105
- 1.24.16.113
- 1.24.16.118
- 1.24.16.12
- 1.24.16.128
- 1.24.16.130
- 1.24.16.143
- 1.24.16.152
- 1.24.16.159
- 1.24.16.160

## News (last ~36h, across outlets)
### The Hacker News
- [CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal](https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html)
- [1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html)
- [Hackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks](https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html)
- [Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html)
- [SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability](https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html)
- [Four Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html)
- [Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html)
- [ThreatsDay: 18-Second Account Hijack, AI-Powered Bank Hacks, 100+ Critical Flaws and 17 More Stories](https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html)
- [PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution Bugs in Its Apache Module](https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html)
- [AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html)
- [AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays Impractical](https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html)
- [Candiru-Linked WeChat Exploit Enabled Zero-Click Code Execution on Android via Friend Requests](https://thehackernews.com/2026/12/candiru-linked-wechat-exploit-enabled.html)
- [Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Payment Card Skimmers](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html)
- [When Attackers Move at Machine Speed: 7 Predictions for Cybersecurity in 2027](https://thehackernews.com/2026/12/when-attackers-move-at-machine-speed-7.html)
- [Google Agrees to Record $1 Billion FTC Settlement Over Gemini's Child Privacy Violations](https://thehackernews.com/2026/12/google-agrees-to-record-1-billion-ftc.html)

### BleepingComputer
- [1Password links November security breach to fake job interview](https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/)
- [Booking.com warns of third-party breach exposing ID verification data](https://www.bleepingcomputer.com/news/security/bookingcom-warns-of-third-party-breach-exposing-id-verification-data/)
- [Redis suffers security breach exposing customer database backups](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups/)
- [Germany sends Android device alerts to Keenadu malware victims](https://www.bleepingcomputer.com/news/security/germany-sends-android-device-alerts-to-keenadu-malware-victims/)
- [PHP fixes two critical RCE flaws in Apache mod_php](https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php/)
- [FTC seeks $1 billion Google settlement over children’s Gemini privacy](https://www.bleepingcomputer.com/news/security/ftc-seeks-1-billion-google-settlement-over-childrens-gemini-privacy/)
- [NemesIIS exploitation: From reconnaissance to ransomware](https://www.bleepingcomputer.com/news/security/nemesiis-exploitation-from-reconnaissance-to-ransomware/)
- [Hackers now exploit max-severity SAP NetWeaver flaw in attacks](https://www.bleepingcomputer.com/news/security/hackers-now-exploit-max-severity-sap-netweaver-flaw-in-attacks/)
- [TikTok fined $2 bilion in Europe over addictive design](https://www.bleepingcomputer.com/news/security/eu-fines-tiktok-record-2-billion-over-addictive-design/)
- [Microsoft: Users may need to reinstall Windows to fix update failures](https://www.bleepingcomputer.com/news/microsoft/microsoft-warns-update-failures-may-require-a-windows-reinstall/)
- [Microsoft: Windows IIS2Bleed flaw now exploited in attacks](https://www.bleepingcomputer.com/news/microsoft/microsoft-flags-windows-iis2bleed-flaw-as-actively-exploited/)
- [New GhostBroker Android malware uses 133 exploits to root devices](https://www.bleepingcomputer.com/news/security/new-ghostbroker-android-malware-uses-133-exploits-to-root-devices/)
- [US Justice Department confirms cyberattack amid AI hacking wave](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/)
- [Luxury watchmaker OMEGA discloses data breach impacting customers](https://www.bleepingcomputer.com/news/security/luxury-watchmaker-omega-discloses-data-breach-impacting-customers/)
- [Hostelworld data breach exposes guest bookings, contact details](https://www.bleepingcomputer.com/news/security/hostelworld-data-breach-exposes-guest-bookings-contact-details/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
- [Abbott Suffers 14M+ Data Breach &amp; Class 1 Device Recall](https://www.darkreading.com/cyberattacks-data-breaches/abbott-14m-data-breach-class-1-device-recall)
- [What We Missed: Chinese Code Found in Air Force's Platform One](https://www.darkreading.com/application-security/what-we-missed-chinese-code-air-force-platform-one)
- [UAE, Saudi Institutions Targeted by Hackers for Hire](https://www.darkreading.com/cyberattacks-data-breaches/uae-saudi-institutions-hackers-hire)
- [Insurance Sector's Cybersecurity Challenges Spiral Amid Spate of Attacks](https://www.darkreading.com/cyber-risk/insurance-sector-cybersecurity-challenges-attacks)

### SecurityWeek
- [Barracuda Warns of Third Exploited ESG Vulnerability Since November](https://www.securityweek.com/barracuda-warns-of-third-exploited-esg-vulnerability-since-november/)
- [SonicWall Fixes SMA 1000 Flaw After Suspected Attacks](https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks/)
- [PHP Security Updates Resolve Critical Code Execution Vulnerabilities](https://www.securityweek.com/php-security-updates-resolve-critical-code-execution-vulnerabilities/)
- [Redis Development Systems Hacked, Customer Data Exposed](https://www.securityweek.com/redis-development-systems-hacked-customer-data-exposed/)
- [US Justice Department Reportedly Hacked via NemesIIS Vulnerability](https://www.securityweek.com/us-justice-department-reportedly-hacked-via-nemesiis-vulnerability/)
- [Microsoft Flags In-the-Wild Exploitation of IIS2Bleed Vulnerability](https://www.securityweek.com/microsoft-flags-in-the-wild-exploitation-of-iis2bleed-vulnerability/)
- [Abbott Data Breach Reportedly Impacts 14.5 Million People](https://www.securityweek.com/abbott-data-breach-reportedly-impacts-14-5-million-people/)
- [Code Execution Flaw in Cisco Firewalls Exploited in Attacks](https://www.securityweek.com/code-execution-flaw-in-cisco-firewalls-exploited-in-attacks/)
- [Irregular Bags $200 Million at $1.5 Billion Valuation](https://www.securityweek.com/irregular-bags-200-million-at-1-5-billion-valuation/)

### The Record
- [Crypto thefts top record $10 billion in 2026, with North Korea behind most losses](https://therecord.media/crypto-thefts-hit-record-ten-billion)
- [Russian hacker jailed for attacks on U.S. and European energy facilities](https://therecord.media/russian-hacker-artem-revenskii-sentenced)
- [Spyware maker Candiru developed zero-click exploit targeting WeChat users, researchers say](https://therecord.media/spyware-maker-candiru-developed-zero-click-exploit-targeting-wechat)
- [Canada’s Alberta province says citizen data stolen during cyberattack](https://therecord.media/canada-alberta-cyberattack-data)
- [House votes to extend powerful surveillance law, but faces obstacles in Senate](https://therecord.media/house-votes-to-extend-powerful-surveillance-law-but-faces-obstacles-senate)

### Infosecurity Magazine
- [PHP Releases Patches Fixing New Series of Critical Vulnerabilities](https://www.infosecurity-magazine.com/news/php-patches-fixing-critical/)
- [DarkApex Kit Lets AI Draft Fraud Emails From Hijacked Inboxes](https://www.infosecurity-magazine.com/news/darkapex-phishing-kit-ai-fraud/)
- [Redis Swaps Signing Key After Attack on Its Build Systems](https://www.infosecurity-magazine.com/news/redis-signing-key-build-systems/)
- [ARTEX-Like Frameworks Account for Third of Critical Incidents](https://www.infosecurity-magazine.com/news/artexlike-frameworks-third/)
- [Google Unveils Gemini Titanium AI Model for Advanced Cybersecurity Operations](https://www.infosecurity-magazine.com/news/google-gemini-titanium-ai-model/)
- [N0n Group Makes Up Quarter of Ransomware Attacks in November](https://www.infosecurity-magazine.com/news/n0n-ransomware-attacks-november/)
- [ICO Fines NHS Dumfries & Galloway After 4.7TB Data Theft](https://www.infosecurity-magazine.com/news/ico-fines-nhs-dumfries-galloway/)

### CyberScoop
- [Russian man gets 100 months in prison for role in oil and gas hacking conspiracy](https://cyberscoop.com/russian-access-broker-artem-revenskii-100-months-prison-sector16-scada/)
- [Iranian espionage campaign targeting academics, former officials tracks alongside war](https://cyberscoop.com/iranian-hackers-fake-cbs-news-atlantic-council-randapp-dotnetagent/)
- [Finland sounds alarm over Russian spies targeting Signal users](https://cyberscoop.com/finland-supo-warns-russian-intelligence-signal-account-hijacking/)
- [Vibecoding comes to the mercenary spyware business](https://cyberscoop.com/citizen-lab-candiru-vibecoding-ai-wechat-zero-click-exploit/)

### Cisco Talos
- [Pour one out for our incident response friends](https://blog.talosintelligence.com/pour-one-out-for-our-incident-response-friends/)

### Unit 42 (Palo Alto)
- [The Future of OAuth Threats](https://unit42.paloaltonetworks.com/future-of-oauth-threats/)

### Microsoft Security Blog
- [How Project Hyenas found a missing reference in ksmbd](https://www.microsoft.com/en-us/security/blog/2026/12/17/hyenas-found-missing-reference-ksmbd/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Friday, December 18th, 2026 https://isc.sans.edu/podcastdetail/10224, (Fri, Dec 18th)](https://isc.sans.edu/diary/rss/33640)
- [Proactive Leadership Communication as Part of Incident Management, (Fri, Dec 18th)](https://isc.sans.edu/diary/rss/33636)
- [Probing for AI Tooling: MCP Scans and AI-Named SSH Logins &#x5b;Guest Diary&#x5d;, (Thu, Dec 17th)](https://isc.sans.edu/diary/rss/33596)
- [ISC Stormcast For Thursday, December 17th, 2026 https://isc.sans.edu/podcastdetail/10222, (Thu, Dec 17th)](https://isc.sans.edu/diary/rss/33634)

### Securelist (Kaspersky)
- [A new Rekoobe variant seen in the wild](https://securelist.com/new-rekoobe-variant-linux-backdoor/122374/)
- [Threat landscape for industrial automation systems. Q3 2026](https://securelist.com/industrial-threat-report-q3-2026/122383/)

### CrowdStrike Blog
- [CrowdStrike Capabilities Aligned to the CISA Logging Reference Architecture](https://www.crowdstrike.com/en-us/blog/crowdstrike-cisa-logging-reference-architecture/)
- [How the Falcon Platform Defends Against CVE-2026-142748 (NemesIIS)](https://www.crowdstrike.com/en-us/blog/crowdstrike-falcon-platform-defends-against-nemesiis/)
- [New Details Emerge on VAPOR PANDA&rsquo;s Ongoing Global ARTEX Campaign](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- [CrowdStrike&rsquo;s OpenClaw Research Exposes the Limits of LLM Self-Enforced Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-openclaw-research-exposes-llm-self-enforced-security-limitations/)
- [CrowdStrike Named a Market Shaper in the Gartner&reg; Emerging Market Quadrant for AI TRiSM Services as of November 2026](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-market-shaper-gartner-emerging-market-quadrant-ai-trism-services/)
- [The Rise of ARTEX: How Security Leaders Must Respond](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/)
- [CrowdStrike Responds to Mass Opportunistic Exploitation of CVE-2026-142748 (NemesIIS) Globally](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/)
- [CrowdStrike Partners with CMU's CyLab to Advance the Science of Autonomous Cyber Defense](https://www.crowdstrike.com/en-us/blog/crowdstrike-and-carnegie-mellon-cylab-autonomous-cyber-defense/)
- [CrowdStrike Advances Open Standards for AI Agent Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-advances-open-standards-ai-agent-security/)
- [December 2026 Patch Tuesday: 1,314 CVEs Include Four Zero-Days, 105 Critical Vulnerabilities](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/)

### FortiGuard Threat Signal
- [Oracle24Shell Pre-Authentication Remote Code Execution](https://fortiguard.fortinet.com/threat-signal-report/6720)
- [Cisco ASA and FTD VPN Web Server Remote Code Execution](https://fortiguard.fortinet.com/threat-signal-report/6717)
- [VMware vCenter Directory Service Authentication Bypass](https://fortiguard.fortinet.com/threat-signal-report/6716)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal