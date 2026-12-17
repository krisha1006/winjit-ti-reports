# Winjit Daily TI Digest — 2026-12-17

_Auto-generated. Window: last ~24h. Fetched at 2026-12-17T09:28:01.393584+00:00Z_

**At a glance:** 22 new KEV · 59 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
| CVE | Vendor | Product | Name | Ransomware use | Required action |
|---|---|---|---|---|---|
| CVE-2022-32793 | Apple | Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2022-26771 | Apple | Multiple Products | Apple Multiple Products Out-of-Bounds Write Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2024-3157 | Google | Chromium | Google Chromium Out-of-Bounds Write Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-120017 | SAP | NetWeaver AS ABAP and ABAP Platform | SAP NetWeaver AS ABAP and ABAP Platform Improper Verification of Cryptographic Signature Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2025-29927 | Vercel | Next.js | Vercel Next.js Improper Authorization Vulnerability | Unknown | Apply mitigations per vendor instructions, follow applicable BOD 22-01 guidance for cloud services, or discontinue use of the product if mitigations are unavailable. |
| CVE-2026-86934 | Claris | FileMaker Server | Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-58072 | Veeam | Service Provider Console | Veeam Service Provider Console Path Traversal Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-58073 | Veeam | Service Provider Console | Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-41225 | F5 | BIG-IP | F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2025-54249 | Adobe | Experience Manager | Adobe Experience Manager Server-Side Request Forgery Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2025-4576 | Liferay | Portal and DXP | Liferay Portal and DXP Cross-Site Scripting Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2025-4123 | Grafana | Grafana | Grafana Cross-Site Scripting and Open Redirect Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2025-4388 | Liferay | Portal and DXP | Liferay Portal and DXP Cross-Site Scripting Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2025-46337 | ADOdb | ADOdb | ADOdb SQL Injection Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2024-38474 | Apache | HTTP Server | Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2024-25608 | Liferay | Portal and DXP | Liferay Portal and DXP Open Redirect Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2024-37152 | Argo Project | Argo CD | Argo Project Argo CD Improper Authentication Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2023-45648 | Apache | Tomcat | Apache Tomcat Improper Input Validation Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2022-0342 | Zyxel | Multiple Firewalls | Zyxel Multiple Firewalls Improper Authentication Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-142383 | Fortinet | FortiWeb | Fortinet FortiWeb Path Traversal Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-131524 | Cisco | Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software | Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software Heap-based Buffer Overflow Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |
| CVE-2026-145705 | Microsoft | Windows | Microsoft Windows Out-of-bounds Read Vulnerability | Unknown | Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security Updates Based on Risk (see URL in Notes) guidance and CISA’s “Forensics Triage Requirements” (see URL in Notes). Follow applicable BOD 26-04 guidance for cloud services or discontinue use of the product if mitigations are unavailable. Stakeholders are responsible for evaluating each asset's internet exposure and ensuring adherence to BOD 26-04 patching guidelines. |

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-153349 | 10.0 | n/a | A security vulnerability has been detected in Tenda AC6 15.03.05.16. Affected by this issue is some unknown functionality of the file /goform/fast_setting_internet_set of the component httpd. Such man |
| CVE-2026-153405 | 10.0 | n/a | A vulnerability was determined in Tenda AC18 15.03.05.19. Affected is the function tpi_set_user_policy of the component netctrl. Executing a manipulation can lead to os command injection. The attack c |
| CVE-2026-153406 | 10.0 | n/a | A vulnerability was identified in TOTOLINK EX200 5.2.3c.7200_B20190524. Affected by this vulnerability is the function setPasswordCfg of the file /tmp/loginAuth of the component Page Authentication. T |
| CVE-2026-154160 | 10.0 | n/a | A vulnerability was identified in D-Link DIR-615 5.11RU. This vulnerability affects the function FUN_0042cf54 of the file /sbin/httpd of the component HTTP Request Handler. The manipulation of the arg |
| CVE-2026-154143 | 9.9 | n/a | A vulnerability has been found in HestiaCP up to 1.10.5. This affects the function is_format_valid of the file func/main.sh of the component Web Domain Proxy. The manipulation of the argument v_proxy_ |
| CVE-2026-154632 | 9.9 | n/a | Source review identified potential credential disclosure in 3scale Operator. Tenant-controlled resource references can make the operator read credentials from another namespace and send them to a tena |
| CVE-2026-133427 | 9.8 | 1.0% | The WP Steam Auth plugin for WordPress is vulnerable to Authentication Bypass in all versions up to, and including, 0.6.4. This is due to the plugin's OpenID login callback trusting any OpenID provide |
| CVE-2026-154162 | 9.8 | n/a | aprsc 2.0.20 before 3.0.2 contains a heap-based out-of-bounds write in filter_parse_one_callsignset() that allows unauthenticated attackers to corrupt memory via extended callsign-set filters. Attacke |
| CVE-2026-154140 | 9.8 | n/a | A security flaw has been discovered in Tenda AC18 15.03.05.05. This affects the function formGetPortStatus of the file /bin/httpd. The manipulation of the argument wan.ipv6.en results in stack-based b |
| CVE-2026-73689 | 9.1 | n/a | ICTBroadcast before 7.3.01 contains an unauthenticated SQL injection vulnerability in the response.php delivery and inbound webhook that allows remote attackers to read and modify the application data |
| CVE-2026-28706 | 9.1 | n/a | An unsafe default password exists for the Linux root user of Econolite Cobalt 03.02.20. Successful recovery of `/etc/shadow` enables an attacker to crack the cryptographically weak password hash to th |
| CVE-2026-154228 | 8.8 | n/a | UrBackup Server before 2.5.39 contains an OS command injection vulnerability that allows unauthenticated adjacent-network attackers to execute arbitrary shell commands by registering a fake client who |
| CVE-2026-32793 | 8.8 | n/a | A privilege escalation vulnerability exists in the S02prescript functionality of Econolite Cobalt 03.02.20. A specially crafted .zip file can lead to privilege escalation. An attacker can upload a mal |
| CVE-2026-33562 | 8.8 | n/a | An authorization bypass vulnerability exists in the asc3app IsLocalhostCheck functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to increased privileges. An attacker  |
| CVE-2026-41638 | 8.8 | n/a | A privilege escalation vulnerability exists in the S03apps functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can upload a malicious fil |
| CVE-2026-154158 | 8.8 | n/a | A vulnerability was found in DirectAdmin up to 1.714. Affected by this issue is some unknown functionality of the component TLS System. Performing a manipulation results in os command injection. Remot |
| CVE-2026-154227 | 8.5 | n/a | Source review identified potential unauthorized control of shared Kafka eventing infrastructure through KnativeKafka resources. Its controller can process resources outside the intended namespace when |
| CVE-2026-154329 | 8.5 | n/a | A privilege escalation flaw was found in the Red Hat OpenShift Logging Operator (Cluster Logging Operator). When a ClusterLogForwarder custom resource that declares only receiver-type inputs is create |
| CVE-2026-154484 | 8.5 | n/a | SigNoz from 0.52.0 before 0.154.1 contains a ClickHouse sql injection vulnerability that allows authenticated Viewer users to inject SQL through variables sent to legacy /api/v1/messaging-queues/kafka |
| CVE-2026-154639 | 8.4 | n/a | Source review identified potential unauthorized cross-namespace actions in ActiveMQ Artemis Operator's scaledown controller. Tenant-controlled annotations can select a StatefulSet in another namespace |
| CVE-2026-154172 | 8.3 | n/a | xyOps before 1.1.21 contains a mass assignment vulnerability in the api_user_settings handler in lib/api/user.js that fails to strip the username parameter. Authenticated attackers can submit another  |
| CVE-2026-40696 | 8.3 | n/a | A buffer overflow vulnerability exists in the asc3app chk_pfxTyp functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to a buffer overflow. An attacker can send an SNM |
| CVE-2026-126719 | 8.1 | 0.7% | The Quentn WP plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 1.2.16. The `quentn_reset_password()` function, regist |
| CVE-2026-152677 | 8.1 | n/a | A vulnerability has been identified in Mendix Forgot Password (All versions >= V6.4.0 < V6.6.0). The Forgot Password Module lets users reset their password and then signs them in automatically. For th |
| CVE-2026-154368 | 8.1 | n/a | FeatBit before 6.1.3 contains an authorization bypass vulnerability in DefaultPermissionChecker.IsGrantedAsync() that resolves project and environment resource names without filtering on organization. |
| CVE-2026-154353 | 7.8 | n/a | xpopple through 3.04+git20260802 contains a heap-based buffer overflow in XPDFCore::updateTileData() that allows attackers to corrupt heap memory by writing bitmap pixels without clipping to tile dime |
| CVE-2026-154354 | 7.8 | n/a | nomarch through 1.4 contains an out-of-bounds write vulnerability in readlzw.c that allows attackers to corrupt memory by supplying an unchecked maxstr value for method 127 archive members. Attackers  |
| CVE-2026-154124 | 7.7 | n/a | A flaw was found in the Tempo Operator for Red Hat OpenShift distributed tracing. When the operator's Subscription is configured with the ROLEARN environment variable, a user with namespace-level edit |
| CVE-2026-33564 | 7.6 | n/a | A privilege escalation vulnerability exists in the S99local functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can insert a USB storage  |
| CVE-2026-93692 | 7.6 | n/a | In the agent-based installer, the connection from the agents to the assisted-service API is over plain HTTP. The agent polls the server for the “next step” to run and then executes it. In a Man-in-the |
| CVE-2026-151959 | 7.5 | 0.6% | The VikAppointments Services Booking Calendar plugin for WordPress is vulnerable to generic SQL Injection via the 'import_args[id_employee]' parameter in all versions up to, and including, 1.2.24 due  |
| CVE-2026-154385 | 7.5 | n/a | Buildbot through 4.4.0rc1 contains an improper removal of sensitive information vulnerability that allows users with build read access to retrieve plaintext secrets from build properties. Attackers, i |
| CVE-2026-154141 | 7.5 | n/a | A weakness has been identified in Tenda AC18 15.03.05.19(6318). This impacts the function formGetSysToolDDNS of the component httpd. This manipulation causes stack-based buffer overflow. The attack ca |
| CVE-2026-154433 | 7.5 | n/a | YT Zero before 2026.12.9 contains an authentication bypass vulnerability in oidcCallback that allows identity provider users to sign into other profiles by matching only a configurable claim value. At |
| CVE-2026-35557 | 7.5 | n/a | A denial of service vulnerability exists in the asc3app SNMP Websocket functionality of Econolite Cobalt 03.02.20. A specially crafted websocket message can lead to a denial of service. An attacker ca |
| CVE-2026-154159 | 7.5 | n/a | A vulnerability was determined in D-Link DIR-615 2.5.11. This affects the function parse_special_char in the library libproject.so. Executing a manipulation can lead to stack-based buffer overflow. Th |
| CVE-2026-152981 | 7.4 | 0.4% | libEtPan through 2.0.1 contains an improper certificate validation vulnerability in mailstream_openssl.c that fails to verify server hostnames and skips certificate verification unless mailstream_ssl_ |
| CVE-2026-131525 | 7.4 | n/a | A vulnerability in the remote access SSL VPN user authentication process of Cisco Secure Firewall ASA Software and Cisco Secure FTD Software could allow an unauthenticated, remote attacker to obtain a |
| CVE-2026-153093 | 7.3 | 0.7% | A vulnerability was determined in baiwumm vue3-admin up to 1.2.6. This impacts the function validate of the file server/.env of the component Jwt Authentication Module. Executing a manipulation of the |
| CVE-2026-153338 | 7.3 | 0.6% | A security flaw has been discovered in TommyLemon APIAuto up to a61946f6e1121565261c9536fe1c9914b438a225. Affected by this issue is some unknown functionality of the file js/server.js of the component |
| CVE-2026-120576 | 7.3 | n/a | A vulnerability has been identified in Siemens Software Center (All versions < V4.0.9.9). The affected application loads dynamic-link libraries (DLLs) from an uncontrolled search path. 
This could al |
| CVE-2026-154152 | 7.3 | n/a | A vulnerability was detected in SourceCodester Document Tracking System 1.0. This impacts an unknown function of the file sample_data.php. The manipulation results in active debug code. The attack can |
| CVE-2026-154156 | 7.3 | n/a | A flaw has been found in PyTorch TorchServe up to 0.12.0. Affected is the function handle of the file ts/torch_handler/densenet_handler.py of the component DenseNet Handler. This manipulation causes d |
| CVE-2026-42053 | 7.3 | n/a | An authorization bypass vulnerability exists in the asc3app SNMP functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to an authorization bypass. An attacker can send  |
| CVE-2026-42054 | 7.3 | n/a | An authorization bypass vulnerability exists in the asc3app SNMP functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP request can lead to an authorization bypass. An attacker can send  |
| CVE-2026-154418 | 7.3 | n/a | A weakness has been identified in awinogrodzki next-firebase-auth-edge 1.12.0/1.12.1/1.13.0-canary.1. This issue affects the function setAuthCookies/getCustomIdAndRefreshTokens of the file src/next/co |
| CVE-2026-136595 | 7.2 | 0.5% | The ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'mapped email field (e.g. your-email)' parameter in all ver |
| CVE-2026-146672 | 7.2 | 0.5% | The WebToffee eCommerce Marketing Automation – Email marketing, Popups, Email customizer plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'billing_address.first_name' paramete |
| CVE-2026-137055 | 7.2 | 0.4% | The FundEngine – Donation and Crowdfunding Platform plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'xs_donate_data_submit[additonal][receipt_note] (and any additonal key)' p |
| CVE-2026-144219 | 7.2 | 0.4% | The Ultimate Gift Cards for WooCommerce plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'wps_wgm_message' parameter in all versions up to, and including, 3.2.14 due to insuff |
| CVE-2026-151679 | 7.2 | 0.4% | The CryptX plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'comment (css_class attribute of [cryptx] inside comment body)' parameter in all versions up to, and including, 4.2 |
| CVE-2026-136603 | 7.2 | 0.4% | The WP First Letter Avatar plugin for WordPress is vulnerable to Stored Cross-Site Scripting via the 'name' parameter in all versions up to, and including, 2.2.8 due to insufficient input sanitization |
| CVE-2026-73690 | 7.2 | n/a | ICTBroadcast before 7.3.01 contains a PHP code injection vulnerability in node.php and trunk.php that allows authenticated administrators to execute arbitrary PHP code. The multi-select flag fields ga |
| CVE-2026-154389 | 7.2 | n/a | nopCommerce 4.70.0 through 5.00.2 contains an incorrect authorization vulnerability in ImportManager.ImportCustomersFromXlsxAsync that allows staff users with customer import rights to modify administ |
| CVE-2026-40428 | 7.1 | n/a | A stack-based buffer overflow vulnerability exists in the asc3app oer_decode functionality of Econolite Cobalt 03.02.20. A specially crafted SNMP OID value can lead to stack-based memory corruption. A |
| CVE-2026-42059 | 7.1 | n/a | A privilege escalation vulnerability exists in the S10EcoUsbHotplugd functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can insert a USB |
| CVE-2026-42060 | 7.1 | n/a | A privilege escalation vulnerability exists in the S10EcoUsbHotplugd functionality of Econolite Cobalt 03.02.20. A specially crafted file can lead to privilege escalation. An attacker can insert a USB |
| CVE-2026-154195 | 7.0 | n/a | A flaw was found in cryptsetup. A local attacker could exploit this vulnerability by persuading a user or administrator to open a specially crafted Linux Unified Key Setup (LUKS2) storage volume on a  |
| CVE-2026-154197 | 7.0 | n/a | A flaw was found in cryptsetup. An attacker who provides a crafted Linux Unified Key Setup (LUKS) disk image or modifies a disk header can exploit this vulnerability when a user or administrator opens |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-gp3v-jcxq-p6h9 | CVE-2026-154418 | medium | A weakness has been identified in awinogrodzki next-firebase-auth-edge 1.12.0/1.12.1/1.13.0... |
| GHSA-p2fm-wmhc-vr4v | CVE-2026-154419 | low | A security vulnerability has been detected in vgmstream r2083/r2117/r2168. Impacted is the... |
| GHSA-whwh-ph8w-g6m4 | CVE-2026-154420 | medium | A vulnerability was detected in langgenius dify up to 1.21.0. The affected element is the... |
| GHSA-vxvm-v43q-w973 | CVE-2026-154417 | low | A security flaw has been discovered in awinogrodzki next-firebase-auth-edge 1.12.0/1.12.1/1.13.0... |
| GHSA-5929-pjv6-jq7r | CVE-2026-14473 | medium | Baserow 2.2.2 contains a stored cross-site scripting vulnerability in the Application Builder... |
| GHSA-j7j6-f94v-r9jq | CVE-2026-149339 | high | Joomla Extension - joomboost.com - Stored XSS in names, descriptions, social links and custom... |
| GHSA-hxf3-r673-5gg8 | CVE-2026-149332 | high | Joomla Extension - joomboost.com - Path traversal and unrestricted file upload in documents in... |
| GHSA-rxcr-g58x-2g85 | CVE-2026-149338 | medium | Joomla Extension - joomboost.com - CSRF in data changing tasks in JoomCRM extension 1.0.0-6.4.9 -... |
| GHSA-hx92-4678-2fgm | CVE-2026-149334 | critical | Joomla Extension - joomboost.com - SQL injection in lead notifier in JoomCRM extension 1.0.0-6.4... |
| GHSA-wq76-3f25-q8rc | CVE-2026-154160 | critical | A vulnerability was identified in D-Link DIR-615 5.11RU. This vulnerability affects the function... |
| GHSA-v437-392c-cq4v | CVE-2026-154240 | unknown | HTTP::Message::Signature versions from 0.0.3 before 0.2.4 for Perl include unescaped component... |
| GHSA-qjjh-x388-qw48 | CVE-2026-149333 | medium | Joomla Extension - joomboost.com - Improper validation of lead form submissions in JoomCRM... |
| GHSA-rmhj-hg98-fvxw | CVE-2026-145394 | unknown | A logic issue was addressed with improved checks. This issue is fixed in iPadOS 26.7.4. An... |
| GHSA-4v67-9gx4-5v4r | CVE-2026-154239 | unknown | HTTP::Message::Signature versions from 0.1.0 before 0.2.4 for Perl let one request choose the... |
| GHSA-gq9j-7jp2-c33c | CVE-2026-154483 | unknown | Clone versions before 0.53 for Perl read freed memory when a tied FETCH run during the clone... |
| GHSA-h39x-m8q6-3jjq | CVE-2026-132405 | unknown | A memory initialization issue was addressed with improved memory handling. This issue is fixed in... |
| GHSA-m5h5-8h7j-5xgx | CVE-2026-149336 | medium | Joomla Extension - joomboost.com - Missing authorization in item, note, conversation and report... |
| GHSA-jf3p-hw5j-jw9p | CVE-2026-154241 | unknown | HTTP::Message::Signature versions from 0.2.1 before 0.2.4 for Perl accept an expired signature... |
| GHSA-m3q6-f9r7-q65f | CVE-2026-149337 | medium | Joomla Extension - joomboost.com - Member impersonation through posted user id in JoomCRM... |
| GHSA-2vvf-g72v-mm3h | CVE-2026-149330 | critical | Joomla Extension - vi-solutions - Unauthenticated SQL injection in reload task through input... |
| GHSA-h728-j337-cm6r | CVE-2026-149331 | high | Joomla Extension - joomboost.com - Unauthenticated access to import and mail tasks in JoomCRM... |
| GHSA-6j4j-x728-8gq8 | CVE-2026-149329 | medium | Joomla Extension - hikashop.com - Cacheable guest checkout order pages in HikaShop extension < 6... |
| GHSA-5mg4-h249-rv52 | CVE-2026-149335 | low | Joomla Extension - joomboost.com - Deserialization of untrusted data in lead notifier in JoomCRM... |
| GHSA-r8x9-hh5v-7j45 | CVE-2026-154632 | critical | Source review identified potential credential disclosure in 3scale Operator. Tenant-controlled... |
| GHSA-v22q-6vjv-pg6f | CVE-2026-146805 | critical | Joomla Extension - tzportfolio.com - Unauthenticated SQL injection in portfolio view in TZ... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Catalyst MedTech | Vortex |  | 2026-12-17T02:28:36.923779+00:00 |
| Grifols | Vortex | ES | 2026-12-17T02:28:03.329510+00:00 |
| kmkconsultinginc.com | 2027 Dataleaks | US | 2026-12-16T23:29:45.527493+00:00 |
| kolster.fi | 2027 Dataleaks | FI | 2026-12-16T23:29:23.232762+00:00 |
| legacyhealthllc.com | 2027 Dataleaks | US | 2026-12-16T23:29:00.678763+00:00 |
| legalaid.nsw.gov.au | 2027 Dataleaks | AU | 2026-12-16T23:28:38.022553+00:00 |
| liakaslaw.com | 2027 Dataleaks | GR | 2026-12-16T23:28:14.134646+00:00 |
| lifespacecommunities.com | 2027 Dataleaks | US | 2026-12-16T23:27:51.050733+00:00 |
| majesticcare.com | 2027 Dataleaks | US | 2026-12-16T23:27:28.288994+00:00 |
| manniksmithgroup.com | 2027 Dataleaks | GB | 2026-12-16T23:26:52.252466+00:00 |
| marylandattorneygeneral.gov | 2027 Dataleaks | US | 2026-12-16T23:26:29.543010+00:00 |
| metrofin.com.au | 2027 Dataleaks | AU | 2026-12-16T23:26:07.121053+00:00 |
| miorthosurgeons.com | 2027 Dataleaks |  | 2026-12-16T23:25:44.172704+00:00 |
| muh.org.au | 2027 Dataleaks | AU | 2026-12-16T23:25:21.532609+00:00 |
| nayax.com | 2027 Dataleaks | IL | 2026-12-16T23:24:58.594560+00:00 |
| nshorehc.com | 2027 Dataleaks | US | 2026-12-16T23:24:35.526541+00:00 |
| pageexecutive.com | 2027 Dataleaks | GB | 2026-12-16T23:24:12.132969+00:00 |
| parkhill.com | 2027 Dataleaks | US | 2026-12-16T23:23:49.152038+00:00 |
| patria.com | 2027 Dataleaks | MX | 2026-12-16T23:23:25.898094+00:00 |
| ramboll.com | 2027 Dataleaks | DK | 2026-12-16T23:23:02.786238+00:00 |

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
| 193.47.62.152 | 11 |
| 193.47.62.153 | 11 |
| 167.94.146.58 | 10 |
| 193.47.62.149 | 10 |
| 36.66.16.233 | 9 |
| 66.132.172.214 | 9 |
| 66.132.172.220 | 9 |
| 85.217.140.36 | 9 |
| 93.123.109.181 | 9 |
| 189.238.220.199 | 9 |
| 193.24.211.213 | 9 |
| 193.47.62.148 | 9 |
| 196.190.151.250 | 9 |
| 2.57.121.112 | 8 |
| 35.206.132.190 | 8 |
| 35.206.163.251 | 8 |
| 35.210.36.43 | 8 |
| 35.210.167.237 | 8 |
| 35.222.117.243 | 8 |
| 36.64.190.82 | 8 |

