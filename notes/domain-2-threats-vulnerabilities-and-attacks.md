# Domain 2: Threats, Vulnerabilities, and Attacks (24%)

The second-heaviest domain. Most items give a few observable details (a log excerpt, how a message arrived, a scan finding, a claim of responsibility) and ask you to name the actor, motivation, vector, vulnerability type, attack or indicator. The options are usually siblings from the same objective list, so learn the single fact that separates each near-twin. Objective 2.6 on AI threats is new in V8.

## 2.1 Explain characteristics of threats and vulnerabilities

- **Threat** = a potential cause of harm (actor, event, circumstance), mostly outside your control. **Vulnerability** = a weakness you can patch, reconfigure or encrypt. **Risk** = likelihood combined with impact.
- **Likelihood vs impact:** patching, hardening, MFA and reduced exposure lower likelihood. Backups, segmentation, encryption at rest and redundancy lower impact. Insurance transfers cost; it lowers neither.
  - Making a bucket public raises likelihood; the impact (the same files) is unchanged.
  - "A two-day outage would cost a week of revenue" is an impact estimate.

| Intelligence source      | Who produces / who sees it | Best for                                     |
| ------------------------ | -------------------------- | -------------------------------------------- |
| OSINT                    | Public                     | Free broad awareness                         |
| Proprietary / commercial | Vendor, by subscription    | Curated, higher-confidence indicators        |
| ISACs                    | Sector members             | Attacks aimed at your industry               |
| Government (e.g. CISA)   | Published to all           | Authoritative advisories                     |
| Dark web monitoring      | Usually a paid service     | Leaked credentials or data for sale          |
| Internal                 | Only you                   | Your own logs, SIEM events, incident records |

- **Threat feed** = machine-readable indicators (IPs, domains, URLs, hashes) ingested automatically.
  - **STIX** is the content language (JSON in 2.1). **TAXII** is the HTTPS transport. STIX is what is said; TAXII is how it is sent.
  - Good feeds are accurate (confidence-scored), timely, relevant and age out stale entries. Auto-blocking a large low-confidence feed causes outages.
- **Intelligence life cycle:** planning and direction → collection → processing → analysis → dissemination → feedback.
  - Analysts chasing irrelevant groups → planning failure. Findings stuck on the team wiki → dissemination. Noisy rules quietly disabled with no change → feedback.
- **CVE** names one disclosed flaw (CVE-year-number), assigned by CNAs. The NIST NVD enriches records with CVSS, CWE and CPE, sometimes later than publication.
- **CWE** names the weakness type (CWE-89 SQL injection). Many CVEs map to one CWE.
- **CVSS** (FIRST): 0.0–10.0. Low 0.1–3.9, Medium 4.0–6.9, High 7.0–8.9, Critical 9.0–10.0.
  - Attack Vector: N (routed network), A (same segment, Bluetooth, NFC), L (local, including a user opening a file), P (physical touch). A malicious file opened locally is AV:L with UI:R, even if it was downloaded.
  - Privileges Required N/L/H; User Interaction (v3.1 None/Required; v4.0 None/Passive/Active).
  - v3.1 has Scope; v4.0 drops it, scores vulnerable and subsequent systems separately and adds Attack Requirements.

| Purpose                  | v3.1          | v4.0          | Changes score? |
| ------------------------ | ------------- | ------------- | -------------- |
| The flaw itself          | Base          | Base          | Yes            |
| Exploit status over time | Temporal      | Threat        | Yes            |
| Your context (CR/IR/AR)  | Environmental | Environmental | Yes            |
| Extra description        | —             | Supplemental  | No             |

- v4.0 labels: CVSS-B, -BT, -BE, -BTE. Check the label and version before comparing scores.
- **Prioritize by risk, not severity:** CISA KEV = exploited now (fact); EPSS = probability of exploitation in the next 30 days (forecast); plus exposure and asset criticality. A Medium on an internet-facing gateway with high EPSS can outrank a Critical in an unreachable library.

