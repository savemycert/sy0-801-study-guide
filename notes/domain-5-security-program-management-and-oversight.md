# Domain 5: Security Program Management and Oversight (14%)

The governance domain: documents, risk decisions, vendors, compliance, audits and awareness training. Questions are mostly "which artifact, treatment, agreement, consequence or training type fits this situation", with siblings from the same list as options. Know the SLE, ARO and ALE formulas well enough to work one through.

## 5.1 Explain the importance of governance, risk, and compliance artifacts

| Artifact  | Answers                           | Mandatory? | Example                                                     |
| --------- | --------------------------------- | ---------- | ----------------------------------------------------------- |
| Policy    | Intent, authority, accountability | Yes        | "Data in transit must be protected; the CISO enforces this" |
| Standard  | Measurable requirement            | Yes        | "Every laptop uses full-disk encryption"                    |
| Procedure | Ordered steps                     | Yes        | Steps to enable and escrow disk encryption                  |
| Guideline | Recommended practice              | No         | Suggested browser privacy settings                          |

- Policies stay technology-neutral. Changes flow down: a new standard changes procedures and configs, not the policy. You can only mandate what you control; advice for others' equipment is a guideline.
- **Guidelines:**
  - Benchmark (CIS, STIGs) → hardening one platform.
  - Advisory → one specific flaw, flowing outward from a vendor or agency.
  - Reference architecture → design before products are chosen.
  - Implementation guide → deploying the chosen product.
- **Standards:** security baseline (build template and drift yardstick), password, physical security, encryption, and RFCs (IETF protocol specs; TLS 1.3 is RFC 8446, RFC 8996 deprecated TLS 1.0/1.1). "Should" = advice; "must", enforced = standard.
- **SOP** = a recurring people-driven process. **Runbook** = exact technical steps for one task or alert, often automated.
- **BC plan** keeps the business running (paper fallbacks, alternate sites); **DR plan** restores IT; **IR plan** handles the incident. One event can trigger all three.
- **Information security policy** is the top-level, leadership-approved root of authority. **Incident response policy** defines incidents, authority and reporting duties; the plan and playbooks sit below it.
- **User policies:** BYOD (personal devices accessing company data: MDM, remote wipe of company data), AUP (use of company systems; signed), clean desk (nothing sensitive left out).
- **Data policies:** classification (sensitivity and handling, usually first), retention (how long, with an end), disposal (how destroyed), privacy (what personal data is used for).
- **Access control policy:** request, approval, recertification, role changes, leavers, privileged accounts.
- **Vulnerability disclosure policy:** scope, rules, reporting channel (security.txt, RFC 9116), safe harbor. Reports flow in; an advisory flows out; a bug bounty pays.

📖 Full lesson: [CompTIA Security+ SY0-801 Policies, Standards, Procedures and Guidelines](https://www.savemycert.com/revision/comptia-security-plus/security-plus-governance-policies-standards-procedures/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 5.2 Explain the impact of risk management processes on the security of the organization

- **Identification starts with assets and owners.** The risk owner is the accountable business stakeholder (e.g. the department head), not whoever found, runs or audits it.
- **Assessment:** score likelihood × impact (rank by the product, not the highest factor), band and plot on a heat map. **Categorization** groups by type (operational, compliance, third-party) but doesn't rank.
- **Analysis** records impact, likelihood, owner and current mitigations.
- **Inherent risk** ignores controls; **residual risk** counts them and is what's compared with appetite.

|          | Qualitative                | Quantitative                |
| -------- | -------------------------- | --------------------------- |
| Output   | Ratings, heat maps         | Dollar values, annual rates |
| Data     | Expert judgment            | Valuations and loss history |
| Best for | Ranking many risks quickly | Justifying spending         |

| Value | Formula              | Meaning                  |
| ----- | -------------------- | ------------------------ |
| SLE   | AV × EF              | Loss per occurrence      |
| ARO   | Occurrences per year | Once every N years = 1/N |
| ALE   | SLE × ARO            | Expected loss per year   |

- **Worked example (from the lesson):** AV $300,000, EF 30% → SLE $90,000; once every five years → ARO 0.2; ALE $18,000.
- **Control value** = (ALE before − ALE after) − annual cost of the control. The biggest ALE isn't automatically the best investment. Spread one-off costs over the control's life.
- If the scenario gives "loss per incident", that already is the SLE.

| Treatment | Action                                        | Doesn't                     |
| --------- | --------------------------------------------- | --------------------------- |
| Mitigate  | Keep activity, add controls                   | Remove all risk             |
| Avoid     | Stop or never start it                        | Keep the activity's benefit |
| Transfer  | Shift financial impact (insurance, indemnity) | Transfer accountability     |
| Accept    | Documented decision within appetite           | Remove it from the register |

- Ignoring a risk is not acceptance; it is a governance failure.
- **Risk register:** description, asset, category, owner, inherent and residual scores, mitigations, treatment, actions, status, review date; often KRIs. Review on a schedule and on change. Accepted risks stay in it.
- **BIA** assumes the disruption happens and measures how harm grows over time; outputs priorities, dependencies, MTD, RTO, RPO. Quantitative analysis uses likelihood (ARO).
- **Risk appetite** (set by leadership) vs **tolerance** (acceptable variation for one risk); delegated thresholds decide who may accept. Above appetite → escalate to management oversight.
- **Laws, regulations and binding contracts** decide which treatments are allowed before cost-benefit picks among them (e.g. PCI DSS requires stored PANs be unreadable).

📖 Full lesson: [CompTIA Security+ SY0-801 Risk Management: Risk Analysis, Treatment, BIA and SLE, ALE and ARO](https://www.savemycert.com/revision/comptia-security-plus/security-plus-risk-management-ale-sle-aro/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 5.3 Explain the assessment and management processes associated with third-party risk

| Document | Buyer knows                 | Asks for                          |
| -------- | --------------------------- | --------------------------------- |
| RFI      | Little; no requirements yet | What solutions exist              |
| EOI      | The need, not who'll bid    | Interest and basic qualifications |
| RFP      | Written requirements        | Full proposals to compare         |
| RFQ      | Exact specification         | Price only                        |

- **Due diligence** happens before signing: security evidence (SOC 2, ISO/IEC 27001), financial stability, breach and legal history, fourth parties. Scale it to risk.
- **Conflict of interest** belongs to the evaluator: disclose and recuse that person; the bidder did nothing wrong.

| Agreement | Defines                                       |
| --------- | --------------------------------------------- |
| MSA       | Terms for all engagements, signed once        |
| SOW       | One engagement's deliverables, timeline, cost |
| SLA       | Service levels, measurement and remedies      |
| SLO       | One measurable target inside the SLA          |
| NDA       | Confidentiality, possible before any contract |
| MOU       | Shared intent, generally not binding          |
| MOA       | Each party's specific responsibilities        |

- **Monitoring after signing:**
  - Right to audit: the customer chooses who examines the vendor; must be negotiated in.
  - Service-level monitoring: your own measurements, the evidence for claiming SLA remedies.
  - Vendor registry: every vendor with access, owner, contract dates and risk tier.
  - Vendor assessment: periodic, depth by tier; self-reported questionnaires are weak alone.
  - Compliance attestation: the vendor's assessor examines; you receive the report.
- **SOC 2 Type 1** = control design at a point in time. **Type 2** = operating effectiveness over a period (stronger). Check scope and period.
- Multitenant cloud providers refuse individual audits and tests of shared infrastructure (the environment constraint) and offer attestations instead.
- **Rules of engagement:** scope, permitted techniques, windows, contacts, handling of findings. A testing clause grants permission; the ROE sets the limits. Report anything beyond scope; don't pursue it.
- **Limitations:** staffing, resource availability, environment, legal/regulatory (your obligations), geography/jurisdiction (where the vendor and data sit), financial/ROI, vendor lock-in (dependence; prevent with export and exit terms), assurance mechanisms. Answer staffing limits with risk tiering.

📖 Full lesson: [Security+ SY0-801 Third-Party Risk: Vendor Selection, Agreements and Monitoring](https://www.savemycert.com/revision/comptia-security-plus/security-plus-third-party-risk-management/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 5.4 Summarize elements of effective security compliance

- **Compliance training matched to role:** data handling (anyone touching regulated data), AML/CTF (anyone who sees money move), anti-bribery (sales, procurement, anyone dealing with officials or intermediaries).
  - Laundering disguises where money came from; terrorist financing can use lawful money, so screen destinations. Bribery influences a decision.
  - Structuring (smurfing) splits cash under a reporting threshold. Staff report to the compliance officer and never tip off the customer.
- **Acknowledgement** = a person read the policy. **Attestation** = an accountable party formally declares controls or requirements are met.

| Consequence     | Who acts                               |
| --------------- | -------------------------------------- |
| Reputational    | The market                             |
| Financial       | Regulators, courts, card brands, costs |
| Legal           | Courts, prosecutors, plaintiffs        |
| Contractual     | A contract partner                     |
| Sanctions       | A regulator or government              |
| Loss of license | The licensing authority                |

- PCI DSS is enforced through merchant and acquirer agreements, so failing it is primarily a contractual consequence.

| Right                           | Data afterwards           |
| ------------------------------- | ------------------------- |
| Erasure (right to be forgotten) | Deleted                   |
| Correction                      | Fixed                     |
| Restriction                     | Kept, frozen for all use  |
| Prevention (objection)          | Kept, one purpose stopped |

- Erasure yields to legal obligations and legal claims: erase what you can now, keep only what the law requires.
- **Opt-in** = off until an affirmative act (GDPR consent; pre-ticked boxes and silence don't count). **Opt-out** = on until the person objects.
- **Controller** decides purposes and means; **processor** acts on instructions; a processor that decides its own purpose becomes a controller for it (GDPR Art. 28(10)). **Data ownership** is set by contract (export, return or delete at exit).
- **Legal hold:** suspends every deletion route (jobs, cleanup, backup rotation, erasure requests) for in-scope data only. Destroying held data is spoliation.
- **Legal orders:** counsel validates, then produce exactly what's covered; preserve in-scope data on arrival.
- **Retention:** floors (keep at least, for the records named) and ceilings (GDPR storage limitation). Deletion means destroyed, not moved.

📖 Full lesson: [Security+ SY0-801 Security Compliance, Privacy and Legal Holds](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-compliance-and-privacy/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 5.5 Explain concepts associated with audit and assessment activities

- **Sampling** tests a subset of records and projects to the population; **questionnaires** give breadth; **interviews** give depth and follow-up. Corroborate testimony with records.
  - Exception rate = exceptions ÷ items tested (4 of 80 = 5%); compare with the tolerable rate set before testing.
- **Assertion** = management's claim (e.g. in a SOC 2 examination) that evidence supports or refutes.

| Model            | Describes                    | Structure                                                                             |
| ---------------- | ---------------------------- | ------------------------------------------------------------------------------------- |
| MITRE ATT&CK     | Specific attacker behaviours | Tactics → techniques → sub-techniques                                                 |
| Cyber Kill Chain | Attack stages in order       | Recon, weaponization, delivery, exploitation, installation, C2, actions on objectives |
| Diamond Model    | One intrusion event          | Adversary, capability, infrastructure, victim                                         |

- Kill chain: break any link; weaponization happens on the attacker's side, so defenders can't act on it directly.
- **Audit charter** (board or audit committee approved) grants authority, scope and access. **Audit frequency** follows risk.
- **Engagements:** gap analysis (vs a standard's requirements), internal compliance audit, audit committee (independent directors overseeing internal audit), self-assessment (least independent), external examinations (opinion on an assertion), external assessments (e.g. PCI DSS QSA), regulatory examinations (legal authority), independent third-party audits, benchmarking (vs peers).
- **Pen test environments:** known (white box, full info), partially known (gray box, insider view), unknown (black box, outsider view, discovery-heavy). Physical tests target buildings and people.
- **Teams:** red (offensive), blue (defensive), purple (integrated, real-time tuning, pairs with ATT&CK), white (referee).
- **Passive recon** sends nothing to the target (OSINT, WHOIS, certificate transparency logs, internet-wide scan databases). **Active recon** touches it (ping sweeps, port scans, banner grabbing).
- **Standards:** industry (PCI DSS), international (ISO/IEC 27001 certifiable; 27002 is guidance only), regional (UK Cyber Essentials).
- **Functional testing** checks the control against its specification; **behavioral testing** checks how people and systems really act (shared accounts, propped doors).

📖 Full lesson: [Security+ SY0-801 Audits, Assessments and Penetration Testing](https://www.savemycert.com/revision/comptia-security-plus/security-plus-audits-assessments-penetration-testing/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 5.6 Given a scenario, apply security awareness concepts to improve organizational security

| Type       | Trigger                          | Audience                   |
| ---------- | -------------------------------- | -------------------------- |
| Onboarding | Joining                          | Every new starter          |
| Ongoing    | The calendar (awareness decays)  | Everyone                   |
| Targeted   | A risky role, before any failure | A group chosen by exposure |
| Corrective | An individual's failure          | Only those who failed      |

- Workforce-wide decline over time → ongoing. Could you name the audience before anything went wrong? Targeted. Defined by what they did? Corrective.

| Mechanism           | Strength                            | Limit                               |
| ------------------- | ----------------------------------- | ----------------------------------- |
| LMS                 | Assigns, tracks, evidences at scale | Generic                             |
| Self-service portal | On-demand reference                 | Untracked                           |
| One-to-one          | Tailored, two-way                   | Doesn't scale                       |
| One-to-many         | Everyone at once                    | Attendance isn't tracked completion |

- **Metrics:** completion and quiz scores show activity; click rate, report rate, time to first report and repeat clickers show behaviour. Once clicks are low, push reporting.
- **Managerial reports** give managers their team's status. **Personnel behavior risk scoring** ranks individuals by observed behaviour to target coaching and controls; handle under privacy and HR policy.
- **BEC:** usually no malware or link. Verify payment changes out of band using contact details you already hold. SPF/DKIM/DMARC pass for a compromised real supplier mailbox.
- **Emerging topics:** AI-written phishing removes grammar cues; deepfakes make a familiar face or voice no proof. Judge the request and verify independently.
- **Credentials:** never reuse (credential stuffing); an MFA prompt you didn't trigger means the password is known: deny and report.
- **Remote/hybrid:** VPN on untrusted networks, privacy screen, lock when away. **BYOD:** report a lost device immediately so company data can be wiped and sessions revoked.
- **Removable media and cables:** hand found devices to security without connecting them; HID devices bypass mass-storage blocks.
- **Situational awareness:** don't hold the door for tailgaters; send visitors to reception. **OPSEC:** watch photo backgrounds, out-of-office details and public posts.

📖 Full lesson: [Security+ SY0-801 Security Awareness Training: Types, Delivery, Metrics and Topics](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-awareness-training/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

[← Back to the study guide](../README.md)