### OpenPhish (live phishing URLs)
- http://www.sklsckkslkss.weebly.com/
- http://3ewkg-gjk-kopq-g3ehz-17-09-2026-hh.pages.dev/
- https://mobilelegendsbangbang.blogspot.com/
- https://ithelpbay.com/?r=c150114b-b904-499d-9552-e51a4201ca4e&rg=eu
- http://pp.fixonget.com/us/smarthelp/contact-us
- https://kuiycoin-org.gitbook.io/
- https://braventhornix.pro/
- http://dynad-61d-vogv-0wd69-12122026-aa.pages.dev/
- https://www.roblox.com.pt/games/110351569067280/DO-NOT-JOIN?privateServerLinkCode=08023925143516806444568088490647
- https://authentication.ms/E.ZTfrCOyZUQ8?/VGhlIG5leHQgZ2VuZXJhdGlvbiBvZiBzZWN1cml0eSBhd2FyZW5lc3MgaXMgZGVzaWduZWQgZm9yIGVtcGxveWVlcyBhbmQgYnVpbHQgZm9yIGVudGVycHJpc2VzLiBPdXIgaW5kdXN0cnktbGVhZGluZyByZXN1bHRzIGFyZSBwb3dlcmVkIGJ5IGNvZ25pdGl2ZSBhdXRvbWF0aW9uLg
- https://142cee4.sazivann.at/referal/load71.php
- https://pp.fixonget.com/login/authflow.html
- https://kcucoin-login.gitbook.io/
- https://atttdssfvfsdfbvsf.weebly.com/
- http://www.01kk.vip/
- http://wap-online.aniter65.cc/
- https://kuc0inlgin2.gitbook.io/
- https://tiny-smoke-7070.robbiewatkins31.workers.dev/
- https://gunceldenizmenu.vercel.app/
- https://metamaskdiuxtension.gitbook.io/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 7.8 | https://dhfnsedd.eu.cc/ |
| 8 | http://www.allegrolokalnie.eternalplug.sbs/ |
| 8 | http://allegrolokalnie.pod4.sbs/ |
| 7.3 | https://maverif03.com/5tynbei |
| 7.3 | https://maverif04.com/5tynbei |
| 6.8 | http://allegrolokalnie.pod4.sbs/i2r9tl4g9 |
| 6.8 | https://scanned.page/4V9jaF |
| 5.8 | https://resourcer.club/DJMDesigns/ |
| 5.9 | https://neodumpsters.sfo3.digitaloceanspaces.com/ScreenConnect.ClientSetup.msi |
| 5.2 | https://aqexypartg4ce3t9.s3.ap-northeast-3.amazonaws.com/7NOW.apk |
| 6.4 | https://citrusfor.icu/neodumpster/opd.html |
| 8 | http://allegrolokalne.aimwj4sw5.sbs/ |
| 7.7 | https://newimaceformen.com/ |
| 8 | https://allegro.oferta37291.click/dewalt-dcn890n-xj-akumulatorowa/ayyc8w9rmgn2 |
| 8.7 | https://prime-assistance-info.com/ |
| 5.6 | https://rapiditltd.com/rd22m/gvbty.html |
| 4 | https://dng.screenconnect.com/Bin/ScreenConnect.ClientSetup.exe |
| 7.5 | https://prime-assistance-info.com/index.php |
| 6.6 | https://scanned.page/Lg77Lg |
| 7.3 | https://autoferia2026.shop/bhdleon-login.html |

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
- 1.12.241.98
- 1.14.60.125
- 1.162.221.138
- 1.174.164.9
- 1.179.247.18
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
- 1.238.106.229

### CINS Army (poorly-rated IPs)
- 1.13.79.252
- 1.14.3.170
- 1.14.97.198
- 1.189.128.176
- 1.192.129.106
- 1.193.63.125
- 1.193.63.32
- 1.193.63.41
- 1.20.151.114
- 1.20.187.92
- 1.233.158.9
- 1.24.16.103
- 1.24.16.104
- 1.24.16.105
- 1.24.16.107
- 1.24.16.113
- 1.24.16.117
- 1.24.16.138
- 1.24.16.156
- 1.24.16.158

## News (last ~36h, across outlets)
### The Hacker News
- [To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html)
- [Hackers Exploit Critical Barracuda Flaw to Hijack Email Security Gateways and Erase Logs](https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html)
- [Suspected Hack-for-Hire Group Targets Gulf Strategic Sectors With Targeted Credential Phishing](https://thehackernews.com/2026/12/suspected-hack-for-hire-group-targets.html)
- [Hackers Breach U.S. Justice Department Emergency Alert System Using AI-Assisted Attack Tools](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html)
- [Drupal Warns of Actively Exploited Critical JSON:API Flaw That Can Expose Restricted Data](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html)
- [Hackers Exploit Critical FortiWeb Flaw to Plant Admin Backdoors that Survive Patching](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html)
- [New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root Across Major Distributions](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html)
- [Cisco Discloses Actively Exploited CVSS 10.0 VPN RCE Flaw in ASA and FTD Firewalls](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)
- [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html)
- [Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html)
- [New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html)
- [Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)
- [Rebuild the planet](https://thehackernews.com/2026/12/rebuild-planet.html)
- [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)
- [Hackers Exploit CVSS 10.0 SAP NetWeaver Flaw to Target Privileged Accounts](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html)

### BleepingComputer
- [US Justice Department confirms cyberattack amid AI hacking wave](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/)
- [Luxury watchmaker OMEGA discloses data breach impacting customers](https://www.bleepingcomputer.com/news/security/luxury-watchmaker-omega-discloses-data-breach-impacting-customers/)
- [Hostelworld data breach exposes guest bookings, contact details](https://www.bleepingcomputer.com/news/security/hostelworld-data-breach-exposes-guest-bookings-contact-details/)
- [Resy dining reservation service taken offline after security incident](https://www.bleepingcomputer.com/news/security/resy-dining-reservation-service-taken-offline-after-security-incident/)
- [Hackers exploit critical FortiWeb flaw to create rogue admin accounts](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/)
- [Cisco warns of max severity ASA, FTD firewall flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/)
- [24-year-old Oracle24Shell database flaw lets remote hackers run commands](https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands/)
- [RandReaper UEFI data wiper poses as Windows CHKDSK while erasing drives](https://www.bleepingcomputer.com/news/security/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/)
- [CISA warns of critical VMware vCenter Server flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/)
- [The Real Challenge Isn’t the Deadline; It’s Knowing Your Exposure](https://www.bleepingcomputer.com/news/security/the-real-challenge-isnt-the-deadline-its-knowing-your-exposure/)
- [Webinar: How browser-based attacks bypass traditional security defenses](https://www.bleepingcomputer.com/news/security/webinar-how-browser-based-attacks-bypass-traditional-security-defenses/)
- [Microsoft fixes Windows Hello issues caused by December updates](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-windows-hello-issues-caused-by-december-updates/)
- [Allstate blames service disruptions on AI-driven cyberattacks](https://www.bleepingcomputer.com/news/security/allstate-blames-service-disruptions-on-ai-driven-cyberattacks/)
- [CISA: Ransomware gangs now exploiting VMware auth bypass flaw](https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/)
- [Insurance giant MetLife discloses breach of groups benefits portals](https://www.bleepingcomputer.com/news/security/insurance-giant-metlife-discloses-breach-of-groups-benefits-portals/)

### Krebs on Security
- [AI Attack Tools are Making Margin Calls on Tech Debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/)

### Dark Reading
- [UAE, Saudi Institutions Targeted by Hackers for Hire](https://www.darkreading.com/cyberattacks-data-breaches/uae-saudi-institutions-hackers-hire)
- [Insurance Sector's Cybersecurity Challenges Spiral Amid Spate of Attacks](https://www.darkreading.com/cyber-risk/insurance-sector-cybersecurity-challenges-attacks)
- [RandReaper UEFI Wiper Targets Israeli Security Ecosystem](https://www.darkreading.com/cyberattacks-data-breaches/randreaper-uefi-wiper-targets-israeli-security-ecosystem)
- ['Operation Fake Badge' Targets Israelis for Remote System Takeover](https://www.darkreading.com/cyberattacks-data-breaches/operation-fake-badge-targets-israelis-remote-system-takeover)
- [Privacy Is Hard. NIST Updates Framework to Make It Easier](https://www.darkreading.com/data-privacy/privacy-hard-nist-update-framework-help)
- [LG Probe Puts South Korea's Industrial Cyber Defenses Under Scrutiny](https://www.darkreading.com/cyberattacks-data-breaches/lg-probe-south-korea-industrial-cyber-defenses)
- [Kryptos Logic's Ties to Intellexa Reveals Scope of Spyware Ecosystem](https://www.darkreading.com/threat-intelligence/kryptos-logics-ties-intellexa-reveals-scope-spyware-ecosystem)
- [IBM Resets PQC Timeline, Moves Trust Roots Up](https://www.darkreading.com/cybersecurity-operations/ibm-resets-pqc-timeline-moves-trust-roots)
- [Agentic Attack on German Engine Diagnostics Rapidly Infects Supply Chain](https://www.darkreading.com/cyber-risk/agentic-attack-german-engine-diagnostics-supply-chain)

### SecurityWeek
- [Irregular Bags $200 Million at $1.5 Billion Valuation](https://www.securityweek.com/irregular-bags-200-million-at-1-5-billion-valuation/)
- [Recently Patched FortiWeb Vulnerability Comes Under Attack](https://www.securityweek.com/recently-patched-fortiweb-vulnerability-comes-under-attack/)
- [Oracle Patches 797 Vulnerabilities With December 2026 CSPU](https://www.securityweek.com/oracle-patches-797-vulnerabilities-with-december-2026-cspu/)
- [$1 Billion Funding Round Lifts Cyera Valuation to $20 Billion](https://www.securityweek.com/1-billion-funding-round-lifts-cyera-valuation-to-20-billion/)
- [Trend Micro Hacked via NemesIIS Vulnerability](https://www.securityweek.com/trend-micro-hacked-via-nemesiis-vulnerability/)
- [Cyberattack Wave Hits US Insurers as MetLife, Athene, Allstate Disclose Incidents](https://www.securityweek.com/cyberattack-wave-hits-us-insurers-as-metlife-athene-allstate-come-forward/)
- [Max-Severity SAP NetWeaver Vulnerability Exploited in Attacks](https://www.securityweek.com/max-severity-sap-netweaver-vulnerability-exploited-in-attacks/)
- [Governors of Missouri and Virginia Announce Actions Over Cyberattacks on Unemployment Systems](https://www.securityweek.com/governors-of-missouri-and-virginia-announce-actions-over-cyberattacks-on-unemployment-systems/)
- [CISA Urges Immediate Patching of OnlyOffice Flaw Exploited as Zero-Day](https://www.securityweek.com/cisa-urges-immediate-patching-of-onlyoffice-flaw-exploited-as-zero-day/)
- [Critical VMware vCenter Flaw Exploited in AI-Assisted Attack](https://www.securityweek.com/critical-vmware-vcenter-flaw-exploited-in-ai-assisted-attack/)

### The Record
- [Warner plans AI focus as Senate Intel Committee chair](https://therecord.media/warner-senate-intelligence-ai)
- [CISA, cyber researchers warn of ransomware gangs using ‘NemesIIS’ bug](https://therecord.media/cisa-researchers-warn-of-ransomware-gangs-exploiting-nemesIIS)
- [Australia grapples with dozens of cyberattacks as PM blames AI](https://therecord.media/australia-grapples-with-cyberattacks-as-pm-blames-ai)
- [States sue AI giants to halt development of new models](https://therecord.media/states-sue-ai-giants-to-halt-development-of-new-models)
- [City of Omaha and surrounding county government offices closed after cyberattack](https://therecord.media/omaha-and-county-offices-closed-cyberattack)

### Infosecurity Magazine
- [Oracle Patches Database Bug That Went Unnoticed Since 2002](https://www.infosecurity-magazine.com/news/oracle-database-bug-unnoticed/)
- [Attacker Rigged Bex Log Redactor to Leak Cloud Secrets](https://www.infosecurity-magazine.com/news/bex-log-redactor-cloud-secrets-leak/)
- [UK Retailers Hit by Wave of Cyber Incidents Ahead of Christmas](https://www.infosecurity-magazine.com/news/retailers-cyber-incidents-christmas/)
- [Trend Micro Confirms Hack Via NemesIIS Exploit, Customer Data Leaked](https://www.infosecurity-magazine.com/news/trend-micro-hack-nemesiis/)
- [Nine in 10 Companies Report a Printer Compromise](https://www.infosecurity-magazine.com/news/nine-10-companies-report-printer/)
- [Crypto Attacks Triple to Hit $9bn in Losses](https://www.infosecurity-magazine.com/news/crypto-attacks-triple-to-hit-9bn/)

### CyberScoop
- [ESET identifies new wiper malware targeting Israeli critical infrastructure](https://cyberscoop.com/eset-randreaper-uefi-wiper-malware-israeli-firm-iran-aligned/)
- [Google debuts Titanium, a restricted-access AI model for cyber defense](https://cyberscoop.com/google-debuts-gemini-titanium-ai-cyber-defense-fairwind-beacon/)
- [Four states sued AI companies, citing ‘reckless’ agentic hacking spree](https://cyberscoop.com/four-states-sue-openai-anthropic-google-deepseek-ai-hacking-safeguards/)
- [Com-linked extortion group shows signs of using ARTEX](https://cyberscoop.com/unit-42-com-extortion-group-inception-artex-ai-framework/)
- [An acquisition is an attack surface you paid for](https://cyberscoop.com/mergers-acquisitions-cybersecurity-due-diligence-inherited-risk-opinion/)
- [Financial regulators confident on bank security, mostly mum on technical details](https://fedscoop.com/ai-agents-banking-system-cybersecurity-risks-occ-fed-fdic/)

### Cisco Talos
- [Bridging PR and cyber research with Blake Thompson Heuer](https://blog.talosintelligence.com/bridging-pr-and-cyber-research-with-blake-thompson-heuer/)

### Unit 42 (Palo Alto)
- [The Future of OAuth Threats](https://unit42.paloaltonetworks.com/future-of-oauth-threats/)

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Thursday, December 17th, 2026 https://isc.sans.edu/podcastdetail/10222, (Thu, Dec 17th)](https://isc.sans.edu/diary/rss/33634)
- [Thank You, Johannes: Twenty-Five Years of ISC Diaries, (Wed, Dec 16th)](https://isc.sans.edu/diary/rss/33632)
- [ISC Stormcast For Wednesday, December 16th, 2026 https://isc.sans.edu/podcastdetail/10220, (Wed, Dec 16th)](https://isc.sans.edu/diary/rss/33630)
- [Who Can Pull the Plug on December 24&#x3f;, (Wed, Dec 16th)](https://isc.sans.edu/diary/rss/33628)

### Securelist (Kaspersky)
- [Pickle attacks: how threat actors use AI models and PyInstaller for stealthy code execution](https://securelist.com/python-pickle-exploitation/122317/)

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
- [Cisco ASA and FTD VPN Web Server Remote Code Execution](https://fortiguard.fortinet.com/threat-signal-report/6717)
- [VMware vCenter Directory Service Authentication Bypass](https://fortiguard.fortinet.com/threat-signal-report/6716)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal