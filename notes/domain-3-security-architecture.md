# Domain 3: Security Architecture (19%)

Where systems are built and hosted, how the infrastructure around them is laid out, how data is protected, and how everything recovers. Expect two-requirement scenarios: the right answer meets both the security constraint and the business constraint (cost, no new hardware, a recovery target), while each wrong option meets only one.

## 3.1 Compare and contrast security implications of different architecture models

- No model is secure by itself. Each moves control, responsibility, cost and attack surface somewhere else.

| Deployment | Who shares the hardware                 | Main implication                                                 |
| ---------- | --------------------------------------- | ---------------------------------------------------------------- |
| Public     | Any paying customer                     | Tenant isolation is the provider's; you can't inspect hardware   |
| Private    | One organization (hosted or self-run)   | More control, more cost; self-run means you patch the hypervisor |
| Community  | A closed group with shared requirements | Shared cost, still shared hardware                               |
| Hybrid     | A connected mix, often with on-prem     | The interconnection is a new entry point to secure               |

- **Private is about tenancy, not location.** Separate cloud accounts and VNets are still multitenant; dedicated hosts and colocation leave a third party with the hardware or the room. "No hardware shared with any other organization" → private or on-premises only.

| Layer                          | On-prem | IaaS     | PaaS     | SaaS     | Serverless      |
| ------------------------------ | ------- | -------- | -------- | -------- | --------------- |
| Facility, hardware, hypervisor | You     | Provider | Provider | Provider | Provider        |
| Guest OS                       | You     | You      | Provider | Provider | Provider        |
| Runtime, middleware            | You     | You      | Provider | Provider | Provider        |
| Application code               | You     | You      | You      | Provider | You (functions) |
| Data, users, access, MFA       | You     | You      | You      | You      | You             |

- You always keep data, identities and access. A SaaS account takeover through weak customer-side authentication is the customer's failure.
- **Serverless:** no hosts to patch; the function's permissions set the blast radius of a code flaw. Give each function its own least-privilege identity.
- **Multicloud** survives a provider-wide failure (multiple regions of one provider don't) and reduces lock-in, at the cost of several identity, logging and policy sets that drift apart.
- **Infrastructure as Code:** consistent, reviewable, fast to rebuild. A template flaw is copied everywhere.
  - Template scanning catches insecure settings before deployment. Drift detection catches live changes, but not flaws in the template itself.
  - Launch scaled-out instances from a hardened image.
- **On-premises:** full control, full responsibility (physical security, power, every patch), CapEx sized for peak.
- **Air-gapped:** no network path at all. Removable media becomes the attack path; patching is slow. Any link, even a one-way data diode, ends the air gap. Vet media at a controlled transfer station.
- **OT:** safety and availability first; long-lived, fragile controllers; no agents. Segment unpatchable devices and use passive monitoring, not active scans.
- **Microservices:** fault isolation and independent deployment, but many more APIs. Authenticate every service-to-service call (mutual TLS, scoped tokens).
- **Logical segmentation** (VLANs, ACLs, SDN, microsegmentation) is cheap and flexible, but one misconfigured switch can bridge segments. **Physical** removes the shared device; it can still have controlled gateways, unlike an air gap.
- **Technical considerations:**
  - Availability = uptime share. Resilience = keeps working through a failure. Ease of recovery = how quickly it is restored afterwards.
  - Proprietary gives an accountable vendor contract; open source gives auditable code and no lock-in, but community help carries no obligation.
  - Usability: controls that are too hard get bypassed.
  - Compute and power: constrained devices collect lightly and analyze elsewhere.
- **Business considerations:**
  - Data sovereignty = the laws of where data is stored. Encrypting a copy doesn't change where it sits.
  - Classification decides which models may hold each data set.
  - Cost: CapEx vs OpEx. A leaked key can run up a cloud bill; launch quotas and budget alerts bound it, rotation and invoice review don't.
  - Ownership: provider infrastructure is influenced through contracts and audit reports, not inspection.

📖 Full lesson: [CompTIA Security+ SY0-801 Security Architecture Models: Cloud, On-Premises, OT and Segmentation](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-architecture-models/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 3.2 Given a scenario, manage the security architecture to best protect the infrastructure

- **Device placement:** only inline devices (firewall, IPS, WAF, proxy, content filter) can block. An IDS on a SPAN port or tap sees copies and can only alert; an IPS on a SPAN port is effectively an IDS.
  - A sensor sees only its own segments. East-west traffic inside one VLAN never crosses a perimeter link. If a detection works in one place and not another, suspect placement first.
- **Security zones:** screened subnet (formerly DMZ) for internet-facing services; internal; management; dedicated device zone (IoT, printers, OT); guest.
  - Keep back-end databases out of the screened subnet, and scope each inter-zone rule to exact source, destination and port. Getting only one right still leaves a path.
- **Attack surface reduction** removes exposure: unbind unused management interfaces, consolidate gateways, replace standing vendor access with on-request access. MFA, patches, IPS signatures and nonstandard ports leave the service reachable.
- **Diversity** = layers that share no common component (beware two brands embedding one engine). Defense in depth counts layers; diversity asks whether they fail together.
- **Zero Trust architecture**, per request from any network:

| Check                          | Catches                                      |
| ------------------------------ | -------------------------------------------- |
| User authentication            | Stolen password, even from inside the office |
| Device health (posture)        | Enrolled laptop with protection disabled     |
| Device inventory (certificate) | Valid credentials from a personal device     |
| Application access control     | User reaching other apps on the same subnet  |

- Lost laptop → revoke that device's enrollment and certificate, not the user. Noncompliant device → deny sensitive apps but allow remediation services. ZTNA brokers one application; a VPN joins the network.
- MFA only off the corporate range still trusts the network. Stronger sign-in doesn't stop token replay; continuous evaluation and token revocation do.
- **VPNs:** remote access (client or clientless TLS portal) vs site-to-site (gateway to gateway). Reach RDP through a VPN, RD gateway or jump server.
  - **Full tunnel** sends everything through company inspection. **Split tunnel** saves capacity but bypasses it; only send trusted, self-protecting external traffic direct.

|     | Transport mode                     | Tunnel mode                                       |
| --- | ---------------------------------- | ------------------------------------------------- |
| ESP | Payload encrypted, headers visible | Whole packet encrypted, internal addresses hidden |
| AH  | Integrity only, payload readable   | Integrity only, nothing encrypted                 |

- IKE negotiates keys and carries no data. GRE carries multicast and routing traffic but encrypts nothing; use GRE inside IPsec ESP. L2TP is normally paired with IPsec.
- **Least-privilege remote access** has scope (only the systems needed) and time (expires with the task). Contractor accounts should auto-expire. Role-based VPN policies tied to directory groups narrow access without new hardware.
- **E2EE messaging:** only endpoints can read. Server-side archiving, DLP and proxy inspection stop working; move them to managed endpoints.

| Protocol | Security                | Connections                            |
| -------- | ----------------------- | -------------------------------------- |
| FTP      | None                    | Control plus separate data connections |
| TFTP     | None, no authentication | UDP                                    |
| FTPS     | FTP plus TLS            | Control plus data (port range)         |
| SFTP     | SSH subsystem           | One SSH connection                     |

- **Trap:** SFTP is not FTP over anything. An FTP-only client needs FTPS; a single-port firewall rule fits SFTP.
- **Out-of-band management** is the only option that both isolates management from users and works when production is down.
- **SSE** = cloud-delivered SWG + CASB + ZTNA (often FWaaS and DLP). **SASE** = SSE + SD-WAN. Already running SD-WAN → add SSE.
- **gMSA:** AD-generated, auto-rotated password (default every 30 days) shared by a defined group of hosts; no admin knows it. **sMSA** is limited to one computer.
- **Separate admin accounts:** daily work in a standard account; privileged account only for admin tasks, with delegated, scoped rights.
- **Privilege creep:** prevent by removing prior-role access at every transfer and granting through role groups; detect with periodic access recertification.

| Failure mode     | On failure                | Fits                           |
| ---------------- | ------------------------- | ------------------------------ |
| Fail-open        | Traffic flows uninspected | Availability-first systems     |
| Fail-closed      | Traffic stops             | Regulated or sensitive traffic |
| Fail-safe lock   | Releases on power loss    | Evacuation routes              |
| Fail-secure lock | Stays locked              | Server rooms, vaults           |

- Choose per system. Taking a device out of line is not a failure mode.

📖 Full lesson: [CompTIA Security+ SY0-801 Securing Infrastructure: Zones, Zero Trust, VPNs and Failure Modes](https://www.savemycert.com/revision/comptia-security-plus/security-plus-securing-infrastructure-zero-trust/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 3.3 Summarize concepts and strategies used to protect data

- **Structured** data has fixed fields (column encryption and masking work). **Unstructured** (documents, recordings, images) needs file encryption, DLP and labels. Semi-structured (JSON, XML, logs) has keys but no fixed schema.

| State      | Controls                                | Doesn't cover                        |
| ---------- | --------------------------------------- | ------------------------------------ |
| At rest    | Disk, volume, file, column encryption   | The copy on the network or in memory |
| In transit | TLS, IPsec, SSH, SFTP                   | The copy landing on disk             |
| In use     | Secure enclaves, confidential computing | —                                    |

- Full-disk encryption is transparent while running; it isn't an access control.
- **Government classification:** confidential (damage) < secret (serious damage) < top secret (exceptionally grave damage).
- **Commercial:** public, sensitive (commonly PII, PHI, IP), confidential, restricted. Organizations rank their own tiers. **Critical** is about availability and integrity: public data can be critical.

| Method       | Reversible?                                                | Use when                                                       |
| ------------ | ---------------------------------------------------------- | -------------------------------------------------------------- |
| Hashing      | No                                                         | You only ever verify                                           |
| Encryption   | Yes, with the key                                          | Data must be restored or read later                            |
| Tokenization | Only via the vault                                         | Systems must reference without holding (shrinks PCI DSS scope) |
| Masking      | Dynamic: original still stored; static: gone from the copy | Partial visibility, realistic test data                        |

- **Anonymization** is irreversible and outside GDPR. **Pseudonymization** keeps a way back somewhere, so it is still personal data, and records stay linkable.
- **Filtering** leaves fields or records out. **Data transpose** rearranges values (weak, the pattern is the secret). **Obfuscation** makes content hard to read while still usable, without a key.

| Role                     | Does                                                                                                |
| ------------------------ | --------------------------------------------------------------------------------------------------- |
| Owner                    | Accountable; decides classification and access                                                      |
| Custodian                | Implements controls (permissions, backups, encryption)                                              |
| Steward                  | Data quality, definitions, consistent labeling                                                      |
| Operator                 | Works with the data day to day within granted access                                                |
| Controller               | Decides why and how personal data is processed                                                      |
| Processor / subprocessor | Processes on the controller's behalf; subprocessors need controller authorization (GDPR Art. 28(2)) |

- **Endpoints:** FDE covers a lost powered-off device; copies to USB or personal cloud need endpoint DLP or file-level encryption / rights management.
- **Marking** is visible to people; **labeling** is metadata for tools. A label protects only the copy that carries it.
- **Geofencing** = where the requesting device is. **Data location** = the jurisdiction where data is stored. **Data placement** = which systems may hold it.
- **Life cycle:** creation → management → distribution → retention → disposal. Uncontrolled sharing at distribution defeats careful disposal later.
- **Legal hold** suspends every disposal process for relevant data (purge jobs, re-imaging, backup rotation) from when litigation is reasonably anticipated or the hold is issued.
- **Compliance categories:** health (HIPAA), personal (GDPR), financial (PCI DSS), child/minor (COPPA, under 13), intellectual property, legal (privilege, preservation). Pick the most specific category driving the obligation.
- PCI DSS is a standard enforced by card brands through contracts, not a law.

📖 Full lesson: [CompTIA Security+ SY0-801 Data Protection: States, Classifications, Methods and Roles](https://www.savemycert.com/revision/comptia-security-plus/security-plus-data-protection-concepts/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 3.4 Explain the importance of resilience and recovery in security architecture

| Metric | Measures                              | Source                 |
| ------ | ------------------------------------- | ---------------------- |
| RTO    | Maximum acceptable downtime           | Business target (BIA)  |
| RPO    | Maximum acceptable data loss, as time | Business target        |
| MTTR   | Average time to repair                | Measured               |
| MTBF   | Average time between failures         | Measured or data sheet |

- RPO sets backup or replication frequency. RTO sets how ready the recovery environment must be. If MTTR exceeds RTO, add a standby. MTBF is "how often", MTTR is "how long".

| Site | In place                             | Recovery      | Cost     |
| ---- | ------------------------------------ | ------------- | -------- |
| Hot  | Running systems, near-real-time data | Minutes       | Highest  |
| Warm | Hardware, connectivity, software     | Hours to days | Moderate |
| Cold | Space, power, cooling                | Days to weeks | Lowest   |

- Pick the cheapest site that meets the RTO. **Environmental:** the recovery site must not share the primary's flood zone, fault, storm path or power grid.
- **Platform diversity** (vendor, hardware, virtualization) stops one flaw hitting every redundant copy. **Multicloud** survives a provider-wide failure; multiple regions don't.
- **High availability** removes single points of failure. Walk every tier: any tier with one component and no standby is a SPOF.
  - Load balancing spreads requests; health checks make it a resilience control.
  - Clustering moves a failed node's service and virtual IP to a standby (heartbeat).
  - Autoscaling changes the number of instances.

| Power control   | Covers                                   | Doesn't cover       |
| --------------- | ---------------------------------------- | ------------------- |
| UPS             | Seconds to minutes, bridges to generator | Long outages        |
| Generator       | Hours to days                            | The first seconds   |
| Redundant PSU   | A failed PSU inside a device             | Building power loss |
| Surge protector | Voltage spikes                           | Any outage          |

| RAID | Survives                       | Capacity cost |
| ---- | ------------------------------ | ------------- |
| 0    | Nothing                        | None          |
| 1    | Either disk                    | Half          |
| 5    | Any one disk (3+ disks)        | One disk      |
| 6    | Any two disks (4+ disks)       | Two disks     |
| 10   | Two only if in different pairs | Half          |

- **RAID and replication are not backups:** they copy deletions, corruption and ransomware instantly.
- **Backups:**
  - Full = everything. Incremental = since the last backup (restore needs full plus every incremental). Differential = since the last full (restore needs full plus latest differential). Snapshots often live on the same platform; copy them elsewhere.
  - Scope decides what can be rebuilt (include system images and config); frequency decides RPO.
  - Retention must outlast attacker dwell time.
  - Immutable (WORM) in compliance/locked mode: not even root can delete. Governance mode can be overridden.
  - Only a timed full restore proves the RTO.
- **Tests:** failover moves production (needs a window, proves the switchover); parallel processing runs the real workload alongside production; simulation rehearses people with a scripted scenario.
- **DR** restores IT systems; **BC** keeps the business running (paper charts); BIA sets RTO/RPO first. **Capacity planning** covers people as well as technology: cross-train, document, arrange contractors.

📖 Full lesson: [CompTIA Security+ SY0-801 Resilience and Recovery: Sites, Backups, Redundancy and RTO/RPO](https://www.savemycert.com/revision/comptia-security-plus/security-plus-resilience-and-disaster-recovery/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

[← Back to the study guide](../README.md)
