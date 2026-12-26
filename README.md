# SY0-801 Study Guide: CompTIA Security+

A free, open study guide for the **CompTIA Security+ (SY0-801)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide) are a one-time paid upgrade.

> **Our CompTIA Security+ content follows SY0-801 (V8).** CompTIA launched SY0-801 on 17 November 2026. The English SY0-701 exam stays available until 11 June 2027, so check which version your booking is for. Source: [CompTIA Security+ V8 exam page](https://www.comptia.org/en-us/certifications/security/v8/).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: General Security Concepts](#domain-1-general-security-concepts)
  - [Domain 2: Threats, Vulnerabilities, and Attacks](#domain-2-threats-vulnerabilities-and-attacks)
  - [Domain 3: Security Architecture](#domain-3-security-architecture)
  - [Domain 4: Security Operations](#domain-4-security-operations)
  - [Domain 5: Security Program Management and Oversight](#domain-5-security-program-management-and-oversight)
- [How to study for SY0-801](#how-to-study-for-sy0-801)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | SY0-801 |
| Level | Associate |
| Questions | Up to 90 |
| Time limit | 90 min |
| Passing score | 750 / 900 |
| Format | Multiple choice & performance-based |
| Valid for | 3 years |

Exam details change. Always confirm them in the official [CompTIA Security+ (V8) exam details and objectives](https://www.comptia.org/en-us/certifications/security/v8/) from CompTIA.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [General Security Concepts](#domain-1-general-security-concepts) | 16% | 3 |
| 2 | [Threats, Vulnerabilities, and Attacks](#domain-2-threats-vulnerabilities-and-attacks) | 24% | 6 |
| 3 | [Security Architecture](#domain-3-security-architecture) | 19% | 4 |
| 4 | [Security Operations](#domain-4-security-operations) | 27% | 8 |
| 5 | [Security Program Management and Oversight](#domain-5-security-program-management-and-oversight) | 14% | 6 |

That is 5 domains and 27 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-general-security-concepts.md) | General Security Concepts: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-threats-vulnerabilities-and-attacks.md) | Threats, Vulnerabilities, and Attacks: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-security-architecture.md) | Security Architecture: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-security-operations.md) | Security Operations: condensed revision notes per topic |
| [Domain 5 notes](notes/domain-5-security-program-management-and-oversight.md) | Security Program Management and Oversight: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: General Security Concepts

**Weight: 16%.** Security concepts and control categories/types, the security impact of change management, and cryptographic solutions.

📝 Revision notes: [Domain 1: General Security Concepts](notes/domain-1-general-security-concepts.md)

- [ ] **Explain security concepts and controls**
  <br>Defense in depth (CIA, AAA, non-repudiation, Zero Trust principles, least privilege); control categories (technical/logical, managerial/administrative, physical/environmental, operational); control types (preventive, deterring, corrective, detective, compensating, directive).
  - 📖 Lesson: [Security+ SY0-801 Security Controls: Categories, Types, CIA, AAA and Zero Trust](https://www.savemycert.com/revision/comptia-security-plus/security-control-types-categories-cia-zero-trust/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Defense in depth stacks independent, diverse layers; a second copy of the control that failed, or a tweak to it, is not a new layer.
  - Must know: Ask what happened to the data: disclosed is confidentiality, changed is integrity, unreachable is availability. Ransomware without exfiltration is an availability attack.
- [ ] **Given a scenario, demonstrate the impact of change management processes on security**
  <br>Business processes (change advisory board and approval, ownership, stakeholders, impact analysis, test results, backout planning, fail forward, maintenance window, SOPs); technical implications (allow/deny lists, restricted activities, downtime, service/application restart, legacy applications, dependencies); updating diagrams and policies/procedures; version control.
  - 📖 Lesson: [Security+ SY0-801 Change Management: CAB, Backout and Fail Forward](https://www.savemycert.com/revision/comptia-security-plus/security-plus-change-management-process/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: The CAB is cross-functional so each affected area can judge a change's risk; it decides, while the owner and implementers plan, test and do the work.
  - Must know: Emergency changes get expedited approval and an after-the-fact review; they are never undocumented.
- [ ] **Explain the importance of using appropriate cryptographic solutions**
  <br>PKI (public/private keys, key escrow); certificates (CAs, CRLs, OCSP, self-signed, third-party, root of trust, CSR generation, wildcard); encryption (protocols, symmetric/asymmetric, full-disk/partition/file/volume/database/record level, transport, key exchange, algorithms, key length); digital signatures; salting; tools; obfuscation; hashing algorithms.
  - 📖 Lesson: [Security+ SY0-801 Cryptography: PKI, Certificates, Encryption and Hashing](https://www.savemycert.com/revision/comptia-security-plus/cryptography-pki-certificates-hashing/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Symmetric encryption is fast but has a key-distribution problem; asymmetric solves distribution but is slow, so systems use hybrid encryption.
  - Must know: Encrypt with the recipient's public key; sign with your own private key. Losing a private key loses everything encrypted to it.

### Domain 2: Threats, Vulnerabilities, and Attacks

**Weight: 24%.** Threat and vulnerability characteristics, threat actors, threat vectors, vulnerability types, indicators of malicious activity, and AI-related threats.

📝 Revision notes: [Domain 2: Threats, Vulnerabilities, and Attacks](notes/domain-2-threats-vulnerabilities-and-attacks.md)

- [ ] **Explain characteristics of threats and vulnerabilities**
  <br>Threats (threat feeds, likelihood, impact, intelligence sources, life cycle); vulnerabilities (scoring with CVSS, prioritization, vulnerability types, CVE).
  - 📖 Lesson: [CompTIA Security+ SY0-801 Threat Intelligence, CVSS and CVE Explained](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-intelligence-cvss-cve/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Threat = what could cause harm; vulnerability = the weakness it exploits; risk = likelihood combined with impact.
  - Must know: Preventive measures and patching lower likelihood; backups, segmentation, encryption and recovery lower impact; insurance transfers cost rather than reducing harm.
- [ ] **Describe common threat actors and motivations**
  <br>Actors (organized crime, terrorist, unskilled attacker, hacktivist, insider, accidental, competitor, state-sponsored); motivations (financial, influence, intellectual property, notoriety, espionage, fear/chaos, extortion, curiosity, revenge, ideological, political, ethical); attributes (internal/external, resources/funding, sophistication).
  - 📖 Lesson: [Security+ SY0-801 Threat Actors and Motivations](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-actors-and-motivations/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Actor type (who), motivation (why) and attributes (position and capacity) are separate dimensions: classify each on its own
  - Must know: Internal means access the organization granted, including contractors and MSP staff; external actors must break in or trick someone first
- [ ] **Describe threat vectors and sources**
  <br>APT; message-based (email, SMS, RCS, IM, collaboration tools); image-based (QR codes, embedded content, CAPTCHA); attachments (macros, RTF, PDF); browser-based (extensions, JavaScript, password managers, cookies, session tokens); network, remote access (RDP, VNC, VPN) and endpoint vectors incl. living-off-the-land tools; supply chain (third parties, MSPs, logistics, SaaS); malicious USB; human-based (impersonation, contractor, visitor, watering hole); IoT, OT, physical and signal-based (Bluetooth, RF, NFC).
  - 📖 Lesson: [Security+ SY0-801 Threat Vectors and Attack Sources](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-vectors-and-sources/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: A threat vector is how an attack arrives; classify a scenario by what the malicious content or access actually travelled through, because each channel has its own controls.
  - Must know: An APT is defined by long, quiet dwell time and rotating infrastructure; blocking its old indicators fails, and hunting for anomalous use of valid accounts finds it.
- [ ] **Explain types of vulnerabilities and attack surfaces**
  <br>Unsupported, unpatched, obsolete and unmanaged systems; ports and services; application flaws (race conditions TOC/TOU, malicious update); code (hardcoded secrets, unsafe exception handling); OS-based; virtualization; zero-day; cryptographic weaknesses; unmanaged/stale credentials; rogue devices; shadow IT; wireless and low-powered comms; LLMs; identity providers; mobile devices; misconfiguration; public repositories and public object storage.
  - 📖 Lesson: [Security+ SY0-801 Vulnerability Types and Attack Surfaces](https://www.savemycert.com/revision/comptia-security-plus/security-plus-vulnerability-types-attack-surfaces/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: No fix yet = zero-day; fix available but not installed = unpatched; no fix ever for this version = unsupported; can't meet current requirements even if patched = obsolete
  - Must know: Approved but outside management tools = unmanaged system; never approved hardware on the network = rogue device; unapproved service adopted by staff = shadow IT
- [ ] **Given a scenario, analyze indicators of malicious activity**
  <br>Malware (ransomware, trojan, worm, spyware, adware, virus, rootkit, keylogger, logic bomb, fileless); physical attacks (tailgating, shoulder surfing, skimming, forced entry); network attacks (DDoS, protocol downgrade, rogue, sniffing, spoofing, on-path, DNS attacks, cache poisoning); social engineering (smishing, vishing, phishing, whaling, spear phishing, quishing, impersonation, deepfake); application attacks (injection, buffer overflow, replay, privilege escalation, forgery, directory traversal); credential attacks (password spraying, brute force, user enumeration, MFA bypass); indicators of compromise (hashes, IPs, domains, processes, file-system artifacts, log manipulation, resource consumption, account lockout, impossible travel, concurrent sessions).
  - 📖 Lesson: [Security+ SY0-801 Indicators of Malicious Activity](https://www.savemycert.com/revision/comptia-security-plus/security-plus-indicators-of-malicious-activity/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Name an attack by the one detail that separates it from its near twins, then check the tempting alternatives' defining traits are missing
  - Must know: A worm spreads with no user action; a virus needs a user to run its host file; a trojan hides inside software the user wanted
- [ ] **Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage**
  <br>Model manipulation, poisoning, prompt injection, data loss, bias, explainability, hallucinations, jailbreaking, evasion, privacy, ethical considerations, session hijacking and code execution.
  - 📖 Lesson: [Security+ SY0-801 AI Threats and Vulnerabilities](https://www.savemycert.com/revision/comptia-security-plus/security-plus-ai-threats-and-vulnerabilities/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Poisoning corrupts training or retraining data (including feedback loops and trigger backdoors); model manipulation alters the trained model's weights, file or threshold directly; evasion fools an unchanged model with crafted inputs.
  - Must know: Integrity checks locate the attack: training data that no longer matches its source means poisoning; a deployed model or setting that no longer matches the approved build means manipulation; if both are intact, crafted inputs mean evasion.

### Domain 3: Security Architecture

**Weight: 19%.** Security implications of architecture models, securing enterprise infrastructure, data protection, and resilience and recovery.

📝 Revision notes: [Domain 3: Security Architecture](notes/domain-3-security-architecture.md)

- [ ] **Compare and contrast security implications of different architecture models**
  <br>Cloud (serverless, multicloud, hybrid/private/public/community deployment, IaC), OT, on-premises, air-gapped networks, microservices, logical/physical segmentation; technical considerations (availability, resilience, proprietary vs open source, usability, responsibility, compute, power, ease of recovery); business considerations (data sovereignty, classification, cost, ownership, environment, scalability, risk).
  - 📖 Lesson: [CompTIA Security+ SY0-801 Security Architecture Models: Cloud, On-Premises, OT and Segmentation](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-architecture-models/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Deployment models differ by who shares the hardware: public (anyone), private (one organization, hosted or self-run), community (a closed group with shared requirements), hybrid (a connected mix whose link must be secured).
  - Must know: Private is about tenancy, not location; isolated virtual networks, dedicated hosts and colocation all leave a third party with the hardware or the room.
- [ ] **Given a scenario, manage the security architecture to best protect the infrastructure**
  <br>Device placement, security zones, attack surface, diversity; Zero Trust architecture (user authentication, device health/inventory, application access control); secure communication/access (VPN, remote access, tunneling, least-privilege user access, end-to-end encrypted messaging, out-of-band management, file transfer, Security Service Edge); identity management (gMSAs, least-privilege accounts, privilege creep); failure modes.
  - 📖 Lesson: [CompTIA Security+ SY0-801 Securing Infrastructure: Zones, Zero Trust, VPNs and Failure Modes](https://www.savemycert.com/revision/comptia-security-plus/security-plus-securing-infrastructure-zero-trust/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Only inline devices can block; a sensor on a SPAN port or tap alerts on copies and sees only the segments it is attached to.
  - Must know: Keep back-end data out of the screened subnet and scope every inter-zone rule to exact source, destination and port; put IoT and OT devices in their own zone.
- [ ] **Summarize concepts and strategies used to protect data**
  <br>Structured/unstructured data; data at rest, in use, in transit; classifications (public to top secret); securing methods (masking, hashing, filtering, tokenization, encryption, transposition, deidentification, obfuscation); data roles (owner, custodian, steward, operator, controller, subprocessor); handling (marking/labeling, geofencing, location, placement); data life cycle; compliance categories (health, personal, financial, child/minor, IP, legal data).
  - 📖 Lesson: [CompTIA Security+ SY0-801 Data Protection: States, Classifications, Methods and Roles](https://www.savemycert.com/revision/comptia-security-plus/security-plus-data-protection-concepts/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Data type (structured or unstructured) and data state (at rest, in transit, in use) are independent; field-based controls such as column encryption cannot reach unstructured documents, recordings and images.
  - Must know: Full-disk encryption protects only against offline access to a powered-off drive; storage and transport encryption do nothing for data in use, which needs isolated processing such as a secure enclave.
- [ ] **Explain the importance of resilience and recovery in security architecture**
  <br>Hot/warm/cold sites and environmental factors; platform diversity; redundancy (load balancing, clustering, autoscaling, high availability, multicloud, UPS/RPS/generator/surge protection); storage; backups (retention, immutability, scope, restoration testing); failover, simulation and parallel-processing tests; DR, business continuity, capacity planning; RTO, RPO, MTTR, MTBF.
  - 📖 Lesson: [CompTIA Security+ SY0-801 Resilience and Recovery: Sites, Backups, Redundancy and RTO/RPO](https://www.savemycert.com/revision/comptia-security-plus/security-plus-resilience-and-disaster-recovery/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: RTO = maximum acceptable downtime; RPO = maximum acceptable data loss in time. Both are business targets. MTTR (average repair time) and MTBF (average time between failures) are measured figures.
  - Must know: RPO sets backup or replication frequency; RTO sets how ready the recovery site must be. If MTTR exceeds RTO, add redundancy; a higher MTBF only makes failures rarer.

### Domain 4: Security Operations

**Weight: 27%.** Mitigating controls, asset management, vulnerability management, monitoring and alerting, identity and access management, automation (incl. AI), incident response, and investigations.

📝 Revision notes: [Domain 4: Security Operations](notes/domain-4-security-operations.md)

- [ ] **Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment**
  <br>Segmentation, access controls, hardening, sandboxing; deception (honeypot/net/file/token, canary account); MDM; application allow/block lists; NIDS/NIPS, HIDS/HIPS, WIPS; firewalls (rate limiting, WAF, rule-based, UTM, Layer 4/7); content filtering (DLP, agent-based, proxy); EDR/XDR/antivirus; NAC (captive portal, 802.1X, posture); secrets scanning; application security (input validation, secure cookies, static analysis, code signing); email security (DMARC, SPF, DKIM, BIMI); Group Policy and SELinux.
  - 📖 Lesson: [CompTIA Security+ SY0-801 Mitigating Controls: Firewalls, IDS/IPS, EDR, NAC and Email Security](https://www.savemycert.com/revision/comptia-security-plus/security-plus-mitigating-controls-techniques/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Can't change the device? Segment it and permit only the peers it needs. Can change it? Harden it to a secure baseline.
  - Must know: Deception decoys alert on any contact: honeypot = fake system, honeynet = fake network, honeyfile = decoy file, honeytoken = decoy data or credential, canary account = decoy user.
- [ ] **Explain the security implications of proper hardware, software, and data asset management**
  <br>The asset management life cycle: planning/scoping, acquisition/procurement, assignment/accounting, monitoring/asset tracking, and disposal/decommissioning.
  - 📖 Lesson: [CompTIA Security+ SY0-801 Asset Management Life Cycle: Procurement, Tracking and Secure Disposal](https://www.savemycert.com/revision/comptia-security-plus/security-plus-asset-management-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: You cannot protect what you do not know you have: unlisted assets are missed by scanning, patching and monitoring.
  - Must know: The five stages are planning/scoping, acquisition/procurement, assignment/accounting, monitoring/asset tracking and disposal/decommissioning.
- [ ] **Given a scenario, perform tasks associated with vulnerability management**
  <br>Identification (scanning, IPAM, CSPM, source code review); prioritization (severity assessment, penetration-test report review); remediation; verification; internal and external reporting (bug bounty, responsible disclosure).
  - 📖 Lesson: [CompTIA Security+ SY0-801 Vulnerability Management: Scanning, Prioritization, Remediation and Disclosure](https://www.savemycert.com/revision/comptia-security-plus/security-plus-vulnerability-management/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Vulnerability management is a cycle: identify, prioritize, remediate, verify, report.
  - Must know: Credentialed scans see patch levels and local settings; non-credentialed internal scans model an unauthenticated insider; fragile devices get non-intrusive checks, not no scans.
- [ ] **Explain security alerting and monitoring concepts and tools**
  <br>Monitoring systems, applications and infrastructure; log aggregation, alerting, scanning, archiving, reporting, alert tuning; tools (benchmarks, agents/agentless, SIEM, antivirus, DLP, vulnerability scanners, orchestration, packet analyzers); protocols (NetFlow, SNMP, syslog, SCAP); automated alerts, port mirroring, dashboards, network management systems.
  - 📖 Lesson: [Security+ SY0-801 Security Monitoring and Alerting: SIEM, Logs, NetFlow, SNMP and SCAP](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-monitoring-and-alerting/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Systems monitoring watches hosts, application monitoring watches the software and its transactions, infrastructure monitoring watches the network and shared services; locate a problem by where its symptom is measured
  - Must know: Aggregated logs need parsers (missing parser = raw data but empty fields) and synchronised clocks via NTP (drift = events out of order)
- [ ] **Given a scenario, apply concepts related to identity and access management**
  <br>Provisioning/deprovisioning, permissions, identity proofing, federation, SSO (SAML, LDAP, OAuth); account types (user, privileged global/local, service, third-party, emergency access); MFA (hard/soft tokens, biometrics, OTP, backup codes); access control models (rule, role, time-based, mandatory, discretionary, just-in-time); access policies and reviews; passkeys, password managers, passwordless and password best practices.
  - 📖 Lesson: [CompTIA Security+ SY0-801 Identity and Access Management: SSO, MFA, Access Control Models and Passkeys](https://www.savemycert.com/revision/comptia-security-plus/security-plus-identity-and-access-management/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: A leaver whose account still works failed deprovisioning; disabling the directory account is not enough when apps issue their own tokens, so deprovision inside each app too (SCIM, or manual revocation where the app does not support it).
  - Must know: Access that piles up across job changes is privilege creep; access reviews by owners who check entitlements, not just employment status, catch it along with orphaned accounts.
- [ ] **Given a scenario, apply automation and orchestration solutions to secure operations**
  <br>Automation use cases (user/resource provisioning, desired state, anomaly detection, ticketing); AI capabilities (agentic, chatbot, predictive analysis, AI-augmented baselines); considerations (guardrails, automation logic, process engineering, complexity, cost, process risks, deployment); intended outcomes; SecOps CI/CD; workflow automation and integrations.
  - 📖 Lesson: [Security+ SY0-801 Automation and Orchestration: Use Cases, AI, Guardrails and CI/CD](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-automation-orchestration/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Automation does one task without a person; orchestration chains tasks across tools into a workflow, and integrations (APIs) make that possible.
  - Must know: Automated deprovisioning must remove every account that automated provisioning created, including local accounts outside the directory.
- [ ] **Summarize concepts associated with incident response activities**
  <br>Preparation (training, testing, tabletop exercises, playbooks, simulation, roles); identification (detection, advisories, threat hunting); investigation (digital forensics, chain of custody, e-discovery, preservation); containment (quarantine/isolation); negotiation; eradication/recovery; notification and external reporting; post-incident (lessons learned, root cause analysis, reporting).
  - 📖 Lesson: [Security+ SY0-801 Incident Response: Process, Forensics, Containment and Reporting](https://www.savemycert.com/revision/comptia-security-plus/security-plus-incident-response-process/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: After preparation: identify, investigate and contain, then eradicate, then recover; never restore a system while its foothold or entry point remains.
  - Must know: Train people on their roles before testing the plan; a tabletop talks through decisions, a simulation proves hands-on skill with real tools, off production.
- [ ] **Given a scenario, use data, artifacts and sources to support a security investigation**
  <br>Log and trace data (access/accounting, device, server, application, authentication, communication, audit, endpoint, network, metadata); data sources (vulnerability scans, automated reports, NetFlow/IPFIX, surveillance, security tools, dashboards, packet captures); file/log integrity; system images (memory dump, bit-level copy, snapshot); stakeholders (HR, accounts, legal); log-parsing techniques.
  - 📖 Lesson: [Security+ SY0-801 Investigation Data: Logs, Data Sources, System Images and Log Parsing](https://www.savemycert.com/revision/comptia-security-plus/security-plus-investigation-logs-and-data-sources/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Authentication logs show who signed in; logical access logs show what they opened; accounting shows how long and how much; audit logs show who changed a setting.
  - Must know: Physical access logs prove which badge opened a door; surveillance footage shows who walked through it.

### Domain 5: Security Program Management and Oversight

**Weight: 14%.** Governance artifacts, risk management, third-party risk, compliance and privacy, audits and assessments, and security awareness.

📝 Revision notes: [Domain 5: Security Program Management and Oversight](notes/domain-5-security-program-management-and-oversight.md)

- [ ] **Explain the importance of governance, risk, and compliance artifacts**
  <br>Guidelines (benchmarks, advisories, implementation guides, reference architecture); standards (baselines, passwords, physical security, RFCs, encryption); procedures (SOPs, runbooks); BC and DR plans; policies (BYOD, AUP, clean desk, information security, incident response, data classification and retention, access control, data disposal, vulnerability disclosure, privacy).
  - 📖 Lesson: [CompTIA Security+ SY0-801 Policies, Standards, Procedures and Guidelines](https://www.savemycert.com/revision/comptia-security-plus/security-plus-governance-policies-standards-procedures/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Policy = intent, authority and accountability; standard = mandatory, measurable requirement; procedure = mandatory steps; guideline = advice.
  - Must know: Changes flow down: a new standard forces procedures and configurations to change, not the policy above it.
- [ ] **Explain the impact of risk management processes on the security of the organization**
  <br>Risk identification, assessment (scoring, categorization) and analysis (impact, likelihood, owner, current mitigations, qualitative vs quantitative); risk register; treatment (transfer, accept, avoid, mitigate); business impact analysis, risk appetite, residual risk, oversight, regulatory/legal factors; SLE, ALE, ARO.
  - 📖 Lesson: [CompTIA Security+ SY0-801 Risk Management: Risk Analysis, Treatment, BIA and SLE, ALE and ARO](https://www.savemycert.com/revision/comptia-security-plus/security-plus-risk-management-ale-sle-aro/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: No asset list, no risk list: inventory assets and assign an accountable business owner before scoring anything.
  - Must know: The risk owner is the accountable business stakeholder with authority to decide treatment; reporting, operating or auditing a risk does not make someone its owner.
- [ ] **Explain the assessment and management processes associated with third-party risk**
  <br>Vendor selection (RFP, RFI, RFQ, EOI, due diligence, conflict of interest); agreements (SLA, SLO, MOU, MOA, NDA, MSA, SOW); vendor monitoring (right to audit, service-level monitoring, vendor registry, assessments, compliance attestation, penetration testing); limitations (staffing, resources, jurisdiction, ROI, vendor lock-in, assurance); rules of engagement.
  - 📖 Lesson: [Security+ SY0-801 Third-Party Risk: Vendor Selection, Agreements and Monitoring](https://www.savemycert.com/revision/comptia-security-plus/security-plus-third-party-risk-management/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: RFI explores the market, EOI builds a shortlist, RFP asks for full proposals against written requirements, RFQ prices an exact specification.
  - Must know: Due diligence happens before signing; monitoring happens after. Scale both to the vendor's risk.
- [ ] **Summarize elements of effective security compliance**
  <br>Compliance training (data handling, AML/CTF, anti-bribery); monitoring (attestations, acknowledgements); consequences of non-compliance (reputational, financial, legal, contractual, sanctions, loss of license); privacy (right to be forgotten, opt-in/opt-out, data correction, processing restrictions, controller vs processor, ownership); legal hold, legal orders, retention requirements.
  - 📖 Lesson: [Security+ SY0-801 Security Compliance, Privacy and Legal Holds](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-compliance-and-privacy/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Compliance training is matched to role: data handling for people who touch regulated data, AML/CTF for people who see money move, anti-bribery for people who deal with officials and intermediaries.
  - Must know: Structuring is splitting cash to stay under a reporting threshold; staff report suspicions to the compliance officer and never tip off the customer.
- [ ] **Explain concepts associated with audit and assessment activities**
  <br>Data gathering (sampling, questionnaires, interviews, assertion; MITRE ATT&CK, Cyber Kill Chain, Diamond Model); scoping (audit charter, frequency); engagement types (gap analysis, internal, external, regulatory, independent audits, benchmarking); penetration testing (known/unknown/partially known, physical, offensive/defensive/integrated, passive/active recon); industry, international and regional standards; functional and behavioral testing.
  - 📖 Lesson: [Security+ SY0-801 Audits, Assessments and Penetration Testing](https://www.savemycert.com/revision/comptia-security-plus/security-plus-audits-assessments-penetration-testing/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Sampling tests a subset of records and projects the result; surveys give breadth; interviews give depth and allow follow-up questions.
  - Must know: A sample exception rate is exceptions divided by items tested, compared with the tolerable rate set before testing, and the conclusion is projected to the whole population.
- [ ] **Given a scenario, apply security awareness concepts to improve organizational security**
  <br>Training types (onboarding, ongoing, targeted, corrective); delivery (LMS, self-service portals, one-to-one, one-to-many); effectiveness reporting (metrics, managerial reports, personnel behavior risk scoring); topics (social engineering, emerging threats, credential management, hybrid work, BYOD, business email compromise, removable media and cables, situational awareness, operational security).
  - 📖 Lesson: [Security+ SY0-801 Security Awareness Training: Types, Delivery, Metrics and Topics](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-awareness-training/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
  - Must know: Training type is set by the trigger: joining (onboarding), the calendar (ongoing), a risky role before any failure (targeted), an individual's failure (corrective).
  - Must know: Decline across the whole workforce over time calls for ongoing training; individual failures call for corrective training scoped to those individuals.

## How to study for SY0-801

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [SY0-801 revision notes](https://www.savemycert.com/revision/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide), free with an account.
2. **Practice straight after reading.** Answer [SY0-801 practice questions](https://www.savemycert.com/practice/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [SY0-801 mock exam](https://www.savemycert.com/mocks/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [SY0-801 cheat sheet](https://www.savemycert.com/cheat-sheet/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked SY0-801 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [CompTIA Security+ (V8) exam details and objectives](https://www.comptia.org/en-us/certifications/security/v8/): the official source (CompTIA)
- [SY0-801 certification overview](https://www.savemycert.com/certifications/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)
- [SY0-801 revision notes](https://www.savemycert.com/revision/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide): every lesson, free with an account
- [SY0-801 practice questions](https://www.savemycert.com/practice/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide): with an explanation on every option
- [SY0-801 mock exams](https://www.savemycert.com/mocks/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [SY0-801 cheat sheet](https://www.savemycert.com/cheat-sheet/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by CompTIA. CompTIA Security+ and SY0-801 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
