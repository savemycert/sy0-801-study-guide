# Domain 1: General Security Concepts (16%)

The vocabulary domain. Questions describe a control, an incident or a change request and ask you to name the CIA property, the AAA step, the control category and type, the change-management step that was missed, or the cryptographic tool that fits a stated constraint. Distractors are usually sibling terms from the same objective list, so read for the one deciding detail.

## 1.1 Explain security concepts and controls

- **Defense in depth**: layers of independent, diverse controls so one failure does not expose the asset.
  - A layer counts only if it still protects the asset when the layer in front fails. Tuning or duplicating the control that failed is not a new layer.
  - **Control diversity:** layers that share an engine, a credential, an admin or a building fail together. Vary vendors, technologies, locations and categories.
- **CIA triad:** ask what happened to the data.

| Property        | Violated when           | Typical controls                                         |
| --------------- | ----------------------- | -------------------------------------------------------- |
| Confidentiality | Data is disclosed       | Encryption, access control, classification               |
| Integrity       | Data or systems changed | Hashing, digital signatures, FIM, WORM storage, versions |
| Availability    | Users cannot reach it   | Redundancy, alternate sites, backups, DDoS protection    |

- **CIA traps:**
  - Ransomware is an availability attack unless data was also exfiltrated (double extortion adds confidentiality).
  - Reading traffic is confidentiality, not integrity.
  - Encryption alone does not prove integrity: anyone with the key can decrypt, alter and re-encrypt.
  - Mirroring and replication copy tampering too. Recovery from tampering needs immutable, versioned or offline backups.
  - A private circuit (leased line, MPLS) is isolated, not encrypted.
- **Trade-offs:** extra verification and short timeouts help confidentiality and cost availability. File locking favours integrity over availability. The control's purpose names the winner; the business harm names the loser.
- **AAA (preceded by identification):**

| Step           | Question                  | Example                               |
| -------------- | ------------------------- | ------------------------------------- |
| Identification | Who do you claim to be?   | Typing a username; nothing proven     |
| Authentication | Can you prove it?         | Fingerprint plus PIN                  |
| Authorization  | What may you do?          | Role allows read, not delete          |
| Accounting     | What did you do, and when | TACACS+ command logs, session records |

- **AAA cues:**
  - Denied after a successful sign-in → authorization.
  - Legitimate users reaching data their job doesn't need → authorization failure.
  - Authorization is per request and per object. A portal that returns any record whose ID is put in the URL has an insecure direct object reference.
  - Activity the owner could not have done → authentication was defeated; the logs showing it are accounting working.
  - A MAC address only identifies a device. Device authentication needs a machine certificate checked by 802.1X (EAP-TLS).
  - Accounting must sit outside the subject's control: forward logs to a SIEM the admin can't edit.
- **Non-repudiation** needs a key only the signer holds plus one account per person. Digital signatures give it. Plain hashes, HMACs (shared secret) and shared accounts do not.
- **Zero Trust:** no implicit trust from network location (LAN, VLAN or VPN). Verify every request using identity, device health and context; re-evaluate continuously; adaptive identity; assume breach.

| Component (NIST SP 800-207)    | Role                            | Plane   |
| ------------------------------ | ------------------------------- | ------- |
| Policy engine (PE)             | Decides grant, deny or revoke   | Control |
| Policy administrator (PA)      | Sets up or tears down the path  | Control |
| Policy enforcement point (PEP) | Sits in the data path, enforces | Data    |

- **Least privilege** = minimum rights, for minimum time. Scope service accounts too; use just-in-time elevation for occasional admin work. It is not separation of duties, which splits a process between people.
- **Control categories** (how it is implemented):

| Category                    | Meaning                       | Examples                                       |
| --------------------------- | ----------------------------- | ---------------------------------------------- |
| Technical (logical)         | Enforced by systems           | Firewall ACLs, MFA, EDR, DLP, auto screen lock |
| Managerial (administrative) | Governance decisions          | Policies, risk assessments, program plans      |
| Operational                 | Performed by people each time | Training, guard patrols, manual log review     |
| Physical (environmental)    | Protects sites and equipment  | Fences, badge readers, vestibules, HVAC        |

- **Control types** (what it does): preventive blocks, deterrent (deterring) warns, detective finds, corrective fixes, compensating stands in, directive instructs.
- **Traps:**
  - Defining a requirement is managerial; performing it each time is operational.
  - A badge reader is physical despite its electronics. An auto screen lock is technical once configured.
  - A config tool that reverts unauthorized changes is corrective, however fast. Only stopping the event is preventive.
  - A WAF in detection-only mode is detective. Classify the current configuration, not the product name.
  - Compensating is defined by why it exists: it replaces a required control that can't be applied.
  - Decoy accounts and files are detective.
  - Signs and dummy cameras are deterrent, not preventive.

📖 Full lesson: [Security+ SY0-801 Security Controls: Categories, Types, CIA, AAA and Zero Trust](https://www.savemycert.com/revision/comptia-security-plus/security-control-types-categories-cia-zero-trust/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 1.2 Given a scenario, demonstrate the impact of change management processes on security

- **Stages:** request → assess (impact analysis, test results, backout plan) → CAB approval → implement in the window → verify → update documents and close.
- **Change advisory board (CAB):** cross-functional (security, operations, application support, business). It decides; the owner and implementers plan and do the work.
- **CAB sends a request back for:** failed or missing tests, an unrehearsed backout plan, a window too short for work plus backout, no accountable owner.

| Change type | Applies to                          | Approval                                           |
| ----------- | ----------------------------------- | -------------------------------------------------- |
| Normal      | Planned, non-routine work           | Full CAB review                                    |
| Standard    | Routine, low-risk, repeatable work  | Pre-approved once, done under an SOP               |
| Emergency   | Actively exploited flaw, urgent fix | Expedited (often an emergency CAB), reviewed after |

- **Emergency changes** are faster, never undocumented. A business deadline is not an emergency.
- **Roles:** the change owner is accountable end to end (often the business owner); the implementer does the work; stakeholders are everyone affected (records teams, lab managers, facilities owning devices that can't do 802.1X).
- **Impact analysis** = one change. **BIA** = the organization's critical functions for continuity. **Gap analysis** = current vs target state.
  - Flag security impacts (a sensor or DLP offline during the change), single points of failure and legacy systems that can't use the replacement protocol.
  - Test results come from a test environment that matches production in versions and enforced controls.
- **Backout vs fail forward:**
  - Capture a restore point first (exported config plus firmware image).
  - Back out when the change is badly broken, no fix is known and the backout still fits the window.
  - Fail forward when rollback would reopen a security flaw or restore a stale rule set, and a fix exists.
  - Fail forward is not fail-open (a device failure mode).
- **Maintenance window** = when changes may happen. **Change freeze** = when non-emergency changes may not. Work outside the approved window or scope is a process failure even if the work was approved.
- **Downtime:** plan and communicate it; rolling changes behind a load balancer avoid it.
- **Allow/deny lists:** hash-based allow lists block an upgraded binary until its new hash is added. Firewall rules are first-match: put the specific permit above the explicit deny.
- **Restricted activities:** anything outside the approved scope needs its own change request, even a small fix spotted on the way.
- **Restarts:** plan the narrowest restart that applies the change. Restart security agents in waves and confirm telemetry resumes.
- **Legacy applications:** exempt the one host from the breaking setting, isolate it with compensating controls, apply the baseline elsewhere.
- **Dependencies:** time sources (Kerberos), mail relays, and every consumer of a shared key or service account before rotation.
- **Documentation:** network diagram (devices, paths), data-flow diagram (where data goes), policy (what must be true), procedure (how to do it). If systems enforce a stronger rule than the policy, update the policy.
- **Version control:** revert the bad commit and redeploy; never rewrite history; build production from the repository to avoid drift. Dated policy revisions prove which version applied when.

📖 Full lesson: [Security+ SY0-801 Change Management: CAB, Backout and Fail Forward](https://www.savemycert.com/revision/comptia-security-plus/security-plus-change-management-process/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

## 1.3 Explain the importance of using appropriate cryptographic solutions

|                   | Symmetric         | Asymmetric                           |
| ----------------- | ----------------- | ------------------------------------ |
| Keys              | One shared secret | Public and private pair per party    |
| Speed             | Fast, bulk data   | Slow, small values (keys, hashes)    |
| Problem           | Key distribution  | Performance; trusting the public key |
| Examples          | AES, ChaCha20     | RSA, ECC (ECDH, ECDSA), DH           |
| Keys for n people | n(n-1)/2          | 2n                                   |

- **Hybrid encryption** (TLS, S/MIME, PGP): a random symmetric session key encrypts the data; the recipient's public key wraps the session key.
- **Key roles:** encrypt with the recipient's public key; sign with your own private key. For both, sign then encrypt.
- **Key escrow** keeps decryption keys recoverable. It concentrates risk, so use dual control and auditing. Never escrow signing keys (destroys non-repudiation), so separate encryption and signing keys.
- **Chain of trust:** leaf → intermediate → root in the trust store (the root of trust). Roots stay offline; intermediates can be revoked and replaced. Servers must send the full chain, or some clients fail.
- Whoever controls a trusted root can issue for any name. That is how TLS-inspection proxies work, so control additions to trust stores.

| Certificate    | Signed by   | Trusted by                     | Use                        |
| -------------- | ----------- | ------------------------------ | -------------------------- |
| Self-signed    | Itself      | Nobody until added per client  | Labs, bootstrapping        |
| Internal CA    | Your own CA | Managed devices with your root | Internal names, VPN, Wi-Fi |
| Third-party CA | Public CA   | Nearly every device by default | Customer-facing sites      |

- **CSR:** generate the key pair on the host or HSM, build and sign the CSR, send only the CSR, install the certificate beside the existing private key. The private key never travels.
- **Wildcard** `*.example.net` covers one label: not the apex, not `a.b.example.net`. **SAN** lists specific names, and can include a wildcard entry. Many servers sharing one wildcard key widen the blast radius.
- **CRL vs OCSP:** CRL is a scheduled signed list (exposure = publication interval plus cache); OCSP answers per certificate in real time. **Stapling** puts the signed response in the TLS handshake. Soft-fail clients accept a missing answer; must-staple or hard-fail closes that gap.

| Level                          | Protects against                       | Doesn't protect against            |
| ------------------------------ | -------------------------------------- | ---------------------------------- |
| Full disk / partition / volume | Theft of a powered-off device          | Anyone using the unlocked system   |
| File                           | Exposure wherever the file travels     | Holders of the file's key          |
| Database (TDE)                 | Theft of DB files and backups          | Any authorized session, incl. DBAs |
| Record / field                 | Anyone who can query but lacks the key | The app holding the key            |

- **Transport:** TLS per application session; STARTTLS upgrades a plaintext session on the same port; S/MIME and PGP protect the message end to end; SSH for remote shells; IPsec for every packet (UDP 500 IKE, UDP 4500 NAT-T); SNMPv3 for management. TLS VPNs run over TCP 443.
- **Key exchange:** Diffie-Hellman is key agreement, not a cipher. Ephemeral DHE/ECDHE gives forward secrecy; a stolen server key then enables impersonation going forward, not decryption of past sessions. Unauthenticated DH is open to on-path attackers.
- **Key length** is exponential: each bit doubles the keyspace. Compare only within a family. Roughly 128-bit strength = RSA-3072 = 256-bit ECC; RSA-2048 ≈ 112-bit. ECC suits constrained devices.
- **Hashing:** fixed length, one-way, no key, avalanche effect. MD5 and SHA-1 have practical collisions; use SHA-2 or SHA-3.
- **Salt:** unique per account, stored in the clear, defeats rainbow tables and hides reuse. It does not slow guessing; key stretching (bcrypt, PBKDF2, scrypt, Argon2) does. A pepper is a secret kept outside the database.
- **Digital signature** = hash signed with the private key. Content stays readable.

| Tool           | Where the key lives                | Best fit                                      |
| -------------- | ---------------------------------- | --------------------------------------------- |
| TPM            | Chip on one computer               | Measured boot, sealing the FDE key            |
| HSM            | Tamper-resistant appliance or card | High-volume key operations: CA, payments, TLS |
| KMS            | Central (often cloud) service      | Key lifecycle for many apps                   |
| Secure enclave | Isolated processor area            | A device's own secrets, often biometric-gated |

- **Obfuscation** has no key, so effort undoes it: steganography (hides existence), code obfuscation, masking, tokenization.
- **Tokenization vs encryption:** a token has no mathematical link to the value; only the vault reverses it, so systems holding tokens can leave regulated scope. Encrypted data with the key in-house stays in scope.

📖 Full lesson: [Security+ SY0-801 Cryptography: PKI, Certificates, Encryption and Hashing](https://www.savemycert.com/revision/comptia-security-plus/cryptography-pki-certificates-hashing/?utm_source=github&utm_medium=readme&utm_campaign=sy0-801-study-guide)

[← Back to the study guide](../README.md)
