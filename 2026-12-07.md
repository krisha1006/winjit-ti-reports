# Winjit Daily TI Digest — 2026-12-07

_Auto-generated. Window: last ~24h. Fetched at 2026-12-07T12:56:04.598213+00:00Z_

**At a glance:** 0 new KEV · 74 new HIGH/CRITICAL CVEs · 25 new GitHub advisories · 20 new ransomware victims posted
_Note: CISA KEV, NVD, GitHub Advisories and ransomware.live are genuinely "new since yesterday." The IOC blocklists below (Spamhaus DROP, blocklist.de, CINS Army, IPsum, SSL Blacklist, Feodo Tracker) are current full-list snapshots from each provider, not day-over-day diffs -- expect a lot of overlap with yesterday's report there, that's expected, not a bug._

## CISA KEV — newly added actively-exploited CVEs
_No new KEV entries in this window._

## NVD — new HIGH/CRITICAL CVEs published
_Sorted by CVSS (highest first). EPSS = probability of real-world exploitation in the next 30 days (FIRST.org)._
| CVE | CVSS | EPSS | Description |
|---|---|---|---|
| CVE-2026-145650 | 10.0 | 1.1% | pnpm from 12.0.0 before 12.10.0 contains a path traversal vulnerability that allows malicious dependencies to write files outside the store via a crafted manifest version string. When enable-global-vi |
| CVE-2026-145672 | 10.0 | 0.7% | BerriAI LiteLLM before 1.103.10, 1.104.x before 1.104.8, 1.105.x before 1.105.6, and 1.106.x before 1.106.5 contains an unauthenticated file read vulnerability on Enterprise-licensed proxies, where ca |
| CVE-2026-145767 | 10.0 | n/a | A vulnerability has been found in Edimax BR-6288ACL 1.12. Impacted is the function formAccept of the file /goform/formAccept. Such manipulation of the argument submit-url leads to command injection. T |
| CVE-2026-145768 | 10.0 | n/a | A vulnerability was found in Edimax BR-6288ACL 1.12. The affected element is an unknown function of the file /goform/formAutoFWupgrade. Performing a manipulation of the argument tftpsIP results in os  |
| CVE-2026-145769 | 10.0 | n/a | A vulnerability was determined in Edimax BR-6288ACL up to 1.12. The impacted element is an unknown function of the file /goform/formWlanMP. Executing a manipulation of the argument e2pTxFreqOffset can |
| CVE-2026-145770 | 10.0 | n/a | A vulnerability was identified in Edimax BR-6288ACL 1.12. This affects the function formWlbasic of the file /goform/formWlbasic of the component POST Request Handler. The manipulation of the argument  |
| CVE-2026-145771 | 10.0 | n/a | A security flaw has been discovered in Edimax BR-6288ACL up to 1.12. This impacts the function wlgetHiddenSSIDinfo5g of the file /goform/formWlbasic5G. The manipulation of the argument repeaterSSID re |
| CVE-2026-145858 | 10.0 | n/a | A flaw has been found in Edimax BR-6288ACL 1.12. Affected by this issue is the function mp of the file /goform/mp. Executing a manipulation of the argument command can lead to os command injection. It |
| CVE-2026-145861 | 9.9 | n/a | A vulnerability was determined in Edimax BR-6288ACL 1.12. This issue affects some unknown processing of the file /goform/formWlSiteSurvey5G. This manipulation of the argument ifname causes buffer over |
| CVE-2026-145875 | 9.9 | n/a | A vulnerability was detected in TOTOLINK LR350 9.3.5u. The impacted element is the function setModemImei of the file /www/cgi-bin/cstecgi.cgi. Performing a manipulation of the argument imei results in |
| CVE-2026-144940 | 9.9 | n/a | A vulnerability was determined in Tenda AC5 03.03.14.11_multi_TDE01. Affected by this issue is the function app_set_ucloud_info_sn of the component Cloud Info Setter. Executing a manipulation of the a |
| CVE-2026-145883 | 9.9 | n/a | A security vulnerability has been detected in Tenda AC8 02.03.01.90_multi. This issue affects some unknown processing of the file /goform/setWifi. The manipulation of the argument wifiPwd leads to sta |
| CVE-2026-145659 | 9.8 | 0.5% | ARTEX from 0.6.0 before 0.7.0 contains an IP pinning bypass vulnerability that lets proxy-routed requests skip the target gate's approved-address check. Requests routed through the recording proxy or  |
| CVE-2026-145810 | 9.8 | n/a | NebulaGraph through 3.8.0 contains a missing authentication vulnerability in the metad Thrift MetaService that allows unauthenticated attackers to invoke user and role management RPCs. Attackers with  |
| CVE-2026-145825 | 9.8 | n/a | Memphis through 1.4.4 contains a hardcoded default root password vulnerability that allows unauthenticated attackers to gain administrative access when ROOT_PASSWORD is unset. Attackers can log in as  |
| CVE-2026-146463 | 9.8 | n/a | The Electronic Bulletin Board System developed by Excellent Infotek has an Arbitrary File Upload vulnerability. Unauthenticated remote attackers can upload and execute web shell backdoors, thereby ena |
| CVE-2026-145654 | 9.6 | 0.4% | Obot from 0.21.1 before 0.28.2 contains an authorization bypass vulnerability that allows authenticated users to skip MCP server access checks by renaming themselves to anonymous. Attackers who know a |
| CVE-2026-145811 | 9.4 | n/a | Mycodo before 8.18.0 contains a missing authentication vulnerability in the Pyro5 RPC server of mycodo_daemon.py, which listens on all interfaces on TCP port 9080. Unauthenticated remote attackers can |
| CVE-2026-145831 | 9.1 | n/a | Tbed through 20240319 contains a path traversal vulnerability in SetFiles.changeFile_new that allows unauthenticated attackers to overwrite and delete files by supplying crafted multipart filenames. A |
| CVE-2026-145860 | 9.1 | n/a | A vulnerability was found in Edimax BR-6288ACL 1.12. This vulnerability affects the function formWlSiteSurvey of the file /goform/formWlSiteSurvey. The manipulation of the argument ifname results in b |
| CVE-2026-145581 | 8.8 | 0.8% | Dockhand before 1.0.43 contains a missing authorization vulnerability in the server.js WebSocket terminal handler that allows low-privilege users to bypass the containers:exec permission check. Attack |
| CVE-2026-145614 | 8.8 | 0.7% | MONAI before 1.6.2 contains an arbitrary code execution vulnerability in monai.apps.mmars.load_from_mmar(), which imports and instantiates any callable named by the path and args fields of an untruste |
| CVE-2026-145661 | 8.8 | 0.6% | ARTEX before 0.7.0 exposes the capture-proxy MITM CA private key because the workspace file API resolves paths under the data directory without excluding platform-internal subtrees such as traffic/_ca |
| CVE-2026-145805 | 8.8 | n/a | FiftyOne through 1.22.1 contains a cross-site request forgery vulnerability in the POST /operators/execute endpoint, which lacks Origin, CSRF-token, or authentication checks. Attackers can lure App us |
| CVE-2026-145832 | 8.8 | n/a | Team Fortress 2 before build 26876676 contains a heap buffer overflow vulnerability that allows malicious VScripts to write past entity fields via NetProps.SetPropString. Attackers can deliver VScript |
| CVE-2026-145620 | 8.7 | 0.5% | Snipe-IT before 8.8.0 contains a stored cross-site scripting vulnerability because uploaded-file notes are HTML-encoded once but parsed twice, via the gallery lightbox anchor's data-footer attribute a |
| CVE-2026-145627 | 8.7 | 0.7% | Snipe-IT from 8.7.0 before 8.8.0 contains a CSS injection vulnerability that allows superusers to bypass the Custom CSS sanitizer by using CSS-escaped at-keywords. Attackers can save escaped @import r |
| CVE-2026-145653 | 8.7 | 0.2% | Obot 0.8.0 before 0.28.2 does not verify that the user completing an OAuth sign-in to a remote MCP server is the user who started it, so the upstream token is stored for the initiator. An authenticate |
| CVE-2026-145609 | 8.3 | 0.6% | MONAI before 1.6.2 contains an unsafe class loading vulnerability in nnunet_bundle.py that allows attackers to invoke arbitrary callables via an attacker-controlled plans.json network_class_name. Atta |
| CVE-2026-145801 | 8.2 | n/a | gensio 2.1.2 through 2.8.15 and 3.0.0 before 3.0.5 contains an integer underflow vulnerability in lib/gensio_mux.c that allows remote peers to read heap memory by closing a mux channel mid-write. Atta |
| CVE-2026-145673 | 8.1 | 0.6% | BerriAI LiteLLM before 1.88.6, 1.89.x before 1.89.7, 1.90.x before 1.90.7, 1.91.x before 1.91.5, 1.92.x before 1.92.2, 1.93.x before 1.93.2, and 1.94.x before 1.94.3 lets authenticated users pass Vert |
| CVE-2026-145676 | 8.1 | 0.6% | LiteLLM before 1.83.0 contains an authentication bypass vulnerability that allows authenticated users to log in as other users by replaying exposed unsalted SHA-256 password hashes. Attackers can retr |
| CVE-2026-145669 | 8.1 | n/a | JeecgBoot before 3.9.6 contains a missing authorization vulnerability in OnlineBaseExtAPIController that allows low-privileged authenticated users to bypass per-form authorization on /online/api endpo |
| CVE-2026-145814 | 8.1 | n/a | MeterSphere 3.6.4-lts through 3.6.10-lts contains an authentication bypass vulnerability in ApiKeyHandler.getUser that allows unauthenticated attackers to log in using only a valid accessKey. Attacker |
| CVE-2026-146396 | 8.1 | n/a | Chaterm 0.9.0 before 0.12.5 contains a path traversal vulnerability in handleDirectoryDownload that allows malicious SFTP servers to write files outside the selected download folder. Attackers control |
| CVE-2026-145578 | 8.0 | 0.9% | Dockhand from 1.0.18 before 1.0.50 contains a command injection vulnerability that allows non-administrator users to execute shell commands by crafting Docker network names evaluated by the self-updat |
| CVE-2026-145600 | 8.0 | 0.5% | SiYuan before 3.8.12 contains an OAuth mix-up vulnerability in the MCP OAuth callback route that accepts state-valid authorization responses lacking the iss parameter despite metadata advertising issu |
| CVE-2026-145606 | 7.9 | 0.1% | Contrast before 1.26.2 ships guest images with systemd-gpt-auto-generator enabled, which at boot mounts or activates plaintext, unverified swap, home, srv, var, and var/tmp partitions found on the roo |
| CVE-2026-145607 | 7.8 | 0.3% | MONAI before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleAlgo.get_score() that evaluates the ckpt_path value from configs/hyper_parameters.yaml with Python eval(). Attackers can s |
| CVE-2026-145608 | 7.8 | 0.3% | MONAI from 1.0.0 before 1.6.2 contains a code injection vulnerability in Auto3DSeg BundleGen that allows attackers to execute arbitrary Python code by supplying a crafted algos dict parsed through Con |
| CVE-2026-145610 | 7.8 | 0.4% | MONAI before 1.6.2 contains a code injection vulnerability in monai.auto3dseg.utils.algo_from_json(), which copies _state_.template_path from an algo JSON file into a ConfigParser that evaluates '$' e |
| CVE-2026-145796 | 7.8 | n/a | Lcapy through 1.26 contains a code injection vulnerability that allows attackers to execute Python code by supplying crafted component values in netlist files parsed by lcapy.sym.parse. Attackers can  |
| CVE-2026-145617 | 7.7 | 0.4% | Snipe-IT before 8.8.0 contains an incorrect authorization vulnerability in BulkUsersController::destroy() that allows company-scoped users to delete other companies' accessory checkout rows and pendin |
| CVE-2026-145635 | 7.7 | 0.5% | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows authenticated users with assets.edit permission to re-parent maintenances across companies by supplying item_id instead |
| CVE-2026-145637 | 7.7 | 0.5% | Snipe-IT before 8.8.0 contains an authorization bypass vulnerability that allows non-superusers with companies.edit permission to re-parent their company under a foreign tenant by submitting an unscop |
| CVE-2026-145671 | 7.7 | 0.5% | BerriAI LiteLLM before 1.106.9, and later branches before 1.108.6, 1.109.1, and 1.110.0-rc.2, has an incomplete proxy request-body blocklist that omits Azure Entra ID credential parameters. An authent |
| CVE-2026-145815 | 7.6 | n/a | xxl-job through 3.5.0 contains a missing authorization vulnerability in the /jobinfo/update endpoint that allows authenticated group-scoped users to take over jobs in other job groups by checking perm |
| CVE-2026-145589 | 7.5 | 0.4% | Crawl4AI before 0.9.6 declares a brotli>=1.1.0 dependency that permits, and its Docker image ships, brotli versions affected by CVE-2026-111497, an out-of-bounds write in the Brotli decoder. A malicio |
| CVE-2026-145602 | 7.5 | 0.6% | SiYuan from 3.8.10 before 3.8.12 contains a DOM-based cross-site scripting vulnerability in AgentSessionPanel.ts, where model-generated session titles are inserted into an aria-label without escaping  |
| CVE-2026-145611 | 7.5 | 0.6% | MONAI before 1.6.2 contains a path traversal vulnerability in BundleAlgo.export_to_disk() that fails to verify that a caller-supplied algo_name stays under output_path. Attackers who control algo_name |
| CVE-2026-145657 | 7.5 | 0.4% | Trigger.dev before 4.7.4 contains an improper token revocation vulnerability in CLI sign-in that allows revoked CLI personal access tokens to be reactivated when the user signs in again. Attackers who |
| CVE-2026-145808 | 7.5 | n/a | Hugging Face Transformers before 5.25.0 fails to enforce the force_model pin in the serve command's /load_model and /v1/audio/transcriptions handlers, allowing unauthenticated clients to load arbitrar |
| CVE-2026-145813 | 7.5 | n/a | Aptos Go SDK through 1.14.0 and 2.0.0 through 2.3.0 contains an unbounded allocation vulnerability in MultiKey.UnmarshalBCS and MultiKeySignature.UnmarshalBCS that allows unauthenticated attackers to  |
| CVE-2026-145820 | 7.5 | n/a | Dragonfly through 2.1.0 contains a memory exhaustion vulnerability in RespSrvParser::ParseArg that allows remote unauthenticated attackers to force 1 MiB preallocation per connection via RESP bulk len |
| CVE-2026-145859 | 7.5 | n/a | A vulnerability has been found in Edimax BR-6288ACL 1.12. This affects an unknown part of the file /goform/formINTSch of the component Web Management Interface. The manipulation of the argument MacAdd |
| CVE-2026-135214 | 7.5 | n/a | A flaw was found in GStreamer's RTP JPEG 2000 depayloader in gst-plugins-good. A remote, unauthenticated attacker who can deliver crafted RTP packets to an application that processes JPEG 2000 video s |
| CVE-2026-135216 | 7.5 | n/a | A flaw was found in GStreamer's robust MPEG audio (MPA-ROBUST) RTP depayloader. A remote, unauthenticated attacker who can send RTP packets to an application processing MPA-ROBUST audio streams can ca |
| CVE-2026-135217 | 7.5 | n/a | A flaw was found in the legacy adaptive streaming (HLS, DASH and MSS) demuxers of GStreamer's gst-plugins-bad. When processing a media playlist or manifest, URIs referenced in the manifest content are |
| CVE-2026-145625 | 7.4 | 0.6% | Snipe-IT before 8.8.0 contains a stored CSS injection vulnerability that allows low-privileged users with statuslabels.create or statuslabels.edit permission to inject CSS declarations by supplying an |
| CVE-2026-145649 | 7.4 | n/a | JeecgBoot before 3.9.6 fails to limit verification attempts for the 6-digit SMS code in the anonymous password-reset flow, allowing unauthenticated attackers to brute force reset codes. Attackers know |
| CVE-2026-145826 | 7.4 | n/a | Assinador Serpro before 4.6.0 contains an improper certificate validation vulnerability that allows network-positioned attackers to intercept HTTPS traffic by exploiting disabled TLS certificate and h |
| CVE-2026-145829 | 7.4 | n/a | Edgeless Systems Contrast through 1.28.1 contains an attestation binding weakness in attested TLS that binds evidence to the TLS public key but not the handshake. Attackers who extract an enclave's TL |
| CVE-2026-145836 | 7.3 | n/a | A weakness has been identified in Tenda AC5 03.03.14.11. This issue affects some unknown processing of the file /js/aes/util.js of the component Web Management Portal. Executing a manipulation can lea |
| CVE-2026-145863 | 7.3 | n/a | A security flaw has been discovered in itsourcecode Restaurant Management System 1.0. The affected element is an unknown function of the file admin/event_save.php of the component Admin Panel. Perform |
| CVE-2026-145867 | 7.3 | n/a | A flaw has been found in eosphoros-ai DB-GPT up to 0.8.2. Affected is the function get_db_list/update_db_info of the file packages/dbgpt-serve/src/dbgpt_serve/datasource/manages/connect_config_db.py o |
| CVE-2026-145878 | 7.3 | n/a | A vulnerability was found in jprocms up to 1.7.7. Affected is the function FileServiceImpl.createFile of the file /app-api/infra/file/upload of the component File Upload. The manipulation of the argum |
| CVE-2026-145879 | 7.3 | n/a | A vulnerability was determined in ngzxing IntellectKindergarten_Managamenet_System up to e01c2d383d08e78a4b96a923d6e7952f16829210. Affected by this vulnerability is an unknown functionality of the fil |
| CVE-2026-145882 | 7.3 | n/a | A weakness has been identified in Zhouc02 PHP_Library_Management_System up to aa983c2944e9aba29ef6184cd685d6424c4df491. This vulnerability affects unknown code of the file changeAct.php. Executing a m |
| CVE-2026-145886 | 7.3 | n/a | A vulnerability has been found in chrisvel tududi up to 1.5.0. The impacted element is the function provisionUser of the file backend/modules/oidc/provisioningService.js of the component OIDC SSO Prov |
| CVE-2026-145797 | 7.2 | n/a | Pi-hole FTL 6.8 with Pi-hole Core before 6.6 contains an SQL injection vulnerability that allows authenticated admins to execute OS commands as the pihole user via the files.gravity setting. Attackers |
| CVE-2026-145835 | 7.2 | n/a | A security flaw has been discovered in Tenda AC5 03.03.14.11. This vulnerability affects unknown code of the file /cgi-bin/upgrade of the component Firmware Upgrade Handler. Performing a manipulation  |
| CVE-2026-145651 | 7.1 | 0.2% | Obot before 0.28.2 contains a cross-site request forgery vulnerability that allows same-site attackers to perform actions as signed-in users by abusing session or bootstrap cookies without origin chec |
| CVE-2026-145604 | 7.1 | n/a | Builderz Labs Mission Control 2.1.0 before 2.4.0 contains an authorization bypass vulnerability that allows agent API keys to access other agents because the files, diagnostics and attribution routes  |
| CVE-2026-145613 | 7.0 | 0.9% | MONAI from 1.0.0 before 1.6.2 contains an OS command injection vulnerability in Auto3DSeg AutoRunner that allows attackers to execute commands via the work_dir field. Attackers can supply a YAML confi |

