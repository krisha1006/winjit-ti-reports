# Winjit Daily TI Digest — 2026-12-06

_Auto-generated. Window: last ~24h. Fetched at 2026-12-06T11:36:34.346313+00:00Z_

**At a glance:** 0 new KEV · 52 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-144988 | 10.0 | n/a | A vulnerability has been found in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. This affects the function Form_Login of the file /bin/lighttpd. The manipulation of the argument authCode leads to improper a |
| CVE-2026-144990 | 10.0 | n/a | A vulnerability was found in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. This impacts the function NTPSyncWithHost in the library lib/cste_modules/system.so. The manipulation of the argument hostTime res |
| CVE-2026-144994 | 10.0 | n/a | A security flaw has been discovered in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. Affected by this issue is some unknown functionality of the file web_cste/cgi-bin/downloadFlile.cgi. Performing a manipu |
| CVE-2026-145650 | 10.0 | n/a | pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write files outside the store via a crafted manifest version string. When enable-global-vi |
| CVE-2026-145672 | 10.0 | n/a | BerriAI LiteLLM before 1.103.10, 1.104.x before 1.104.8, 1.105.x before 1.105.6, and 1.106.x before 1.106.5 contains an unauthenticated file read vulnerability on Enterprise-licensed proxies, where ca |
| CVE-2026-144937 | 9.9 | n/a | A vulnerability has been found in Tenda AC5 03.03.14.11. Affected is the function app_set_ucloud_info_manage_en of the component ucloud. Such manipulation leads to stack-based buffer overflow. The att |
| CVE-2026-144991 | 9.9 | n/a | A vulnerability was determined in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. Affected is the function recvUpgradeNewFw in the library lib/cste_modules/ap.so. This manipulation of the argument fwUrl/magi |
| CVE-2026-144993 | 9.9 | n/a | A vulnerability was identified in TOTOLINK CA1200-PoE 5.9c.3994_B20190326. Affected by this vulnerability is the function setUpgradeFW in the library lib/cste_modules/upgrade.so of the component Web M |
| CVE-2026-142640 | 9.8 | n/a | The FireBox – WooCommerce Popup Builder, Exit Intent Popup, Email Optin & Cart Abandonment plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions |
| CVE-2026-142685 | 9.8 | n/a | The Essential Widgets plugin for WordPress is vulnerable to Privilege Escalation via Administrator Account Takeover in all versions up to, and including, 3.2.1 This is due to the `ew_tags_render_short |
| CVE-2026-145659 | 9.8 | n/a | ARTEX from 0.6.0 before 0.7.0 contains an IP pinning bypass vulnerability that lets proxy-routed requests skip the target gate's approved-address check. Requests routed through the recording proxy or  |
| CVE-2026-145654 | 9.6 | n/a | Obot from 0.21.1 before 0.28.2 contains an authorization bypass vulnerability that allows authenticated users to skip MCP server access checks by renaming themselves to anonymous. Attackers who know a |
| CVE-2026-144939 | 8.8 | n/a | A vulnerability was found in Tenda AC5 03.03.14.11. Affected by this vulnerability is the function app_set_ucloud_info_clear_account of the component ucloud. Performing a manipulation of the argument  |
| CVE-2026-145581 | 8.8 | n/a | Dockhand before 1.0.43 contains a missing authorization vulnerability in the server.js WebSocket terminal handler that allows low-privilege users to bypass the containers:exec permission check. Attack |
| CVE-2026-145614 | 8.8 | n/a | MONAI before 1.6.2 contains an arbitrary code execution vulnerability in monai.apps.mmars.load_from_mmar(), which imports and instantiates any callable named by the path and args fields of an untruste |
| CVE-2026-145661 | 8.8 | n/a | ARTEX before 0.7.0 exposes the capture-proxy MITM CA private key because the workspace file API resolves paths under the data directory without excluding platform-internal subtrees such as traffic/_ca |
| CVE-2026-145620 | 8.7 | n/a | Snipe-IT before 8.8.0 contains a stored cross-site scripting vulnerability because uploaded-file notes are HTML-encoded once but parsed twice, via the gallery lightbox anchor's data-footer attribute a |
| CVE-2026-145627 | 8.7 | n/a | Snipe-IT from 8.7.0 before 8.8.0 contains a CSS injection vulnerability that allows superusers to bypass the Custom CSS sanitizer by using CSS-escaped at-keywords. Attackers can save escaped @import r |
| CVE-2026-145653 | 8.7 | n/a | Obot 0.8.0 before 0.28.2 does not verify that the user completing an OAuth sign-in to a remote MCP server is the user who started it, so the upstream token is stored for the initiator. An authenticate |
| CVE-2026-145558 | 8.6 | n/a | WuKongIM 2.0.8-20241129 through 2.2.5-20260422 contains an authentication bypass vulnerability that allows unauthenticated attackers to access manager APIs using a hardcoded default JWT secret. Attack |
| CVE-2026-145609 | 8.3 | n/a | MONAI before 1.6.2 contains an unsafe class loading vulnerability in nnunet_bundle.py that allows attackers to invoke arbitrary callables via an attacker-controlled plans.json network_class_name. Atta |
| CVE-2026-145572 | 8.2 | n/a | Verbb Formie for Craft CMS 1.4.22 before 1.7.0, 2.x before 2.2.34, and 3.x before 3.1.37 contains a server-side template injection vulnerability that allows unauthenticated attackers to evaluate Twig  |
| CVE-2026-145556 | 8.1 | n/a | SiYuan before 3.9.0-alpha.14 contains a stored cross-site scripting vulnerability in the Inbox dock that allows attackers to inject script through unsanitized shorthandTitle, shorthandURL and shorthan |
| CVE-2026-145668 | 8.1 | n/a | pyLoad from 0.5.0b3.dev1 before 0.5.0b3.dev102 contains an improper authorization vulnerability that allows any authenticated user to verify administrator credentials through the getUserData and get_u |
| CVE-2026-145673 | 8.1 | n/a | BerriAI LiteLLM before 1.88.6, 1.89.x before 1.89.7, 1.90.x before 1.90.7, 1.91.x before 1.91.5, 1.92.x before 1.92.2, 1.93.x before 1.93.2, and 1.94.x before 1.94.3 lets authenticated users pass Vert |
| CVE-2026-145676 | 8.1 | n/a | LiteLLM before 1.83.0 contains an authentication bypass vulnerability that allows authenticated users to log in as other users by replaying exposed unsalted SHA-256 password hashes. Attackers can retr |
| CVE-2026-145578 | 8.0 | n/a | Dockhand from 1.0.18 before 1.0.50 contains a command injection vulnerability that allows non-administrator users to execute shell commands by crafting Docker network names evaluated by the self-updat |
| CVE-2026-145600 | 8.0 | n/a | SiYuan before 3.8.12 contains an OAuth mix-up vulnerability in the MCP OAuth callback route that accepts state-valid authorization responses lacking the iss parameter despite metadata advertising issu |
| CVE-2026-145606 | 7.9 | n/a | Contrast before 1.26.2 ships guest images with systemd-gpt-auto-generator enabled, which at boot mounts or activates plaintext, unverified swap, home, srv, var, and var/tmp partitions found on the roo |
| CVE-2026-145607 | 7.8 | n/a | MONAI before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleAlgo.get_score() that evaluates the ckpt_path value from configs/hyper_parameters.yaml with Python eval(). Attackers can s |
| CVE-2026-145608 | 7.8 | n/a | MONAI from 1.0.0 before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleGen that allows attackers to execute arbitrary Python code by supplying a crafted algos dict parsed through Con |
| CVE-2026-145610 | 7.8 | n/a | MONAI before 1.6.2 contains a code injection vulnerability in monai.auto3dseg.utils.algo_from_json(), which copies _state_.template_path from an algo JSON file into a ConfigParser that evaluates '$' e |
| CVE-2026-145617 | 7.7 | n/a | Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability in BulkUsersController::destroy() that allows company-scoped users to delete other companies' accessory checkout rows and pendin |
| CVE-2026-145635 | 7.7 | n/a | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows authenticated users with assets.edit permission to re-parent maintenances across companies by supplying item_id instead |
| CVE-2026-145637 | 7.7 | n/a | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows non-superusers with companies.edit permission to re-parent their company under a foreign tenant by submitting an unscop |
| CVE-2026-145671 | 7.7 | n/a | BerriAI LiteLLM before 1.106.9, and later branches before 1.108.6, 1.109.1, and 1.110.0-rc.2, has an incomplete proxy request-body blocklist that omits Azure Entra ID credential parameters. An authent |
| CVE-2026-144497 | 7.5 | n/a | Chaptarr before 0.9.999 contains an authentication bypass vulnerability that allows remote attackers to access the UI by exploiting missing HTTP Host header validation when local-address authenticatio |
| CVE-2026-118203 | 7.5 | n/a | The Events Manager – Calendar, Bookings, Tickets, Appointments and more! plugin for WordPress is vulnerable to Sensitive Information Exposure in all versions up to, and including, 7.4.10 via the 'form |
| CVE-2026-136895 | 7.5 | n/a | The Arigato Autoresponder and Newsletter plugin for WordPress is vulnerable to blind SQL Injection via the 'wpforms[fields][<name_field_id>][first] / [last]' parameter in all versions up to, and inclu |
| CVE-2026-145555 | 7.5 | n/a | ProFTPD 1.3.6rc1 through 1.3.9f and 1.3.10rc1 through 1.3.10rc6 contains a login timeout bypass vulnerability in modules/mod_auth.c that allows unauthenticated attackers to evade TimeoutLogin by sendi |
| CVE-2026-145589 | 7.5 | n/a | Crawl4AI before 0.9.6 declares a brotli>=1.1.0 dependency that permits, and its Docker image ships, brotli versions affected by CVE-2026-111497, an out-of-bounds write in the Brotli decoder. A malicio |
| CVE-2026-145602 | 7.5 | n/a | SiYuan from 3.8.10 before 3.8.12 contains a DOM-based cross-site scripting vulnerability in AgentSessionPanel.ts, where model-generated session titles are inserted into an aria-label without escaping  |
| CVE-2026-145611 | 7.5 | n/a | MONAI before 1.6.2 contains a path traversal vulnerability in BundleAlgo.export_to_disk() that fails to verify that a caller-supplied algo_name stays under output_path. Attackers who control algo_name |
| CVE-2026-145657 | 7.5 | n/a | Trigger.dev before 4.7.4 contains an improper token revocation vulnerability in CLI sign-in that allows revoked CLI personal access tokens to be reactivated when the user signs in again. Attackers who |
| CVE-2026-145667 | 7.5 | n/a | pyLoad (pyload-ng) before 0.5.0b3.dev102 preserves setuid/setgid mode bits on extracted regular files because UnTar._safe_extractall calls tarfile.extractall without a filter argument, which defaults  |
| CVE-2026-145571 | 7.4 | n/a | Mesop before 1.3.5 contains a class-level attribute pollution vulnerability in _recursive_update_dataclass_from_json_obj() that allows unauthenticated attackers to modify shared class attributes via c |
| CVE-2026-145625 | 7.4 | n/a | Snipe-IT before 8.8.0 contains a stored CSS injection vulnerability that allows low-privileged users with statuslabels.create or statuslabels.edit permission to inject CSS declarations by supplying an |
| CVE-2026-144912 | 7.3 | n/a | A vulnerability was detected in SourceCodester Online Clothing Store 1.0. This vulnerability affects unknown code of the file check.php. Performing a manipulation of the argument hello results in sql  |
| CVE-2026-144914 | 7.3 | n/a | A vulnerability has been found in Youzan ZanProxy 5.0.0/5.1.0. Impacted is the function getDataFilePath of the file src/core/services/mock.ts of the component Mock Data Service. The manipulation of th |
| CVE-2026-144916 | 7.3 | n/a | A vulnerability was determined in eosphoros-ai DB-GPT up to 0.8.3. The impacted element is an unknown function of the file packages/dbgpt-serve/src/dbgpt_serve/connector/api/endpoints.py of the compon |
| CVE-2026-145651 | 7.1 | n/a | Obot before 0.28.2 contains a cross-site request forgery vulnerability that allows same-site attackers to perform actions as signed-in users by abusing session or bootstrap cookies without origin chec |
| CVE-2026-145613 | 7.0 | n/a | MONAI from 1.0.0 before 1.6.2 contains an OS command injection vulnerability in Auto3DSeg AutoRunner that allows attackers to execute commands via the work_dir field. Attackers can supply a YAML confi |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-g28g-42h3-g995 | CVE-2026-145738 | medium | The cweagans composer-patches (aka Composer Patches) plugin 2.0.0 for Composer allows local users... |
| GHSA-h464-3v65-43fj | CVE-2026-136104 | high | Deserialization of Untrusted Data vulnerability in ServMask, Inc All-in-One WP Migration all-in... |
| GHSA-w8pm-5f44-vc43 | CVE-2026-145755 | critical | The OpenSAML C++ library before 3.3.2, as used by the Shibboleth Service Provider (e.g., before 3... |
| GHSA-r9m7-gppw-j6w3 | CVE-2026-145754 | medium | less before 713 mishandles escape sequences. less -R is intended to filter escape sequences so... |
| GHSA-wfr9-gr24-ff47 | CVE-2026-13141 | unknown | The Hostinger Tools WordPress plugin before 3.0.70 does not exclude a cloud authentication... |
| GHSA-mvmc-mg64-p97w | CVE-2026-132067 | unknown | The Amazon Product in a Post Plugin WordPress plugin through 5.2.2 does not check authorisation... |
| GHSA-265f-gwqj-r863 | CVE-2026-128903 | unknown | The Social News Center WordPress plugin through 0.0.8 does not have authorisation and CSRF checks... |
| GHSA-c7v7-4vjh-2w59 | CVE-2026-132060 | unknown | The Webcomic WordPress plugin through 5.0.8 does not restrict the post statuses that can be... |
| GHSA-hhmg-3jvw-93f3 | CVE-2026-119041 | unknown | The WP Crowdfunding WordPress plugin through 2.2.2 does not verify that a requested user profile... |
| GHSA-p4g4-c5fr-36x5 | CVE-2026-118419 | unknown | The WP Directory Kit WordPress plugin before 1.6.5 does not restrict the URL scheme of its... |
| GHSA-7wx3-7623-489c | CVE-2026-111968 | unknown | The Mail Subscribe List WordPress plugin through 2.1.10 does not perform CSRF checks when... |
| GHSA-74m4-x4xr-cff2 | CVE-2026-104640 | unknown | The Gutenberg Block Editor Toolkit  WordPress plugin through 1.40.6 does not validate a user... |
| GHSA-63xc-3fx9-85fh | CVE-2026-145673 | high | BerriAI LiteLLM before 1.88.6, 1.89.x before 1.89.7, 1.90.x before 1.90.7, 1.91.x before 1.91.5,... |
| GHSA-prjp-f8qf-cr66 | CVE-2026-145676 | high | LiteLLM before 1.83.0 contains an authentication bypass vulnerability that allows authenticated... |
| GHSA-7qh5-q4vp-4f6j | CVE-2026-145674 | high | BerriAI LiteLLM from 1.65.5 before 1.85.0 contains a reflected cross-site scripting vulnerability... |
| GHSA-37hf-9346-vc4x | CVE-2026-145675 | medium | BerriAI LiteLLM before 1.106.12, 1.108.x before 1.108.13, 1.109.x before 1.109.3, and 1.110.x... |
| GHSA-rpfj-7m4j-vrm7 | CVE-2026-145668 | high | pyLoad from 0.5.0b3.dev1 before 0.5.0b3.dev102 contains an improper authorization vulnerability... |
| GHSA-xw7h-g474-v3r5 | CVE-2026-145665 | medium | pyLoad before 0.5.0b3.dev102 contains an improper handling of highly compressed data... |
| GHSA-4jw8-x9r7-8g6q | CVE-2026-145663 | medium | RabbitMQ Server 3.13.0 before 3.13.19, 4.0.0 before 4.0.24, 4.1.0 before 4.1.15, 4.2.0 before 4.2... |
| GHSA-fm6r-7w5q-7qq5 | CVE-2026-145671 | high | BerriAI LiteLLM before 1.106.9, and later branches before 1.108.6, 1.109.1, and 1.110.0-rc.2, has... |
| GHSA-pjg5-cjm5-2468 | CVE-2026-145666 | medium | pyLoad before 0.5.0b3.dev102 contains a server-side request forgery vulnerability in... |
| GHSA-4wfj-p8m4-6h23 | CVE-2026-145661 | high | ARTEX before 0.7.0 exposes the capture-proxy MITM CA private key because the workspace file API... |
| GHSA-qwjr-vrvc-999g | CVE-2026-145672 | critical | BerriAI LiteLLM before 1.103.10, 1.104.x before 1.104.8, 1.105.x before 1.105.6, and 1.106.x... |
| GHSA-94cj-75cx-9m28 | CVE-2026-145667 | high | pyLoad (pyload-ng) before 0.5.0b3.dev102 preserves setuid/setgid mode bits on extracted regular... |
| GHSA-5rx6-9fhv-cq2c | CVE-2026-145664 | medium | pyLoad before 0.5.0b3.dev103 contains a server-side request forgery vulnerability in the XDCC... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Mount Sinai Health System | Redwire | US | 2026-12-06T04:30:59.747528+00:00 |
| Estes Express Lines | emperador | US | 2026-12-06T01:51:22.013132+00:00 |
| Mudajaya Group Berhad | lamashtu | MY | 2026-12-05T19:40:31.122171+00:00 |
| UNKNOWN - United States | Vexy Ransomware | US | 2026-12-05T16:56:20.135385+00:00 |
| Hunza Group | lamashtu | PK | 2026-12-05T16:36:21.235965+00:00 |
| iDocket | Wallstreet | US | 2026-12-05T15:29:09.255987+00:00 |
| Leware Construction Company of Florida | akira | US | 2026-12-05T12:27:13.450141+00:00 |
| bloomapp.com | Kotik | US | 2026-12-05T12:22:04.950683+00:00 |
| SUPERYACHTSCREW | h4x0r LAaB | IO | 2026-12-05T09:09:22.654651+00:00 |
| Turkish Airlines Business Class Services | SoulGroup | TR | 2026-12-05T04:27:08.151868+00:00 |
| Ochsner Health | Redwire | US | 2026-12-05T04:25:21.503072+00:00 |
| Graphic Packaging International | takahashi | US | 2026-12-05T03:43:27.351497+00:00 |
| Certificate Retrieval System | Nexent Innovations | Spirals | US | 2026-12-05T01:36:09.351926+00:00 |
| Enteracloud | qilin | US | 2026-12-05T14:17:56.579984+00:00 |
| ZYCA (Zamsky Yao Chartered Accountants) | qilin | AU | 2026-12-05T12:14:15.286524+00:00 |
| NCM Engineering | qilin | GB | 2026-12-05T12:13:38.864956+00:00 |
| L... G... | SilentRansomGroup |  | 2026-12-04T21:30:22.858791+00:00 |
| Consolidated Electrical Distributors | takahashi | US | 2026-12-04T20:25:47.979303+00:00 |
| dubapp.com | Kotik | IE | 2026-12-04T19:52:16.492030+00:00 |
| Jasper County Remc | play | US | 2026-12-04T19:51:52.230515+00:00 |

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
| 193.47.62.148 | 10 |
| 2.57.122.165 | 9 |
| 62.60.130.148 | 9 |
| 93.123.109.181 | 9 |
| 138.226.239.233 | 9 |
| 138.226.239.234 | 9 |
| 193.47.62.149 | 9 |
| 2.57.121.25 | 8 |
| 2.57.121.112 | 8 |
| 2.57.122.164 | 8 |
| 2.57.122.166 | 8 |
| 18.116.101.220 | 8 |
| 18.218.118.203 | 8 |
| 35.210.218.170 | 8 |
| 45.144.52.239 | 8 |
| 64.62.197.107 | 8 |
| 64.62.197.137 | 8 |
| 64.62.197.152 | 8 |
| 66.132.159.106 | 8 |
| 66.132.172.201 | 8 |

### OpenPhish (live phishing URLs)
- http://admin.foroshgahma.com/rfp/proposal/shared/microsoft_passwordless_1787664630667.html
- https://errrnda403-emc0hxhhekb9amgw.australiacentral-01.azurewebsites.net/
- http://www.nepbe.com/
- http://adfccc.blogspot.com/
- http://www.adfccc.blogspot.com/
- https://www.binance-news.blogspot.com/
- http://www.cek-profil-facebook-com1fgv234vdxytr6.blogspot.com/
- https://www.bigshopee597.blogspot.com/
- http://www.facebooksocialpage.blogspot.com/
- http://www.facebooklinksk.blogspot.com/
- https://www.facebookmz.blogspot.com/
- https://www.facebook-reward.blogspot.com/
- http://www.facebooklende.blogspot.com/
- https://956473coinbase.com/pages/coinbase/load/
- https://www.booking-ledger-phi.vercel.app/
- https://control-found-rocky-llp.trycloudflare.com/public/index?ref=business-support-center-DASDFDSYUYEE43FJDSHFSDFsetting%25popup%3Fclient_id=889943718806-ual26tplnot2ea8b7n5t4p77keo8eb
- https://facebooklogin9902.blogspot.com/
- https://customer-sp-opwincouresilvia.pages.dev/help/contact/116479291539690appeals/appeals/appeals/submit-appeal-form/return/
- https://glittery-dodol-d87481.netlify.app/
- http://shopee1799.blogspot.com/

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 8 | http://allegro.neverrod.cfd/ |
| 7.4 | https://secured.landbankphiaccess.com/ |
| 6.8 | https://maxis-o.shop/max |
| 6.8 | https://maxis-p.shop/max |
| 7.2 | http://allegrolokainie.nowleapinstant.cfd/jbmjkezi |
| 7.3 | https://fuzzyasteroid.xyz/hcx78lc-18752/ |
| 8.2 | https://login-claim.lb-iaccess.online/ |
| 6.7 | https://quwzl.com/ |
| 8.2 | https://coinbase-rewards.weebly.com/ |
| 7.4 | https://main-linkdln.com/ |
| 6.4 | https://scanned.page/A5dTPu |
| 6 | http://xrfej.com/ |
| 8.7 | https://prime-factu-7.com/ |
| 6.1 | https://dragonflyshipctmsnl.eu.cc/ |
| 6.7 | http://q17gg5.cn/deviceCheck.php |
| 7.3 | http://allegrolokalnie.pl761562j91082f81.rest |
| 7.5 | https://prime-factu-7.com/index.php |
| 8.2 | https://servxflnity435.weebly.com/ |
| 8.2 | https://ydtrsdedert.weebly.com/ |
| 5.4 | https://gktechguvenlik.com/fonts/ |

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
- 1.0.132.122
- 1.1.220.166
- 1.12.207.124
- 1.12.55.80
- 1.13.79.149
- 1.14.43.237
- 1.141.32.230
- 1.15.24.14
- 1.170.71.196
- 1.193.60.206
- 1.209.148.143
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.234.27.159
- 1.234.53.65
- 1.234.75.76
- 1.235.183.146

### CINS Army (poorly-rated IPs)
- 1.10.142.128
- 1.117.232.51
- 1.14.3.170
- 1.15.14.29
- 1.170.196.184
- 1.170.251.10
- 1.189.41.213
- 1.192.129.106
- 1.193.63.125
- 1.193.63.252
- 1.198.30.247
- 1.20.151.114
- 1.205.48.23
- 1.208.108.242
- 1.24.16.101
- 1.24.16.102
- 1.24.16.106
- 1.24.16.123
- 1.24.16.140
- 1.24.16.151

## News (last ~36h, across outlets)
### The Hacker News
- [OpenAI and Anthropic Confirm Internet Cryptography Weaknesses Found During AI Model Testing](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html)
- [FBI Warns Hackers Are Using Autonomous AI to Attack Government and Critical Infrastructure](https://thehackernews.com/2026/12/fbi-warns-hackers-are-using-autonomous.html)
- [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)
- [The State of Cybersecurity in the Age of AI](https://thehackernews.com/2026/12/the-state-of-cybersecurity-in-age-of-ai.html)
- [Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html)
- [Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)
- [CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html)

### BleepingComputer
- [Mixpanel discloses new security breach impacting customers](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)
- [Anthropic, OpenAI confirm flaws in cryptography securing the internet](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/)
- [GL.iNet admits using reverse shells on routers during breach response](https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/)
- [CTM360: Fake Google Play and App Store pages push casino scams](https://www.bleepingcomputer.com/news/security/ctm360-fake-google-play-and-app-store-pages-push-casino-scams/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
_No new items / feed unavailable this run._

### SecurityWeek
- [British Spy Chief Warns of AI’s ‘Catastrophic Risks’ and Cyber Disruption Ahead](https://www.securityweek.com/british-spy-chief-warns-of-ais-catastrophic-risks-and-cyber-disruption-ahead/)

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
_No new items / feed unavailable this run._

### Securelist (Kaspersky)
_No new items / feed unavailable this run._

### CrowdStrike Blog
- [Falcon Exposure Management Introduces Compensating Control Awareness](https://www.crowdstrike.com/en-us/blog/falcon-exposure-management-compensating-control-awareness/)
- [Preparing for Post-Quantum Cryptography: What Enterprises Can Do Today](https://www.crowdstrike.com/en-us/blog/preparing-for-post-quantum-cryptography/)
- [CrowdStrike Named a Leader in the 2026 Frost Radar&trade; for Endpoint Security](https://www.crowdstrike.com/en-us/blog/crowdstrike-leader-in-2026-frost-radar-endpoint-security/)
- [Beyond the Container: Securing Kubernetes from Audit Logs to Runtime](https://www.crowdstrike.com/en-us/blog/securing-kubernetes-falcon-runtime-protection/)
- [How CrowdStrike SafeMind Decision Models Catch Malicious Prompts at Scale](https://www.crowdstrike.com/en-us/blog/crowdstrike-safemind-decision-models-catch-malicious-prompts/)
- [CrowdStrike Secures AI Agents and the AWS Workloads Behind Them](https://www.crowdstrike.com/en-us/blog/crowdstrike-secures-ai-agents-and-aws-workloads/)
- [Inside the Agents of Chaos Challenge: Winners, Insights, and Lessons Learned](https://www.crowdstrike.com/en-us/blog/crowdstrike-agents-of-chaos-challenge-winners-and-findings/)
- [How Session Token Theft Works and How CrowdStrike Stops It](https://www.crowdstrike.com/en-us/blog/how-session-token-theft-works-how-crowdstrike-stops-it/)
- [At AWS re:Invent, CrowdStrike Connects Build to Runtime to Secure the Cloud AI Runs On](https://www.crowdstrike.com/en-us/blog/crowdstrike-connects-build-to-runtime-aws-reinvent/)
- [Securing Employees&rsquo; AI Use Requires a Unified Architecture](https://www.crowdstrike.com/en-us/blog/securing-employees-ai-use-requires-unified-architecture/)

### FortiGuard Threat Signal
- [NSA Post-Quantum Cryptography Advisory](https://fortiguard.fortinet.com/threat-signal-report/6690)

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal