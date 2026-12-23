# Winjit Daily TI Digest — 2026-12-23

_Auto-generated. Window: last ~24h. Fetched at 2026-12-23T09:43:33.700632+00:00Z_

**At a glance:** 2 new KEV · 154 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2026-138442 | ServiceNow | ServiceNow AI Platform | ServiceNow AI Platform Unsafe Reflection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-145459 | Apple | iOS and iPadOS | Apple iOS and iPadOS SQL Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-156587 | 10.0 | 0.6% | A vulnerability was identified in TRENDnet TV-IP121W 1.1.1 Build 36. This impacts an unknown function. Such manipulation leads to hard-coded credentials. The attack may be performed from remote. The e |
| CVE-2026-156589 | 10.0 | 1.4% | A weakness has been identified in TRENDnet TV-IP751WIC 1.03.03. Affected by this vulnerability is the function landap_authentication of the file /bin/lanconfig. Executing a manipulation can lead to st |
| CVE-2026-156833 | 10.0 | 1.4% | A weakness has been identified in D-Link DIR-882 4.0.1. This vulnerability affects the function stun_udp_conn_req_handle of the file /sbin/tr069 of the component TR-069 CWMP Client. Executing a manipu |
| CVE-2026-156354 | 10.0 | 4.2% | A flaw has been found in D-Link DCS-933L 1.14.11. This affects the function landap_change_idpassword of the component lanconfig. This manipulation causes os command injection. The attack can be initia |
| CVE-2026-156901 | 10.0 | n/a | A weakness has been identified in GL.iNet GL-MT3000, GL-MT6000, GL-MG1300, GL-E5800, GL-BE3600, GL-BE9300, GL-BE14000, GL-BE6500, GL-MT3600BE, GL-MT5000, GL-BE10000, GL-AX1800, GL-SFT1200, GL-X3000, G |
| CVE-2026-156911 | 10.0 | n/a | A vulnerability was found in Edimax BR-6428nS 1.16. This impacts the function formUpload of the file /bin/webs of the component Web Server. The manipulation of the argument binary results in improper  |
| CVE-2026-157089 | 10.0 | n/a | A vulnerability was identified in Four-Faith F-NR100 2.0. This issue affects some unknown processing. Such manipulation leads to hard-coded credentials. The attack can be executed remotely. The exploi |
| CVE-2026-156591 | 9.9 | 2.9% | A vulnerability was detected in D-Link DCS-1100 and DCS-1130L 1.08.8707. This affects the function doIt of the file /var/www/infMain.sh of the component Web Interface. The manipulation of the argument |
| CVE-2026-156546 | 9.9 | n/a | A flaw was found in the OpenStack meta-operator. The operator reconciles its namespaced OpenStack custom resource from any namespace on the cluster and identifies the single authoritative instance by  |
| CVE-2026-156255 | 9.9 | 1.2% | A security vulnerability has been detected in Linksys Velop LN1100 1.0.9.216616. This impacts an unknown function of the file /cgi-bin/container.cgi?CMD=install of the component Web Interface CGI Hand |
| CVE-2026-158189 | 9.9 | n/a | Source review identified potential privilege escalation during Multicluster Global Hub initialization. A tenant-created MulticlusterGlobalHub or MulticlusterGlobalHubAgent can be selected as the singl |
| CVE-2026-158192 | 9.9 | n/a | Source review identified potential unauthenticated cross-namespace access through Agent Sandbox's router. In the reviewed allow-all configuration, a caller able to reach the router can name another te |
| CVE-2026-158145 | 9.9 | n/a | A vulnerability was identified in Panabit Smart Application Gateway TANGr7p10. Affected by this vulnerability is an unknown functionality of the file admin/cgi-bin/system/ajax_terminal. The manipulati |
| CVE-2021-48010 | 9.8 | n/a | find-process 1.0.1 before 1.4.5 contains an OS command injection vulnerability in lib/find_process.js that allows attackers to execute shell commands through an unvalidated pid value. Attackers contro |
| CVE-2026-157866 | 9.8 | n/a | LibVNCServer through 0.9.15 contains a heap-based buffer overflow in the Tight encoder that allows connected VNC clients to read and write past buffer bounds via an inconsistent pixel format. Attacker |
| CVE-2026-157914 | 9.8 | n/a | Lucee before 5.4.4.22 and 6.0 before 6.0.1.1 contains a missing authentication vulnerability in the Admin.cfc invoke() method that lets unauthenticated attackers reach the cfadmin schedule action befo |
| CVE-2026-158243 | 9.8 | n/a | Kodbox before 1.71.04 contains an authentication bypass vulnerability in KodSSO::checkToken() that allows unauthenticated attackers to forge identities by spoofing the Host header. Attackers can point |
| CVE-2026-158298 | 9.8 | n/a | ovos-tts-plugin-cotovia before 0.5.1a1 contains an OS command injection vulnerability in CotoviaTTSPlugin.get_tts() that interpolates the text to synthesize into a shell command run with subprocess.ca |
| CVE-2026-157121 | 9.8 | n/a | EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing unauthenticated remote attackers to inject arbitrary SQL commands to read, modify, and delete database cont |
| CVE-2026-157122 | 9.8 | n/a | EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing unauthenticated remote attackers to inject arbitrary SQL commands to read, modify, and delete database cont |
| CVE-2026-133008 | 9.8 | n/a | Unrestricted upload of file with dangerous type vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu allows Upload a Web Shell to a |
| CVE-2026-158271 | 9.3 | n/a | rConfig Core 8.0.0 before 8.3.10 and rConfig Pro 8.0.0 before 8.5.1 contain a cross-site scripting vulnerability via client-side Vue template injection on sign-in pages, allowing attackers to execute  |
| CVE-2026-158278 | 9.3 | n/a | Outstatic 1.5.0-canary.0 before 2.2.6 contains a cross-site scripting vulnerability in the /api/outstatic/media/* route that serves fetched GitHub files without Content-Type or CSP headers. Attackers  |
| CVE-2026-156583 | 9.1 | 4.2% | A flaw has been found in TOTOLINK A3700R 9.1.2u.6322_20220609. Impacted is the function setStaticDhcpRules of the file /www/cgi-bin/cstecgi.cgi. Executing a manipulation of the argument mac can lead t |
| CVE-2026-156339 | 9.1 | 1.2% | A vulnerability was found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. This impacts the function setIPv6LanCfg.set_DhcpSParam in the library /lib/cste_modules/ipv6.so. Performing a manipulation of the a |
| CVE-2026-156254 | 9.1 | 4.3% | A weakness has been identified in Linksys Velop LN1100 1.0.9.216616. This affects the function ExecSysCommand of the component JNAP Diagnostics. This manipulation of the argument cmd/param causes os c |
| CVE-2026-157933 | 9.1 | n/a | Hanko before 3.1.0 contains an improper authentication vulnerability in LinkAccount() that skips the email verification check for Flow API OAuth/OIDC logins. Unauthenticated attackers can sign in at a |
| CVE-2026-156337 | 9.1 | 1.5% | A flaw has been found in TOTOLINK A950RG 4.1.2cu.5268_B20221104. The impacted element is the function setWiFiRepeaterConfig in the library /lib/cste_modules/wireless.so. This manipulation of the argum |
| CVE-2026-156340 | 9.1 | 1.1% | A vulnerability was determined in TOTOLINK A950RG up to 4.1.2cu.5268_B20221104. Affected is the function setWiFiWdsAddConfig of the file wireless.so. Executing a manipulation of the argument wdsList c |
| CVE-2026-157164 | 9.1 | n/a | A vulnerability was found in usmannasir cyberpanel up to 1.9.1. Affected by this issue is the function leaveSwarm of the file highAvailability/haManager.py of the component Cloud API. The manipulation |
| CVE-2026-158251 | 9.1 | n/a | Proxmox VE libpve-network-api-perl before 1.6.16 contains an OS command injection vulnerability that allows SDN administrators to execute root commands by abusing inconsistent subnet identifier parsin |
| CVE-2026-158339 | 9.1 | n/a | NASA F Prime 4.3.0 through 4.4.2 contains a path traversal vulnerability in the Svc::Ccsds::CfdpManager receive path that allows attackers to write files outside intended directories by supplying craf |
| CVE-2026-144413 | 9.1 | n/a | The WooCommerce Multiple Email Recipients plugin for WordPress is vulnerable to Privilege Escalation via Account Takeover in all versions up to, and including, 1.2.16 This is due to the `add_multiple_ |
| CVE-2026-155820 | 8.8 | n/a | StudERP 17.1.1 contains an unrestricted file upload vulnerability in the photo field of the guru/profile/update teacher profile endpoint, which does not validate the extension or content of uploaded f |
| CVE-2026-7369 | 8.8 | n/a | PHP HR 13.7.9 contains an unrestricted file upload vulnerability in the profile_picture field of the team/edit_submit/{id} profile update endpoint, which does not validate the extension or content of  |
| CVE-2026-157088 | 8.8 | n/a | A vulnerability was determined in Four-Faith F2A16 V4. This vulnerability affects unknown code of the component Serial AT Command Configuration Interface. This manipulation causes missing authenticati |
| CVE-2026-77208 | 8.8 | n/a | Flowable through 8.0.0 contains an insecure deserialization vulnerability in the process, case, and task variable REST endpoints that deserialize uploaded serializable variables with ObjectInputStream |
| CVE-2026-77209 | 8.8 | n/a | Flowable through 8.0.0 contains a SQL injection vulnerability in the management table data REST endpoint that concatenates the orderAscendingColumn and orderDescendingColumn parameters into the ORDER  |
| CVE-2026-158232 | 8.8 | n/a | Dawarich before 1.26.0 contains an insecure deserialization vulnerability that allows authenticated users to instantiate arbitrary Ruby classes by uploading import files parsed with bare Oj.load in ob |
| CVE-2026-158238 | 8.8 | n/a | mirror-leech-telegram-bot before commit bdbf0d0 contains an eval injection vulnerability in YtDlp.new_event() in bot/modules/ytdlp.py that passes the -opt argument to Python eval(). Non-owner members  |
| CVE-2026-158256 | 8.8 | n/a | Tidewave for Rails 0.2.0 before 0.9.2 contains an insecure default configuration that sets allow_remote_access to true, causing valid_client_ip? to skip loopback checks on REMOTE_ADDR. Unauthenticated |
| CVE-2026-158335 | 8.8 | n/a | Gravitee API Management before 4.10.35, 4.11.x before 4.11.32, 4.12.x before 4.12.26, and 4.13.x before 4.13.2 contains an expression language injection vulnerability in PlanBasedAuthenticationHandler |
| CVE-2026-118520 | 8.8 | n/a | The Bookster – Appointment Booking Management System plugin for WordPress is vulnerable to Remote Code Execution in all versions up to, and including, 3.3.0 via the '<any JSON key with sanitize_callba |
| CVE-2026-109451 | 8.8 | n/a | The WP EasyCart: Shopping Cart and eCommerce Store plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 6.0.9 via the `ecv2_role_assign`, `ecv2_role_toggle_ |
| CVE-2026-147763 | 8.8 | n/a | The GiveWP – Donation Plugin and Fundraising Platform plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 4.21.1 This is |
| CVE-2026-15504 | 8.8 | n/a | The Challan Pro plugin for WordPress is vulnerable to Arbitrary File Upload in all versions up to, and including, 5.0.1 via the woo_invoice_font_download_ajax function. This is due to insufficient fil |
| CVE-2026-158483 | 8.6 | n/a | llama.cpp through b13638 contains a heap out-of-bounds read and write vulnerability in rpc_server::deserialize_tensor() that allows unauthenticated attackers to bypass buffer bounds checks by supplyin |
| CVE-2026-156342 | 8.3 | 0.5% | A security flaw has been discovered in RT-Thread up to 5.3.0. Affected by this issue is the function _long_handle_second of the file components/utilities/rt-link/src/rtlink.c of the component rt-link. |
| CVE-2026-157917 | 8.2 | n/a | OpenJPEG through 2.5.4 contains an integer underflow in the OpenJPIP server's aux_streaming() function that allows remote attackers to read heap memory past the response buffer. Attackers can open a J |
| CVE-2026-158247 | 8.2 | n/a | OpenDeepWiki before 2.0.7 contains a missing authorization vulnerability in RepositoryDocsService and RepositoryService handlers that look up repositories without checking the IsPublic flag or request |
| CVE-2026-133614 | 8.2 | n/a | Missing authentication for critical function vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu allows Using Unpublished Interfac |
| CVE-2026-157907 | 8.1 | n/a | PiGallery2 3.5.2 before 4.0.0 contains an improper authentication vulnerability in OIDCAuthService that maps OIDC logins to local users by the email local-part. Attackers holding an account at the con |
| CVE-2026-77229 | 8.1 | n/a | Camunda 8.9.0 before 8.9.18 and 8.10.0-alpha4 through 8.10.0-alpha5 contain an insecure deserialization vulnerability in the Zeebe cluster transport, where Namespaces.BASIC registers Kryo's JavaSerial |
| CVE-2026-158241 | 8.1 | n/a | Alerta 6.0.0 before 9.1.2 contains a weak password recovery vulnerability that allows unauthenticated attackers to poison reset links by supplying a forged Referer header to POST /auth/forgot. Attacke |
| CVE-2026-149704 | 8.1 | n/a | The Easy PayPal Events & Tickets plugin for WordPress is vulnerable to Cross-Site Request Forgery in all versions up to, and including, 1.4.3. This is due to missing or incorrect nonce validation on t |
| CVE-2026-126718 | 8.1 | n/a | The Tablesome Table – Contact Form DB – WPForms, CF7, Gravity, Forminator, Fluent plugin for WordPress is vulnerable to Privilege Escalation in all versions up to, and including, 1.3.0 This is due to  |
| CVE-2026-147727 | 8.1 | n/a | The Modula Image Gallery – Photo Grid & Video Gallery plugin for WordPress is vulnerable to unauthorized file deletion in all versions up to, and including, 3.0.22 The vulnerability exists because the |
| CVE-2026-147759 | 8.1 | n/a | The Post to Google My Business (Google Business Profile) plugin for WordPress is vulnerable to Missing Authorization in versions up to, and including, 3.6.4 This is due to the process_bulk_action() fu |
| CVE-2026-149718 | 8.1 | n/a | The Activity Logs, User Activity Tracking, Multisite Activity Log from PublishPress plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 3.3.15 via deserial |
| CVE-2026-158264 | 7.8 | n/a | cdrkit through 1.1.11 contains a global buffer overflow vulnerability in the parse_rr() function of isoinfo that allows attackers to overwrite adjacent global data by supplying oversized Rock Ridge NM |
| CVE-2026-158267 | 7.8 | n/a | Cdrkit through 1.1.11 contains a global buffer overflow vulnerability in the parse_rr() function of isoinfo that allows attackers to overwrite global data by supplying oversized Rock Ridge SL symlink  |
| CVE-2026-158289 | 7.8 | n/a | LUNAR before commit a9ef88c contains a code injection vulnerability in nuttered_eval() in src/cif2lmp.py that passes CIF symmetry operation entries to eval(). Attackers can supply a crafted .cif file  |
| CVE-2026-158291 | 7.8 | n/a | pydantic-avro before 0.13.1 contains a code injection vulnerability in the avro_to_pydantic code generator that allows attackers to inject Python code through unvalidated Avro record, enum, symbol, an |
| CVE-2026-158292 | 7.8 | n/a | jaxkineticmodel before 0.0.5 contains a code injection vulnerability in get_events_dictionary() that allows attackers to execute code by passing SBML event trigger text to sympy.sympify(). Attackers c |
| CVE-2026-158293 | 7.8 | n/a | deflacue before 2.1.1 contains an OS command injection vulnerability in Deflacue.sox_extract_audio() and Deflacue._process_command() that allows attackers to execute commands via crafted cue sheet met |
| CVE-2026-158294 | 7.8 | n/a | py_mesa_reader before 0.4.1 contains an eval injection vulnerability in MesaData.read_log_data() and read_model_data() that passes MESA file header values to eval(). Attackers can supply a crafted MES |
| CVE-2026-158295 | 7.8 | n/a | biobb_common before 5.4.1 contains an OS command injection vulnerability in unzip_list() and unzip_top() that allows attackers to execute shell commands via crafted zip member names. Attackers can sup |
| CVE-2026-158296 | 7.8 | n/a | cardiac-geometries before 1.1.9 contains an eval injection vulnerability in populate_data(), Geometry.from_folder(), and load_microstructure() that passes HDF5 function signature attributes to eval(). |
| CVE-2026-132867 | 7.7 | n/a | Adobe Experience Manager Forms is affected by an Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability that could lead to arbitrary file system read. An attacker |
| CVE-2026-156604 | 7.5 | 0.8% | A vulnerability was detected in TOTOLINK X6000R 9.4.0cu.1360_B20241207. Affected by this vulnerability is the function delVpnAccountCfg of the file /usr/sbin/shttpd. Performing a manipulation of the a |
| CVE-2026-157867 | 7.5 | n/a | FUXA before 1.3.5 contains an excessive iteration vulnerability in the GET /api/daq handler that allows remote attackers to exhaust server resources by supplying an unvalidated sids length. Attackers  |
| CVE-2020-37294 | 7.5 | n/a | libparistraceroute 0.93 before 0.94 contains a stack-based buffer overflow in whois_query() in whois.c that lets attackers write past a 1000-byte stack buffer by sending a WHOIS reply line without a n |
| CVE-2026-157911 | 7.5 | n/a | WorkAdventure before 1.36.0 contains a path traversal vulnerability in the map-storage proxyFiles() handler that allows unauthenticated attackers to read private files by sending percent-encoded reque |
| CVE-2026-156913 | 7.5 | n/a | A vulnerability was identified in Edimax BR-6428nS 1.16. Affected by this vulnerability is the function setWAN of the file /bin/webs of the component goform. Such manipulation of the argument pppUserN |
| CVE-2026-156914 | 7.5 | n/a | A weakness has been identified in Edimax BR-6428nS 1.16. This affects the function formUploadConfig of the file /goform/formUploadConfig of the component goform. Executing a manipulation can lead to o |
| CVE-2026-158234 | 7.5 | n/a | Flowise 3.1.0 through 3.1.4 contains an information disclosure vulnerability in sanitizeFlowDataForPublicEndpoint() that allows unauthenticated attackers to read secrets by requesting public chatflow  |
| CVE-2026-158252 | 7.5 | n/a | Inscriptis before 2.9.0 contains an uncontrolled resource consumption vulnerability in Canvas.open_block() and Canvas.close_block() that appends unlimited newlines for block margins. Attackers can sup |
| CVE-2026-158253 | 7.5 | n/a | Inscriptis before 2.8.0 contains an uncontrolled resource consumption vulnerability in Prefix.register_prefix() that sums nested padding-left values without any upper bound. Attackers supplying HTML t |
| CVE-2026-158257 | 7.5 | n/a | Community Store for Concrete CMS before 2.8.2 contains an improper input validation vulnerability in Cart::add() that allows unauthenticated shoppers to manipulate order totals by submitting option it |
| CVE-2026-158269 | 7.5 | n/a | cdrkit through 1.1.11 contains a heap buffer overflow vulnerability in the process_cddb_titles() function of icedax that allows remote attackers to overwrite heap memory via unbounded strcat of DTITLE |
| CVE-2026-158273 | 7.5 | n/a | serverless-aws-static-file-handler before 5.0.4 contains a path traversal vulnerability in StaticFileHandler.get() that joins request paths onto clientFilesPath without containment checks. Unauthentic |
| CVE-2026-158276 | 7.5 | n/a | Tunarr before 2026.12.1 contains a path traversal vulnerability in extractLocalUploadFilename() and deleteIfLocalAndCleared() in iconUtil.ts that allows unauthenticated attackers to delete files by ab |
| CVE-2026-158282 | 7.5 | n/a | OverblogGraphQLBundle before 1.11.0 contains an incorrect authorization vulnerability in AccessResolver::processFilter() that treats promise-returning hasAccess() results as truthy in non-strict mode. |
| CVE-2026-158288 | 7.5 | n/a | graphql-docs 6.0.0 before 6.0.1 contains a path traversal vulnerability in GraphQLDocs::App#serve_asset that allows unauthenticated attackers to read files outside the layouts/assets directory. Attack |
| CVE-2026-158297 | 7.5 | n/a | ampworks before 0.1.1 contains a code injection vulnerability in the dQdV GUI upload_data callback that passes the triggering component prop_id to eval(). Attackers can lure a GUI user to a malicious  |
| CVE-2026-158299 | 7.5 | n/a | DStarGateway 0.5 through 1.0 contains an uncaught exception vulnerability in CStringUtils::stringToPort() that allows remote unauthenticated ircDDB users to crash the gateway with oversized port value |
| CVE-2026-158327 | 7.5 | n/a | SGLang before 1.0.1 contains a denial of service vulnerability in get_lm_head_pruned_lens() that ignores the prefill-only token_indices_to_pool path when computing LoRA lm_head row counts. Unauthentic |
| CVE-2026-158328 | 7.5 | n/a | SGLang through 1.0.1 contains a denial of service vulnerability in ModelRunner._extend_forward_kwargs() that passes input_embeds to Qwen3VLForConditionalGeneration.forward(), which lacks that paramete |
| CVE-2026-158338 | 7.5 | n/a | zip-a-folder 2.0.0 before 7.0.1 contains a path traversal vulnerability in collectGlobEntries() that allows attackers controlling the source argument to package files outside the working directory. At |
| CVE-2026-115511 | 7.5 | n/a | The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to generic SQL Injection via the '_pods_id[sql]' parameter in all versions up to, and including, 3.3.9.2 due to insufficie |
| CVE-2026-136940 | 7.5 | n/a | The Newsletters plugin for WordPress is vulnerable to time-based SQL Injection via the 'fieldsconditions' parameter in all versions up to, and including, 4.18.3 due to insufficient escaping on the use |
| CVE-2026-141369 | 7.5 | n/a | The Dr. Flex plugin for WordPress is vulnerable to generic SQL Injection via the 'URL path (WP_REST_Request::get_route())' parameter in all versions up to, and including, 2.0.3 due to insufficient esc |
| CVE-2026-151991 | 7.5 | n/a | The eCommerce Product Catalog plugin for WordPress is vulnerable to generic SQL Injection via the 'query_vars' parameter in all versions up to, and including, 3.7.0 due to insufficient escaping on the |
| CVE-2026-97021 | 7.5 | n/a | The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to time-based SQL Injection via the 'author_id' parameter in all versions up to, and including, 3.3.9.2 due to insufficien |
| CVE-2026-149806 | 7.5 | n/a | The Activity Logs, User Activity Tracking, Multisite Activity Log from PublishPress plugin for WordPress is vulnerable to PHP Object Injection in all versions up to, and including, 3.3.15 via deserial |
| CVE-2026-151988 | 7.5 | n/a | The Essential Addons for Elementor – Popular Elementor Templates & Widgets plugin for WordPress is vulnerable to time-based SQL Injection via the 'args' parameter in all versions up to, and including, |
| CVE-2026-158149 | 7.5 | n/a | A vulnerability has been found in Netcore POWER 8L 3.0.8.904. The affected element is the function plugin_update_status_set_cgi of the file plugin_update_status_set.cgi of the component CGI Action Han |
| CVE-2026-158150 | 7.5 | n/a | A vulnerability was found in Netcore POWER 8L 3.0.8.904. The impacted element is the function plugin_local_debug_set_cgi of the file plugin_local_debug_set.cgi of the component CGI Action Handler. The |
| CVE-2026-158151 | 7.5 | n/a | A vulnerability was determined in Netcore POWER 8L 3.0.8.904. This affects the function detect_connect_type/nc_uiname2if of the file get_wan_type.cgi of the component Get WAN Type CGI Action Handler.  |
| CVE-2026-157120 | 7.5 | n/a | EFence developed by Thinking Software Technology has a Missing Authentication vulnerability, allowing unauthenticated remote attackers to remove mobile device management control using a valid registra |
| CVE-2026-132852 | 7.5 | n/a | Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in Yordam Bilişim Teknoloji Dan. Eğit. Ve Elekt. Sist. San. Tic. A.Ş. Yordam Medya Arşiv Yönetim Otomasyonu |
| CVE-2026-158270 | 7.4 | n/a | rConfig Core 8.0.0 before 8.3.9 contains an improper certificate validation vulnerability in SocialiteController::redirect() that disables TLS verification when downloading SAML2 identity provider met |
| CVE-2026-158336 | 7.4 | n/a | Twenty before 2.74.0 contains an improper authentication vulnerability in workspace invitation handling that allows unauthenticated attackers to claim pending invitations by registering the invitee's  |
| CVE-2026-158501 | 7.4 | n/a | A flaw was found in xerial snappy-java. The BitShuffle.unshuffle(ByteBuffer shuffled, BitShuffleType type, ByteBuffer output) method validates the available space at the output buffer's position but w |
| CVE-2026-156585 | 7.3 | 0.5% | A vulnerability was found in TOTOLINK A3700R 9.1.2u.6322_20220609. The impacted element is the function getCrpcConfig of the file /www/cgi-bin/cstecgi.cgi. The manipulation results in missing authenti |
| CVE-2026-156598 | 7.3 | 0.4% | A security flaw has been discovered in Elias-Black Landing-CMS up to f036d8bfa3795e797ca4201f8ef7178fe9084568. This affects an unknown function of the component Bundled Responsive File Manager. The ma |
| CVE-2026-156839 | 7.3 | n/a | A vulnerability was determined in Plasmic up to 595917ff483c0c8523863b6e656d1dbdc7f7cf56. This impacts the function getOpEncryptionKey of the file platform/wab/src/wab/server/secrets.ts of the compone |
| CVE-2026-156841 | 7.3 | n/a | A security flaw has been discovered in Setiawan007 Sistem Informasi Keuangan up to 7af88dc6eabcef587d7a5bc9bd68e1a349f25a40. Affected by this vulnerability is an unknown functionality of the file peri |
| CVE-2026-156257 | 7.3 | 0.4% | A vulnerability has been found in rishirajsinghjhelumi Restaurant-Management-Ordering-System up to 807a43068225b963758c5dcf2b2515f57d03be62. Affected by this issue is some unknown functionality of the |
| CVE-2026-156336 | 7.3 | 0.6% | A vulnerability was detected in SourceCodester Basic Hotel Online Reservation System 1.0. The affected element is an unknown function of the file add_query_reserve.php. The manipulation results in sql |
| CVE-2026-156907 | 7.3 | n/a | A flaw has been found in tayyab007-dot Automated-Mall-Management-System 1.0. The impacted element is an unknown function of the file checkout.php. Executing a manipulation of the argument product_id/t |
| CVE-2026-156272 | 7.3 | 0.7% | A flaw has been found in SparkShop up to 1.1.13. Impacted is the function getJWT of the file sparkshop/app/common.php of the component API JWT Authentication. This manipulation causes use of hard-code |
| CVE-2026-157079 | 7.3 | n/a | A security flaw has been discovered in Weaver Network e-cology 9.0.0/9.00.2112.03.220528. The impacted element is the function getFromSql of the file RequestBrowserService.java of the component Public |
| CVE-2026-157092 | 7.3 | n/a | A vulnerability was detected in ahknight httpsig up to 1.3.0. This affects the function HeaderVerifier.__init__ of the file httpsig/verify.py of the component Header Verifier. The manipulation results |
| CVE-2026-157109 | 7.3 | n/a | A vulnerability was determined in Ausland Consultoria & Informática GoldWay ERP 1.0.0. Affected by this issue is some unknown functionality of the file /API/api/info/DadosLicenciamento. Executing a ma |
| CVE-2026-157110 | 7.3 | n/a | A vulnerability was identified in Ausland Consultoria & Informática GoldWay ERP 1.0.0. This affects an unknown part of the file /API/api/profissional/RecuperaSenhaUsuario. The manipulation leads to we |
| CVE-2026-157165 | 7.3 | n/a | A vulnerability was determined in CodehubX Gas Connection Booking up to 4a8339bd5dae8427cbb159424ce593f7ec3ba2b7. This affects an unknown part of the file admin_log.php. This manipulation of the argum |
| CVE-2026-158290 | 7.3 | n/a | SeldomQA lounger before 1.8.1 contains an insecure deserialization vulnerability that allows local users to execute code as another user by planting malicious pickle files in a shared temporary cache  |
| CVE-2026-158329 | 7.3 | n/a | Mage AI through 0.9.81 contains a missing authentication vulnerability in event handlers in mage_ai/server/api/events.py that skip the BaseApiHandler login check even when REQUIRE_USER_AUTHENTICATION  |
| CVE-2026-157167 | 7.3 | n/a | A security flaw has been discovered in WeEngine up to 2.9.13. This issue affects some unknown processing of the file web/source/site/entry.ctrl.php of the component Site Module Entry Controller. Perfo |
| CVE-2026-157169 | 7.3 | n/a | A security vulnerability has been detected in WeEngine up to 1.7.7. The affected element is an unknown function of the file web/source/cloud/dock.ctrl.php of the component Cloud Update Endpoint. The m |
| CVE-2026-158337 | 7.3 | n/a | custom-merge through 1.0.0 contains a prototype pollution vulnerability in the merge() function of createMerger() that allows attackers to modify Object.prototype via __proto__ keys. Attackers can sup |
| CVE-2026-157171 | 7.3 | n/a | A flaw has been found in NASA CryptoLib up to 1.5.1. This affects the function Crypto_AOS_ProcessSecurity of the file src/core/crypto_aos.c. This manipulation causes integer underflow. Remote exploita |
| CVE-2026-157172 | 7.3 | n/a | A vulnerability has been found in NASA CryptoLib up to 1.5.1. This impacts the function Crypto_TM_Do_Decrypt of the file src/core/crypto_tm.c of the component TM Security Processing. Such manipulation |
| CVE-2026-155827 | 7.2 | n/a | Dolibarr ERP/CRM 23.0.2 prior to 24.0.5 contains an authenticated remote code execution vulnerability in the dol_eval_standard() function in htdocs/core/lib/functions.lib.php, which fails to forbid fu |
| CVE-2026-126702 | 7.2 | n/a | The Advanced Spoiler plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (shortcode `show` attribute inside the comment body)' parameter in all versions up to, and inclu |
| CVE-2026-144256 | 7.2 | n/a | The AMP for WP – Accelerated Mobile Pages plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 1.1.23 due to insufficient |
| CVE-2026-144396 | 7.2 | n/a | The Breeze Cache plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 2.6.7 due to insufficient input sanitization and ou |
| CVE-2026-151954 | 7.2 | n/a | The Subscriptions for WooCommerce – Membership & Recurring Billing plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'payload (inputs.<text_element_id>)' parameter in all versi |
| CVE-2026-118069 | 7.2 | n/a | The Schema & Structured Data for WP & AMP plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'saswp_review_text' parameter in all versions up to, and including, 1.71.1 due to in |
| CVE-2026-128103 | 7.2 | n/a | The Newsletters plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'firstname' parameter in all versions up to, and including, 4.18.3 due to insufficient input sanitization and  |
| CVE-2026-129324 | 7.2 | n/a | The OceanWP theme for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'post_content (a.mfp-inline / a[data-mfp-src])' parameter in all versions up to, and including, 4.2.9 due |
| CVE-2026-131839 | 7.2 | n/a | The WP EasyCart: Shopping Cart and eCommerce Store plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'ec_newsletter_name' parameter in all versions up to, and including, 6.0.9  |
| CVE-2026-133328 | 7.2 | n/a | The WP QuickLaTeX plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 3.8.10 due to insufficient input sanitization and  |
| CVE-2026-136602 | 7.2 | n/a | The GEO Plugin by Squirrly SEO plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment' parameter in all versions up to, and including, 14.2.17 due to insufficient input san |
| CVE-2026-136948 | 7.2 | n/a | The Texty – SMS Notification for WordPress, WooCommerce, Dokan and more plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name' parameter in all versions |
| CVE-2026-141366 | 7.2 | n/a | The Dokan: AI Powered WooCommerce Multivendor Marketplace Solution – Build Your Own Amazon, eBay, Etsy plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'customer_note' paramet |
| CVE-2026-141427 | 7.2 | n/a | The Gift Wrapper for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'note' parameter in all versions up to, and including, 6.32 due to insufficient input sanitiz |
| CVE-2026-147790 | 7.2 | n/a | The Essential Addons for Elementor – Popular Elementor Templates & Widgets plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'cart_item_data[i][name]' parameter in all versions |
| CVE-2026-149925 | 7.2 | n/a | The GeoDirectory – WP Business Directory Plugin and Classified Listings Directory plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'post_content' parameter in all ve |
| CVE-2026-151676 | 7.2 | n/a | The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'content' parameter in all versions up to, and includ |
| CVE-2026-151963 | 7.2 | n/a | The Event Booking Manager for WooCommerce – Sell Tickets, Event Registration, RSVP & Event Calendar plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'mep_event_location_cart'  |
| CVE-2026-96569 | 7.2 | n/a | The Pods – Custom Content Types and Fields plugin for WordPress is vulnerable to Stored Cross-Site Scripting via Comment Meta via Pods 'Code' Field in all versions up to, and including, 3.3.9.2 due to |
| CVE-2026-141541 | 7.2 | n/a | The ProfilePress – Paid Membership, Online Courses (LMS), Ecommerce, User Registration & Login Form, User Profile & Restrict Content plugin for WordPress is vulnerable to Stored Cross-Site Scripting v |
| CVE-2026-142460 | 7.2 | n/a | The VikRentItems Flexible Rental Management System plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'optionals[]' parameter in all versions up to, and including, 1.2.9 due to  |
| CVE-2026-144347 | 7.2 | n/a | The Translate and boost SEO – Automatic AI translation – wpLingua plugin for WordPress is vulnerable to Stored DOM-Based Cross-Site Scripting via the 'wplng_translation_original (post meta)' parameter |
| CVE-2026-146734 | 7.2 | n/a | The VikRentCar Car Rental Management System plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'docsupload[files]' parameter in all versions up to, and including, 1.4.12 due to  |
| CVE-2026-147384 | 7.2 | n/a | The ElementsKit Elementor Addons – Advanced Widgets & Templates Addons for Elementor plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'your-message (or any CF7 field reflected |
| CVE-2026-147719 | 7.2 | n/a | The Product Option Kit – Product Options & Addons for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'pkset_field_data' parameter in all versions up to, and incl |
| CVE-2026-85039 | 7.2 | n/a | The Massive Cryptocurrency Widgets | Crypto Plugin plugin for WordPress is vulnerable to Stored Cross-Site Scripting via 'default_currency_format[symbol]' Parameter in all versions up to, and includin |
| CVE-2026-77231 | 7.1 | n/a | Camunda 8.10.0 before 8.10.11, 8.11.0-alpha1, and 8.11.0-alpha2 contain an authorization bypass vulnerability in job streaming, where the PROVIDED tenant filter branch of BpmnJobActivationBehavior onl |
| CVE-2026-158236 | 7.1 | n/a | Dolibarr before 24.0.5 contains a missing authorization vulnerability in htdocs/core/actions_massactions.inc.php that allows authenticated users to modify objects by supplying arbitrary IDs in the tos |
| CVE-2026-158237 | 7.1 | n/a | RMQTT through 0.24.0 contains an authorization bypass vulnerability that allows authenticated attackers to hijack other users' sessions by reusing their client ID in the MQTT CONNECT handshake. Attack |
| CVE-2026-158255 | 7.1 | n/a | PDM 2.10.0 before 2.30.0 contains an improper link resolution vulnerability in Backend._ensure_clean() that deletes contents of a .venv directory without checking whether it is a symlink. Attackers ca |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-4fc4-jp3m-87fg | CVE-2026-158644 | high | Crypto++ through 8.9.0 does not check that the x coordinate of a compressed point decoded by EC2N... |
| GHSA-mjvr-gfgm-f999 | CVE-2026-8150 | medium | The Razorpay for WooCommerce plugin for WordPress is vulnerable to Improper Input Validation... |
| GHSA-x56x-3pj5-25vj | CVE-2026-133008 | critical | Unrestricted upload of file with dangerous type vulnerability in Yordam Bilişim Teknoloji Dan.... |
| GHSA-33jj-7wm4-79v6 | CVE-2026-156462 | high | Missing Authentication for Critical Function vulnerability in Apache APISIX Ingress Controller.

... |
| GHSA-9xm4-g4jx-89f7 | CVE-2026-156463 | high | Improper Neutralization of Special Elements in Output Used by a Downstream Component ('Injection'... |
| GHSA-w22v-c96w-6p7c | CVE-2026-133614 | high | Missing authentication for critical function vulnerability in Yordam Bilişim Teknoloji Dan. Eğit.... |
| GHSA-h4rv-q6x5-7r4r | CVE-2026-150881 | medium | Missing Authorization vulnerability in Datasolution AcyMailing SMTP Newsletter acymailing allows... |
| GHSA-g24j-p8ff-g73j | CVE-2026-158614 | medium | In HAProxy before 3.5.2, a QUIC listener can record the version negotiated by the client before... |
| GHSA-67vr-6hqv-f9fv | CVE-2026-132852 | high | Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') vulnerability in... |
| GHSA-753c-4f2j-3x6w | CVE-2026-158572 | medium | In HAProxy before 3.5.2, when an error is reported on a frontend QUIC connection that is still... |
| GHSA-54gc-h76x-3wcv | CVE-2026-158573 | medium | In HAProxy before 3.5.2, when the idle timeout of a QUIC connection expires while the multiplexer... |
| GHSA-v7pp-mv76-5w3j | CVE-2026-158520 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-6gqc-h76q-98m7 | CVE-2026-158518 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-5j5r-phc9-qjm2 | CVE-2026-158516 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-qp4p-33rj-4pr6 | CVE-2026-158517 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-5qpw-x52w-7x82 | CVE-2026-158515 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-9wp5-q2q8-h8hx | CVE-2026-158183 | low | A vulnerability was determined in Tencent TNN up to 0.3.0. Affected by this vulnerability is the... |
| GHSA-cmgg-2f39-mcch | CVE-2026-158182 | low | A vulnerability has been found in Tencent ncnn 20260526/20261020. This impacts the function... |
| GHSA-pcj6-8vj9-rm64 | CVE-2026-158513 | medium | Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) vulnerability in... |
| GHSA-fp27-ch55-qhw9 | CVE-2026-158181 | low | A flaw has been found in Tencent ncnn 20261020. This affects the function Slice::load_param/Slice... |
| GHSA-xm7p-762v-4m6m | CVE-2026-157174 | medium | Missing Authorization vulnerability in Haptiq picu picu allows Exploiting Incorrectly Configured... |
| GHSA-6px5-qg7p-7v8v | CVE-2026-157121 | critical | EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing... |
| GHSA-j2j4-wgf9-6h2c | CVE-2026-157122 | critical | EFence developed by Thinking Software Technology has a SQL Injection vulnerability, allowing... |
| GHSA-7fjf-ghxx-jxw6 | CVE-2026-157123 | medium | EFence developed by Thinking Software Technology has a XML External Entity Reference... |
| GHSA-gfqr-7mm9-984r | CVE-2026-152409 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| MDFlow Systems | Spirals |  | 2026-12-23T04:54:01.471558+00:00 |
| Bridgeway, Inc. Data Breach | HYFLOCK | US | 2026-12-23T04:22:54.103761+00:00 |
| Little Otter Health | Redwire | US | 2026-12-22T21:37:56.636931+00:00 |
| Wellthy | Redwire | US | 2026-12-22T21:37:13.137207+00:00 |
| Aster DM Healthcare | Redwire | IN | 2026-12-22T21:36:29.324612+00:00 |
| Freedom Mortgage | Redwire | US | 2026-12-22T21:35:44.562487+00:00 |
| Coyote Logistics | Redwire | US | 2026-12-22T21:34:59.606470+00:00 |
| Thomson Linear | Redwire | US | 2026-12-22T21:34:16.747714+00:00 |
| Keep | Redwire | CN | 2026-12-22T21:33:33.330657+00:00 |
| Saia | Redwire | US | 2026-12-22T21:32:29.263587+00:00 |
| CommonSpirit Health | Redwire | US | 2026-12-22T21:31:45.963217+00:00 |
| Pitt Ohio | Redwire | US | 2026-12-22T21:31:02.111512+00:00 |
| MeUndies | Redwire | US | 2026-12-22T21:30:18.300451+00:00 |
| Protective Life | Redwire | US | 2026-12-22T21:29:30.270374+00:00 |
| Usha Fire | netrunner | IN | 2026-12-22T21:27:03.513389+00:00 |
| isoskele.fr | BrainCipher | FR | 2026-12-22T21:22:37.387653+00:00 |
| ascendlaboratories.com | BrainCipher | US | 2026-12-22T21:22:04.831283+00:00 |
| dcwater.com | BrainCipher | US | 2026-12-22T21:21:27.509307+00:00 |
| 1-800Accountant | Redwire | US | 2026-12-22T20:31:36.339306+00:00 |
| Opus Packaging | Global Secret Group | US | 2026-12-22T20:23:23.848655+00:00 |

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
| 66.132.159.145 | 9 |
| 66.132.186.186 | 9 |
| 80.94.95.115 | 9 |
| 85.217.140.0 | 9 |
| 85.217.140.10 | 9 |
| 85.217.140.18 | 9 |
| 85.217.149.30 | 9 |
| 85.217.149.35 | 9 |
| 85.217.149.61 | 9 |
| 93.174.95.106 | 9 |
| 104.244.79.113 | 9 |
| 151.243.11.177 | 9 |
| 167.94.146.50 | 9 |
| 167.94.146.56 | 9 |
| 167.94.146.59 | 9 |
| 193.47.62.149 | 9 |
| 14.55.199.214 | 8 |
| 45.148.10.123 | 8 |
| 45.156.128.164 | 8 |
| 45.156.129.87 | 8 |

### OpenPhish (live phishing URLs)
- http://www.verification-protection-center.vercel.app/
- https://info-facebook.blogspot.com/
- https://www.dhlreggio.andrewebsite.it/
- http://kraken.plat-forme.com/api/auth/google/callback
- https://vikas7350.github.io/Netflix_clone
- http://tara-facebook.blogspot.com/
- http://z-facebook.blogspot.com/
- http://eu-facebook.blogspot.com/
- http://facebooklogin-page.blogspot.com/
- http://brasil-facebook.blogspot.com/
- https://ns2.coinbex.app/
- http://microsoftsignin.azurewebsites.net/
- http://metamaskeswallet.gitbook.io/us/
- http://coinbase-rewards.weebly.com/
- http://www.www-uspstracking.com/
- http://bas.api.usps.zda.com/
- http://instagramlogin68.blogspot.com/
- http://whatsapp.waplusapks.net/
- http://facebook-vn-com.blogspot.com/
- http://icloud.delacion.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 1.4 | https://www.sej.co.jp/cmp/ |
| 4.9 | https://galabau-heidmuehlen.de/ |
| 7.3 | https://gamefortresi.com/ |
| 5.5 | https://demosorgula.com.tr/cgi-sys/suspendedpage.cgi |
| 8.6 | https://76543n.com/CoWyGzdLj9.aomori.jp |
| 6.9 | http://vnwcou4.top/ |
| 7.2 | http://doneduodoc.top/ |
| 7 | http://viverpddf.cfd/ |
| 6.8 | http://osmalldocu.top/ |
| 6.9 | http://suvcceepdffiles.cfd/ |
| 7.5 | http://pointreader-pdf.online/ |
| 7.3 | https://viasolicitud.click/ |
| 7.3 | http://inciatusolicitudpersonal.com |
| 6.8 | https://asesoria-via.click/ |
| 7.8 | https://bootsbase.com/XXQENCdRlD.xyz |
| 7 | https://serenaenergia.online/ |
| 6.3 | https://brazabank.efatacapital.com.br/ |
| 8.8 | https://perthfloodrestoration.com.au//wp-content/zostpfc/eibuvzp/iktypne/ap/card.php |
| 6.7 | https://xasmhg.com/ |
| 5.4 | https://czyhmn.com/ |

### SSL Blacklist (abuse.ch — certs tied to malware/botnet C2)
_No data returned this run._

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
- 1.13.79.149
- 1.13.92.219
- 1.14.43.237
- 1.14.97.49
- 1.15.135.116
- 1.15.245.10
- 1.162.235.56
- 1.179.247.18
- 1.194.219.250
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.228.52.217
- 1.234.2.45
- 1.234.53.65
- 1.235.183.146

### CINS Army (poorly-rated IPs)
- 1.117.58.78
- 1.121.220.64
- 1.14.3.170
- 1.15.14.29
- 1.180.44.138
- 1.183.225.6
- 1.193.63.234
- 1.193.63.89
- 1.199.73.34
- 1.208.108.242
- 1.214.29.155
- 1.220.119.115
- 1.221.65.174
- 1.24.16.103
- 1.24.16.107
- 1.24.16.117
- 1.24.16.122
- 1.24.16.130
- 1.24.16.139
- 1.24.16.140

## News (last ~36h, across outlets)
### The Hacker News
- [WhatsApp Begins Rolling Out Hybrid Post-Quantum Encryption for One-on-One Chats](https://thehackernews.com/2026/12/whatsapp-begins-rolling-out-hybrid-post.html)
- [Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html)
- [Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)
- [New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)
- [Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)
- [Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)
- [Tophant's MopMonk Security LLM Lifts DeepSeek Score by 58% on ExploitGym](https://thehackernews.com/2026/12/tophants-mopmonk-security-llm-lifts.html)
- [OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)
- [U.S. Unseals ShinyHunters Indictment Over Alleged Hacks of More Than 60 Companies](https://thehackernews.com/2026/12/us-unseals-shinyhunters-indictment-over.html)
- [Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)
- [Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)
- [ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)

### BleepingComputer
- [Man pleads guilty to laundering crypto stolen in $190 million heist](https://www.bleepingcomputer.com/news/security/man-pleads-guilty-to-laundering-crypto-stolen-in-190-million-heist/)
- [Insurance giant Sompo warns of breach exposing 27.6 million records](https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/)
- [Hackers breach Microsoft Cloud Partner environments at Dicker Data](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)
- [German police investigate teen behind AI-built Prime Market drug platform](https://www.bleepingcomputer.com/news/legal/german-police-investigate-teen-behind-ai-built-prime-market-drug-platform/)
- [Vercel removes 9,100 malicious AI skills stealing Windows credentials](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/)
- [USPS confirms cyberattack after 'The Cabal' claims data theft](https://www.bleepingcomputer.com/news/security/usps-confirms-cyberattack-after-the-cabal-claims-data-theft/)
- [Archetyp dark web marketplace admin gets nine years in prison](https://www.bleepingcomputer.com/news/security/archetyp-dark-web-marketplace-admin-gets-nine-years-in-prison/)
- [Ivanti shuts down ITSM cloud services after AI-driven cyberattack](https://www.bleepingcomputer.com/news/security/ivanti-suspends-itsm-cloud-environments-after-ai-powered-cyberattack/)
- [Apple patches MobileBackup zero-day flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/apple-patches-mobilebackup-zero-day-flaw-exploited-in-attacks/)
- [US charges ShinyHunters members with operating BreachForums hacker forum](https://www.bleepingcomputer.com/news/security/us-charges-shinyhunters-members-over-breachforums-operation/)
- [Yazio data breach exposes personal data of 26.5 million users](https://www.bleepingcomputer.com/news/security/yazio-data-breach-exposes-personal-data-of-265-million-users/)

### Krebs on Security
- [Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge](https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge/)

### Dark Reading
- [Alleged ShinyHunters Members, BreachForums Founders Indicted](https://www.darkreading.com/cyberattacks-data-breaches/alleged-shinyhunters-hackers-breachforums-founders-indicted)
- [Zero-Click RCE Chain Opens Devices to Takeover via Google Messages](https://www.darkreading.com/mobile-security/zero-click-rce-chain-devices-takeover-google-messages)
- [AI Auditors Are Training Up to Find Proof of Governance in Action](https://www.darkreading.com/cybersecurity-careers/ai-auditors-trust-issues-job-requirement)
- [1Password Breach Illustrates the Dangers of Fake Interviews](https://www.darkreading.com/cyberattacks-data-breaches/1password-breach-dangers-fake-interviews)

### SecurityWeek
- [CISA Calls for Urgent Patching of ServiceNow Flaw Exploited as Zero-Day](https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/)
- [Voya Financial Discloses Data Breach Impacting Thousands](https://www.securityweek.com/voya-financial-discloses-data-breach-impacting-thousands/)
- [Critical Trellix Vulnerabilities Linked to Zero-Day Attacks](https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks/)
- [Hackers Accessed Data of 26.5 Million Yazio Users](https://www.securityweek.com/hackers-accessed-data-of-26-5-million-yazio-users/)
- [Game Over: Continue?](https://www.securityweek.com/game-over-continue/)
- [OpenAI’s New GPT-6.2 Cyber Finds and Patches Flaws Without Source Code](https://www.securityweek.com/openais-new-gpt-6-2-cyber-finds-and-patches-flaws-without-source-code/)
- [Australia Says Criminal Groups, Not State Actors, Are Behind a Wave of Cyberattacks](https://www.securityweek.com/australia-says-criminal-groups-not-state-actors-are-behind-a-wave-of-cyberattacks/)
- [1 Million Email Addresses Exposed in Nestle Data Breach](https://www.securityweek.com/1-million-email-addresses-exposed-in-nestle-data-breach/)
- [Cyberattack Disrupts Healthcare Platform Used by 65,000 US Practitioners](https://www.securityweek.com/cyberattack-disrupts-healthcare-platform-used-by-65000-us-practitioners/)
- [US Charges Two Suspected ShinyHunters Hackers Held in France](https://www.securityweek.com/us-charges-two-suspected-shinyhunters-hackers-held-in-france/)

### The Record
- [Guitar Center says 4.3 million had payment card info stolen during Black Friday breach](https://therecord.media/guitar-center-says-credit-cards-stolen-data-breach)
- [FTC sues Roblox, alleging it failed to protect children from predators](https://therecord.media/ftc-sues-roblox-arguing-it-failed-to-protect-children)
- [UK Labour Party confirms member data ‘accessed’ in cyber incident](https://therecord.media/uk-labor-party-data-breach)
- [UK PM tells ministers to move faster on cyber defense as AI risk accelerates](https://therecord.media/uk-prime-minister-urges-faster-ai-cyberdefense-development)
- [USPS says it contained cyberattack after finding suspicious activity on servers](https://therecord.media/usps-contained-cyberattack-after-suspicious-activity)

### Infosecurity Magazine
- [Duke University and CMU Restrict Online Access After AI Attacks](https://www.infosecurity-magazine.com/news/duke-university-cmu-restrict/)
- [Card Skimmer Hides Stolen Data in WebRTC Channels, Evading Logs](https://www.infosecurity-magazine.com/news/jscrambler-webrtc-card-skimmer/)
- [Thousands of Fake AI Agent Skills Push Windows Infostealer](https://www.infosecurity-magazine.com/news/jfrog-fake-ai-agent-skills/)
- [Windows Updates Left Unpatched Weeks After Release](https://www.infosecurity-magazine.com/news/windows-updates-left-unpatched/)
- [ICO Reprimands HMRC for Six-Year-Old Unpatched Flaw](https://www.infosecurity-magazine.com/news/ico-reprimands-hmrc-sixyearold/)

### CyberScoop
- [AI agents are accelerating cyberattacks against states. Can they keep up?](https://statescoop.com/ai-agents-are-accelerating-cyberattacks-against-states-can-they-keep-up/)
- [USPS confirms cyberattack after extortion group claims theft of customer, employee data](https://cyberscoop.com/usps-confirms-cyberattack-the-cabal-extortion-group-data-theft/)
- [Apple patches iPhone flaws, including one suspected in targeted attacks](https://cyberscoop.com/apple-patches-ios-27-3-1-zero-day-cve-2026-145459-mobilebackup/)
- [Ivanti takes ITSM cloud offline after automated attack using AI tools](https://cyberscoop.com/ivanti-itsm-cloud-offline-artex-ai-attack-storm-3429/)
- [Beijing is recruiting the engineers behind American AI](https://cyberscoop.com/china-recruiting-american-ai-engineers-miracleplus-sanctions-opinion-op-ed/)
- [Unsealed indictment names 2 more members of ShinyHunters hacking group](https://cyberscoop.com/unsealed-indictment-shinyhunters-breachforums-french-men-charged/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
- [A Valid Signature in the Wrong Zone: DNSSEC Insights From ACM CCS 2026, DNS-OARC 47 and IETF 127](https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/)
- [Breaking the Agentic Attack Lifecycle: Tactical Defense Against Agentic Offensive Frameworks](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/)

### Microsoft Security Blog
- [Storm-3429 uses AOFs and targets Ivanti integration credentials for Microsoft Graph reconnaissance and mailbox access](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/)
- [Defending against a critical JSON.parse vulnerability in Node.js](https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/)
- [Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/)

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [Wireshark's Process Metadata Capture, (Wed, Dec 23rd)](https://isc.sans.edu/diary/rss/33650)
- [ISC Stormcast For Wednesday, December 23rd, 2026 https://isc.sans.edu/podcastdetail/10230, (Wed, Dec 23rd)](https://isc.sans.edu/diary/rss/33652)
- [1.1.1.1 Leaves Belgium: What About Your IoT Devices&#x3f;, (Tue, Dec 22nd)](https://isc.sans.edu/diary/rss/33648)
- [ISC Stormcast For Tuesday, December 22nd, 2026 https://isc.sans.edu/podcastdetail/10228, (Tue, Dec 22nd)](https://isc.sans.edu/diary/rss/33646)

### Securelist (Kaspersky)
- [How I taught a fly to detect vishing emails](https://securelist.com/fruit-fly-connectome-versus-vishing-emails/122441/)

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
- https://sslbl.abuse.ch/blacklist/sslblacklist.csv -> HTTPSConnectionPool(host='sslbl.abuse.ch', port=443): Read timed out. (read timeout=25)

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal