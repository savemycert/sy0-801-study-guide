# Domain 4: Security Operations (27%)

The heaviest domain and the most scenario-driven. Questions describe an environment, a constraint (can't change the device, can't decrypt, users are off-network, must stay automatic) and ask which control, scan, log source, account type or response step fits. Each wrong option usually satisfies half the scenario. Read every constraint before choosing.

## 4.1 Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment

- **Can you change the vulnerable system?** Yes → harden it to a secure baseline (CIS Benchmarks, STIGs: change defaults, remove unused services, close ports, patch, enable logging). No → segment it and write an ACL permitting only the peers it needs. An IDS on the segment only alerts.
- **Sandboxing** runs a sample in an instrumented, isolated environment and reports behaviour. Gateways use it to catch never-seen malware that has no signature and may pass SPF/DKIM/DMARC from a compromised legitimate account.

| Decoy          | It is                            | Catches                                |
| -------------- | -------------------------------- | -------------------------------------- |
| Honeypot       | Fake system                      | Scanning and attacks on hosts          |
| Honeynet       | Network of honeypots             | Lateral movement between decoys        |
| Honeyfile      | Decoy file on a real share       | Someone browsing shares and opening it |
| Honeytoken     | Fake data value or credential    | Use of planted data or credentials     |
| Canary account | Decoy user in the real directory | Password spraying, account enumeration |

- **Allow list** = default deny, stops unknown malware, suits fixed-purpose systems (kiosks, POS). **Block list** = default allow, stops known-bad, keeps flexibility. Neither controls which websites an allowed browser visits.
- **MDM:** PIN, encryption, app control, OS minimums, remote locate/lock/wipe; containers for BYOD.
- **Group Policy** configures domain-joined Windows only.
- **SELinux** is mandatory access control by labels. Enforcing blocks and logs; permissive only logs (AVC denials); disabled does neither. `setenforce` switches enforcing/permissive until reboot; `getenforce` shows the mode.

| Type      | Placement        | Blocks?  | Note                                          |
| --------- | ---------------- | -------- | --------------------------------------------- |
| NIDS      | Tap or SPAN copy | No       | Can't disrupt production; blind to encryption |
| NIPS      | Inline           | Yes      | Failure or false positive can drop traffic    |
| HIDS/HIPS | Host agent       | HIPS yes | Sees traffic after decryption                 |
| WIDS/WIPS | Wireless sensors | WIPS yes | Only option for rogue access points           |

- **Firewall rules:** top-down, first match wins, implicit deny. Specific permit above the broad deny. Source = whoever opens the connection.
- **Layer 4** decides on IPs, ports and state. **Layer 7** sees the application and content, so it can block SSH tunnelled over 443 or SQL injection inside HTTPS. NGFWs combine both.
- **WAF** protects inbound web applications, not outbound browsing. **Rate limiting** slows guessing without locking real users out. **UTM** is one box with many engines: simple for small sites, but a single point of failure.
- **Content filtering:** a central proxy only sees traffic sent through it; roaming devices need agent-based filtering. **Endpoint DLP** sees USB copies and off-network uploads; network DLP sees only its egress point.

|          | Antivirus       | EDR                                    | XDR                                           |
| -------- | --------------- | -------------------------------------- | --------------------------------------------- |
| Scope    | Files           | One endpoint's full behaviour timeline | Endpoint + email + identity + network + cloud |
| Response | Quarantine file | Kill process, isolate host, roll back  | Coordinated across layers                     |

- **NAC:** captive portal (a person accepts terms), 802.1X (supplicant → authenticator → RADIUS via EAP), posture check (patches, AV, encryption). Identity plus health → 802.1X with posture. Posture agents can be persistent, dissolvable or agentless.
- **Secrets scanning:** revoke or rotate first, review usage logs, then purge history and enable push protection.
- **Input validation** must happen on the server. **Cookies:** Secure (HTTPS only), HttpOnly (no script access), SameSite (CSRF). **SAST** reads source without running it. **Code signing** proves publisher and integrity, not safety.

| Email | Publishes in DNS                                           | Checks                                                 |
| ----- | ---------------------------------------------------------- | ------------------------------------------------------ |
| SPF   | Authorized sending hosts (`-all`, `~all`)                  | Connecting server vs envelope sender                   |
| DKIM  | Public key under a selector                                | Signature by the `d=` domain                           |
| DMARC | Policy (`none`/`quarantine`/`reject`) and report addresses | SPF or DKIM passes **and aligns** with the From domain |
| BIMI  | Logo location                                              | Shows logo only under enforced DMARC                   |

- **Third-party sender failing DMARC:** have it DKIM-sign with your domain. Adding it to SPF doesn't align; relaxing the policy only changes what happens to failures.
- All four prove the sending infrastructure, not that content is safe.

📖 Full lesson: [CompTIA Security+ SY0-801 Mitigating Controls: Firewalls, IDS/IPS, EDR, NAC and Email Security](https://www.savemycert.com/revision/comptia-security-plus/security-plus-mitigating-controls-techniques/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 4.2 Explain the security implications of proper hardware, software, and data asset management

- You can't protect what you don't know you have. Track hardware, software (versions, subscriptions, SaaS) and data.

| Stage                     | Question                                | If skipped                                               |
| ------------------------- | --------------------------------------- | -------------------------------------------------------- |
| Planning/scoping          | What's in scope, what must it support?  | Whole classes (SaaS, data) never inventoried             |
| Acquisition/procurement   | Right product, trustworthy source?      | Counterfeit hardware, shadow IT                          |
| Assignment/accounting     | Who owns and who holds it?              | No one approves patch downtime; lost devices untraceable |
| Monitoring/asset tracking | Does the record match reality?          | Unmanaged hosts, missing assets                          |
| Disposal/decommissioning  | Retired without leaving data or access? | Recoverable media, orphaned rules and accounts           |

- **Planning vs procurement:** planning sets requirements (supported update period, MFA, logging, crypto-erase capable drives); procurement checks specific products against them before the contract.
- Buy through authorized suppliers; post-delivery hardening can't fix tampered hardware. Contractual firmware-update commitments beat point-in-time reports.
- **Shadow IT** is fixed at the root by routing every purchase through procurement; detection only finds it later.
- **Assignment:** owner (accountable, makes decisions) vs holder (has it now). Reassignment = sanitize, reimage, update the record at handover.
- **Monitoring:** reconcile automated discovery with the inventory. Live host with no record → unmanaged. Record with no host → possibly lost or stolen.
  - RFID is read automatically at gates; barcodes need someone to scan.
  - Track cloud instances from provider API events, not periodic scans.
  - Record versions so "do we run the affected release?" can be answered.
- **Software:** discover installs (not purchases), versions, end-of-support (no more patches ever) and license renewal dates.

| Media     | Reuse                            | No reuse                        | Doesn't work                                  |
| --------- | -------------------------------- | ------------------------------- | --------------------------------------------- |
| HDD       | Overwrite                        | Degauss, shred, pulverize       | Overwriting a dead drive                      |
| SSD       | Secure erase, crypto erase (SED) | Shred or disintegrate           | Degaussing; host overwrites                   |
| USB flash | Device erase                     | Shred                           | Degaussing; a drill hole that misses the chip |
| Cloud     | —                                | Crypto-shredding (destroy keys) | Deleting visible copies                       |

- NIST SP 800-88 categories: clear, purge, destroy.
- **Certificate of destruction** should list drive serial numbers (not host tags), reconciled against your own chain-of-custody records. Trace any gap before escalating it as an incident.
- **Decommissioning order:** archive retained data first → sanitize/destroy → remove DNS records and firewall rules → disable service and computer accounts, revoke certificates → update inventory and reclaim licenses.

📖 Full lesson: [CompTIA Security+ SY0-801 Asset Management Life Cycle: Procurement, Tracking and Secure Disposal](https://www.savemycert.com/revision/comptia-security-plus/security-plus-asset-management-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 4.3 Given a scenario, perform tasks associated with vulnerability management

- **Cycle:** identify → prioritize → remediate → verify → report. Track findings by asset and owner; close only after verification.

| Choice      | Option           | Shows                                            |
| ----------- | ---------------- | ------------------------------------------------ |
| Credentials | Credentialed     | Patch levels, local settings, installed packages |
| Credentials | Non-credentialed | Only what's exposed: ports, banners              |
| Position    | Internal         | What an insider or compromised laptop can reach  |
| Position    | External         | The public attack surface                        |
| Checks      | Intrusive        | Confirms by exploiting or stressing              |
| Checks      | Non-intrusive    | Detection only, for fragile devices              |

- An unauthenticated insider = non-credentialed internal scan. Fragile devices crashing = switch to non-intrusive checks, never drop them. A port scan is not a vulnerability scan.
- **False positives:** distributions backport fixes and keep the old version string. Confirm with a credentialed check of the package changelog, then document the false positive.
- **IPAM** shows which addresses are actually in use. Feed scan targets from it; bring unknown hosts into scope first; track findings by asset, not IP.
- **CSPM** checks cloud control-plane settings (public buckets, logging off, broad IAM) that host scans can't see. Fix IaC findings in the template or they come back.
- **Source code review** finds business-logic and authorization flaws (missing ownership checks, skippable steps) that pattern-based tools can't infer.
- **Prioritize by context:** asset criticality, exposure, compensating controls. A medium on an internet-facing payment server can outrank a critical on an isolated lab box.
- **Penetration test reports:** demonstrated exploitation beats scanner confidence; an attack chain of mediums outranks an isolated critical. Break one link quickly.
- **Remediation options:** patch, configuration change, disable the unused feature, upgrade or replace, compensating controls, or an approved exception.
- **Unpatchable:** isolate in an internal segment with only needed flows (source = client, destination = protected host, one port, then deny all).
- **Exceptions:** approved by the accountable risk owner, time-limited, record controls and plan, finding stays open. Renewal is a fresh decision.
- **Verify** with a rescan, retest, next CSPM check or review of the fix. Installed isn't running: kernels need a reboot.
- **Reports:** owners get per-owner fix lists; managers get trends (MTTR = mean time to remediate here, though the acronym list expands it as mean time to repair); executives get a short risk summary.

| Mechanism  | Who tests                | Paid?                               |
| ---------- | ------------------------ | ----------------------------------- |
| Bug bounty | Open pool of researchers | Per valid finding                   |
| VDP        | Anyone                   | No (maybe recognition), safe harbor |
| Pen test   | Contracted team          | Contract fee                        |

- Bounty scope must exclude anything you can't authorize (third-party hosted). Publish `/.well-known/security.txt` (RFC 9116: Contact and Expires required).
- **Responsible (coordinated) disclosure:** report privately to the vendor first; if it stops responding past the deadline, escalate to CERT/CC or a national CSIRT.

📖 Full lesson: [CompTIA Security+ SY0-801 Vulnerability Management: Scanning, Prioritization, Remediation and Disclosure](https://www.savemycert.com/revision/comptia-security-plus/security-plus-vulnerability-management/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 4.4 Explain security alerting and monitoring concepts and tools

- **Pipeline:** generate → transport → collect and analyze → notify and act → present and keep.
- **Systems** monitoring = hosts; **application** = software and transactions; **infrastructure** = network and shared services. Locate the problem where the symptom is measured.
- **Log aggregation** needs parsers (missing parser → events present but fields blank), NTP-synced clocks (drift → events out of order) and reliable transport and retention.
- **SIEM** correlates events from several sources on a shared field within a time window. Forward AV, EDR and DLP events to the SIEM queue the SOC actually watches.
- **Alert tuning:** exclude the exact known-good pattern (one scanner, one rule, its scan window). Excluding a general-purpose host creates a blind spot; loosening the rule for everyone creates false negatives.
- **Archiving:** move aged logs (the records, not summaries) to cheaper storage; prove integrity with WORM storage plus hashes recorded at archiving.
- **Dashboard** = live status. **Report** = periodic summary. **Automated alert** = one event needing action now. **NMS** = device discovery, topology, health via SNMP.
- **Benchmarks** (CIS) are external configuration yardsticks; your own template only shows drift from itself.
- **Agents** keep reporting off-network; **agentless** installs nothing but sees only reachable devices. Credentialed vs non-credentialed is a separate choice.
- **Vulnerability scan results** enrich alerts: an exploit only matters if the target has the flaw.
- **Orchestration (SOAR)** runs playbooks across separate tools through APIs. The SIEM detects; SOAR acts.

| Source         | Answers                            | Can't answer               |
| -------------- | ---------------------------------- | -------------------------- |
| SNMP counters  | How much crossed the interface     | Who sent it                |
| NetFlow/IPFIX  | Who talked to whom, how much, when | What was inside            |
| Packet capture | Exactly what was sent              | — (heavy, short retention) |

- A switch only forwards unicast to the destination port, so an analyzer needs **port mirroring (SPAN)** or a TAP. Out-of-band sensors can't disrupt traffic or block.
- **SNMP:** polling UDP 161 (manager → agent), traps UDP 162 (agent → manager). v1/v2c use cleartext community strings; only SNMPv3 at authPriv encrypts.
- **syslog severities:** 0 Emergency, 1 Alert, 2 Critical, 3 Error, 4 Warning, 5 Notice, 6 Informational, 7 Debug. "Warning or worse" = 0–4.
- **syslog transport:** UDP 514 (cleartext, lossy); TCP (reliable, cleartext); TLS on TCP 6514 (encrypted and reliable).
- **SCAP** (NIST): XCCDF checklists, OVAL checks, CVE/CCE/CPE names, CVSS scores. Any SCAP-validated scanner runs the same content.

📖 Full lesson: [Security+ SY0-801 Security Monitoring and Alerting: SIEM, Logs, NetFlow, SNMP and SCAP](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-monitoring-and-alerting/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 4.5 Given a scenario, apply concepts related to identity and access management

- **Joiners, movers, leavers.** Movers must lose old access. A leaver whose credentials still work is a lifecycle failure. Disabling the directory account doesn't revoke app-local accounts or API tokens; use SCIM or revoke in each app.
- **Privilege creep** = legitimate rights never removed (toxic combinations break separation of duties). **Privilege escalation** = rights never granted. **Orphaned account** = no current owner.
- **Identity proofing** verifies the person before issuing or resetting credentials. Live photo-ID checks are strong; knowledge-based questions are weak. Help-desk MFA resets need re-proofing.

| Protocol  | Does                       | Recognize it by                                            |
| --------- | -------------------------- | ---------------------------------------------------------- |
| SAML      | Browser SSO and federation | Redirect to IdP, signed XML assertion                      |
| OAuth 2.0 | Delegated authorization    | Consent screen, scoped access token                        |
| OIDC      | Identity layer on OAuth    | Signed ID token (JWT) naming user and audience             |
| LDAP      | Directory query and bind   | Direct bind, no redirect; LDAPS TCP 636 or StartTLS on 389 |

- **Federation:** each organization's IdP trusts the other's; if you are creating accounts for partner staff, it isn't federation. Kerberos (tickets in a realm) and RADIUS (network access) are distractors.
- **Accounts:**
  - User accounts never hold admin rights; admins get a separate privileged account.
  - Global privileged (domain, tenant) vs local (one system). One shared local admin password across an image acts as a global credential; use Windows LAPS.
  - Service accounts: non-interactive, least privilege, system-rotated secrets (gMSA, managed identities).
  - Third-party: named, sponsored, scoped, with an expiration date set at creation.
  - Emergency (break-glass): independent of whatever failed (cloud-only, not federated), strong credentials, alert on every use.
- **MFA** = two different categories (know, have, are). Two secrets is still single-factor.
  - HOTP: counter, valid until used. TOTP: time-based, new code every interval (commonly 30 seconds).
  - SMS is weakest (SIM swap). Biometrics can't be reissued. Backup codes are single-use and offline.
  - Only origin-bound FIDO2/WebAuthn keys and passkeys resist real-time phishing proxies.

| Model         | Decided by                                               |
| ------------- | -------------------------------------------------------- |
| Role-based    | Job role                                                 |
| Rule-based    | Conditions applied to everyone (network, time, protocol) |
| Time-based    | A schedule                                               |
| Just-in-time  | A request, approved and expiring                         |
| Mandatory     | Labels vs clearances; owner can't override               |
| Discretionary | The resource owner                                       |

- Logical/technical policies are enforced by systems; administrative/business policies are processes people follow.
- **Access reviews** must check entitlements (not just employment) and be done by people who know the job.
- **Passkeys:** origin-bound key pairs; the server holds only public keys; the local PIN unlocks a key that never leaves the device.
- **Passwords (NIST SP 800-63B Rev. 4):** length first (at least 15 characters when single-factor, 8 with MFA, allow at least 64); no composition rules; no timed expiry, change on evidence of compromise; screen against breached passwords. History stops reuse on one system; minimum age stops cycling back. Password managers cover apps outside SSO.
- **Compromised credential monitoring** watches outside sources; **account auditing** checks your own accounts; a **password policy report** compares configured settings with the standard.

📖 Full lesson: [CompTIA Security+ SY0-801 Identity and Access Management: SSO, MFA, Access Control Models and Passkeys](https://www.savemycert.com/revision/comptia-security-plus/security-plus-identity-and-access-management/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 4.6 Given a scenario, apply automation and orchestration solutions to secure operations

- **Automation** = one task without a person. **Orchestration** = tasks chained across tools (SOAR playbooks). Integrations (APIs) make orchestration possible. Automation repeats good and bad logic at machine speed.
- **User provisioning** from an HR trigger. Classic failure: offboarding disables only the directory account while provisioning also created app-local accounts. Fix the offboarding automation itself.
- **Resource provisioning** (IaC) secures systems at creation. **Desired state management** continuously reverts drift, including legitimate manual changes; change the declaration, not the server. That is the outcome "enforcing baselines".
- **Anomaly detection** catches the unknown but raises false positives. Run it alert-only while it learns, then allow automatic response.
- **Ticket management:** create, enrich, route, escalate. Group related alerts into one ticket instead of discarding them.

| AI capability          | Does                                 | Key control or weakness                                 |
| ---------------------- | ------------------------------------ | ------------------------------------------------------- |
| Agentic                | Plans and acts on its own            | Least privilege; human approval for high-impact steps   |
| Chatbot                | Answers, doesn't act                 | Must query with the asking user's permissions           |
| Predictive analysis    | Forecasts                            | Informs decisions; doesn't detect or act                |
| AI-augmented baselines | Learns normal per entity, time-aware | Learns any compromise present during training as normal |

- **Guardrails** bound automation without making it manual: protected-asset allowlists, change-volume circuit breakers, scoped credentials, approval only for high-impact actions.
- **Automation logic** verifies each step's outcome and escalates failures. **Process engineering** fixes the process before automating it.
- **Complexity**, **cost**, **process risks** (single point of failure → redundancy; shared powerful credential → per-workflow credentials) and **deployment** (pilot, staged rollout, rollback).
- **Intended outcomes:** efficiency/time saving, enforcing baselines (config returns to approved state), continuous improvements, productivity, reduced downtime (service back after a failure), increased proactivity (acting before the problem exists).
- **CI/CD:** secret scanning, dependency scanning, SAST, IaC and image checks as gates that fail the build. A warning-only check protects nothing; tune a noisy gate rather than removing it.
- Swivel-chair copying between consoles means an integration is missing.

📖 Full lesson: [Security+ SY0-801 Automation and Orchestration: Use Cases, AI, Guardrails and CI/CD](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-automation-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 4.7 Summarize concepts associated with incident response activities

- **Order:** preparation → identification → containment → eradication → recovery → post-incident. Investigation runs alongside from identification onward; negotiation and notification run in parallel when they apply.
  - Contain before you eradicate. Eradicate before you recover.
- **Preparation:** train people before testing them. One owner per task: the incident commander settles conflicting priorities; the communications lead owns all media and public statements; legal advises; executives decide on ransom and downtime.
- **Policy** gives authority; **plan** sets scope, roles and phases; **playbook** gives ordered steps for one incident type.
- **Tabletop** = discussion, no systems, proves decisions and roles. **Simulation** = real tools, usually off production, proves hands-on skill.
- **Identification:** detection (your tools or users), external advisory (vendor, agency, ISAC), internal advisory (your own team's notice). **Threat hunting** is hypothesis-driven, searches for behaviours with no alert; missing known indicators is weak evidence of absence.
- **Order of volatility:** CPU registers and cache → RAM, processes, connections → temporary files and swap → disk → remote logs and backups. Powering off destroys memory-resident malware.
- **Write blocker** prevents change; **hash at acquisition** proves there was none. Work on an image.
- **Chain of custody** records every handler; a matching hash can't fill an undocumented custody gap.
- **Preservation:** Faraday bag (remote wipe), write blocker, tamper-evident bag, legal hold (from when litigation is reasonably expected). **E-discovery** identifies, preserves, collects, reviews and produces records for legal proceedings.
- **Containment:** isolate the host itself (EDR network isolation keeps it powered and covers every path). Contain when harm is ongoing; delaying to scope is a risk decision for the incident commander.
- **Negotiation:** an executive decision with legal counsel. Check sanctions (OFAC) before any payment. Backups defeat encryption, not data theft (double extortion). Payment changes no notification duty.
- **Eradication** removes malware, persistence, stolen credentials (reset and revoke) and the entry point. **Recovery** restores from before first compromise, fixes the entry point before reconnecting, then monitors.
- **Notification:** regulators (mandatory, on a legal clock from awareness), affected individuals, law enforcement (usually voluntary), ISACs (voluntary). GDPR: notify the supervisory authority without undue delay and, where feasible, within 72 hours of awareness; information can follow in phases.
- **Post-incident:** lessons learned (how the response went), root cause analysis (the underlying condition, not the trigger), post-incident report (the record).

📖 Full lesson: [Security+ SY0-801 Incident Response: Process, Forensics, Containment and Reporting](https://www.savemycert.com/revision/comptia-security-plus/security-plus-incident-response-process/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 4.8 Given a scenario, use data, artifacts and sources to support a security investigation

| Question                             | Log type                               |
| ------------------------------------ | -------------------------------------- |
| Did the account sign in, from where? | Authentication                         |
| Which records did it open?           | Logical access                         |
| How long, how much data?             | Accounting (RADIUS start/interim/stop) |
| Who changed a setting?               | Audit                                  |
| Which badge opened the door?         | Physical access                        |

- **Endpoint logs:** process creation with parent and command line, file and registry changes, USB connections, logons (a destination's logon events trace internal movement).
- **Web server logs** are written after TLS decryption, so they hold URLs and parameters an encrypted capture can't show. Behind a load balancer, the real client is in the LB's logs or `X-Forwarded-For`.
- **Device logs:** infrastructure events (faults, interface changes). **Network logs:** firewall, proxy, DNS queries (which hosts resolved a C2 domain), NAT. **DHCP leases** map IP to MAC and hostname. **Communication logs:** message traces, chat logs, call detail records.
- **Metadata:** document properties, EXIF, email headers (read Received lines bottom up; only trust lines from relays you can verify; the From display name proves nothing), file system times. Metadata can be edited; corroborate it.
- **NetFlow/IPFIX** (no payload, long retention) vs **packet capture** (payload, short retention, unreadable if encrypted). Neither sees traffic that bypasses its sensor.
- **Other sources:** archived scan results show past exposure; archived automated reports show past status; dashboards show now; surveillance footage shows who was physically present.

| Image          | Captures                                       | Use when                                       |
| -------------- | ---------------------------------------------- | ---------------------------------------------- |
| Memory dump    | Processes, fileless code, decrypted data, keys | Malware in memory; disk is encrypted           |
| Bit-level copy | Every sector, deleted files, unallocated space | Recovering deleted data (less certain on SSDs) |
| Snapshot       | VM or cloud volume (VM can include memory)     | No physical access; instance may be terminated |

- **Integrity:** hash at collection; forward logs off the host in real time to write-once storage. If local and forwarded copies disagree, trust the forwarded one.
- **Log parsing:** `grep` (filter; `-v` inverts, `-i` ignores case), regex to match by shape, `awk '{print $1}'` or `cut` to extract fields, `sort | uniq -c | sort -rn` to count and rank (`uniq` needs sorted input). Normalize every timestamp to one zone (usually UTC).
- **Attribution:** IP → device using the DHCP lease or NAT/PAT translation log at that exact time and port, then device → user using authentication logs.
- **Stakeholders:** HR for employee discipline, Legal for legal exposure and holds, Accounts for the payment trail (BEC, invoice fraud).

📖 Full lesson: [Security+ SY0-801 Investigation Data: Logs, Data Sources, System Images and Log Parsing](https://www.savemycert.com/revision/comptia-security-plus/security-plus-investigation-logs-and-data-sources/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

[← Back to the study guide](../README.md)
