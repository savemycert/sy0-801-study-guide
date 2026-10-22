# SY0-801 Sample Questions with Answers

20 worked practice questions for the **CompTIA Security+ (SY0-801)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [SY0-801 practice questions](https://www.savemycert.com/practice/comptia-security-plus/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide) on SaveMyCert.

## Question 1

*General Security Concepts*

**A security architect protects a public web application with a perimeter firewall, a web application firewall, host-based firewalls and endpoint detection on its servers, so that the failure of one control does not expose the application. Which of the following concepts does this design apply?** Choose one.

- **a.** Least privilege
- **b.** Zero Trust
- **c.** Defense in depth
- **d.** Separation of duties

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Least privilege limits the rights a user or process holds. The design here stacks protective layers; it does not change anyone's permissions.
- **b** ❌ Zero Trust removes implicit trust and verifies each access request. Stacking firewalls and endpoint tools is layering, not per-request verification of identity and context.
- **c** ✅ Several independent layers protect the same asset, so an attacker who defeats one still meets the next. That is the defining idea of defense in depth.
- **d** ❌ Separation of duties splits a sensitive task between people so no one can complete it alone. It concerns people and processes, not stacked technical layers.

**The concept.** Defense in depth layers multiple, ideally different, controls around an asset so that a single failure does not lead to compromise.

**Why this is correct.** The deciding detail is the stated goal: the failure of one control must not expose the application. That is the reason for layering. Zero Trust is tempting because it is also a modern architecture term, but it is about verifying every request rather than adding layers; least privilege and separation of duties are about permissions and people.

**How to reason it out**

1. Notice that several controls protect the same asset.
2. Notice the goal: no single failure exposes it.
3. Match 'layers so one failure is not fatal' to defense in depth.
4. Rule out the permission- and people-focused principles.

> **Exam tip:** Defense in depth = several layers, so one failed control is not a breach.

</details>

📖 Learn this topic: [Security+ SY0-801 Security Controls: Categories, Types, CIA, AAA and Zero Trust](https://www.savemycert.com/revision/comptia-security-plus/security-control-types-categories-cia-zero-trust/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 2

*General Security Concepts*

**An analyst finds that an attacker quietly changed the bank account numbers in a payroll file two weeks ago. No records were deleted, and nothing was copied out of the network. Which of the following security properties was primarily violated?** Choose one.

- **a.** Confidentiality
- **b.** Non-repudiation
- **c.** Availability
- **d.** Integrity

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Confidentiality is violated by disclosure. The scenario states nothing was copied out, so no one unauthorized read the data.
- **b** ❌ Non-repudiation is about proving who performed an action. The harm described is that the data itself was changed.
- **c** ❌ Availability is violated when authorized users cannot reach data or systems. The payroll file stayed accessible; it was wrong, not missing.
- **d** ✅ The data was altered without authorization, so it is no longer accurate. Unauthorized modification is a violation of integrity.

**The concept.** Integrity means data is accurate and has not been altered without authorization.

**Why this is correct.** The attacker changed values in the file. Nothing was disclosed (confidentiality) and nothing became unreachable (availability). Non-repudiation would help identify who made a change, but the property damaged by the change itself is integrity.

**How to reason it out**

1. Identify what happened to the data: it was modified.
2. Check disclosure: none, so not confidentiality.
3. Check access: still available, so not availability.
4. Unauthorized modification maps to integrity.

> **Exam tip:** Changed data = integrity; disclosed data = confidentiality; unreachable data = availability.

</details>

📖 Learn this topic: [Security+ SY0-801 Security Controls: Categories, Types, CIA, AAA and Zero Trust](https://www.savemycert.com/revision/comptia-security-plus/security-control-types-categories-cia-zero-trust/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 3

*General Security Concepts*

**A systems administrator has drafted a request to change firewall rules on production servers. Which of the following should review and authorize the request before the change is scheduled?** Choose one.

- **a.** Change advisory board
- **b.** Security operations center
- **c.** Incident response team
- **d.** Data protection officer

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The CAB is the group that reviews change requests, weighs their risk and impact, and approves, defers or rejects them before implementation is scheduled.
- **b** ❌ The SOC monitors and responds to security events. It may be told about a change, but approving changes is the CAB's role.
- **c** ❌ The incident response team handles security incidents after detection; it does not authorize planned changes.
- **d** ❌ A DPO oversees privacy compliance for personal data. It may be consulted as a stakeholder, but it is not the body that approves production changes.

**The concept.** The change advisory board (CAB) reviews and approves change requests before they are implemented.

**Why this is correct.** Formal change management routes every non-standard change through an approval process, and the body that performs that review is the change advisory board. The CAB looks at the request's impact analysis, test results, backout plan and timing, then approves, defers or rejects it. The SOC, incident response team and DPO all have security roles, but none of them is the approving authority for planned changes.

**How to reason it out**

1. Recognise that the request is a planned production change, not an incident.
2. Recall which group owns the approval step in a change management process.
3. Separate the approving body from groups that are only consulted or informed.
4. Choose the change advisory board.

> **Exam tip:** Planned changes go to the CAB for approval before they are scheduled.

</details>

📖 Learn this topic: [Security+ SY0-801 Change Management: CAB, Backout and Fail Forward](https://www.savemycert.com/revision/comptia-security-plus/security-plus-change-management-process/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 4

*Threats, Vulnerabilities, and Attacks*

**A security analyst finds that a public web server runs an outdated code library with a published flaw, and that criminal groups are scanning the internet for that flaw. Which of the following best describes the outdated library?** Choose one.

- **a.** An exploit chain
- **b.** An inherent risk
- **c.** A threat vector
- **d.** A vulnerability

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ An exploit chain is a sequence of exploits used together to compromise a system. The library contains a weakness; it is not the attack technique.
- **b** ❌ Inherent risk is the level of risk before any controls are applied, a combination of likelihood and impact. The library is one ingredient of that risk, not the risk itself.
- **c** ❌ A threat vector is the path or method an attacker uses to reach a target, such as email or an exposed service. The library is the weakness at the end of that path, not the path itself.
- **d** ✅ The outdated library is a weakness in the system that a threat could exploit, which is exactly what a vulnerability is.

**The concept.** A vulnerability is a weakness that a threat could exploit; a threat is the potential cause of harm; risk is the likelihood and impact of the two meeting.

**Why this is correct.** The library is the weakness in the organization's own system, so it is the vulnerability. The criminal groups scanning for it are the threat, and the chance that they succeed combined with the harm they would cause is the risk. A threat vector is the route an attacker uses to reach the target, and an exploit chain is a sequence of attack techniques - neither describes the weakness itself.

**How to reason it out**

1. Separate the scenario into who could cause harm and what they could take advantage of.
2. The criminal groups are the source of potential harm - the threat.
3. The outdated library is the weakness they would use - the vulnerability.
4. Risk only exists as the combination of the two, so it does not describe the library alone.

> **Exam tip:** Threat = who or what could cause harm; vulnerability = the weakness; risk = likelihood x impact.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Threat Intelligence, CVSS and CVE Explained](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-intelligence-cvss-cve/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 5

*Threats, Vulnerabilities, and Attacks*

**A company applies the vendor patch that fixes a critical flaw in its internet-facing VPN gateway. The same threat groups continue to target the company. Which of the following has changed as a direct result of the patch?** Choose one.

- **a.** The value of the assets behind the gateway
- **b.** The number of threat actors targeting it
- **c.** The impact if the gateway were breached
- **d.** The likelihood of a successful attack

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Asset value is a business property of the data and systems; fixing a flaw does not make them more or less valuable.
- **b** ❌ The patch does nothing to the attackers themselves; the stem says the same groups keep targeting the company. Threats exist independently of the organization's weaknesses.
- **c** ❌ Impact depends on what an attacker could reach and the harm it would cause, which is unchanged - the gateway still fronts the same network and data.
- **d** ✅ Patching removes the weakness the attackers would use, so the probability that an attack on the gateway succeeds drops.

**The concept.** Patching a vulnerability lowers the likelihood of a successful attack; it does not change the threat or the impact if a breach still happened.

**Why this is correct.** Risk is driven by likelihood and impact. Removing the weakness the attackers would use lowers the likelihood that an attack succeeds. The threat actors are outside the company's control and keep targeting it, and the impact of a breach is set by the gateway's position and the assets behind it, both unchanged. The tempting answer is impact, because 'less risk' feels like 'less damage', but the damage of a breach that did occur is the same.

**How to reason it out**

1. Identify what the patch actually removes: the vulnerability.
2. Ask which risk factor depends on the vulnerability: the likelihood of success.
3. Check the threat: the stem says the same groups keep targeting the company.
4. Check the impact: the assets and network behind the gateway are unchanged.

> **Exam tip:** Fixing a weakness lowers likelihood; reducing the harm of a breach (backups, segmentation) lowers impact.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Threat Intelligence, CVSS and CVE Explained](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-intelligence-cvss-cve/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 6

*Threats, Vulnerabilities, and Attacks*

**A security analyst investigating an intrusion finds that the attackers rent their ransomware to affiliates, take a percentage of each payment, and run a support portal for victims. Which of the following threat actors is most likely responsible?** Choose one.

- **a.** Hacktivist
- **b.** Competitor
- **c.** Organized crime
- **d.** Unskilled attacker

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Hacktivists attack to promote a cause and seek publicity for it; running a revenue-sharing ransomware operation with victim support is a business model, not activism.
- **b** ❌ A competitor attacks to gain market advantage over a rival, not to collect ransom payments from many unrelated victims.
- **c** ✅ A crime syndicate runs attacks as a business: affiliate programs, revenue shares and payment support are the marks of a well-organized, profit-driven criminal group.
- **d** ❌ An unskilled attacker uses tools other people built; operating and monetizing a ransomware platform for affiliates takes organization and capability they lack.

**The concept.** Crime syndicates (organized crime) treat cyberattacks as a business and are motivated by money.

**Why this is correct.** The clues describe a commercial operation: a product rented to affiliates, a share of every payment and customer-style support. That is organized crime, an external actor with funding and capability whose motivation is profit. Hacktivists want publicity for a cause, unskilled attackers lack the capability to run such a platform, and competitors target a specific rival rather than any victim who will pay.

**How to reason it out**

1. Identify what the attackers gain: a cut of ransom payments from many victims.
2. Note the business structure: affiliates, revenue sharing, support portal.
3. Match profit plus organization to a crime syndicate.
4. Rule out actors whose goals are a cause, a rival or self-taught experimentation.

> **Exam tip:** Attacks run like a business for profit point to organized crime.

</details>

📖 Learn this topic: [Security+ SY0-801 Threat Actors and Motivations](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-actors-and-motivations/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 7

*Threats, Vulnerabilities, and Attacks*

**A threat hunter finds that an intruder has held quiet access to an aerospace firm's design servers for 14 months, rotating command-and-control domains and copying small amounts of data each week. Which of the following best describes this threat source?** Choose one.

- **a.** Automated opportunistic botnet
- **b.** Advanced persistent threat
- **c.** Accidental data leak
- **d.** Drive-by download

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Botnets spread widely and monetize hosts quickly (spam, DDoS, mining); they do not quietly target one firm's design data for over a year.
- **b** ✅ Months of stealthy access, changing infrastructure to avoid blocklists and slow, steady exfiltration of design data are the defining traits of an APT.
- **c** ❌ An accidental leak has no intruder, no command-and-control and no deliberate weekly exfiltration.
- **d** ❌ A drive-by download is a one-time delivery method through a web page; it says nothing about long-term, targeted presence.

**The concept.** An advanced persistent threat is a capable, well-resourced source that gains access to a chosen target and keeps it for a long time without being noticed.

**Why this is correct.** The clues are duration (14 months), stealth (quiet access, rotating domains) and purpose (steady theft of valuable design data). That combination is an APT. A botnet is noisy and opportunistic, a drive-by download is only a delivery method, and an accidental leak involves no attacker at all.

**How to reason it out**

1. Note how long the intruder stayed: more than a year.
2. Note the effort spent staying hidden: rotating command-and-control.
3. Note the target: one firm's high-value data, taken slowly.
4. Match long, stealthy, targeted presence to an APT.

> **Exam tip:** Long dwell time + stealth + a chosen high-value target = advanced persistent threat.

</details>

📖 Learn this topic: [Security+ SY0-801 Threat Vectors and Attack Sources](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-vectors-and-sources/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 8

*Threats, Vulnerabilities, and Attacks*

**A vulnerability scan shows that a file server is missing a security update that the vendor released three months ago for a remotely exploitable flaw. Which of the following best describes this vulnerability?** Choose one.

- **a.** Unpatched system
- **b.** Zero-day
- **c.** Misconfiguration
- **d.** Unsupported product

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The fix exists and is available, but it has not been installed on this server. That gap between release and installation is what makes a system unpatched.
- **b** ❌ A zero-day has no vendor fix yet. Here the vendor released the update three months ago, so the flaw is no longer a zero-day.
- **c** ❌ A misconfiguration is an insecure setting. The finding is a missing vendor update, not a setting that was chosen badly.
- **d** ❌ An unsupported product no longer receives fixes from its vendor. This vendor is still issuing updates for the file server software.

**The concept.** An unpatched system is one where the vendor has released a fix but it has not been applied.

**Why this is correct.** The scan reports a missing update that the vendor has already published. The weakness is the organization's failure to install an available fix, which is the definition of an unpatched system. A zero-day has no fix yet, an unsupported product will not get one, and a misconfiguration is a settings problem rather than missing code.

**How to reason it out**

1. Ask whether a vendor fix exists for this flaw.
2. A fix was released three months ago, so it exists.
3. Ask whether it has been applied: the scan says it has not.
4. Fix available but not installed means an unpatched system.

> **Exam tip:** Fix exists but is not installed = unpatched; no fix yet = zero-day; no fix ever = unsupported.

</details>

📖 Learn this topic: [Security+ SY0-801 Vulnerability Types and Attack Surfaces](https://www.savemycert.com/revision/comptia-security-plus/security-plus-vulnerability-types-attack-surfaces/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 9

*Security Architecture*

**A development team deploys code that runs only when an event triggers it. The team never provisions, sizes or patches the underlying hosts. Which of the following architecture models is the team using?** Choose one.

- **a.** Microservices
- **b.** Serverless
- **c.** Infrastructure as Code
- **d.** Private cloud

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Microservices split an application into independent services, but those services can still run on hosts or containers the team provisions and patches.
- **b** ✅ Serverless code runs on demand in response to events, and the provider provisions, scales and patches everything beneath the code.
- **c** ❌ IaC describes infrastructure in templates; the team still owns the servers it deploys, so it does not remove host provisioning or patching.
- **d** ❌ A private cloud is a deployment model for infrastructure used by one organization; someone in that organization or its host still manages the servers.

**The concept.** Serverless computing runs event-driven code without the customer managing any servers.

**Why this is correct.** The two clues are event-triggered execution and no host management at all. That is serverless: the provider runs and patches the hosts, operating system and runtime, and the customer supplies only code and configuration. Microservices and IaC are design and deployment approaches that still leave servers in the customer's hands, and a private cloud is a deployment model, not an execution model.

**How to reason it out**

1. Note that the code runs only when an event triggers it.
2. Note that the team manages no hosts at all.
3. Match event-driven code with no server management to serverless.
4. Rule out options that describe design style, deployment tooling or a deployment model.

> **Exam tip:** Event-driven code with no servers to manage is serverless.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Security Architecture Models: Cloud, On-Premises, OT and Segmentation](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-architecture-models/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 10

*Security Architecture*

**A company moves its order-processing workload from virtual machines it manages to a serverless platform. Which of the following security tasks remains the company's responsibility after the move?** Choose one.

- **a.** Patching the host operating system
- **b.** Scaling server capacity for peak demand
- **c.** Function code and access permissions
- **d.** Maintaining the hypervisor hosts

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ In serverless the provider patches the operating system beneath the functions; the customer no longer has access to it.
- **b** ❌ The platform runs more function instances automatically as events arrive; the customer only sets limits such as concurrency, not the underlying capacity.
- **c** ✅ The customer still writes the function code and decides what each function is allowed to access, so code flaws and over-broad permissions remain its problem.
- **d** ❌ Hypervisors and physical hosts belong to the provider in every cloud model, serverless included.

**The concept.** Serverless shifts infrastructure, OS and runtime maintenance to the provider; the customer keeps its code, data and permissions.

**Why this is correct.** Moving to serverless removes every layer below the code from the customer's control: the physical hosts, hypervisor, operating system and managed runtime are maintained by the provider, and the platform scales capacity on its own. What the company still owns is the function itself, meaning secure code, input validation and the permissions the function runs with. The OS patching option is tempting because the company patched it on virtual machines, but that duty moved to the provider.

**How to reason it out**

1. List what the company managed on virtual machines: OS, runtime, code and permissions.
2. Remove the layers a serverless provider takes over: hosts, hypervisor, OS and runtime.
3. What remains is the function code and the permissions it uses.

> **Exam tip:** In serverless you secure the code and its permissions; the provider secures everything underneath.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Security Architecture Models: Cloud, On-Premises, OT and Segmentation](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-architecture-models/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 11

*Security Architecture*

**A network team needs a device that can drop malicious packets arriving from the internet before they reach internal hosts. Which of the following placements of an IPS meets this requirement?** Choose one.

- **a.** Inline behind the edge firewall
- **b.** On a SPAN port of the core switch
- **c.** As an agent on each workstation
- **d.** On a passive tap at the core

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Inline placement puts the IPS in the traffic path, so it can drop a malicious packet before forwarding it to internal hosts.
- **b** ❌ A SPAN port sends the IPS copies of traffic. The original packets are already on their way, so the device can alert but cannot drop them.
- **c** ❌ A host agent acts only after traffic has reached the workstation, which is too late for a requirement to stop packets before they reach internal hosts.
- **d** ❌ A passive tap also delivers copies only; nothing the sensor does stops the original packets.

**The concept.** Where a security device sits decides what it can do: inline devices can block, devices fed copies of traffic can only detect.

**Why this is correct.** Blocking requires the device to be in the path of the traffic so that every packet passes through it. Behind the edge firewall, an inline IPS sees all inbound traffic and can drop malicious packets. SPAN ports and taps send copies, which makes the device an IDS in effect, and a host agent only sees traffic after it has reached the internal host.

**How to reason it out**

1. Note the requirement: drop packets, not just alert.
2. Recall that only an inline device can drop traffic.
3. Note that the drop must happen before traffic reaches internal hosts.
4. Choose the inline position at the network edge.

> **Exam tip:** To block, a device must be inline; SPAN ports and taps only allow detection.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Securing Infrastructure: Zones, Zero Trust, VPNs and Failure Modes](https://www.savemycert.com/revision/comptia-security-plus/security-plus-securing-infrastructure-zero-trust/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 12

*Security Architecture*

**A security analyst is cataloguing sensitive data. Customer records sit in relational database tables, while signed contracts are stored as scanned PDF images on a file share. Which of the following best describes the scanned contracts?** Choose one.

- **a.** Structured data
- **b.** Unstructured data
- **c.** Data in transit
- **d.** Semi-structured data

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Structured data follows a fixed schema of rows and named fields, like the database tables; a scanned image of a contract has no such fields.
- **b** ✅ Scanned documents, images, email and recordings have no predefined data model, which makes them unstructured data.
- **c** ❌ Files sitting on a file share are stored, not moving across a network, so they are not in transit.
- **d** ❌ Semi-structured data carries tags or keys, as JSON or XML does; a scanned image of a contract has none.

**The concept.** Structured data fits a predefined schema; unstructured data such as documents, images and recordings does not.

**Why this is correct.** The database records are structured because every value sits in a defined field. A scanned contract is an image of a document with no field layout and no tags or keys, so it is unstructured rather than semi-structured. Data in transit is a data state, not a data type, and stored files are at rest anyway.

**How to reason it out**

1. Ask whether the data fits a fixed set of named fields.
2. If not, ask whether it at least carries tags or keys, as JSON or XML does.
3. A scanned image has neither, so it is unstructured.
4. Separate data types (structured/semi-structured/unstructured) from data states (rest/transit/use).

> **Exam tip:** No fixed fields, no schema: documents, images and recordings are unstructured data.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Data Protection: States, Classifications, Methods and Roles](https://www.savemycert.com/revision/comptia-security-plus/security-plus-data-protection-concepts/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 13

*Security Operations*

**A security team places a spreadsheet named admin-passwords.xlsx on a busy file share. No employee has a reason to open it, and any attempt to open it raises an alert. Which of the following has the team deployed?** Choose one.

- **a.** Honeyfile
- **b.** Honeypot
- **c.** Canary account
- **d.** Honeytoken

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A honeyfile is a decoy file with a tempting name; because no legitimate user needs it, any access is a strong sign of an intruder browsing the share.
- **b** ❌ A honeypot is a decoy system or service that attracts attackers; the team planted a file on an existing share, not a fake host.
- **c** ❌ A canary account is a decoy user account that alerts on any sign-in attempt; nothing here involves an account.
- **d** ❌ A honeytoken is a fake piece of data or credential, such as a bogus record or API key, that alerts when it is used or appears elsewhere; here the decoy is a whole file that alerts when opened.

**The concept.** Deception technology plants decoys that legitimate users never touch, so any interaction is a high-confidence alert.

**Why this is correct.** The decoy is a single file on a real file share, and the alert fires when someone opens it. That is a honeyfile. A honeytoken is a fake credential or data value tracked when it is used, a honeypot is a fake system, and a canary account is a fake user account; all are deception tools, but only the honeyfile is a decoy file.

**How to reason it out**

1. Identify what the decoy is: a file.
2. Note where it lives: on a real share, not a fake system.
3. Match a decoy file that alerts on access to a honeyfile.

> **Exam tip:** Decoy file = honeyfile; decoy data or credential = honeytoken; decoy system = honeypot; decoy user = canary account.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Mitigating Controls: Firewalls, IDS/IPS, EDR, NAC and Email Security](https://www.savemycert.com/revision/comptia-security-plus/security-plus-mitigating-controls-techniques/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 14

*Security Operations*

**After a breach, a security team wants early warning if an intruder sprays common passwords against every username it can enumerate. The alert must produce almost no false positives, and the team cannot add any new hosts to the network. Which of the following should the team deploy?** Choose one.

- **a.** Honeytoken in a shared document
- **b.** Honeyfile on a file share
- **c.** Honeypot server
- **d.** Canary account

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A planted credential alerts only when someone copies and uses it; a spray tries common passwords against real usernames and never touches the planted credential, so it would stay silent.
- **b** ❌ A honeyfile alerts when a decoy file is opened; a password spray against accounts never opens a file, so it would stay silent.
- **c** ❌ A honeypot could attract an intruder, but it is an additional decoy system, which the team cannot add.
- **d** ✅ A decoy directory account that no person or service uses alerts on any authentication attempt against it, which is exactly what a password spray touches, and it needs no new host.

**The concept.** A canary account is a realistic-looking but unused account whose every sign-in attempt is suspicious.

**Why this is correct.** Two requirements decide this. The activity to detect is password guessing against existing usernames, which rules out the honeyfile (a spray never opens a file) and the honeytoken (a spray never uses a planted credential). The team cannot add hosts, which rules out the honeypot server. A canary account lives in the existing directory, so an enumerating spray reaches it, and because nobody legitimately uses it, any sign-in attempt against it is a near-certain sign of hostile activity.

**How to reason it out**

1. Name the attacker behaviour: guessing common passwords against enumerated usernames.
2. Drop decoys the behaviour never touches: a file, or a planted credential the spray does not know about.
3. Drop decoys that need new systems: a honeypot server.
4. Choose the decoy that sits inside the existing directory: a canary account.

> **Exam tip:** To catch credential attacks without new hardware, plant a canary account and alert on any use of it.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Mitigating Controls: Firewalls, IDS/IPS, EDR, NAC and Email Security](https://www.savemycert.com/revision/comptia-security-plus/security-plus-mitigating-controls-techniques/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 15

*Security Operations*

**A company has approved the purchase of 200 laptops. Before handing them out, the IT team records each serial number against the employee who will receive it. Which of the following stages does this describe?** Choose one.

- **a.** Acquisition/procurement
- **b.** Assignment/accounting
- **c.** Planning/scoping
- **d.** Monitoring/asset tracking

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Procurement covers buying the laptops through the approved process; the purchase is already approved here.
- **b** ✅ Recording which employee holds which serial number is accounting for the asset at the moment it is assigned.
- **c** ❌ Planning happens before the purchase is approved: it decides what is needed and the security requirements, not who holds each device.
- **d** ❌ Monitoring follows the asset during its working life, such as discovery scans or audits, after it has been issued.

**The concept.** The asset management life cycle runs planning/scoping, acquisition/procurement, assignment/accounting, monitoring/asset tracking and disposal/decommissioning.

**Why this is correct.** Linking each serial number to the person who will hold it is assignment/accounting: it creates the record of who is accountable for the asset. Planning and procurement come before this point, and monitoring is the ongoing tracking that relies on the record made here.

**How to reason it out**

1. Note that the purchase is already approved, so planning and procurement are done.
2. Note the activity: tying a device to a named person.
3. Match recording custody to assignment/accounting.
4. Rule out monitoring, which tracks the asset after it is issued.

> **Exam tip:** Recording who holds which asset is assignment/accounting.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Asset Management Life Cycle: Procurement, Tracking and Secure Disposal](https://www.savemycert.com/revision/comptia-security-plus/security-plus-asset-management-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 16

*Security Operations*

**A systems administrator wants vulnerability scans to report missing operating system patches and insecure local settings on each server, not only what is exposed on the network. Which of the following should the administrator configure?** Choose one.

- **a.** Port scan
- **b.** Credentialed scan
- **c.** External scan
- **d.** Non-credentialed scan

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A port scan lists open ports and listening services; it does not assess patches or configuration.
- **b** ✅ Logging in with an account lets the scanner read installed software, patch levels and local configuration directly.
- **c** ❌ An external scan runs from outside the perimeter and shows internet-facing exposure, not each server's local patch state.
- **d** ❌ Without an account the scanner sees only network-exposed services and banners; it cannot read installed packages or local settings.

**The concept.** Credentialed scans authenticate to the target and inspect it from the inside; non-credentialed scans see only what the network exposes.

**Why this is correct.** Missing patches and local settings live on the host: in the package database, registry and configuration files. Only a scan that logs in can read them reliably. Non-credentialed and external scans infer versions from what services announce, and a port scan does not assess vulnerabilities at all.

**How to reason it out**

1. Note where the requested data lives: on the host, not on the wire.
2. Ask which scan can read local files and package lists.
3. Choose the scan that authenticates to the target.
4. Rule out views limited to exposed services.

> **Exam tip:** To see patch levels and local settings, give the scanner credentials.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Vulnerability Management: Scanning, Prioritization, Remediation and Disclosure](https://www.savemycert.com/revision/comptia-security-plus/security-plus-vulnerability-management/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 17

*Security Operations*

**A network engineer wants a record of which internal hosts connected to which external addresses, on which ports, and how many bytes each conversation moved. Packet contents must not be stored. Which of the following should the engineer collect?** Choose one.

- **a.** Full packet captures
- **b.** Syslog event messages
- **c.** SNMP interface counters
- **d.** NetFlow records

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A full capture would answer the question, but it stores every packet's payload, which the stem rules out.
- **b** ❌ Syslog carries device and application events; it is not a per-conversation record of addresses, ports and byte counts.
- **c** ❌ SNMP counters give totals per interface, such as bytes in and out, not which hosts talked to which addresses.
- **d** ✅ NetFlow exports one record per flow with source and destination addresses, ports, protocol, byte and packet counts and timestamps, and it carries no payload.

**The concept.** NetFlow summarises traffic as flows: who talked to whom, on which port, for how long and how much, without the contents.

**Why this is correct.** The requirement lists exactly the fields of a flow record (addresses, ports, bytes) and forbids storing contents. NetFlow meets both. A packet capture holds the same facts plus the payload, so it breaks the storage rule; SNMP counters are aggregate per interface; syslog records events rather than conversations.

**How to reason it out**

1. List what must be recorded: endpoints, ports, byte counts.
2. Note the constraint: no packet contents.
3. Match conversation metadata without payload to NetFlow.

> **Exam tip:** NetFlow = who, where, which port, how much. Never what was said.

</details>

📖 Learn this topic: [Security+ SY0-801 Security Monitoring and Alerting: SIEM, Logs, NetFlow, SNMP and SCAP](https://www.savemycert.com/revision/comptia-security-plus/security-plus-security-monitoring-and-alerting/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 18

*Security Program Management and Oversight*

**A document approved by the board states that company data must be protected on every mobile device and makes the CISO responsible for enforcement. It names no products or settings. Which of the following best describes this document?** Choose one.

- **a.** Standard
- **b.** Guideline
- **c.** Policy
- **d.** Procedure

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A standard would set specific, measurable requirements, such as a named encryption algorithm or minimum setting; this document names none.
- **b** ❌ A guideline is advisory, but this document says data must be protected and assigns enforcement, so it is mandatory.
- **c** ✅ A policy states management's mandatory intent and assigns responsibility and authority without prescribing technologies or steps.
- **d** ❌ A procedure lists the steps to carry out a task; this document contains no steps at all.

**The concept.** Governance documents form a hierarchy: policies state mandatory intent, standards set measurable requirements, procedures give steps, guidelines advise.

**Why this is correct.** The document is approved by top leadership, is mandatory, assigns responsibility to the CISO and deliberately avoids naming products or settings. That combination of high-level intent plus authority is what defines a policy. A standard would add measurable specifics, a procedure would add steps, and a guideline would be optional.

**How to reason it out**

1. Note who approved it: senior leadership.
2. Note that it is mandatory and assigns responsibility.
3. Note that it names no technology, setting or step.
4. Match high-level mandatory intent with authority to a policy.

> **Exam tip:** Policy = what and who, mandatory, no technical detail.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Policies, Standards, Procedures and Guidelines](https://www.savemycert.com/revision/comptia-security-plus/security-plus-governance-policies-standards-procedures/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 19

*Security Program Management and Oversight*

**A security team is preparing secure settings for employees' personal home routers used for remote work. The company does not own the routers and has no authority to require any configuration. Which of the following documents should the team issue?** Choose one.

- **a.** Procedure
- **b.** Policy
- **c.** Guideline
- **d.** Standard

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A procedure is a mandatory set of steps for performing a task, not optional advice to employees.
- **b** ❌ A policy states mandatory intent backed by authority, which the company does not have over personal routers.
- **c** ✅ A guideline gives recommended practice that people may follow; it fits when the organization cannot mandate the outcome.
- **d** ❌ A standard is mandatory, and the team has no authority to require settings on equipment it does not own.

**The concept.** Guidelines are the only advisory artifact in the governance hierarchy; policies, standards and procedures are mandatory.

**Why this is correct.** Because the company cannot require any configuration on routers it does not own, the document can only recommend. That is a guideline. Standards, policies and procedures all carry a mandatory expectation that the company could not enforce here.

**How to reason it out**

1. Identify the deciding constraint: no authority to require anything.
2. Recall which governance documents are mandatory: policies, standards, procedures.
3. Recall which is advisory: guidelines.
4. Choose the advisory document.

> **Exam tip:** If compliance can only be recommended, the document is a guideline.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Policies, Standards, Procedures and Guidelines](https://www.savemycert.com/revision/comptia-security-plus/security-plus-governance-policies-standards-procedures/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

## Question 20

*Security Program Management and Oversight*

**A company buys a cyber insurance policy that pays for breach notification costs and legal fees after a data breach. Which of the following risk treatments does this represent?** Choose one.

- **a.** Risk transfer
- **b.** Risk mitigation
- **c.** Risk avoidance
- **d.** Risk acceptance

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Insurance shifts the financial consequence of a covered loss to the insurer in exchange for a premium.
- **b** ❌ Mitigating lowers likelihood or impact with controls; an insurance payout does not make a breach less likely or less damaging to the data.
- **c** ❌ Avoiding means stopping the activity that creates the risk; the company still stores and processes the data.
- **d** ❌ Accepting means the organization absorbs the loss itself; buying a policy moves part of that loss to someone else.

**The concept.** Risk treatment options are transfer, accept, avoid and mitigate.

**Why this is correct.** Insurance is the textbook example of transferring risk: the financial impact of a covered event is moved to a third party. The breach can still happen and the data can still be exposed, so it is not mitigation, and because the company keeps doing the activity, it is not avoidance.

**How to reason it out**

1. Ask what the action changes: likelihood, impact, the activity itself, or who pays.
2. Insurance changes who pays for the loss.
3. Moving a loss to another party is transferring.

> **Exam tip:** Insurance and contractual indemnity transfer the financial side of a risk; they do not stop the event.

</details>

📖 Learn this topic: [CompTIA Security+ SY0-801 Risk Management: Risk Analysis, Treatment, BIA and SLE, ALE and ARO](https://www.savemycert.com/revision/comptia-security-plus/security-plus-risk-management-ale-sle-aro/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

---

[← Back to the SY0-801 study guide](README.md)