📖 Full lesson: [CompTIA Security+ SY0-801 Threat Intelligence, CVSS and CVE Explained](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-intelligence-cvss-cve/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 2.2 Describe common threat actors and motivations

- Three separate dimensions: **actor** (who), **motivation** (why), **attributes** (internal/external, resources/funding, sophistication/capability). Classify each on its own.
- **Internal** = starts from access the organization granted, including contractors and MSP staff. **External** = must break in or trick someone.
- **Funding** = what the actor can buy and replace. **Sophistication** = what it can build and evade with its own skill. They can diverge: premium tools used clumsily is money without skill.

| Actor              | Position         | Funding       | Usual motivations                              |
| ------------------ | ---------------- | ------------- | ---------------------------------------------- |
| Organized crime    | External         | High          | Financial, extortion                           |
| State-sponsored    | External         | Highest       | Espionage, influence, political, disruption    |
| Terrorist          | External         | Varies        | Fear/chaos, ideological                        |
| Hacktivist         | External         | Low–moderate  | Ideological, political (publicity for a cause) |
| Competitor         | External         | Moderate–high | Intellectual property, espionage               |
| Unskilled attacker | External         | Low           | Notoriety, curiosity, revenge                  |
| Insider            | Internal         | Needs little  | Financial, revenge                             |
| Accidental         | Usually internal | n/a           | None (no intent)                               |

- **Cues:**
  - Profit, run like a business → organized crime. Destructive "crime" that never pays out → a state hiding its hand.
  - Endangering the public to spread fear → terrorist. Claimed disruption for a cause, avoiding harm to people → hacktivist.
  - Silent, stolen work reappears in a rival's product → competitor. Ask who benefits.
  - Concealment shows intent → insider, not accidental.
  - Several people in one incident: classify each (the fraud ring is organized crime; the help-desk agent it recruited is an insider).
- **Motivation pairs:**
  - Financial = money taken directly (fraud, card theft, cryptojacking). Extortion = a demand under threat (ransomware, pay-or-we-leak, pay-to-stop DDoS). A grievance plus a ransom demand is still extortion.
  - Intellectual property = taking a creation. Espionage = covert watching over time. Influence = changing opinion (disinformation, doctored leaks).
  - Ideological = a belief system picks the targets. Political = a demand about a law, policy, government or vote.
  - Notoriety needs an audience; curiosity doesn't; revenge follows a grievance and demands nothing; ethical = real wrongdoing disclosed for no gain.

📖 Full lesson: [Security+ SY0-801 Threat Actors and Motivations](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-actors-and-motivations/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 2.3 Describe threat vectors and sources

- **Vector** = the path the attack travels through. **Source** = who or what uses it. Classify by what the content or access actually travelled through, because each channel has its own controls.
- **APT:** long dwell time, stealth, rotating infrastructure, strategic target. Blocking old IPs and domains removes yesterday's servers; threat hunting for anomalous use of valid accounts finds it.
- **Message-based:**
  - Email is the most filtered (SPF, DKIM, DMARC, gateway sandboxing).
  - SMS is plain text on any phone. **RCS** has branded cards, reply buttons and read receipts, runs over data in the phone's built-in app, and isn't governed by controls aimed at chat apps.
  - Collaboration tools bypass every email control. External federation lets outsiders message staff; restrict it to an allowlist of partner domains.
- **Image-based:** QR codes hide the URL and move it to an unmanaged phone. SVG is XML that can carry script and links past image filters. Fake CAPTCHAs that tell you to press Win+R and paste are ClickFix (living-off-the-land execution).

| Attachment | How it runs code                            | Targeted control                                            |
| ---------- | ------------------------------------------- | ----------------------------------------------------------- |
| Macro doc  | VBA after "Enable Content"                  | Block internet macros (Mark of the Web), signed macros only |
| RTF        | No macros; embedded OLE exploit on parse    | Patching, ASR rules blocking Office child processes         |
| PDF        | JavaScript, launch actions, reader exploits | Disable reader JavaScript, restrict embedded launches       |

- **Trap:** blocking macros does not protect against RTF exploits.
- **Browser-based:**
  - Extensions update silently and can turn malicious after approval. Use a managed allowlist.
  - A tampered third-party script still arrives over valid HTTPS. Subresource Integrity (SRI) pins its hash; CSP limits script sources.
  - Password manager autofill keys on the domain. A stolen client-side-encrypted vault is cracked offline, so the master password's strength decides exposure.
  - A stolen session token replays an already-authenticated session and skips MFA. A password reset doesn't end it; revoke sessions and refresh tokens. HttpOnly stops page scripts, not malware copying the cookie store.
- **Network-based:** routers, firewalls and VPN appliances can't run EDR; rely on their own logs and firmware/config baselines. Hypervisor console access (from beneath) differs from VM escape (from a guest). Static RSA key exchange lets a stolen key decrypt recorded traffic; ephemeral DH gives forward secrecy.
- **Remote access:** RDP TCP 3389, VNC TCP 5900, SSH TCP 22. Keep RDP/VNC behind a VPN or gateway with MFA. A pre-authentication VPN flaw is reachable before MFA, so patch edge appliances fast.
- **Endpoint-based:** MDM for lost mobiles; trusted devices (jump hosts) extend their trust to an attacker. **Living off the land** (PowerShell, WMI, certutil, mshta) uses signed tools, so detection must be behavioural.
- **Supply chain:** third party, MSP (its RMM platform reaches every client), logistics (tampering only on one shipping route), SaaS. A malicious vendor update is listed under 2.4.
- **Malicious USB:** dropped drives rely on curiosity; HID devices act as keyboards. Blocking mass storage doesn't stop a keyboard.
- **Human-based:** impersonation, contractor (over-broad, long-lived access), visitor (unescorted movement), biometric copies (liveness detection), watering hole (compromise a site the group already visits; no direct contact).
- **IoT:** default credentials, rare patches, flat networks; segment them. **OT:** availability first, unauthenticated protocols, fragile controllers; segment and use passive monitoring, not active scans.
- **Physical:** mechanical locks keep no record; vestibules stop tailgating but trust any working (even cloned) credential; 125 kHz proximity cards are skimmable. Fix with encrypted smart cards plus PIN.

| Signal attack      | Defeated by                                                                  |
| ------------------ | ---------------------------------------------------------------------------- |
| Skimming / cloning | Challenge-response cards                                                     |
| Replay             | Challenge-response or rolling codes                                          |
| Relay              | Distance bounding, user confirmation, shielding — **not** challenge-response |

- Bluetooth range is metres (bluesnarfing steals data, bluejacking sends messages). NFC is centimetres.

📖 Full lesson: [Security+ SY0-801 Threat Vectors and Attack Sources](https://www.savemycert.com/revision/comptia-security-plus/security-plus-threat-vectors-and-sources/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 2.4 Explain types of vulnerabilities and attack surfaces

| Label       | Fix exists?             | Remedy                                   |
| ----------- | ----------------------- | ---------------------------------------- |
| Zero-day    | Not yet                 | Compensating controls until a fix ships  |
| Unpatched   | Yes, not installed      | Patch management                         |
| Unsupported | Never, for this version | Upgrade, replace or isolate              |
| Obsolete    | May still be patched    | Replace; can't meet current requirements |

- A flaw is a zero-day until the fix ships, then unpatched wherever it isn't installed.

| Label                      | Approved?                        | Known to IT?     | Managed? |
| -------------------------- | -------------------------------- | ---------------- | -------- |
| Unmanaged system           | Yes                              | Yes              | No       |
| Shadow IT                  | No                               | No               | No       |
| Rogue device               | No                               | No (until found) | No       |
| Stale/unmanaged credential | Once, or created outside the IdP | Often not        | No       |

- Unmanaged is often the cause of unpatched: patching by hand clears today's scan only.
- Credentials created outside the identity system aren't revoked by offboarding there.
- **Ports and services:** remove what the role doesn't need. Restricting reach to a running service reduces exposure but leaves its flaws.
- **Misconfiguration** = sound, patched software set up insecurely. A changeable default password is misconfiguration; a secret only a new build can remove is **hardcoded**.
- **Race condition (TOC/TOU):** the resource changes between check and use. Fix by making check and use atomic (locks, transactions, conditional updates).
- **Malicious update:** attacker code through a trusted update channel. Victims are fully up to date; a valid signature proves the publisher, not safety.
- **Unsafe exception handling:** leaking internals in errors, or failing open. Security checks must fail closed.
- **OS-based** = flaw in kernel, built-in service or library. **Virtualization** = VM escape, resource reuse, hypervisor or management-plane flaws. The boundary that failed decides.
- **Cryptographic:** deprecated algorithms (MD5, SHA-1, DES/3DES, RC4, SSL), fast unsalted password hashes, predictable randomness, short or reused keys.
- **Wireless / low-powered:** shared factory keys, weak encryption; segment and set unique keys.
- **Mobile:** jailbreaking (iOS) and rooting (Android) defeat the sandbox; sideloading skips store review without root; carrier unlocking is not a security bypass. MDM detects and blocks.
- **Identity providers:** a stolen token-signing key mints valid sign-ins for any user in every federated app with no password or MFA. Treat as tier zero.
- **LLMs:** attack surface = everything it can read plus every action it can take. Least privilege, narrow tools, human approval.
- **Public repositories:** history keeps removed secrets. First step: revoke or rotate the secret, then clean up. **Public object storage:** anonymous read leaks data; anonymous write lets attackers replace downloads.

📖 Full lesson: [Security+ SY0-801 Vulnerability Types and Attack Surfaces](https://www.savemycert.com/revision/comptia-security-plus/security-plus-vulnerability-types-attack-surfaces/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 2.5 Given a scenario, analyze indicators of malicious activity

| Malware    | Needs a user? | Defining indicator                                                                |
| ---------- | ------------- | --------------------------------------------------------------------------------- |
| Worm       | No            | Many unpatched hosts infected in minutes, scanning spike                          |
| Virus      | Yes           | Infected files, documents (macro virus) or boot sectors                           |
| Trojan     | Yes           | Wanted software with a hidden function (RAT = remote control)                     |
| Ransomware | Varies        | Renamed files, ransom notes, deleted shadow copies                                |
| Logic bomb | No            | Dormant code with a date or event trigger, often an insider                       |
| Spyware    | —             | Uploads of browsing data, screenshots, location                                   |
| Adware     | —             | Pop-ups, changed home page or search engine                                       |
| Keylogger  | —             | Several users' credentials stolen from one shared machine; inline hardware device |
| Rootkit    | —             | Host tools disagree with network, memory or offline evidence                      |
| Fileless   | —             | Office spawning encoded PowerShell, Run-key or WMI persistence, no file to hash   |

- **Physical:** tailgating = normal door, no damage, badge-log mismatch. Forced entry = damage plus "door forced open" with no credential. Shoulder surfing = correct secret used with no prior failures. Skimming = many cards cloned after one terminal.
- **Network:**
  - Reflected DDoS: large unsolicited replies (DNS, NTP, memcached) from many third-party servers; link saturated, hosts' CPU normal.
  - On-path, often after ARP spoofing, rogue AP or rogue DHCP. Protocol downgrade / SSL stripping works where HSTS is absent. Sniffing is passive.
  - Evil twin = known SSID, unknown BSSID.

| Evidence                                           | Cause            |
| -------------------------------------------------- | ---------------- |
| Authoritative DNS correct, internal resolver wrong | Cache poisoning  |
| Authoritative answer itself wrong                  | Domain hijacking |
| One host wrong, hosts file has the entry           | Local tampering  |
| Gateway IP correct, wrong MAC                      | ARP spoofing     |
| Gateway or DNS IP changed on DHCP clients only     | Rogue DHCP       |
| Long random subdomains, heavy TXT lookups          | DNS tunneling    |

- **Social engineering:** phishing (broad) → spear phishing (researched, specific people) → whaling (senior executives). Smishing (SMS/chat), vishing (voice), quishing (QR). Name multi-channel attacks by where the request is made. Deepfakes: a trusted face or voice, an urgent unusual request; verify out of band.
- **Application:**
  - Injection: SQL (`' OR '1'='1`), command (`;`, `|`, `&&`), LDAP (`*)(`). Parameterized queries.
  - Buffer overflow: oversized input, NOP sled (0x90), crash.
  - Directory traversal: `../` or `%2e%2e%2f` to read `/etc/passwd`.
  - CSRF: the victim's browser sends the forged request with a valid cookie. SSRF: the server fetches the URL (often 169.254.169.254 metadata).
  - Replay reuses captured tokens or hashes. Pass-the-hash is countered by credential protections, not nonces.
  - Privilege escalation: vertical (up to admin) vs horizontal (another user at the same level).

| Log pattern                                           | Attack            |
| ----------------------------------------------------- | ----------------- |
| Many passwords, one account, lockouts                 | Brute force       |
| Few passwords, many accounts, no lockouts             | Password spraying |
| Responses differ for valid vs invalid users           | User enumeration  |
| Burst of push prompts, then approval                  | MFA fatigue       |
| New session with no MFA prompt after a phishing click | AiTM token theft  |
| Victim's phone suddenly loses service                 | SIM swap          |

- **IoCs:** hashes and IPs are cheapest for attackers to change (Pyramid of Pain); strings and behaviour last longer. Check process parent and path (`lsass.exe` in Temp is masquerading). Timestomping: $STANDARD_INFORMATION earlier than $FILE_NAME. Event 1102 = Security log cleared; 1104 = log full.
- **Impossible travel** = distance over time (no overlap needed). **Concurrent sessions** = overlap in time (distance irrelevant).

📖 Full lesson: [Security+ SY0-801 Indicators of Malicious Activity](https://www.savemycert.com/revision/comptia-security-plus/security-plus-indicators-of-malicious-activity/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 2.6 Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage

- Thirteen items. First ask: is there an attacker, and what did they touch?
- **No attacker:** bias, explainability, hallucinations, data loss, privacy, ethical considerations.

| Attacker acts on                           | Threat                              |
| ------------------------------------------ | ----------------------------------- |
| Training or retraining data, feedback      | Poisoning (incl. trigger backdoors) |
| Weights, model file, threshold             | Model manipulation                  |
| Inputs to an unchanged model               | Evasion                             |
| Text that overrides the app's instructions | Prompt injection                    |
| The model's own safety rules               | Jailbreaking                        |
| Another user's session or token            | Session hijacking                   |
| Loaded model files or executed output      | Code execution                      |

- **Locate tampering by integrity checks:** training data differs from source → poisoning; deployed model or settings differ from the signed build → manipulation; both intact → evasion.
- **Prompt injection:** direct (typed) or indirect (hidden in a calendar invite, PDF, web page or RAG document the AI processes). Most dangerous when the AI has tools. Neither injection nor jailbreaking changes weights.
- **Session hijacking:** stolen cookies or tokens, or predictable session IDs, let the attacker act with the victim's history and connected tools.
- **Code execution:** pickle-based model files run code on load (prefer safetensors, verify hashes); passing model output to eval, a shell or a non-isolated sandbox. Writing harmful code is jailbreaking; running it is code execution.
- **Hallucinations:** confident, unfounded output. Attackers can register package names assistants invent ("slopsquatting"). Verify against primary sources.
- **Bias** = unfair outcomes across groups, from skewed data even when every record is genuine. Poisoning needs deliberate tampering. **Explainability** = can this single decision be traced?
- **Data loss** = the organization's secrets leave (public AI tools, over-permissioned assistants, sharing features). **Privacy** = individuals' data: memorization, membership inference, erasure from trained models.
- **Ethical considerations:** legal, accurate and unbiased but undisclosed or deceptive (an AI voice agent that doesn't say it's not a person).
- **Trap:** answer with the mechanism, not the downstream harm.

📖 Full lesson: [Security+ SY0-801 AI Threats and Vulnerabilities](https://www.savemycert.com/revision/comptia-security-plus/security-plus-ai-threats-and-vulnerabilities/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

[← Back to the study guide](../README.md)
