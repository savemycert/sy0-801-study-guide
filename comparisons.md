# SY0-801 Commonly Confused Services and Concepts

Side-by-side comparisons of the SY0-801 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: General Security Concepts](#domain-1-general-security-concepts)
- [Domain 2: Threats, Vulnerabilities, and Attacks](#domain-2-threats-vulnerabilities-and-attacks)
- [Domain 3: Security Architecture](#domain-3-security-architecture)
- [Domain 4: Security Operations](#domain-4-security-operations)
- [Domain 5: Security Program Management and Oversight](#domain-5-security-program-management-and-oversight)

## Domain 1: General Security Concepts

### Control category vs control type

|           | Category                                     | Type                                                                  |
| --------- | -------------------------------------------- | --------------------------------------------------------------------- |
| Describes | How the control is implemented and by whom   | What it does relative to the event                                    |
| Values    | Technical, managerial, operational, physical | Preventive, deterrent, detective, corrective, compensating, directive |
| Example   | Screen lock = technical                      | Screen lock = preventive                                              |
| Exam cue  | "enforced by", "performed by", "policy"      | "blocks", "alerts", "restores", "instead of"                          |

**Remember:** every control has one of each, decided independently. Distractors often get one axis right.

### Deterrent vs preventive vs directive

|                   | Deterrent                    | Preventive                       | Directive                    |
| ----------------- | ---------------------------- | -------------------------------- | ---------------------------- |
| How it works      | Makes the attempt look risky | Physically or logically stops it | Tells people what to do      |
| Works if ignored? | No                           | Yes                              | No                           |
| Examples          | Warning sign, dummy camera   | Lock, firewall rule, lockout     | Clean-desk procedure, policy |

**Remember:** ask whether it still works when the attacker ignores it. Only preventive does.

### Authentication vs authorization vs accounting

|                    | Authentication               | Authorization                       | Accounting                              |
| ------------------ | ---------------------------- | ----------------------------------- | --------------------------------------- |
| Question           | Can you prove who you are?   | What may you do?                    | What did you do?                        |
| Failure looks like | Attacker acts as a real user | User reaches data beyond their job  | Logs missing or editable by the subject |
| Example            | Password plus token          | Role permissions, per-object checks | TACACS+ logs, session records           |

**Remember:** a denial after a successful sign-in is authorization. Identification (the claim) comes before all three.

### Backout vs fail forward

|             | Backout (roll back)                            | Fail forward                                        |
| ----------- | ---------------------------------------------- | --------------------------------------------------- |
| Action      | Restore the pre-change known-good state        | Keep the change and deploy a fix                    |
| Needs       | A tested restore point taken before the change | An identified fix, through change control           |
| Choose when | Badly broken, no fix, backout fits the window  | Rollback would reopen a flaw or restore stale rules |

**Remember:** a rollback must be safe, not just possible. Fail forward is not fail-open.

### Impact analysis vs business impact analysis vs gap analysis

|          | Impact analysis       | BIA                                   | Gap analysis                      |
| -------- | --------------------- | ------------------------------------- | --------------------------------- |
| Scope    | One proposed change   | The organization's critical functions | Current vs target state           |
| Used for | Approving that change | Continuity and DR planning (RTO/RPO)  | Planning improvements, compliance |

**Remember:** a change request carries an impact analysis, never a BIA.

### CRL vs OCSP vs OCSP stapling

|              | CRL                                 | OCSP                          | OCSP stapling                          |
| ------------ | ----------------------------------- | ----------------------------- | -------------------------------------- |
| Client gets  | Full signed list of revoked serials | Signed status of one cert     | Signed status inside the TLS handshake |
| Freshness    | As of last publication              | Current                       | As of the server's last fetch          |
| Privacy cost | None per site                       | CA sees which sites you visit | None                                   |

**Remember:** stapled responses are still CA-signed, so the server can't forge them. Soft-fail clients accept a missing answer.

### Wildcard vs SAN certificate

|                      | Wildcard                               | SAN                         |
| -------------------- | -------------------------------------- | --------------------------- |
| Covers               | Any one label at the leftmost position | A fixed list of named hosts |
| Future hosts         | Yes, one level deep                    | No, reissue to add          |
| Apex or deeper names | No                                     | Yes, if listed              |

**Remember:** a wildcard can be one entry in a SAN list. Validation level (DV/OV/EV) is unrelated to which names are covered.

### TPM vs HSM vs KMS vs secure enclave

|          | TPM                              | HSM                              | KMS                          | Secure enclave          |
| -------- | -------------------------------- | -------------------------------- | ---------------------------- | ----------------------- |
| Form     | Chip in one computer             | Appliance or card                | Central service              | Isolated processor area |
| Serves   | That one machine                 | Many servers, high volume        | Many apps' key lifecycle     | That one device         |
| Exam cue | "measured boot", "seal disk key" | "CA signing key", "payment keys" | "rotation", "central policy" | "phone biometrics"      |

**Remember:** the TPM measures and seals; it does not do bulk encryption.

### Salting vs key stretching vs pepper

|          | Salt                          | Key stretching                 | Pepper                           |
| -------- | ----------------------------- | ------------------------------ | -------------------------------- |
| Secret?  | No, stored with the hash      | Not a secret, an algorithm     | Yes, kept outside the database   |
| Defeats  | Rainbow tables, visible reuse | Fast guessing                  | Cracking with the database alone |
| Examples | Random per-account value      | bcrypt, PBKDF2, scrypt, Argon2 | Secret in an HSM                 |

**Remember:** salts add no work per guess, so weak passwords still fall without key stretching.

## Domain 2: Threats, Vulnerabilities, and Attacks

### CVE vs CWE vs CVSS vs EPSS vs KEV

|         | CVE                  | CWE                    | CVSS                    | EPSS                             | CISA KEV             |
| ------- | -------------------- | ---------------------- | ----------------------- | -------------------------------- | -------------------- |
| Answers | Which specific flaw? | What kind of weakness? | How severe?             | How likely is exploitation soon? | Is it exploited now? |
| Output  | An identifier        | A weakness type        | 0.0–10.0 score + vector | Probability 0–1                  | Catalog entry        |

**Remember:** CVSS is severity, not risk. KEV is a fact about the present; EPSS is a forecast.

### Financial vs extortion

|                 | Financial                                | Extortion                                    |
| --------------- | ---------------------------------------- | -------------------------------------------- |
| How money comes | Taken directly                           | Demanded under threat                        |
| Victim contact  | None needed                              | Demand, deadline or ransom note              |
| Examples        | Card theft, payment fraud, cryptojacking | Ransomware, pay-or-we-leak, pay-to-stop DDoS |

**Remember:** if the harm is presented as avoidable or reversible on payment, it is extortion, whatever started it.

### Hacktivist vs terrorist vs state-sponsored

|           | Hacktivist            | Terrorist                 | State-sponsored            |
| --------- | --------------------- | ------------------------- | -------------------------- |
| Goal      | Publicity for a cause | Fear and harm             | National interest          |
| Publicity | Claims and manifestos | Publicizes threat of more | Silent, long covert access |
| Funding   | Low to moderate       | Varies                    | Highest                    |

**Remember:** the target doesn't decide the label; the intent does.

### Macro vs RTF vs PDF attachments

|           | Office macro             | RTF                                 | PDF                                         |
| --------- | ------------------------ | ----------------------------------- | ------------------------------------------- |
| Mechanism | VBA after Enable Content | Embedded object exploits a parser   | JavaScript, launch actions, reader exploits |
| User sees | "Enable Content" lure    | Often nothing                       | A normal document or a link prompt          |
| Fix       | Block internet macros    | Patch, block Office child processes | Disable reader JavaScript                   |

**Remember:** RTF cannot hold macros, so macro blocking doesn't protect against it.

### Replay vs relay vs cloning

|                                | Cloning / skimming             | Replay                            | Relay                                |
| ------------------------------ | ------------------------------ | --------------------------------- | ------------------------------------ |
| What happens                   | Static ID copied to a new card | Recorded signal played back later | Live exchange forwarded in real time |
| Stopped by challenge-response? | Yes                            | Yes                               | No                                   |

**Remember:** a relay never reuses anything, so only distance bounding, confirmation or shielding stops it.

### Zero-day vs unpatched vs unsupported vs obsolete

|          | Zero-day             | Unpatched                   | Unsupported             | Obsolete                      |
| -------- | -------------------- | --------------------------- | ----------------------- | ----------------------------- |
| Fix      | Not released         | Released, not applied       | Never, for this version | May exist, irrelevant         |
| Exam cue | "no patch available" | "update released weeks ago" | "end of support"        | "can't run modern encryption" |

**Remember:** ask whether a fix exists right now and whether it is installed.

### Unmanaged system vs shadow IT vs rogue device

|            | Unmanaged system                       | Shadow IT                           | Rogue device                         |
| ---------- | -------------------------------------- | ----------------------------------- | ------------------------------------ |
| Approved?  | Yes                                    | No                                  | No                                   |
| What it is | Known asset outside management tools   | Unapproved service adopted by staff | Unauthorized hardware on the network |
| Found by   | Inventory vs enrollment reconciliation | CASB discovery                      | NAC, wireless surveys                |

**Remember:** approved but unmanaged is not shadow IT.

### Worm vs virus vs trojan

|             | Worm                        | Virus                  | Trojan                      |
| ----------- | --------------------------- | ---------------------- | --------------------------- |
| User action | None                        | Runs the infected file | Installs the wanted program |
| Spreads by  | Vulnerable network services | Shared infected files  | Doesn't self-spread         |

**Remember:** "no user action, many hosts in minutes" is a worm.

### Rootkit vs fileless malware

|          | Rootkit                                       | Fileless                                       |
| -------- | --------------------------------------------- | ---------------------------------------------- |
| Trick    | Makes the OS's own tools lie                  | Runs in memory through built-in tools          |
| Evidence | Cross-view mismatch, unexpected kernel driver | Encoded PowerShell, Run-key or WMI persistence |
| Response | Rebuild                                       | Behaviour and command-line logging             |

**Remember:** trust evidence gathered outside the infected OS.

### DNS cache poisoning vs domain hijacking vs ARP spoofing

|                 | Cache poisoning            | Domain hijacking                          | ARP spoofing                 |
| --------------- | -------------------------- | ----------------------------------------- | ---------------------------- |
| What's wrong    | A resolver's cached record | The registration or authoritative records | IP-to-MAC mapping on the LAN |
| Who is affected | Users of that resolver     | Everyone on the internet                  | Hosts on that segment        |

**Remember:** check whether the authoritative server's answer is still correct.

### CSRF vs SSRF

|                       | CSRF                                         | SSRF                          |
| --------------------- | -------------------------------------------- | ----------------------------- |
| Who sends the request | The victim's browser                         | The application server        |
| Typical target        | A state change where the victim is logged in | Internal URLs, cloud metadata |

**Remember:** "browser" → CSRF, "server fetches" → SSRF.

### Password spraying vs brute force

|          | Brute force                 | Password spraying            |
| -------- | --------------------------- | ---------------------------- |
| Pattern  | Many passwords, one account | Few passwords, many accounts |
| Lockouts | Usually                     | Avoided deliberately         |

**Remember:** one or two failures on hundreds of accounts with no lockouts is spraying.

### Poisoning vs model manipulation vs evasion

|         | Poisoning              | Model manipulation         | Evasion                               |
| ------- | ---------------------- | -------------------------- | ------------------------------------- |
| When    | Training or retraining | After training             | At inference                          |
| Touches | Data, labels, feedback | Weights, file, threshold   | Inputs only                           |
| Defence | Data provenance        | Signed models, hash checks | Adversarial testing, layered controls |

**Remember:** if data and model both match their trusted versions, it was evasion.

### Prompt injection vs jailbreaking

|           | Prompt injection               | Jailbreaking                        |
| --------- | ------------------------------ | ----------------------------------- |
| Defeats   | The application's instructions | The model's built-in safety rules   |
| Text from | User or third-party content    | The user's own prompts              |
| Outcome   | AI acts for the attacker       | AI produces content it would refuse |

**Remember:** indirect injection hides instructions in content the AI reads for someone else.

## Domain 3: Security Architecture

### Public vs private vs community vs hybrid cloud

|          | Public                         | Private                           | Community                        | Hybrid                        |
| -------- | ------------------------------ | --------------------------------- | -------------------------------- | ----------------------------- |
| Tenancy  | Anyone                         | One organization                  | A closed group with shared rules | A connected mix               |
| Key risk | Shared, uninspectable hardware | Cost; hypervisor duty if self-run | Still shared among members       | The link between environments |

**Remember:** private means single tenant, whether it sits in your building or a provider's.

### IaaS vs PaaS vs SaaS vs serverless

|                 | IaaS                | PaaS                | SaaS                | Serverless                                |
| --------------- | ------------------- | ------------------- | ------------------- | ----------------------------------------- |
| You patch       | Guest OS and up     | Your code only      | Nothing             | Function code only                        |
| You always keep | Data, users, access | Data, users, access | Data, users, access | Data, users, access, function permissions |

**Remember:** responsibility follows control. Only the party who can change a layer can patch it.

### Logical vs physical segmentation vs air gap

|                  | Logical                               | Physical                      | Air gap                        |
| ---------------- | ------------------------------------- | ----------------------------- | ------------------------------ |
| How              | VLANs, ACLs, SDN on shared gear       | Separate switches and cabling | No connection at all           |
| Controlled links | Yes                                   | Yes (gateways, firewalls)     | None; media only               |
| Weakness         | One misconfiguration bridges segments | Cost, physical changes        | Removable media, slow patching |

**Remember:** any link, even a data diode, means it is not an air gap.

### Inline vs passive placement

|           | Inline                    | Passive (SPAN or tap) |
| --------- | ------------------------- | --------------------- |
| Receives  | Real packets              | Copies                |
| Can block | Yes                       | No, alert only        |
| Devices   | Firewall, IPS, WAF, proxy | IDS, packet capture   |

**Remember:** an IPS on a SPAN port is an IDS.

### Full tunnel vs split tunnel

|            | Full tunnel                         | Split tunnel                 |
| ---------- | ----------------------------------- | ---------------------------- |
| Traffic    | Everything through the VPN          | Only chosen destinations     |
| Inspection | Company proxy, filters, DLP see all | Direct traffic bypasses them |
| Cost       | Concentrator carries everything     | Saves bandwidth              |

**Remember:** internal traffic always stays in the tunnel.

### IPsec ESP vs AH

|                | ESP                | AH                                   |
| -------------- | ------------------ | ------------------------------------ |
| Encryption     | Yes                | No                                   |
| Integrity      | Yes                | Yes                                  |
| Packet capture | Unreadable payload | Readable payload, verified integrity |

**Remember:** confidentiality needs ESP; hiding internal addresses also needs tunnel mode.

### SFTP vs FTPS

|             | SFTP                      | FTPS                         |
| ----------- | ------------------------- | ---------------------------- |
| Built on    | SSH                       | FTP plus TLS                 |
| Connections | One                       | Control plus data port range |
| Fits        | Single-port firewall rule | FTP-only client              |

**Remember:** SFTP is not FTP at all.

### Fail-open vs fail-closed

|          | Fail-open                  | Fail-closed                |
| -------- | -------------------------- | -------------------------- |
| On fault | Traffic passes uninspected | Traffic stops              |
| Favours  | Availability               | Confidentiality, integrity |

**Remember:** the choice is per system, by business priority. For locks, fail-safe releases (life safety) and fail-secure stays locked.

### Hashing vs encryption vs tokenization vs masking

|             | Hashing              | Encryption        | Tokenization                        | Masking                                  |
| ----------- | -------------------- | ----------------- | ----------------------------------- | ---------------------------------------- |
| Reversible? | No                   | Yes, with the key | Yes, only via the vault             | Dynamic: stored value intact; static: no |
| Typical use | Passwords, integrity | Confidentiality   | Keep using an ID without holding it | Hide display or build test data          |

**Remember:** tokens have no mathematical link to the original, so stolen tokens have nothing to decrypt and token-only systems can drop out of compliance scope.

### Anonymization vs pseudonymization

|                           | Anonymization | Pseudonymization              |
| ------------------------- | ------------- | ----------------------------- |
| Way back to identity      | None          | Mapping or key held somewhere |
| Personal data under GDPR? | No            | Yes                           |
| Records linkable?         | Usually not   | Yes                           |

**Remember:** if any team holds the lookup table, it is pseudonymized.

### Data owner vs custodian vs steward

|        | Owner                             | Custodian               | Steward                         |
| ------ | --------------------------------- | ----------------------- | ------------------------------- |
| Role   | Decides classification and access | Implements the controls | Keeps data accurate and labeled |
| Holder | Senior business leader            | IT or DB administrator  | Data analyst                    |

**Remember:** the owner decides, the custodian does.

### Geofencing vs data location vs data placement

|       | Geofencing              | Data location           | Data placement            |
| ----- | ----------------------- | ----------------------- | ------------------------- |
| About | Where the device is now | Jurisdiction of storage | Which systems may hold it |

**Remember:** a rule naming a country is location; a rule naming servers or segments is placement.

### RTO vs RPO vs MTTR vs MTBF

|          | RTO              | RPO               | MTTR             | MTBF              |
| -------- | ---------------- | ----------------- | ---------------- | ----------------- |
| Measures | Downtime allowed | Data loss allowed | Repair duration  | Failure frequency |
| Type     | Target           | Target            | Measured         | Measured          |
| Drives   | Site readiness   | Backup frequency  | Need for standby | Component choice  |

**Remember:** better MTBF is higher; better MTTR is lower.

### Hot vs warm vs cold site

|          | Hot                      | Warm                  | Cold                  |
| -------- | ------------------------ | --------------------- | --------------------- |
| Ready    | Systems and current data | Hardware and software | Space, power, cooling |
| Recovery | Minutes                  | Hours to days         | Days to weeks         |

**Remember:** choose the cheapest site that still meets the RTO.

### Incremental vs differential backup

|               | Incremental                           | Differential                  |
| ------------- | ------------------------------------- | ----------------------------- |
| Copies        | Changes since the last backup         | Changes since the last full   |
| Restore needs | Full plus every incremental, in order | Full plus latest differential |

**Remember:** backup type doesn't change RPO; frequency does.

### Failover vs parallel processing vs simulation test

|                   | Failover             | Parallel processing                          | Simulation                 |
| ----------------- | -------------------- | -------------------------------------------- | -------------------------- |
| Production moves? | Yes                  | No, runs alongside                           | No                         |
| Proves            | The switchover works | Recovery systems process real work correctly | People know the procedures |

**Remember:** only a failover test exercises the takeover mechanism.

## Domain 4: Security Operations

### Honeypot vs honeyfile vs honeytoken vs canary account

|          | Honeypot                     | Honeyfile              | Honeytoken                 | Canary account                 |
| -------- | ---------------------------- | ---------------------- | -------------------------- | ------------------------------ |
| Decoy    | A fake system                | A file on a real share | A fake value or credential | A decoy user in the directory  |
| Fires on | Connection or attack         | Opening the file       | Using the value            | Any sign-in attempt            |
| Best for | Host attacks, attacker tools | Share browsing         | Stolen data or credentials | Password spraying, enumeration |

**Remember:** a spray never opens files, so only the canary account catches it without a new host.

### Allow list vs block list

|                    | Allow list                 | Block list              |
| ------------------ | -------------------------- | ----------------------- |
| Default            | Deny                       | Allow                   |
| Stops new malware? | Yes                        | No                      |
| Suits              | Kiosks, POS, fixed-purpose | General-purpose systems |

**Remember:** an allow list doesn't decide what an allowed browser or Word macro does.

### NIDS vs NIPS vs HIPS vs WIPS

|                         | NIDS          | NIPS                  | HIPS                  | WIPS             |
| ----------------------- | ------------- | --------------------- | --------------------- | ---------------- |
| Placement               | Tap/SPAN copy | Inline                | On the host           | Wireless sensors |
| Blocks?                 | No            | Yes                   | Yes                   | Yes              |
| Sees encrypted payload? | No            | No (unless decrypted) | Yes, after decryption | n/a              |

**Remember:** can't decrypt and must block → HIPS. Rogue access point → WIPS.

### Layer 4 vs Layer 7 firewall

|            | Layer 4              | Layer 7                            |
| ---------- | -------------------- | ---------------------------------- |
| Decides on | IPs, ports, state    | Application protocol and content   |
| Blind spot | Two apps on one port | Needs decryption to see inside TLS |

**Remember:** SSH tunnelled over 443 or SQL injection in HTTPS needs Layer 7.

### Antivirus vs EDR vs XDR

|          | Antivirus  | EDR                         | XDR                                       |
| -------- | ---------- | --------------------------- | ----------------------------------------- |
| Scope    | Files      | Endpoint behaviour timeline | Endpoint, email, identity, network, cloud |
| Response | Quarantine | Isolate host, kill process  | Coordinated across layers                 |

**Remember:** alerts stuck in separate consoles with no correlation → XDR.

### Captive portal vs 802.1X vs posture check

|         | Captive portal                 | 802.1X                             | Posture check                          |
| ------- | ------------------------------ | ---------------------------------- | -------------------------------------- |
| Answers | Did the person accept/sign in? | Is this device or user authorized? | Is the device healthy?                 |
| Typical | Guest Wi-Fi                    | Corporate wired and wireless       | Remediation VLAN for unpatched devices |

**Remember:** identity and health together → 802.1X with posture.

### SPF vs DKIM vs DMARC vs BIMI

|           | SPF                      | DKIM                  | DMARC                          | BIMI                         |
| --------- | ------------------------ | --------------------- | ------------------------------ | ---------------------------- |
| Publishes | Authorized senders       | Public key            | Policy and report addresses    | Logo location                |
| Checks    | Envelope sender's server | Signature (d= domain) | Alignment with the From domain | Shows logo if DMARC enforced |

**Remember:** DMARC needs SPF or DKIM to pass and align. BIMI needs `quarantine` or `reject`.

### Bug bounty vs VDP vs penetration test

|         | Bug bounty        | VDP    | Penetration test |
| ------- | ----------------- | ------ | ---------------- |
| Testers | Open pool         | Anyone | Contracted team  |
| Payment | Per valid finding | None   | Contract fee     |

**Remember:** a VDP plus rewards becomes a bounty.

### NetFlow vs SNMP vs syslog vs SCAP

|       | NetFlow/IPFIX  | SNMP                           | syslog                | SCAP                              |
| ----- | -------------- | ------------------------------ | --------------------- | --------------------------------- |
| Moves | Flow summaries | Device status, counters, traps | Event messages        | Checklists and assessment results |
| Ports | Varies         | UDP 161 poll, 162 trap         | UDP 514, TLS TCP 6514 | n/a                               |

**Remember:** only a packet capture shows content.

### SAML vs OAuth vs OIDC vs LDAP

|          | SAML                 | OAuth 2.0               | OIDC                    | LDAP                     |
| -------- | -------------------- | ----------------------- | ----------------------- | ------------------------ |
| Job      | SSO, federation      | Delegated authorization | Authentication on OAuth | Directory bind and query |
| Artifact | Signed XML assertion | Scoped access token     | Signed ID token         | Bind, no tokens          |

**Remember:** an OAuth access token is not proof of who the user is.

### Rule-based vs role-based; MAC vs DAC; time-based vs JIT

|              | Decided by                       |
| ------------ | -------------------------------- |
| Rule-based   | The same condition for everyone  |
| Role-based   | The job                          |
| MAC          | Labels the owner can't override  |
| DAC          | The owner                        |
| Time-based   | A schedule                       |
| Just-in-time | A request, approved and expiring |

**Remember:** only JIT removes standing privilege.

### Agentic AI vs chatbot

|         | Agentic AI                                      | Chatbot                               |
| ------- | ----------------------------------------------- | ------------------------------------- |
| Does    | Plans and takes actions                         | Answers questions                     |
| Control | Least privilege, approval for high-impact steps | Query with the user's own permissions |

**Remember:** ask questions without changing systems → chatbot.

### Tabletop vs simulation

|        | Tabletop                        | Simulation               |
| ------ | ------------------------------- | ------------------------ |
| Format | Discussion                      | Hands-on with real tools |
| Proves | Decisions, roles, communication | Skill and timing         |

**Remember:** train first, then test.

### Lessons learned vs root cause analysis vs post-incident report

|          | Lessons learned          | RCA                | PIR                 |
| -------- | ------------------------ | ------------------ | ------------------- |
| Question | How did the response go? | Why did it happen? | What is the record? |

**Remember:** the root cause is the condition to fix (e.g. a server missing from inventory), not the trigger (the exploit).

### Write blocker vs hash vs chain of custody

|        | Write blocker   | Hash            | Chain of custody       |
| ------ | --------------- | --------------- | ---------------------- |
| Proves | Prevents change | Shows no change | Who held it, when, why |

**Remember:** a matching hash can't explain a custody gap.

### Memory dump vs bit-level copy vs snapshot

|       | Memory dump         | Bit-level copy             | Snapshot                      |
| ----- | ------------------- | -------------------------- | ----------------------------- |
| Holds | Running state, keys | Deleted files, slack space | VM or cloud volume            |
| Needs | A running system    | The physical drive         | Hypervisor or provider access |

**Remember:** capture memory before powering off or imaging an encrypted disk.

## Domain 5: Security Program Management and Oversight

### Policy vs standard vs procedure vs guideline

|           | Policy                               | Standard                | Procedure      | Guideline               |
| --------- | ------------------------------------ | ----------------------- | -------------- | ----------------------- |
| Mandatory | Yes                                  | Yes                     | Yes            | No                      |
| Content   | Intent, authority                    | Measurable requirements | Ordered steps  | Advice                  |
| Exam cue  | "management intent", "CISO enforces" | "must", specific values | "step by step" | "should", "recommended" |

**Remember:** policies name no products or settings; changes flow down the hierarchy.

### Benchmark vs advisory vs reference architecture vs implementation guide

|         | Benchmark                       | Advisory                       | Reference architecture | Implementation guide           |
| ------- | ------------------------------- | ------------------------------ | ---------------------- | ------------------------------ |
| Answers | How do we harden this platform? | What do we do about this flaw? | What should we build?  | How do we deploy this product? |
| When    | Building systems                | A new disclosure               | Before buying          | After selecting a product      |

**Remember:** reference architecture comes before procurement; the implementation guide comes after.

### Business continuity plan vs disaster recovery plan

|         | BC plan                               | DR plan                             |
| ------- | ------------------------------------- | ----------------------------------- |
| Focus   | Business functions carrying on        | Restoring IT systems and data       |
| Example | Staff work from paper lists elsewhere | Restoring the ERP at a standby site |

**Remember:** stopping the attacker is incident response; serving customers meanwhile is BC; getting systems back is DR.

### Qualitative vs quantitative analysis vs BIA

|             | Qualitative       | Quantitative           | BIA                                |
| ----------- | ----------------- | ---------------------- | ---------------------------------- |
| Likelihood? | Rated             | ARO                    | Not considered; disruption assumed |
| Output      | Heat map, ranking | SLE, ALE, cost-benefit | Priorities, RTO, RPO, MTD          |

**Remember:** "is this control worth its cost?" needs quantitative analysis.

### SLE vs ARO vs ALE

|         | SLE            | ARO                  | ALE        |
| ------- | -------------- | -------------------- | ---------- |
| Formula | AV × EF        | Occurrences per year | SLE × ARO  |
| Unit    | $ per incident | Times per year       | $ per year |

**Remember:** once every ten years is ARO 0.1; divide, don't multiply.

### Mitigate vs avoid vs transfer vs accept

|          | Mitigate                | Avoid              | Transfer                 | Accept                        |
| -------- | ----------------------- | ------------------ | ------------------------ | ----------------------------- |
| Activity | Continues with controls | Stops              | Continues                | Continues                     |
| Cue      | "add MFA", "encrypt"    | "retire", "cancel" | "insurance", "indemnity" | "signed off", within appetite |

**Remember:** transfer moves money, never accountability.

### RFI vs EOI vs RFP vs RFQ

|       | RFI       | EOI          | RFP                 | RFQ                  |
| ----- | --------- | ------------ | ------------------- | -------------------- |
| Stage | Exploring | Shortlisting | Comparing solutions | Pricing a fixed spec |

**Remember:** if methods will differ, you need proposals; if only price is open, a quote.

### MSA vs SOW; SLA vs SLO

|       | MSA             | SOW         | SLA                         | SLO                   |
| ----- | --------------- | ----------- | --------------------------- | --------------------- |
| Scope | All engagements | One project | The whole service agreement | One measurable target |

**Remember:** "99.9% availability each quarter" is an SLO.

### Right to audit vs compliance attestation

|              | Right to audit                   | Compliance attestation                           |
| ------------ | -------------------------------- | ------------------------------------------------ |
| Who examines | You, or an auditor you choose    | An assessor the vendor engages                   |
| You get      | Direct examination on your terms | A report (SOC 2, ISO 27001 certificate, PCI AOC) |

**Remember:** multitenant cloud providers usually offer attestation, not audits.

### SOC 2 Type 1 vs Type 2

|        | Type 1                    | Type 2                                |
| ------ | ------------------------- | ------------------------------------- |
| Covers | Design at a point in time | Operating effectiveness over a period |

**Remember:** "controls operated effectively" requires Type 2.

### Acknowledgement vs attestation

|          | Acknowledgement         | Attestation                      |
| -------- | ----------------------- | -------------------------------- |
| Proves   | Someone read the policy | Controls or requirements are met |
| Given by | Everyone covered        | An accountable person or auditor |

**Remember:** nurses acknowledge; ward managers attest.

### Restriction vs prevention vs erasure vs correction

|      | Erasure | Correction | Restriction          | Prevention                |
| ---- | ------- | ---------- | -------------------- | ------------------------- |
| Data | Deleted | Fixed      | Kept, all use frozen | Kept, one purpose stopped |

**Remember:** still wants the service but not the profiling → prevention.

### Opt-in vs opt-out

|         | Opt-in             | Opt-out               |
| ------- | ------------------ | --------------------- |
| Default | Off                | On                    |
| Signal  | An affirmative act | Silence counts as yes |

**Remember:** a pre-ticked box is opt-out, not consent.

### Controller vs processor

|                   | Controller   | Processor                         |
| ----------------- | ------------ | --------------------------------- |
| Decides purposes? | Yes          | No, follows instructions          |
| Example           | The retailer | Its cloud CRM or payroll provider |

**Remember:** a processor that picks its own purpose becomes a controller for it.

### Legal hold vs legal order vs retention requirement

|      | Legal hold             | Legal order                   | Retention requirement       |
| ---- | ---------------------- | ----------------------------- | --------------------------- |
| Does | Preserve in-scope data | Compel production             | Set how long to keep        |
| From | Legal counsel          | Court, party, law enforcement | Laws and retention schedule |

**Remember:** a hold overrides retention and erasure only for in-scope data.

### Known vs partially known vs unknown environment

|             | Known (white box) | Partially known (gray box) | Unknown (black box) |
| ----------- | ----------------- | -------------------------- | ------------------- |
| Testers get | Everything        | Some (accounts, docs)      | Nothing             |
| Models      | Thorough coverage | Insider or logged-in user  | Outside attacker    |

**Remember:** any information shared moves a test away from unknown.

### Passive vs active reconnaissance

|                 | Passive               | Active                      |
| --------------- | --------------------- | --------------------------- |
| Touches target? | No                    | Yes                         |
| Examples        | OSINT, WHOIS, CT logs | Port scans, banner grabbing |

**Remember:** ask whether any packet reaches the target.

### Targeted vs corrective training

|           | Targeted                      | Corrective                       |
| --------- | ----------------------------- | -------------------------------- |
| Chosen by | Role or exposure, proactive   | Individual failure, reactive     |
| Example   | Help-desk caller verification | Module after a failed simulation |

**Remember:** if you could name the audience before anything went wrong, it's targeted.

[← Back to the study guide](README.md)