## GitHub Security Advisories — new since yesterday
| GHSA | CVE | Severity | Summary |
|---|---|---|---|
| GHSA-qffg-43vm-gqvh | CVE-2026-145888 | low | A vulnerability was determined in Molunerfinn PicGo up to 3.0.3. This impacts the function... |
| GHSA-fqpp-r8vh-vf4q | CVE-2026-145889 | low | A vulnerability was identified in TedLiangHK jqp-admin up to... |
| GHSA-4m8v-cgrp-chjw | CVE-2026-90886 | medium | Mattermost versions 11.7.x <= 11.7.14, 12.0.x <= 12.0.1, 11.11.x <= 11.11.3, 11.10.x <= 11.10.4... |
| GHSA-rvmq-c6f5-fw9q | CVE-2026-18940 | medium | Improper neutralization of input during web page generation ('cross-site scripting')... |
| GHSA-6c2p-9p65-rrr2 | CVE-2026-145886 | medium | A vulnerability has been found in chrisvel tududi up to 1.5.0. The impacted element is the... |
| GHSA-vvvw-4w6x-hv27 | CVE-2026-145887 | medium | A vulnerability was found in chrisvel tududi up to 1.5.0. This affects the function... |
| GHSA-mgrx-xj46-2952 | CVE-2026-144125 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-g4xr-w7j7-gm55 | CVE-2026-144129 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-xm45-v88f-2mhm | CVE-2026-144127 | medium | Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')... |
| GHSA-c9gp-p939-57jf | CVE-2026-135217 | high | A flaw was found in the legacy adaptive streaming (HLS, DASH and MSS) demuxers of GStreamer's gst... |
| GHSA-vfrq-m7r5-583m | CVE-2026-135216 | high | A flaw was found in GStreamer's robust MPEG audio (MPA-ROBUST) RTP depayloader. A remote,... |
| GHSA-7ghj-399m-4wx6 | CVE-2026-145884 | medium | A vulnerability was detected in samanhappy MCPHub up to 1.0.45. Impacted is the function... |
| GHSA-h6w8-4xcf-wqf7 | CVE-2026-135214 | high | A flaw was found in GStreamer's RTP JPEG 2000 depayloader in gst-plugins-good. A remote,... |
| GHSA-2598-wqx2-hx6h | CVE-2026-145885 | medium | A flaw has been found in chrisvel tududi up to 1.5.0. The affected element is the function... |
| GHSA-w68h-4m34-mrfw | CVE-2026-124750 | medium | An improper certificate validation vulnerability in the TLS certificate verification of the Qt... |
| GHSA-438m-x3c7-5vrm | CVE-2026-130566 | medium | URL redirection to untrusted site ('open redirect') vulnerability in DivvyDrive Bilişim... |
| GHSA-6wqw-92mg-rxfv | CVE-2026-145883 | high | A security vulnerability has been detected in Tenda AC8 02.03.01.90_multi. This issue affects... |
| GHSA-mf46-gphw-j9r9 | CVE-2026-123121 | medium | Mattermost versions 11.7.x <= 11.7.14, 12.0.x <= 12.0.1, 11.11.x <= 11.11.3, 11.10.x <= 11.10.4... |
| GHSA-q4vw-ggf4-wrpc | CVE-2026-145882 | medium | A weakness has been identified in Zhouc02 PHP_Library_Management_System up to... |
| GHSA-xxg2-52qf-xf44 | CVE-2026-115279 | high | Mattermost versions 11.7.x <= 11.7.14, 12.0.x <= 12.0.1, 11.11.x <= 11.11.3, 11.10.x <= 11.10.4... |
| GHSA-222w-w36h-v6jp | CVE-2026-145880 | low | A vulnerability was identified in SourceCodester CET-Tally System 1.0. Affected by this issue is... |
| GHSA-w33v-7jg4-h6g7 | CVE-2026-134133 | medium | Little Snitch for macOS 6.0 before 6.6 allows a local user without administrator rights to turn... |
| GHSA-x6pv-w76p-q7cr | CVE-2026-141995 | critical | This vulnerability exists in the eSSL eTimeTrackLite due to insufficient validation and... |
| GHSA-8574-qv7h-48f8 | CVE-2026-145881 | medium | A security flaw has been discovered in SourceCodester Student Grading System with Report Card and... |
| GHSA-qfxj-g77c-mxcq | CVE-2026-145879 | medium | A vulnerability was determined in ngzxing IntellectKindergarten_Managamenet_System up to... |

## Ransomware — new leak-site victim postings (ransomware.live)
| Victim | Group | Country | Date |
|---|---|---|---|
| Udo Renner & Associates | N0n | CA | 2026-12-07T06:31:07.994782+00:00 |
| ShipMonk | emperador | US | 2026-12-07T03:21:48.411175+00:00 |
| Destin Solutions Ltd | Spirals |  | 2026-12-07T02:59:03.257564+00:00 |
| Lauderdale County | SoulGroup | US | 2026-12-07T02:58:41.638800+00:00 |
| Kotak | medusalocker | IN | 2026-12-06T22:12:10.293953+00:00 |
| Learnboost | medusalocker | US | 2026-12-06T22:11:34.798422+00:00 |
| Nestle | emperador | CH | 2026-12-06T21:51:58.312191+00:00 |
| Unknown - Belgium | Vexy Ransomware | BE | 2026-12-06T21:02:54.756509+00:00 |
| Estia Health Pty Ltd | 2027 Dataleaks | AU | 2026-12-06T18:20:08.998518+00:00 |
| Company #7 me*****le*****co.*** | OBSOFT | US | 2026-12-06T15:22:23.160199+00:00 |
| Kurume Intelligence System | Spirals | JP | 2026-12-06T15:03:44.130200+00:00 |
| Arnold Thomas & Becker | 2027 Dataleaks | AU | 2026-12-06T14:59:01.748353+00:00 |
| Velocity Trade | 2027 Dataleaks | AU | 2026-12-06T14:58:47.521291+00:00 |
| Ackroyd Legal LLP | 2027 Dataleaks | GB | 2026-12-06T14:58:33.651471+00:00 |
| Ashtons Legal | 2027 Dataleaks | GB | 2026-12-06T14:58:19.985813+00:00 |
| Connective.ca | 2027 Dataleaks | CA | 2026-12-06T14:58:06.048441+00:00 |
| Berry Smith | 2027 Dataleaks | GB | 2026-12-06T14:57:51.183175+00:00 |
| 42br.com | 2027 Dataleaks | GB | 2026-12-06T14:57:37.138296+00:00 |
| Unknown - Spain | Vexy Ransomware | ES | 2026-12-06T21:03:14.904313+00:00 |
| L | incransom | US | 2026-12-06T12:31:34.530931+00:00 |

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
| 193.47.62.153 | 10 |
| 2.57.122.164 | 9 |
| 2.57.122.165 | 9 |
| 93.123.109.183 | 9 |
| 102.88.137.213 | 9 |
| 206.42.56.228 | 9 |
| 2.57.122.166 | 8 |
| 18.218.118.203 | 8 |
| 34.142.110.144 | 8 |
| 45.144.52.239 | 8 |
| 45.172.152.74 | 8 |
| 51.254.130.161 | 8 |
| 61.76.38.54 | 8 |
| 64.62.197.212 | 8 |
| 66.132.172.142 | 8 |
| 66.132.224.233 | 8 |
| 71.6.146.186 | 8 |
| 74.225.156.91 | 8 |
| 93.123.109.181 | 8 |

### OpenPhish (live phishing URLs)
- http://rw2759.craftum.io/
- https://instagram-2-0-chibokaxavier.vercel.app/
- https://u.gy/www-roblox-com-user-41213422125-profile
- https://checkpoins-8.masonlailad1z419ocd1.workers.dev/
- https://facebook-support-secure.vercel.app/
- https://www.facebook-support-secure.vercel.app/
- http://kavlumo-zulmero-vemkari.pages.dev/
- https://verde-country-webster-strike.trycloudflare.com/
- http://whhaattss.blogspot.com/
- http://www.whhaattss.blogspot.com/
- http://to.lk/mwvNRJ
- https://axa6.misbeneficiosaxa.com/
- http://id1002.business-manage-agency.com/
- http://coinbase-btc-15m-demo.pages.dev/
- https://threestarcrm.com/oct8/pui/boxMrenewal.php?rand=13InboxLightaspxn.1774256418&fid.4.1252899642&fid=1&fav.1&rand.13InboxLight.aspxn.1774256418&fid.1252899642&fid.1&fav.1&email=&.rand=13InboxLight.aspx?n=1774256418&fid=4#n=1252899642&fid=1&fav=1'%20%3E
- https://threestarcrm.com/oct8/pui/index.php?email=
- http://xcgfggf444.weebly.com/
- https://digitalgift.criticalsatellites.com/method1/email.html
- http://coinbase-signin.firebaseapp.com/
- http://moringafamily.com/index.html

### PhishStats (recent phishing/malicious URLs, scored)
| Score | URL |
|---|---|
| 6.8 | http://allegrolokainie.tree17.cfd/2f9st70lg |
| 8 | http://www.allegro-lokalnie.streammove.cfd/ |
| 7.6 | https://docbolotov.ru/RED/madeinchina/madeinchina/ |
| 8.7 | https://allegro.postoffz.top/karta-graficza-gigabyte-rtx-4070/c2ekwkc623ta |
| 5 | https://www.brt-cis.eu.cc/it/ |
| 6.1 | https://loquacious-marshmallow-dc3845.netlify.app/ |
| 7.3 | https://rmkindfsurance.com/ |
| 8.2 | http://allegro.micro-47.cfd/o71sapfno3x |
| 8.8 | https://allegrolokalnie.postoffz.top/karta-graficza-gigabyte-rtx-4070/c2ekwkc623ta |
| 7.5 | https://aramex.qm-track-au.com/ |
| 7.7 | https://gestiones2026enlineaa.thsite.top/ |
| 8.7 | https://olx.postoffz.top/karta-graficza-gigabyte-rtx-4070/c2ekwkc623ta |
| 5.6 | https://www.brt-nso.eu.cc/it/ |
| 4.7 | https://www.brt-nar.eu.cc/it/ |
| 8.1 | https://eprime-contact.com/ |
| 5.1 | https://www.brt-cid.eu.cc/it/ |
| 8.7 | http://allegro-lokalnie.sleekday19.cfd/lzfly46fmff6 |
| 7.8 | https://blackfridayenalu.netlify.app/ |
| 6.7 | https://m.nomurbus.vip/ |
| 7.7 | https://3mank85387sfyrukkuy8yuyfygfggfgfg3mank85387sfyrukkuy8yuyfygfgg.weeblysite.com/ |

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
- 1.0.132.122
- 1.1.220.166
- 1.12.207.124
- 1.12.55.80
- 1.13.17.89
- 1.13.79.149
- 1.14.174.234
- 1.14.43.237
- 1.141.32.230
- 1.15.24.14
- 1.168.26.175
- 1.179.247.18
- 1.209.148.143
- 1.212.225.99
- 1.214.214.114
- 1.215.233.74
- 1.222.42.237
- 1.222.80.212
- 1.226.84.248
- 1.234.27.159

### CINS Army (poorly-rated IPs)
- 1.10.142.128
- 1.14.3.170
- 1.170.196.184
- 1.189.41.213
- 1.192.129.106
- 1.193.63.196
- 1.193.63.26
- 1.193.63.76
- 1.193.63.91
- 1.198.30.247
- 1.220.119.115
- 1.223.11.69
- 1.24.16.108
- 1.24.16.110
- 1.24.16.111
- 1.24.16.113
- 1.24.16.124
- 1.24.16.128
- 1.24.16.130
- 1.24.16.136

## News (last ~36h, across outlets)
### The Hacker News
- [Poland’s PM Says NSO Group Had Full Access to Data Gathered Through Pegasus Spyware](https://thehackernews.com/2026/12/polands-pm-says-nso-group-had-full.html)
- [Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html)
- [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html)
- [Apache Warns of Critical 9.8-Rated Submarine Vulnerability With No Patch Planned](https://thehackernews.com/2026/12/apache-warns-of-critical-98-rated.html)

### BleepingComputer
- [TeamViewer urges customers to patch max severity RCE chain](https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/)
- [NRG Energy discloses data breach exposing customer information](https://www.bleepingcomputer.com/news/security/nrg-energy-discloses-data-breach-exposing-customer-information/)
- [CISA warns of actively exploited Microsoft Azure vulnerability](https://www.bleepingcomputer.com/news/security/cisa-warns-of-actively-exploited-microsoft-azure-vulnerability/)
- [Microsoft warns of Exchange Server zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/microsoft-warns-of-exchange-server-zero-day-exploited-in-attacks/)
- [ArtexPot honeypot exploits ARTEX AI flaws to hack back attackers](https://www.bleepingcomputer.com/news/security/artexpot-honeypot-exploits-artex-ai-flaws-to-hack-back-attackers/)
- [Liberty Mutual investigates data breach after hackers email customers](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)
- [Principal Financial Group hit by cyberattack, takes systems offline](https://www.bleepingcomputer.com/news/security/principal-financial-group-cyberattack-forces-systems-offline/)
- [FBI urges automated defenses against AI-powered cyberattacks](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/)
- [Monash IVF data breach exposes fertility, patient data](https://www.bleepingcomputer.com/news/security/monash-ivf-data-breach-exposes-fertility-patient-data/)

### Krebs on Security
_No new items / feed unavailable this run._

### Dark Reading
_No new items / feed unavailable this run._

### SecurityWeek
- [US Power Giant NRG Reveals Customer Data Theft](https://www.securityweek.com/us-power-giant-nrg-reveals-customer-data-theft/)
- [Mixpanel Resets Credentials in Response to Cyberattack](https://www.securityweek.com/mixpanel-resets-credentials-in-response-to-cyberattack/)
- [CISA Adds Exploited Azure API Management Vulnerability to KEV](https://www.securityweek.com/cisa-adds-exploited-azure-api-management-vulnerability-to-kev/)
- [Critical PingIDM Vulnerabilities Exploited in Attacks](https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/)
- [OpenAI, Anthropic Confirm Cryptographic Flaws as Browsers Move Away From P-256](https://www.securityweek.com/openai-anthropic-confirm-cryptographic-flaws-as-browsers-move-away-from-p-256/)
- [Microsoft Warns of Exploited Exchange Zero-Day](https://www.securityweek.com/microsoft-warns-of-exploited-exchange-zero-day/)

### The Record
_No new items / feed unavailable this run._

### Infosecurity Magazine
- [Reddit Withdraws Appeal Over £14.5m Data Privacy Fine](https://www.infosecurity-magazine.com/news/reddit-withdraws-appeal-145m-data/)
- [Microsoft Urges Exchange Server Vulnerability Mitigation Amid Exploitation Evidence](https://www.infosecurity-magazine.com/news/microsoft-exchange-server/)
- [MI6 Boss Warns of “Complex Cyber Disruption Ahead”](https://www.infosecurity-magazine.com/news/mi6-boss-warns-complex-cyber/)

### CyberScoop
- [The FBI wants machine-speed defense. Can you trust the machine?](https://cyberscoop.com/ai-cyber-defense-machine-speed-trust-fbi-countershift/)
- [OpenAI, Anthropic say their nonpublic cryptography research presents no ‘immediate threat to the public’](https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/)

### Cisco Talos
_No new items / feed unavailable this run._

### Unit 42 (Palo Alto)
_No new items / feed unavailable this run._

### Microsoft Security Blog
_No new items / feed unavailable this run._

### Google Cloud Threat Intel
_No new items / feed unavailable this run._

### SANS Internet Storm Center
- [ISC Stormcast For Monday, December 7th, 2026 https://isc.sans.edu/podcastdetail/10206, (Mon, Dec 7th)](https://isc.sans.edu/diary/rss/33580)
- [Wireshark 5.0.0 Released, (Sun, Dec 6th)](https://isc.sans.edu/diary/rss/33578)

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
_No new items / feed unavailable this run._

## Fetch issues this run
- https://urlhaus.abuse.ch/downloads/csv_recent/ -> 410 Client Error: Gone for url: https://urlhaus.abuse.ch/downloads/csv_recent/
- https://threatfox.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://threatfox.abuse.ch/export/csv/recent/
- https://bazaar.abuse.ch/export/csv/recent/ -> 410 Client Error: Gone for url: https://bazaar.abuse.ch/export/csv/recent/
- https://sslbl.abuse.ch/blacklist/sslblacklist.csv -> HTTPSConnectionPool(host='sslbl.abuse.ch', port=443): Read timed out. (read timeout=25)

---
Sources: CISA KEV · NVD · GitHub Security Advisories · abuse.ch (URLhaus/ThreatFox/MalwareBazaar/Feodo Tracker/SSL Blacklist) · IPsum · Spamhaus DROP · blocklist.de · CINS Army · OpenPhish · PhishStats · ransomware.live · The Hacker News, BleepingComputer, Krebs on Security, Dark Reading, SecurityWeek, The Record, Infosecurity Magazine, CyberScoop, Cisco Talos, Unit 42 (Palo Alto), Microsoft Security Blog, Google Cloud Threat Intel, SANS Internet Storm Center, Securelist (Kaspersky), CrowdStrike Blog, FortiGuard Threat Signal