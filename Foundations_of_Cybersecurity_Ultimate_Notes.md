# 🛡️ Foundations of Cybersecurity (ETCYCS305) — Ultimate All-in-One Exam Notes

**B.Tech CSE (Cybersecurity) | 3-0-2 | 4 Credits | Units 1–4**

> Built straight from your syllabus. Every topic listed in Units 1–4 is covered, each with
> **(1) crisp notes/definitions → (2) diagrams → (3) tables → (4) Q&A at three depths**:
> **Short (2–3 marks) · Medium (5 marks) · Long (10 marks)**.
> Answers are written so you can copy the *structure* straight onto paper: definition → points → diagram → example.

---

## 📌 How to use this in the exam hall (read this first)

1. **Definition first, always.** One clean line. Examiners tick this immediately.
2. **Then points/steps** (numbered). Number of points ≈ marks (2 marks → 2–3 points, 5 marks → 5–6 points, 10 marks → full structure).
3. **Draw a diagram/table whenever the topic allows** (kill chain, CIA triad, PKI, TLS handshake, IR lifecycle, XSS flow, etc.). Diagrams are cheap marks.
4. **Close with an example or real case** (Equifax, SolarWinds, WannaCry-style ransomware, SQLi login bypass `' OR '1'='1`).
5. **Use keywords** exactly as in the syllabus: CIA, kill chain, least privilege, hardening, PKI, hashing, digital signature, OWASP, SIEM, IR phases.

### Syllabus ↔ Course Outcome map

| Unit | Topic | CO |
|---|---|---|
| 1 | Intro to Cybersecurity & Threat Landscape | CO1 |
| 2 | System Security & Hardening | CO2 |
| 3 | Network Security & Cryptography Basics | CO3 |
| 4 | Web Security, Attacks & Incident Handling | CO4, CO5 |

### Table of contents
- [Unit 1 — Intro & Threat Landscape](#unit-1--introduction-to-cyber-security--threat-landscape)
- [Unit 2 — System Security & Hardening](#unit-2--system-security--hardening)
- [Unit 3 — Network Security & Cryptography](#unit-3--network-security--cryptography-basics)
- [Unit 4 — Web Security, Attacks & Incident Handling](#unit-4--web-security-attacks--incident-handling)
- [Lab-based & Scenario questions](#lab-based--scenario-questions)
- [Last-night revision: cheat sheets & top predicted questions](#last-night-revision)

---
# UNIT 1 — Introduction to Cyber Security & Threat Landscape
*(12 hrs | CO1)*

## 1.1 What is Cybersecurity?
**Definition:** Cybersecurity is the practice of protecting systems, networks, applications, and data from digital attacks, unauthorized access, damage, or disruption.

## 1.2 CIA Triad (Cybersecurity Goals)

```
                 CONFIDENTIALITY
                  (only authorized
                   people can read)
                       /\
                      /  \
                     /    \
                    /  🔒  \
                   /________\
        INTEGRITY            AVAILABILITY
   (data is accurate &     (systems/data usable
    unaltered)               when needed)
```

| Goal | Meaning | Threat to it | Controls | Example |
|---|---|---|---|---|
| **Confidentiality** | Only authorized users can access info | Data breach, sniffing, shoulder surfing | Encryption, access control, MFA | Bank balance visible only to account owner |
| **Integrity** | Data stays accurate, complete, unmodified | Tampering, MITM, malware, SQLi | Hashing, digital signatures, checksums, version control | Marks changed in DB by attacker |
| **Availability** | Authorized users can access systems when needed | DoS/DDoS, ransomware, hardware failure | Redundancy, backups, load balancers, DDoS protection | Website down during sale due to DDoS |

**Extra concepts (add for bonus marks):**
- **Authentication** – proving who you are (password, OTP, biometrics).
- **Authorization** – what you're allowed to do after login.
- **Accounting/Auditing** – logging what you did. *(Together = AAA)*
- **Non-repudiation** – sender can't deny sending (digital signatures).
- **Authenticity** – data/source is genuine.

## 1.3 Common Threats

### (a) Malware (Malicious Software)
| Type | Key behaviour |
|---|---|
| **Virus** | Attaches to a host file; needs user action to spread |
| **Worm** | Self-replicates over network, no user action needed |
| **Trojan** | Disguised as legit software; creates backdoor |
| **Ransomware** | Encrypts files, demands payment |
| **Spyware / Keylogger** | Secretly collects info / keystrokes |
| **Adware** | Unwanted ads, often bundled |
| **Rootkit** | Hides itself deep in OS, gives persistent admin access |
| **Botnet** | Network of infected machines controlled via C2; used for DDoS/spam |
| **Logic bomb** | Triggers on a condition/date |
| **Fileless malware** | Lives in memory/uses legit tools (PowerShell), no file on disk |

### (b) Phishing
**Definition:** Social engineering attack where the attacker impersonates a trusted entity (bank, boss, courier) to trick the victim into revealing credentials or installing malware.

| Variant | Meaning |
|---|---|
| Email phishing | Mass fake emails |
| **Spear phishing** | Targeted at a specific person using personal info |
| **Whaling** | Targets senior executives (CEO/CFO) |
| **Smishing** | Via SMS |
| **Vishing** | Via voice call |
| Clone phishing | Copy of a real email with malicious link swapped in |

**Red flags:** urgent tone, spoofed sender address, mismatched URL, attachments/links, requests for OTP/password.

### (c) Ransomware
**Definition:** Malware that encrypts the victim's data (or locks the system) and demands ransom (usually cryptocurrency) for the decryption key.
- **Types:** Crypto-ransomware (encrypts files), Locker (locks screen), **Double extortion** (also steals data and threatens to leak it).
- **Lifecycle:** Delivery (phishing/exploit) → Execution → Encryption → Ransom note → Payment demand.
- **Defence:** Offline/immutable backups (3-2-1 rule), patching, email filtering, EDR, least privilege, network segmentation, user training.

### (d) Insider Threats
**Definition:** Threat that comes from people inside the organization with legitimate access.
- **Malicious insider** – intentionally steals/sabotages (disgruntled employee).
- **Negligent insider** – careless (weak passwords, lost laptop, clicking phishing).
- **Compromised insider** – account/credentials hijacked by an outsider.
- **Controls:** least privilege, separation of duties, monitoring/DLP, background checks, prompt de-provisioning, awareness training.

## 1.4 Types of Attackers (Threat Actors)

| Attacker | Motivation | Skill | Resources | Example |
|---|---|---|---|---|
| **Script kiddie** | Fun, fame, curiosity | Low (uses ready-made tools) | Low | Running a downloaded DoS tool |
| **Hacktivist** | Political/social cause | Medium | Medium | Defacing a government site (Anonymous) |
| **Cybercriminal** | Money | Medium–High | Medium | Ransomware gangs, carding |
| **Nation-state / APT** | Espionage, sabotage, geopolitics | Very high | Very high, long-term | SolarWinds, Stuxnet |
| **Insider** | Revenge, money, negligence | Varies | Legit access | Employee leaking data |
| *(Others)* | Competitors (corporate espionage), terrorists | | | |

## 1.5 Security Domains

```
            ┌───────────────────────────────────────┐
            │            CYBERSECURITY              │
            ├────────────┬───────────┬──────────────┤
            │  NETWORK   │ ENDPOINT  │ APPLICATION  │  CLOUD
            │ firewall,  │ antivirus,│ secure coding│  IAM, encryption,
            │ IDS/IPS,   │ EDR,      │ WAF, OWASP,  │  config mgmt,
            │ VPN, NAC   │ patching  │ code review  │  shared responsibility
            └────────────┴───────────┴──────────────┘
```

| Domain | Protects | Key controls | Typical threats |
|---|---|---|---|
| **Network security** | Network infra & traffic | Firewall, IDS/IPS, VPN, segmentation, NAC | Sniffing, MITM, DDoS, port scans |
| **Endpoint security** | Laptops, PCs, phones, servers | Antivirus/EDR, patching, disk encryption, device control | Malware, ransomware, USB attacks |
| **Application security** | Software/web apps | Secure SDLC, input validation, WAF, pen-testing | SQLi, XSS, CSRF |
| **Cloud security** | Cloud data, workloads, accounts | IAM, MFA, encryption at rest/in transit, CSPM, logging | Misconfigured storage, stolen keys, insecure APIs |

> **Cloud tip:** *Shared Responsibility Model* – provider secures the cloud *itself* (hardware, facilities); customer secures what they put *in* the cloud (data, identities, configs).

## 1.6 Cyber Kill Chain (Lockheed Martin)
**Definition:** A model describing the **7 stages** an attacker goes through to achieve their objective. Breaking the chain at any stage stops the attack.

```
 1.RECON → 2.WEAPONIZATION → 3.DELIVERY → 4.EXPLOITATION → 5.INSTALLATION → 6.C2 → 7.ACTIONS ON OBJECTIVES
   │             │               │             │                │            │             │
 gather      build malware   send it       trigger the      install       remote       steal data,
 info on     + exploit       (email, USB,  vulnerability    backdoor/     control      encrypt, destroy
 target      payload         web)                           persistence   channel
```

| # | Stage | What attacker does | Example | Defender's counter |
|---|---|---|---|---|
| 1 | **Reconnaissance** | Collect info: emails, IPs, employees, open ports (OSINT, scanning) | LinkedIn scraping, nmap | Limit public info, monitor scans, awareness |
| 2 | **Weaponization** | Couple an exploit with a payload (e.g., malicious PDF/macro) | Trojanized document | Threat intel, sandbox analysis |
| 3 | **Delivery** | Transmit weapon to victim | Phishing email, USB drop, drive-by download | Email filters, web proxy, training |
| 4 | **Exploitation** | Exploit a vulnerability to run code | Unpatched software flaw, user opens macro | Patch management, EDR, DEP |
| 5 | **Installation** | Install malware/backdoor/persistence | Registry run key, scheduled task, web shell | Antivirus, application whitelisting |
| 6 | **Command & Control (C2)** | Establish channel to attacker server | HTTPS beaconing, DNS tunnelling | Egress filtering, DNS monitoring, IDS |
| 7 | **Actions on Objectives** | Achieve goal: exfiltration, encryption, destruction, lateral movement | Data theft, ransomware | DLP, segmentation, backups, IR plan |

**Mnemonic:** **R**ed **W**olves **D**evour **E**very **I**dle **C**hicken **A**lways *(Recon, Weaponize, Deliver, Exploit, Install, C2, Actions)*.

**Limitation (for 10-marker critique):** linear/perimeter-focused; weak for insider threats and cloud/lateral movement; MITRE ATT&CK is a more detailed alternative.

## 1.7 Risk, Vulnerability, Threat & Exposure

| Term | Definition | Example |
|---|---|---|
| **Asset** | Anything of value to the org | Customer database |
| **Vulnerability** | A weakness that can be exploited | Unpatched server, weak password |
| **Threat** | Potential danger that can exploit a vulnerability | Ransomware gang, insider |
| **Exploit** | Code/technique that takes advantage of a vulnerability | Public exploit for CVE-XXXX |
| **Exposure** | State of being open to attack/loss (vulnerability that is reachable) | Database port open to internet |
| **Risk** | Likelihood of a threat exploiting a vulnerability × resulting impact | High risk: critical vuln on public server |
| **Control / Countermeasure** | Safeguard that reduces risk | Patch, firewall, MFA |

**Formula:** `Risk = Threat × Vulnerability × Impact` (or simply `Likelihood × Impact`)

**Risk matrix (3×3):**

| Likelihood ↓ / Impact → | Low | Medium | High |
|---|---|---|---|
| **High** | Medium | High | **Critical** |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

**Risk treatment options:** **Mitigate** (apply controls) · **Transfer** (insurance/outsourcing) · **Avoid** (stop the risky activity) · **Accept** (knowingly tolerate residual risk).

**Risk management steps:** Identify assets → Identify threats & vulnerabilities → Assess likelihood & impact → Prioritize → Treat → Monitor/review.

## 1.8 Security Policies & Governance Basics
- **Security policy:** A formal, management-approved document stating *what* is allowed/required to protect information assets.
- **Governance:** Framework of leadership, roles, responsibilities and oversight ensuring security aligns with business goals.

**Document hierarchy:**
```
POLICY      (high-level, mandatory – "what & why")
   ↓
STANDARDS   (specific mandatory rules – e.g., min 12-char passwords)
   ↓
PROCEDURES  (step-by-step "how")
   ↓
GUIDELINES  (recommended, optional best practices)
```

**Common policies:** Acceptable Use Policy (AUP), Password Policy, Access Control Policy, Data Classification/Retention, BYOD, Incident Response, Backup, Remote-access.

**Roles:** Board/Top management (accountability), **CISO** (leads security program), Security team/SOC, Data owners & custodians, End users.

**Frameworks/standards (just name & one-line):** **ISO/IEC 27001** (ISMS standard), **NIST Cybersecurity Framework** (Identify, Protect, Detect, Respond, Recover; v2.0 adds **Govern**), CIS Controls, GDPR/IT Act 2000 (India) for legal compliance.

**Defence in depth:** layered controls (physical → network → host → application → data) so failure of one layer doesn't mean total compromise.

## 1.9 Hands-On / Case Studies

### Equifax Breach (2017)
- **What:** Credit bureau; personal data of ~147 million people exposed (names, SSNs, birth dates, addresses).
- **Root cause:** A known vulnerability in **Apache Struts** (web framework) was **not patched** on a public-facing app. (Patch existed months earlier.)
- **Contributing failures:** weak patch management & asset inventory, expired certificate on a network monitoring tool meant exfiltrated traffic wasn't inspected for a long time, poor segmentation, unencrypted sensitive data.
- **Kill chain mapping:** Recon (scan for vulnerable Struts) → Delivery/Exploitation (crafted HTTP request) → Installation (web shells) → C2 → Actions (data exfiltration over months).
- **Lessons:** patch quickly, maintain asset inventory, segment networks, encrypt data, keep monitoring tools healthy.

### SolarWinds Supply-Chain Attack (2020)
- **What:** Attackers (attributed to a Russian state-linked group, APT29) compromised the **SolarWinds Orion** software build process and inserted a backdoor (**SUNBURST**) into legitimate updates.
- **Impact:** Thousands of customers received the trojanized update; a smaller set (government agencies & large companies) were actively exploited for espionage. Discovered in Dec 2020 by FireEye.
- **Why it matters:** Trust in vendor software was abused → **supply-chain attack**; stealthy, long dwell time.
- **Kill chain mapping:** Recon → Weaponization (backdoored DLL) → Delivery (signed update) → Installation → C2 (mimicked legit traffic) → Actions (lateral movement, data theft).
- **Lessons:** vendor risk management, build-pipeline security, code signing integrity, zero-trust, network monitoring, least privilege.

### Personal Cyber Hygiene Checklist (Lab activity)
- [ ] Unique, strong passwords + **password manager**
- [ ] **MFA** on email, banking, social
- [ ] OS, browser & apps **auto-update**
- [ ] Antivirus/Defender ON; firewall ON
- [ ] **Backups** (3-2-1: 3 copies, 2 media, 1 offsite)
- [ ] Don't click unknown links/attachments; verify sender
- [ ] Avoid public Wi-Fi or use **VPN**
- [ ] Lock screen, **full-disk encryption**
- [ ] Review app permissions & privacy settings
- [ ] Don't reuse passwords; check for breaches (haveibeenpwned)

---

## ❓ UNIT 1 — Q&A

### 🟢 Short Questions (2–3 marks)

**Q1. Define the CIA triad.**
CIA triad is the core model of information security: **Confidentiality** (only authorized access), **Integrity** (data stays accurate and unaltered), **Availability** (systems accessible when needed). Example: encryption → confidentiality, hashing → integrity, backups/redundancy → availability.

**Q2. Differentiate between a virus and a worm.**
A **virus** attaches itself to a host file/program and needs user action (running the file) to spread. A **worm** is standalone, self-replicates over networks and spreads automatically without user action (e.g., WannaCry worm component).

**Q3. What is phishing? Name two types.**
Phishing is a social-engineering attack using fake emails/messages/sites that impersonate trusted entities to steal credentials or deliver malware. Types: **spear phishing** (targeted), **whaling** (executives), smishing (SMS), vishing (voice).

**Q4. Who is a script kiddie?**
An unskilled attacker who uses pre-made tools/scripts written by others without understanding them, usually for fun or recognition; low sophistication but can still cause damage.

**Q5. What is a hacktivist?**
An attacker motivated by political, social or ideological causes who uses hacking (defacement, DDoS, leaks) to promote their message, e.g., Anonymous.

**Q6. What is a nation-state actor / APT?**
A government-backed, highly skilled, well-funded group that carries out long-term, stealthy attacks for espionage or sabotage (Advanced Persistent Threat). Example: the SolarWinds campaign.

**Q7. Define vulnerability, threat and risk.**
Vulnerability = weakness. Threat = something that can exploit it. Risk = likelihood × impact of that exploitation. Example: unpatched server (vuln) + ransomware gang (threat) → data loss risk.

**Q8. What is the cyber kill chain?**
A 7-stage model (Recon, Weaponization, Delivery, Exploitation, Installation, C2, Actions on Objectives) showing the steps of an attack; defenders aim to break the chain early.

**Q9. Differentiate between a policy and a procedure.**
A policy is a high-level management statement of *what* must be done and why. A procedure is the detailed step-by-step instructions of *how* to do it.

**Q10. What is an insider threat?**
A security threat from someone inside the organization (employee, contractor) with legitimate access, who misuses it intentionally (malicious), accidentally (negligent), or whose account is hijacked (compromised).

**Q11. List four security domains.**
Network security, Endpoint security, Application security, Cloud security.

**Q12. What is exposure?**
The condition of an asset/vulnerability being accessible to attackers, e.g., a vulnerable service reachable from the internet.

**Q13. Define ransomware.**
Malware that encrypts data and demands payment for the decryption key; modern variants also steal data (double extortion).

**Q14. What is defence in depth?**
Using multiple layered security controls (physical, network, host, application, data) so that if one fails, others still protect the asset.

**Q15. Differentiate authentication and authorization.**
Authentication verifies *who you are* (login/MFA); authorization decides *what you can do* (permissions). Authentication comes first.

### 🟡 Medium Questions (5 marks)

**Q16. Explain the CIA triad with examples and the threats/controls for each.**
*(Use the table in 1.2 + triangle diagram.)* Write: definition of each pillar → one threat → one control → one real-life example → conclusion that a security program must balance all three (e.g., too much confidentiality may reduce availability).

**Q17. Explain different types of malware.**
List virus, worm, trojan, ransomware, spyware, rootkit, botnet, logic bomb with one-line behaviour + example each *(use table 1.3(a))*. Add a line on how they spread (email, USB, drive-by, supply chain) and basic defence (AV/EDR, patching, user awareness).

**Q18. Describe the types of attackers/threat actors.**
Use the table in 1.4: script kiddies, hacktivists, cybercriminals, nation-state, insiders → motivation, skill, resources, example.

**Q19. Explain risk, vulnerability and exposure with a risk matrix.**
Define each (1.7), give formula `Risk = Likelihood × Impact`, draw the 3×3 matrix, mention four treatment options (mitigate, transfer, avoid, accept).

**Q20. Explain the four security domains.**
Use table 1.5: for each: what it protects, key controls, threats. Mention shared responsibility for cloud.

**Q21. What are security policies? Explain their hierarchy and common types.**
Policy → Standards → Procedures → Guidelines (diagram in 1.8), list AUP, password, access control, incident response, backup policies; mention need for management approval, review and enforcement.

**Q22. Explain phishing, its variants and how to prevent it.**
Definition → variants (spear, whaling, smishing, vishing, clone) → red flags → prevention: email filtering, MFA, user training/simulations, URL checking, reporting process.

**Q23. Explain insider threats and mitigation.**
Three types (malicious, negligent, compromised) → examples → controls (least privilege, DLP, monitoring, separation of duties, offboarding, training).

**Q24. Analyze the Equifax breach in brief.**
Cause (unpatched Apache Struts), impact (~147M records), failures (patching, segmentation, monitoring, encryption), lessons.

**Q25. Analyze the SolarWinds attack in brief.**
Supply-chain compromise of Orion updates, SUNBURST backdoor, nation-state attribution, long dwell time, lessons (vendor risk, build-integrity, zero trust).

### 🔴 Long Questions (10 marks)

**Q26. Explain the Cyber Kill Chain in detail with a diagram. How can defenders break the chain?**
**Structure:**
1. Definition + origin (Lockheed Martin, derived from military concept).
2. **Diagram** of 7 stages (1.6).
3. Each stage: what attacker does + example (table).
4. Defender actions per stage (Detect, Deny, Disrupt, Degrade, Deceive, Contain).
5. Case mapping (Equifax or SolarWinds, one paragraph).
6. Limitations (linear, perimeter-based, insider/cloud gaps; MITRE ATT&CK complements it).

**Q27. Discuss the threat landscape: common threats and types of attackers.**
Intro to rising cyber threats → malware types → phishing → ransomware → insider → table of attackers (motivation/skill/resource) → current trends (supply chain, double extortion, AI-driven phishing) → conclusion (need layered defence).

**Q28. Map a real-world breach (Equifax or SolarWinds) to the cyber kill chain, build a risk matrix, and propose mitigation.** *(Lab 1 question)*
1. Brief incident summary (when, what, impact).
2. Classify threat using CIA (e.g., Equifax: **Confidentiality** lost).
3. Kill chain table with evidence at each stage.
4. Risk matrix with 4–5 risks (e.g., unpatched software = High likelihood/High impact = Critical).
5. Mitigation per risk: patch management, segmentation, encryption, monitoring, vendor audits, IR plan.
6. Lessons learned.

**Q29. Explain security governance, policies and the risk management process in an organization.**
Governance roles (Board, CISO) → policy hierarchy → frameworks (ISO 27001, NIST CSF) → risk process (identify → assess → treat → monitor) → compliance/awareness → defence in depth → conclusion.

**Q30. Define cybersecurity and explain its goals. Discuss how confidentiality, integrity and availability may conflict and how they can be balanced.**
Definition → CIA + AAA + non-repudiation → each with threats/controls → trade-offs (e.g., strong encryption/MFA reduces convenience & availability; redundancy increases exposure surface) → balance via risk-based approach & policies.

---
# UNIT 2 — System Security & Hardening
*(10 hrs | CO2)*

## 2.1 System Hardening — the big idea
**Definition:** Hardening is the process of securing a system by reducing its **attack surface**: removing unnecessary software/services/accounts, applying patches, and configuring secure settings.

**Hardening checklist (memorize):**
1. Patch OS & apps  2. Remove/disable unused services & ports  3. Strong password policy + MFA  4. Least privilege (no daily root/admin use)  5. Enable firewall  6. Antivirus/EDR  7. Disk encryption  8. Secure remote access (SSH keys, no root login)  9. Logging & monitoring  10. Backups.

## 2.2 Windows vs Linux Security Fundamentals

| Feature | Windows | Linux |
|---|---|---|
| Account mgmt | Local users/groups, Active Directory, **UAC** | Users/groups, `/etc/passwd`, `/etc/shadow`, **sudo** |
| Password storage | SAM database (hashed) | `/etc/shadow` (salted hashes; root-only readable) |
| File permissions | **NTFS ACLs** (Read, Write, Modify, Full control) | `rwx` for user/group/other (+ ACLs) |
| Admin account | Administrator (UAC prompts) | **root** (use `sudo` instead of logging in as root) |
| Firewall | Windows Defender Firewall | **UFW / iptables / nftables** |
| Antimalware | Microsoft Defender | ClamAV, rkhunter (less malware, but not immune) |
| Encryption | **BitLocker**, EFS | **LUKS/dm-crypt** |
| Mandatory access control | Integrity levels | **SELinux / AppArmor** |
| Logs | Event Viewer | `/var/log/` (auth.log, syslog), `journalctl` |
| Patching | Windows Update / WSUS | `apt`, `yum/dnf` |
| Central policy | **Group Policy (GPO)** | Config mgmt (Ansible), `sudoers` |

**Windows key terms:** UAC (prompts before admin actions), Windows Defender, BitLocker, Group Policy, Event Viewer, Secure Boot, SmartScreen.
**Linux key terms:** Root & sudo, DAC permissions, SELinux/AppArmor, SSH hardening, package repos with signed packages, `/var/log`.

## 2.3 User Access Controls

### Access control basics
- **Authentication** (who) → **Authorization** (what) → **Accounting** (log).
- **Principle of Least Privilege (PoLP):** give users only the minimum access needed for their job.
- **Separation of duties:** no single person controls a whole critical process.
- **Need-to-know**, **Defence in depth**.

### Access control models

| Model | Who decides access | How | Example |
|---|---|---|---|
| **DAC** – Discretionary | **Owner** of the resource | Owner sets permissions | Linux `chmod`, Windows NTFS sharing |
| **MAC** – Mandatory | **System/central authority** | Labels (Top Secret/Secret) & clearance | SELinux, military systems |
| **RBAC** – Role-Based | **Role** assigned to user | Permissions attached to roles (Admin, Teller, Auditor) | Corporate apps, databases |
| **ABAC** – Attribute-Based | Policy using attributes | User/resource/environment (time, location) | Cloud IAM policies |

### Authentication factors (MFA)
- **Something you know** (password/PIN) · **Something you have** (OTP token/phone) · **Something you are** (fingerprint/face).
- **MFA** = two or more *different* factors → blocks most credential-theft attacks.

### Good password practices
Length ≥ 12, passphrases, unique per site, password manager, no reuse, lockout after failed attempts, store as **salted hashes** (never plain text).

## 2.4 File Permissions (Linux) — very exam-friendly

```
 -rwxr-xr--  1  alice  dev  4096  report.sh
 │└┬┘└┬┘└┬┘     │      │
 │ │  │  │      │      └── group owner
 │ │  │  │      └───────── user (owner)
 │ │  │  └── others: r--  (4)
 │ │  └───── group : r-x  (5)
 │ └──────── owner : rwx  (7)   → numeric 754
 └────────── type: - file, d directory, l link
```

| Symbol | Meaning | Value |
|---|---|---|
| r | read | 4 |
| w | write | 2 |
| x | execute (or enter directory) | 1 |

**Numeric examples:** `755` = rwxr-xr-x (owner full, others read/execute) · `644` = rw-r--r-- (normal file) · `600` = rw------- (private file, e.g., SSH keys) · `700` = rwx------ · `777` = everyone full (**dangerous – avoid**).

**Essential commands:**
```bash
ls -l                         # view permissions
chmod 640 file.txt            # numeric mode
chmod u+x script.sh           # symbolic: give owner execute
chown alice:dev file.txt      # change owner and group
sudo adduser bob              # create user (Ubuntu/Debian)
sudo groupadd devs            # create group
sudo usermod -aG devs bob     # ADD bob to group (-a = append, don't forget it!)
id bob                        # show uid, gid, groups
sudo passwd bob               # set/change password
sudo passwd -l bob            # lock account
```
**umask:** default permission mask. Typical umask `022` → new files `644`, new directories `755`.
**Special bits:** **SUID** (run as file owner, e.g., `/usr/bin/passwd`), **SGID** (run/inherit as group), **Sticky bit** (only owner can delete files in directory, e.g., `/tmp`).
**Important files:** `/etc/passwd` (user list, world-readable), `/etc/shadow` (password hashes, root only), `/etc/group`, `/etc/sudoers` (edit with `visudo`).

## 2.5 Patch Management & System Updates
**Definition:** The process of identifying, acquiring, testing, deploying and verifying software updates (patches) to fix vulnerabilities and bugs.

**Why:** Most breaches exploit **known, unpatched** vulnerabilities (Equifax!).

**Patch lifecycle:**
```
Inventory assets → Monitor for patches/CVEs → Assess & prioritize (CVSS)
      → TEST in staging → DEPLOY (schedule) → VERIFY → DOCUMENT/ROLLBACK plan
```
**Types:** security patch, bug fix, feature update, **hotfix** (urgent), service pack.
**Best practices:** automate updates, prioritize critical/internet-facing systems, test first, keep rollback plan, patch third-party apps too, use maintenance windows.
**Terms:** **Zero-day** = vulnerability exploited before a patch exists. **CVE** = unique ID for a public vulnerability. **CVSS** = 0–10 severity score.

**Ubuntu commands:**
```bash
sudo apt update              # refresh package list
sudo apt upgrade             # install available updates
sudo apt install unattended-upgrades   # automatic security updates
```

## 2.6 Antivirus & Endpoint Protection

| Detection method | How | Pros / Cons |
|---|---|---|
| **Signature-based** | Matches known malware hashes/patterns | Fast, accurate for known malware; misses new/zero-day |
| **Heuristic** | Looks for suspicious code traits | Catches variants; false positives |
| **Behaviour-based** | Monitors runtime actions (mass file encryption) | Catches unknown malware; resource heavy |
| **Sandbox/Cloud-based** | Runs file in isolated environment / cloud reputation | Strong; slower |

**Endpoint protection stack:** Antivirus (AV) → **EPP** (Endpoint Protection Platform: AV + firewall + device control) → **EDR** (Endpoint Detection & Response: continuous monitoring, investigation, containment) → **XDR** (cross-domain).
**Other features:** real-time scanning, auto-updates, quarantine, web protection, application control (whitelisting), device control (USB blocking), disk encryption.

## 2.7 Firewalls (Host-based) & Secure Configurations

**Definition:** A firewall is a security device/software that monitors and filters incoming/outgoing network traffic using predefined rules.

**Types:** Packet-filtering (stateless) → **Stateful inspection** → Application/proxy firewall → **NGFW** (next-gen: DPI, IPS, app awareness). **Host-based** firewall runs on the individual machine (Windows Defender Firewall, UFW, iptables); **network-based** protects a whole network at the perimeter.

```
 Internet ──► [ FIREWALL: rules ] ──► ALLOW → Server / Host
                    │
                    └──► DENY / DROP (logged)
```

**Default-deny principle:** deny all incoming by default, allow only what's required.

### UFW (Uncomplicated Firewall — Ubuntu default)
```bash
sudo ufw status verbose             # check status & defaults
sudo ufw default deny incoming      # block all incoming by default
sudo ufw default allow outgoing
sudo ufw allow 22/tcp               # allow SSH  (do this BEFORE enabling!)
sudo ufw allow 80/tcp               # allow HTTP
sudo ufw deny 23                    # block telnet
sudo ufw allow from 192.168.1.10 to any port 22 proto tcp   # specific host
sudo ufw enable                     # turn firewall on
sudo ufw status numbered            # list rules with numbers
sudo ufw delete 3                   # delete rule #3
sudo ufw logging on                 # enable logging
```
> ⚠️ Allow SSH **before** `ufw enable` on a remote machine, otherwise you lock yourself out.

### iptables (lower-level, underlying netfilter)
```bash
sudo iptables -L -n --line-numbers                     # list rules
sudo iptables -A INPUT -i lo -j ACCEPT                 # allow loopback
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   # allow replies
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT     # allow SSH
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT     # allow HTTP
sudo iptables -P INPUT DROP                            # default policy: drop (do LAST)
```
**Concepts:** *tables* (filter, nat, mangle) → *chains* (INPUT, OUTPUT, FORWARD) → *rules* with *targets* (ACCEPT, DROP, REJECT). **Rule order matters** (first match wins). **UFW vs iptables:** UFW is a simple front-end; iptables is the detailed rule engine.

### Secure configuration (Linux quick list)
- Disable root SSH login (`PermitRootLogin no` in `/etc/ssh/sshd_config`), prefer **SSH key auth**.
- Remove unused packages; **disable unused services** (`systemctl disable <svc>`).
- Close unneeded ports; set strong password/lockout policy.
- Enable auto security updates; enable logging; set correct file permissions.

## 2.8 Virtual Machines & Sandboxing

**Virtual Machine (VM):** software-emulated computer running on a physical host, with its own OS, isolated from the host and other VMs.
**Hypervisor:** software that creates & manages VMs.

```
 TYPE 1 (bare-metal)            TYPE 2 (hosted)
 ┌────┬────┬────┐               ┌────┬────┬────┐
 │VM1 │VM2 │VM3 │               │VM1 │VM2 │VM3 │
 ├────┴────┴────┤               ├────┴────┴────┤
 │  HYPERVISOR  │               │  HYPERVISOR  │
 ├──────────────┤               ├──────────────┤
 │   HARDWARE   │               │  Host OS     │
 └──────────────┘               ├──────────────┤
 e.g., VMware ESXi, Hyper-V,    │   HARDWARE   │
 Xen, KVM                       └──────────────┘
                                e.g., VirtualBox, VMware Workstation
```

**Security benefits:** isolation, safe malware analysis, **snapshots/rollback**, safe testing of patches/exploits, lab environments (DVWA, Kali).
**Risks:** VM escape, hypervisor vulnerabilities, VM sprawl, shared resources, unpatched guests.

**Sandboxing:** Running programs/files in a **restricted, isolated environment** so they cannot affect the real system. Examples: browser sandbox, Windows Sandbox, Cuckoo sandbox, Docker containers (lightweight isolation), mobile app sandboxes. Used for malware analysis & testing untrusted files.

| VM | Sandbox |
|---|---|
| Full OS, heavier | Restricted environment, lighter |
| Long-term lab/workload | Short-term analysis/execution of untrusted code |
| Isolation via hypervisor | Isolation via OS/app restrictions |

## 2.9 Hands-On (Labs)

### Lab 2 — Hardening a Linux VM (steps to write)
1. Install Ubuntu VM (VirtualBox) → `sudo apt update && sudo apt upgrade`.
2. Create a normal user, add to `sudo` group; avoid using root.
3. Create groups/users and set permissions with `chmod`/`chown`; verify with `ls -l`.
4. Configure **UFW**: default deny incoming, allow only required ports, enable, verify.
5. Disable unused services; check listening ports (`ss -tuln`).
6. Harden SSH (no root login, key auth).
7. Document changes & explain impact (reduced attack surface).

### Nmap — identify open ports & services
```bash
nmap 192.168.1.10               # default scan (top 1000 ports)
nmap -sS 192.168.1.10           # SYN ("stealth") scan, needs root
nmap -sV 192.168.1.10           # detect service versions
nmap -O 192.168.1.10            # OS detection
nmap -p 1-65535 192.168.1.10    # scan all ports
nmap -A -T4 192.168.1.10        # aggressive: OS + version + scripts + traceroute
nmap -sn 192.168.1.0/24         # ping scan: find live hosts only
nmap -sU 192.168.1.10           # UDP scan
```
**Port states:** **open** (service listening) · **closed** (reachable, nothing listening) · **filtered** (firewall blocking, can't tell).
**Use in hardening:** scan *your own* system → find unnecessary open ports → close them → rescan to verify. ⚠️ Scan only systems you own/have permission for (legal/ethical).

---

## ❓ UNIT 2 — Q&A

### 🟢 Short Questions (2–3 marks)

**Q1. What is system hardening?**
Securing a system by reducing its attack surface — removing unnecessary services/accounts, applying patches, and configuring secure settings.

**Q2. What is the principle of least privilege?**
Users/programs get only the minimum permissions required to do their job — limits damage from mistakes, malware or compromised accounts.

**Q3. Differentiate DAC and MAC.**
In **DAC** the resource owner decides who gets access (Linux chmod). In **MAC** a central authority enforces access using labels/clearances; users can't change it (SELinux).

**Q4. What does `chmod 754 file` mean?**
Owner = 7 (rwx), group = 5 (r-x), others = 4 (r--).

**Q5. What is RBAC?**
Role-Based Access Control: permissions are assigned to roles (Admin, Auditor) and users get access by being assigned roles; simplifies administration and supports least privilege.

**Q6. What is patch management?**
Process of identifying, testing, deploying and verifying software updates to fix vulnerabilities.

**Q7. Define zero-day vulnerability.**
A vulnerability unknown to the vendor (or without a patch) that attackers exploit before a fix is available.

**Q8. What is a host-based firewall?**
Firewall software installed on an individual computer that filters traffic to/from that host (Windows Defender Firewall, UFW).

**Q9. Difference between UFW and iptables.**
UFW is a user-friendly front-end for managing firewall rules; iptables is the lower-level tool that directly configures netfilter rules (tables/chains).

**Q10. What is a sandbox?**
An isolated, restricted environment to run untrusted programs/files safely without affecting the host system.

**Q11. What is a hypervisor? Name its types.**
Software that creates and runs virtual machines. **Type 1** (bare-metal: ESXi, Hyper-V) and **Type 2** (hosted: VirtualBox, VMware Workstation).

**Q12. What is EDR?**
Endpoint Detection and Response: continuously monitors endpoints, detects suspicious behaviour, and enables investigation and automated response.

**Q13. What is the purpose of `nmap`?**
A network scanner used to discover hosts, open ports, running services/versions and OS — used for auditing and hardening.

**Q14. What is the `/etc/shadow` file?**
Stores hashed (salted) passwords and password-aging info of Linux users; readable only by root.

**Q15. What is the sticky bit?**
A permission bit on directories (e.g., `/tmp`) allowing only the file's owner (or root) to delete/rename files inside, even if others have write access.

### 🟡 Medium Questions (5 marks)

**Q16. Explain Linux file permissions with examples.**
Explain `rwx` & the 3 classes (user/group/others) → diagram of `-rwxr-xr--` → numeric values (4/2/1) → examples 755/644/600 → commands `chmod`, `chown`, `ls -l` → special bits + umask. Mention why `777` is dangerous.

**Q17. Explain access control models (DAC, MAC, RBAC).**
Table in 2.3 with who decides, mechanism, example, pros/cons: DAC flexible but risky; MAC strict & secure but rigid; RBAC scalable & enforces least privilege.

**Q18. Explain patch management and its lifecycle.**
Definition → why needed (known vulnerabilities, Equifax) → lifecycle diagram → best practices → challenges (compatibility, downtime, legacy systems) → zero-day mention.

**Q19. Explain how antivirus works and the detection techniques.**
Signature, heuristic, behaviour-based, sandbox/cloud; limitations (zero-day, evasion, false positives); evolution to EPP/EDR.

**Q20. What is a firewall? Explain its types and working.**
Definition → diagram → stateless packet filter, stateful inspection, application/proxy, NGFW → host vs network firewall → default-deny → rule order.

**Q21. Explain virtual machines and sandboxing and their security benefits.**
VM definition, hypervisor Type 1/2 diagram, benefits (isolation, snapshots, malware analysis), risks (VM escape), sandbox definition + examples, difference table.

**Q22. Differentiate Windows and Linux security features.**
Use table 2.2 (UAC vs sudo, NTFS ACLs vs rwx, BitLocker vs LUKS, Defender Firewall vs UFW, GPO vs config mgmt, Event Viewer vs /var/log).

**Q23. Write the steps to configure UFW on Ubuntu to allow only SSH and HTTP.**
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
sudo ufw status verbose
```
Explain each line; note: allow SSH first to avoid lock-out; verify with `nmap` from another machine.

**Q24. How can you identify open ports and services using nmap? Why is it useful in hardening?**
Commands `nmap`, `-sV`, `-p-`, `-O`, `-A`; explain states (open/closed/filtered); workflow: scan → identify unnecessary services → disable/close → rescan.

**Q25. Explain user and group management in Linux.**
`adduser`, `usermod -aG`, `groupadd`, `passwd`, `id`, `sudo`, `/etc/passwd`, `/etc/shadow`, `/etc/group`, `visudo`; least privilege via groups.

### 🔴 Long Questions (10 marks)

**Q26. Explain the process of hardening a Linux system in detail. (Lab 2)**
**Structure:** definition & goal (reduce attack surface) → 1) updates/patching → 2) user & group management with least privilege (sudo, no root login) → 3) file permissions (chmod/chown, 600/644/755) → 4) firewall (UFW/iptables commands, default-deny) → 5) disable unused services & check ports (`ss`, `nmap`) → 6) SSH hardening (keys, no root) → 7) logging & auditing (`/var/log`, auth.log) → 8) antivirus/rootkit scans, SELinux/AppArmor → 9) backups/encryption → verification (rescan with nmap) → document impact → conclusion.

**Q27. Discuss endpoint security: antivirus, EDR, firewall, patching and sandboxing together.**
Define endpoint → threats (malware, ransomware, USB, phishing) → protective stack (patching, AV/EPP, host firewall, disk encryption, application whitelisting, device control) → detection/response (EDR/XDR) → isolation (VM/sandbox) → policy & training → defence-in-depth conclusion.

**Q28. Explain access control in detail: authentication, authorization, models and best practices.**
AAA → MFA factors → DAC/MAC/RBAC/ABAC table → least privilege & separation of duties → password policy → Linux/Windows implementation (permissions, ACLs, sudo/UAC) → auditing → conclusion.

**Q29. Explain firewalls in depth — types, host-based configuration with UFW/iptables, rule design and limitations.**
Definition + diagram → types → stateful vs stateless → UFW commands → iptables chain example (loopback, established, SSH, HTTP, default DROP) → best practices (default deny, least open ports, logging, rule order) → limitations (can't stop insider attacks, encrypted malicious traffic, application-layer attacks alone; needs IDS/IPS, WAF).

**Q30. What is virtualization? Explain hypervisors, VM security benefits/risks and the role of sandboxing in cybersecurity labs.**
VM + hypervisor Type 1/2 diagrams → benefits (isolation, snapshots, cost, safe testing) → risks (VM escape, sprawl, misconfig) → sandboxing & containers → malware analysis workflow → use in labs (Linux hardening, DVWA, Kali) → conclusion.

---
# UNIT 3 — Network Security & Cryptography Basics
*(12 hrs | CO3)*

## 3.1 Network Protocols (TCP/IP, DNS, HTTP, HTTPS)

### TCP/IP model (4 layers)

| Layer | Function | Protocols | Security issues / controls |
|---|---|---|---|
| **Application** | User services | HTTP, HTTPS, DNS, FTP, SMTP, SSH | Web attacks, DNS spoofing → TLS, WAF |
| **Transport** | End-to-end delivery, ports | **TCP**, UDP | SYN flood, port scans → firewall, SYN cookies |
| **Internet** | Addressing & routing | IP, ICMP, IPsec | IP spoofing, ping flood → ingress filtering |
| **Network access / Link** | Physical delivery | Ethernet, Wi-Fi, ARP | ARP spoofing, sniffing → WPA3, port security |

### TCP vs UDP
| TCP | UDP |
|---|---|
| Connection-oriented, reliable, ordered | Connectionless, fast, no guarantee |
| 3-way handshake, retransmission | No handshake |
| HTTP, HTTPS, SSH, FTP, SMTP | DNS (mostly), streaming, VoIP, DHCP |

### TCP 3-way handshake
```
 CLIENT                         SERVER
   │ ──── SYN (seq=x) ──────────► │
   │ ◄─── SYN-ACK (seq=y,ack=x+1)─│
   │ ──── ACK (ack=y+1) ────────► │
   │      CONNECTION ESTABLISHED  │
```
*Attack tie-in:* **SYN flood** sends many SYNs and never completes the handshake → server's half-open connection table fills → DoS.

### Common ports (memorize)
FTP 21 · SSH 22 · Telnet 23 · SMTP 25 · **DNS 53** · **HTTP 80** · POP3 110 · IMAP 143 · **HTTPS 443** · RDP 3389 · MySQL 3306.

### DNS (Domain Name System)
**Definition:** Distributed system that translates domain names (google.com) to IP addresses.
```
 Browser → Local cache → Recursive resolver → Root → TLD (.com) → Authoritative NS → IP returned
```
**Record types:** A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), NS, TXT, PTR (reverse).
**DNS attacks:** **Cache poisoning/spoofing** (fake record injected), DNS hijacking, DNS tunnelling (data exfil/C2), DDoS amplification.
**Defences:** **DNSSEC** (signed records), DoH/DoT (encrypted DNS), trusted resolvers, monitoring.

### HTTP vs HTTPS

| | HTTP | HTTPS |
|---|---|---|
| Port | 80 | 443 |
| Encryption | **None – plaintext** | **TLS encrypted** |
| Certificate | No | Yes (X.509 from CA) |
| Risk | Sniffing, MITM, tampering | Protects confidentiality, integrity, server authentication |
| Wireshark view | Readable requests, cookies, passwords | Only TLS handshake + encrypted "Application Data" |

HTTPS = **HTTP over TLS**. Also guarantees: server authenticity (certificate), integrity (MAC), confidentiality (encryption).

## 3.2 Cryptography Basics

**Definition:** Cryptography is the science of securing information by transforming it so only intended parties can read/verify it.
**Terms:** Plaintext → (Encryption + key) → Ciphertext → (Decryption + key) → Plaintext. **Cipher** = algorithm; **Key** = secret value; **Cryptanalysis** = breaking ciphers.

**Goals served:** Confidentiality (encryption), Integrity (hash/MAC), Authentication (certificates/signatures), Non-repudiation (digital signatures).

```
 3 types:  SYMMETRIC (1 shared key)   ASYMMETRIC (key pair)   HASHING (no key, one-way)
```

## 3.3 Symmetric Encryption (AES)
**Definition:** Same **secret key** is used for both encryption and decryption.

```
 Plaintext ──[ AES + SECRET KEY ]──► Ciphertext ──[ AES + SAME KEY ]──► Plaintext
```
- **Fast**, good for bulk data. **Problem:** *key distribution* — how to share the key securely?
- **Examples:** **AES**, DES (obsolete), 3DES (legacy), ChaCha20.

### AES (Advanced Encryption Standard)
- Block cipher, **block size 128 bits**; key sizes **128 / 192 / 256 bits** → **10 / 12 / 14 rounds**.
- Each round: **SubBytes** (substitution) → **ShiftRows** → **MixColumns** → **AddRoundKey** (final round skips MixColumns).
- Modes: **ECB** (insecure – patterns leak), **CBC** (uses IV), **CTR**, **GCM** (adds authentication — recommended).
- Standard replacing DES (NIST, 2001, Rijndael algorithm). Used in Wi-Fi (WPA2/3), TLS, disk encryption, VPNs.

**Block vs stream cipher:** block encrypts fixed-size chunks (AES); stream encrypts bit/byte at a time (RC4, ChaCha20).

## 3.4 Asymmetric Encryption (RSA)
**Definition:** Uses a **key pair** — **public key** (shared openly) and **private key** (kept secret). What one encrypts, only the other can decrypt.

```
 CONFIDENTIALITY:  encrypt with RECEIVER's PUBLIC key  →  decrypt with RECEIVER's PRIVATE key
 AUTHENTICITY:     sign with SENDER's PRIVATE key      →  verify with SENDER's PUBLIC key
```
- **Slow** → used for key exchange, signatures, certificates (not bulk data).
- **RSA:** based on difficulty of **factoring the product of two large primes**. Key sizes: **2048 bits minimum** recommended (3072/4096 stronger).
- Others: **ECC** (shorter keys, same security), Diffie-Hellman (key agreement), DSA/ECDSA (signatures).

**RSA steps (just for theory marks):** choose primes p,q → n = p×q → φ(n) = (p−1)(q−1) → choose e (coprime to φ) → d = e⁻¹ mod φ → **public key (e, n)**, **private (d, n)** → Encrypt: C = Mᵉ mod n → Decrypt: M = Cᵈ mod n.

### Symmetric vs Asymmetric

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | 1 shared secret key | Public + private pair |
| Speed | Very fast | Slow (100–1000× slower) |
| Key size | 128–256 bits | 2048+ bits (RSA) |
| Key distribution | Hard problem | Easy (public key is public) |
| Use | Bulk data encryption | Key exchange, signatures, certs |
| Examples | AES, 3DES | RSA, ECC, DH |

**Hybrid encryption (what real systems use, e.g., TLS):** Use asymmetric crypto to securely exchange a random **session key**, then use fast **symmetric** encryption (AES) for the actual data.

## 3.5 Hashing (MD5, SHA-256)
**Definition:** A hash function converts input of any size into a **fixed-length digest** using a one-way mathematical function. **No key. Cannot be reversed.**

**Properties (very commonly asked):**
1. **Deterministic** – same input → same hash.
2. **Fixed output length.**
3. **One-way (pre-image resistance)** – can't get input from hash.
4. **Avalanche effect** – tiny input change → completely different hash.
5. **Collision resistance** – infeasible to find two inputs with the same hash.
6. Fast to compute.

| | MD5 | SHA-256 |
|---|---|---|
| Output | 128 bits (32 hex chars) | 256 bits (64 hex chars) |
| Family | MD (Ron Rivest, 1991) | SHA-2 (NSA/NIST) |
| Security | **Broken – collisions found; do NOT use for security** | **Secure; widely used** |
| Use today | Non-security checksums only | Integrity, certificates, blockchain, signatures |

**Uses:** file integrity verification, password storage (with **salt** + slow hash like bcrypt/Argon2/PBKDF2), digital signatures, blockchain, malware signatures.
**Salt:** random value added to password before hashing → defeats rainbow tables & identical-password detection.
**Hash vs Encryption:** hash = one-way, no key, integrity; encryption = two-way, key needed, confidentiality.
**HMAC:** hash + secret key → integrity **and** authenticity.

```bash
sha256sum file.txt                 # compute SHA-256
md5sum file.txt                    # compute MD5
openssl dgst -sha256 file.txt      # SHA-256 using OpenSSL
sha256sum -c checksums.txt         # verify against a list of expected hashes
```
**Verify integrity:** compute hash of downloaded file → compare with publisher's hash → match = unmodified.

## 3.6 Digital Signatures & Certificates

### Digital signature
**Definition:** A cryptographic mechanism to prove **authenticity, integrity and non-repudiation** of a message/document, created using the sender's **private key**.

```
 SIGNING (sender)                              VERIFYING (receiver)
 Message ──► HASH ──► Digest                   Message ──► HASH ──► Digest A
                         │                                              │
          encrypt with SENDER'S PRIVATE KEY                             ▼ compare
                         ▼                     Signature ──► decrypt with SENDER'S PUBLIC KEY ──► Digest B
                    SIGNATURE ── sent with message ──►          A == B  → VALID (authentic + unaltered)
```
**Provides:** Authentication (who signed) · Integrity (unchanged) · Non-repudiation (signer can't deny). **Does NOT provide confidentiality** (message isn't encrypted unless separately encrypted).

### Digital certificate (X.509)
**Definition:** Electronic document that **binds a public key to an identity** (person/website/org), digitally signed by a trusted **Certificate Authority (CA)**.

**Contents:** Subject (owner/domain) · Subject's **public key** · Issuer (CA) · Serial number · **Validity period** (not before/after) · Signature algorithm · **CA's digital signature** · Extensions (SAN – alternate domain names, key usage).

**Types by validation:** DV (domain only) · OV (organization) · EV (extended).
**Revocation:** CRL (list) / **OCSP** (online status check).

## 3.7 PKI — Public Key Infrastructure
**Definition:** The framework of **people, policies, hardware, software and procedures** needed to create, manage, distribute, use, store and revoke digital certificates and public keys.

**Components:**
- **CA (Certificate Authority)** – issues & signs certificates (DigiCert, Let's Encrypt).
- **RA (Registration Authority)** – verifies identity before CA issues.
- **Certificate repository** (directory) + **CRL/OCSP** for revocation.
- **Digital certificates**, **key pairs**, **end entities** (users/servers).

```
        ROOT CA  (self-signed, offline, in browser/OS trust store)
           │ signs
     INTERMEDIATE CA
           │ signs
   END-ENTITY CERT (website, e.g. example.com)       ← "Chain of Trust"
```
**How trust works:** Browser receives server cert → checks signature chain up to a trusted Root CA in its store → checks validity dates, domain name match, revocation status → if all OK, shows 🔒.

**PKI process:** Entity generates key pair + **CSR** (Certificate Signing Request) → RA verifies identity → CA signs & issues certificate → certificate installed on server → clients validate it → revoked/expired when needed.

## 3.8 VPN and SSL/TLS Basics

### VPN (Virtual Private Network)
**Definition:** Creates an **encrypted tunnel** over a public network (internet) so remote users/sites communicate as if on a private network.
```
 Laptop ══════ ENCRYPTED TUNNEL (over Internet) ══════ VPN Gateway ── Corporate LAN
```
- **Types:** **Remote-access VPN** (user → company) · **Site-to-site VPN** (office ↔ office).
- **Protocols:** **IPsec** (network layer), **SSL/TLS VPN / OpenVPN** (works over 443), **WireGuard** (modern, fast), L2TP/IPsec, PPTP (insecure/obsolete).
- **Provides:** confidentiality, integrity, authentication, hides IP from local network. **Limits:** doesn't stop malware/phishing; VPN provider/endpoint is trusted.
- **Split tunnel** (only corporate traffic via VPN) vs **full tunnel** (all traffic).

### SSL/TLS
**Definition:** **TLS (Transport Layer Security)** — successor to SSL — a protocol that provides **encryption, authentication and integrity** for data between client and server (basis of HTTPS). SSL (v2/v3) and TLS 1.0/1.1 are **deprecated**; use **TLS 1.2 / 1.3**.

**Simplified TLS handshake:**
```
 CLIENT                                           SERVER
   │ 1. ClientHello (TLS versions, ciphers, random) ─►│
   │◄─ 2. ServerHello (chosen cipher, random) ────────│
   │◄─ 3. Server CERTIFICATE (public key, signed by CA)│
   │ 4. Client VERIFIES certificate (CA chain, domain, expiry)
   │ 5. Key exchange: client sends PRE-MASTER secret (RSA)  /  ECDHE exchange
   │      both derive same SESSION KEYS (symmetric)    │
   │ 6. Finished (encrypted) ◄────────────────────────►│
   │══════ Secure channel: data encrypted with AES ═════│
```
**TLS combines everything:** asymmetric (key exchange/auth) + symmetric (bulk data) + hashing/MAC (integrity) + certificates (identity).
**TLS 1.3 improvements:** faster (1-RTT), removes weak ciphers, forward secrecy mandatory.
**Forward secrecy:** past sessions stay safe even if the server's private key leaks later (ephemeral DH keys).
**Common attacks:** MITM with fake cert, downgrade, expired/self-signed certs, SSL stripping (counter: **HSTS**).

## 3.9 Wireshark Basics & Packet Analysis
**Wireshark:** open-source **packet analyzer** — captures and dissects network traffic (needs a network interface in capture mode). Command-line cousin: **tshark**; **tcpdump**.

**Workflow:** select interface → **Start capture** → generate traffic (browse) → **Stop** → apply **display filter** → inspect packet list / details / bytes panes → follow stream.

**Three panes:** Packet List (summary) · Packet Details (layer-wise tree: Ethernet → IP → TCP → HTTP) · Packet Bytes (hex).

**Display filters (common):**
```
http                                 # only HTTP
tls                                  # only TLS/HTTPS
tcp.port == 443                      # traffic on port 443
ip.addr == 192.168.1.10              # one host (src or dst)
http.request.method == "POST"        # POST requests (e.g., logins)
tls.handshake.type == 1              # TLS ClientHello
tcp.flags.syn == 1 && tcp.flags.ack == 0    # new connection attempts (SYNs)
dns                                  # DNS queries/responses
```
**Capture filter** (applied *before* capture, BPF syntax): `host 10.0.0.5`, `tcp port 80`. **Display filter** applies *after* capture to what you see. (Don't mix their syntaxes.)

### Lab: HTTP vs HTTPS in Wireshark
| Observation | HTTP (port 80) | HTTPS (port 443) |
|---|---|---|
| Protocol column | HTTP | TLSv1.2 / TLSv1.3 |
| Request URL, headers, cookies | **Visible in plaintext** | Hidden (encrypted) |
| Form login data (POST) | **Username/password readable** | Not readable |
| Handshake | Only TCP 3-way | TCP + **TLS handshake** (Client/Server Hello, certificate) |
| Application data | Plain | "Application Data" encrypted bytes |
| Conclusion | Vulnerable to sniffing/MITM | Confidentiality + integrity protected |

## 3.10 Hands-On — OpenSSL Cheat Sheet

```bash
# ── Symmetric (AES-256-CBC with password-based key) ──
openssl enc -aes-256-cbc -salt -pbkdf2 -in secret.txt -out secret.enc          # encrypt (prompts for password)
openssl enc -d -aes-256-cbc -pbkdf2 -in secret.enc -out secret.dec             # decrypt
# (same options must be used for decrypt; -pbkdf2 derives key from password)

# ── Hashing / integrity ──
openssl dgst -sha256 secret.txt                      # SHA-256 digest
openssl dgst -md5 secret.txt                         # MD5 (for comparison only)

# ── Asymmetric (RSA key pair) ──
openssl genrsa -out private.pem 2048                 # generate private key
openssl rsa -in private.pem -pubout -out public.pem  # extract public key
openssl pkeyutl -encrypt -pubin -inkey public.pem -in msg.txt -out msg.enc    # encrypt with PUBLIC key
openssl pkeyutl -decrypt -inkey private.pem -in msg.enc -out msg.dec          # decrypt with PRIVATE key

# ── Digital signature ──
openssl dgst -sha256 -sign private.pem -out msg.sig msg.txt                   # sign with PRIVATE key
openssl dgst -sha256 -verify public.pem -signature msg.sig msg.txt            # verify with PUBLIC key → "Verified OK"

# ── Certificates ──
openssl x509 -in cert.pem -text -noout               # inspect certificate details
openssl s_client -connect example.com:443            # view a site's TLS handshake & cert chain
```
**Expected results (write in exam):** Encryption → unreadable binary `.enc`; decryption restores identical text; changing even one character of the file changes the SHA-256 completely; modifying the message after signing → verification **fails**.

**Browser certificate analysis (Lab 3):** click 🔒 → *Connection is secure → Certificate* → note Issued to / Issued by (CA) / Validity dates / Public key algorithm / Signature algorithm / SAN / chain.

---

## ❓ UNIT 3 — Q&A

### 🟢 Short Questions (2–3 marks)

**Q1. What is the difference between HTTP and HTTPS?**
HTTP sends data in plaintext on port 80; HTTPS is HTTP over TLS on port 443, giving encryption, integrity and server authentication via certificates.

**Q2. What is DNS? Name one DNS attack.**
DNS translates domain names to IP addresses. Attack: **DNS cache poisoning** — fake records injected so users are redirected to malicious sites.

**Q3. What is the TCP three-way handshake?**
SYN → SYN-ACK → ACK; establishes a reliable TCP connection between client and server.

**Q4. Define symmetric encryption. Give examples.**
Encryption where the same secret key encrypts and decrypts data. Examples: AES, DES, 3DES.

**Q5. Define asymmetric encryption. Give examples.**
Encryption using a public/private key pair. Examples: RSA, ECC, Diffie-Hellman.

**Q6. What is AES? State its block size and key sizes.**
Advanced Encryption Standard — symmetric block cipher with 128-bit blocks and 128/192/256-bit keys (10/12/14 rounds).

**Q7. What is a hash function? State two properties.**
Function mapping data to a fixed-length digest. Properties: one-way (irreversible), deterministic, avalanche effect, collision-resistant.

**Q8. Why is MD5 considered insecure?**
Practical collision attacks exist (two different inputs can produce the same hash), so it can't guarantee integrity; use SHA-256 or stronger.

**Q9. What is a digital signature?**
A hash of a message encrypted with the sender's private key; verified with the public key to ensure authenticity, integrity and non-repudiation.

**Q10. What is a digital certificate?**
An X.509 document that binds a public key to an identity, signed by a trusted CA.

**Q11. What is a CA?**
Certificate Authority — a trusted entity that verifies identities and issues/signs digital certificates (e.g., Let's Encrypt, DigiCert).

**Q12. What is PKI?**
Framework (CA, RA, certificates, key management, revocation) that manages public keys and certificates to enable secure communication.

**Q13. What is a VPN?**
An encrypted tunnel over a public network providing confidential, authenticated communication as if on a private network.

**Q14. What is TLS? Why is it better than SSL?**
TLS is the modern protocol providing encryption/authentication/integrity for network communication; SSL versions are deprecated due to vulnerabilities (POODLE, etc.).

**Q15. What is Wireshark?**
Open-source packet capture and protocol analysis tool used to inspect network traffic.

**Q16. Differentiate hashing and encryption.**
Hashing: one-way, keyless, fixed output, integrity. Encryption: two-way, uses key, reversible, confidentiality.

**Q17. What is a salt in password hashing?**
Random data added to a password before hashing to make each hash unique and defeat rainbow-table attacks.

### 🟡 Medium Questions (5 marks)

**Q18. Differentiate between symmetric and asymmetric encryption.**
Use the table in 3.4 (key, speed, key distribution, use, examples) + mention hybrid encryption in TLS.

**Q19. Explain the AES algorithm briefly.**
Block cipher, 128-bit blocks, key lengths and rounds, round operations (SubBytes, ShiftRows, MixColumns, AddRoundKey), modes (ECB/CBC/GCM), applications, strengths (fast, secure, hardware support).

**Q20. Explain RSA with key generation, encryption and decryption steps.**
Steps in 3.4 (p, q, n, φ, e, d; C = Mᵉ mod n; M = Cᵈ mod n), security from factoring problem, key size 2048+, usage (key exchange, signatures).

**Q21. Explain hash functions, their properties and uses. Compare MD5 and SHA-256.**
Definition, six properties, table MD5 vs SHA-256, uses (integrity, password storage w/ salt, signatures), `sha256sum` example.

**Q22. Explain how digital signatures work with a diagram.**
Diagram from 3.6 (hash → encrypt with private key → verify with public key); services provided (authentication, integrity, non-repudiation); not confidentiality.

**Q23. Explain digital certificates and their contents.**
Definition, X.509 fields list, CA signing, validity/expiry, revocation (CRL/OCSP), validation types (DV/OV/EV), browser check.

**Q24. Explain PKI and its components with the chain of trust.**
Components (CA, RA, repository, certs, CRL/OCSP), diagram Root → Intermediate → End-entity, how a browser validates, CSR process.

**Q25. Explain VPN: types, protocols, and security benefits.**
Remote-access vs site-to-site, IPsec/OpenVPN/WireGuard, tunnel diagram, benefits, limits, split vs full tunnel.

**Q26. Explain the TLS handshake with a diagram.**
Diagram in 3.8: Client Hello → Server Hello + cert → certificate verification → key exchange → session keys → encrypted data. Mention symmetric+asymmetric+hash combo.

**Q27. Compare HTTP and HTTPS traffic as seen in Wireshark.** *(Lab 3)*
Table from 3.9 (protocol column, plaintext visibility, login data, TLS handshake, conclusion) + the filters `http`, `tls`, `tcp.port == 443`.

**Q28. Explain DNS and common DNS attacks and defenses.**
Resolution process diagram, record types, cache poisoning/hijacking/tunnelling, DNSSEC & DoH/DoT.

### 🔴 Long Questions (10 marks)

**Q29. Explain cryptography in detail: symmetric, asymmetric and hashing, with examples and use cases.**
**Structure:** definition & goals mapped to CIA → terminology → symmetric (AES, diagram, pros/cons) → asymmetric (RSA, diagram, pros/cons) → comparison table → hashing (MD5 vs SHA-256, properties, salt) → hybrid encryption → real-world use (TLS, WhatsApp, passwords, Wi-Fi) → conclusion.

**Q30. Explain Public Key Infrastructure, digital certificates and digital signatures and how they together ensure trust on the internet.**
PKI components + trust chain diagram → certificate contents → signing & verification diagram → CSR/issuance/revocation lifecycle → how a browser validates a site → attacks (fake CA, expired cert, MITM) and defences → conclusion.

**Q31. Describe SSL/TLS and how HTTPS secures web communication. Draw the handshake.**
Need for TLS (HTTP weaknesses) → protocols/versions → handshake diagram with each step → cryptographic components (asymmetric/symmetric/hash/cert) → TLS 1.3 + forward secrecy → attacks (SSL stripping, downgrade, MITM) → mitigations (HSTS, certificate pinning, strong ciphers) → conclusion.

**Q32. Explain network protocols (TCP/IP, DNS, HTTP/HTTPS) and the security threats at each layer.**
TCP/IP 4-layer table with protocols & threats → handshake diagram & SYN flood → DNS & poisoning → HTTP vs HTTPS table → defences per layer (firewall, DNSSEC, TLS, ingress filtering) → conclusion.

**Q33. Write the procedure to simulate file encryption/decryption, hashing and digital signature creation/verification using OpenSSL.** *(Lab 3)*
Aim → requirements (Linux, OpenSSL) → steps with commands from 3.10 (AES encrypt/decrypt, SHA-256 hash and tamper check, RSA keygen, sign, verify) → expected output for each → observation (tampering breaks hash/signature) → conclusion.

**Q34. Explain VPN and its working, protocols and role in secure communication.**
Definition, tunnel diagram, encryption & authentication process, IPsec (AH/ESP, transport/tunnel mode) vs TLS VPN vs WireGuard, use-cases (remote work, site-to-site), limitations → conclusion.

---
# UNIT 4 — Web Security, Attacks & Incident Handling
*(11 hrs | CO4, CO5)*

## 4.1 OWASP Top 10 (focus: XSS, SQLi, CSRF)
**OWASP** = Open Worldwide Application Security Project — non-profit that publishes the **Top 10**: a standard *awareness* list of the most critical web application security risks (updated roughly every 3–4 years).

**OWASP Top 10 : 2025 (latest)**
| # | Category |
|---|---|
| A01 | **Broken Access Control** |
| A02 | **Security Misconfiguration** |
| A03 | **Software Supply Chain Failures** *(new; replaces "Vulnerable & Outdated Components")* |
| A04 | **Cryptographic Failures** |
| A05 | **Injection** *(includes SQLi, XSS, command injection)* |
| A06 | **Insecure Design** |
| A07 | **Authentication Failures** |
| A08 | **Software or Data Integrity Failures** |
| A09 | **Security Logging & Alerting Failures** |
| A10 | **Mishandling of Exceptional Conditions** *(new)* |

**OWASP Top 10 : 2021 (older; many textbooks/notes still use it)**
A01 Broken Access Control · A02 Cryptographic Failures · A03 **Injection** (includes XSS) · A04 Insecure Design · A05 Security Misconfiguration · A06 Vulnerable & Outdated Components · A07 Identification & Authentication Failures · A08 Software & Data Integrity Failures · A09 Security Logging & Monitoring Failures · A10 SSRF.

> **Exam tip:** If your teacher/slides use the 2021 list, write 2021; you can add "latest 2025 edition reorders these and adds Supply Chain Failures & Mishandling of Exceptional Conditions" for extra marks. **XSS & SQLi both fall under *Injection*.** CSRF no longer has its own Top-10 slot (it was in 2013) but remains a core attack related to broken session/access control and is on your syllabus.

### A) SQL Injection (SQLi)
**Definition:** Attacker inserts malicious **SQL code** into an input field/parameter so the application's database executes unintended queries.

**Why it happens:** user input is **concatenated directly** into SQL strings (no validation / no parameterization).

**Vulnerable query idea (pseudocode):**
```
query = "SELECT * FROM users WHERE username='" + input_user + "' AND password='" + input_pass + "'"
```
Attacker enters username: `admin' --` (or `' OR '1'='1`) →
```
SELECT * FROM users WHERE username='admin' --' AND password='...'
```
`--` comments out the password check → **login bypass**.

```
 ATTACKER ──malicious input──► WEB APP ──builds unsafe SQL──► DATABASE
     ▲                                                           │
     └──────── dumps users / bypasses login / modifies data ◄────┘
```

**Types:** **In-band** (error-based, **UNION-based**) · **Blind** (boolean-based, time-based) · **Out-of-band**.
**Impact:** authentication bypass, data theft (CIA: **Confidentiality**), data modification/deletion (**Integrity**), sometimes server takeover.

**Prevention (key marks):**
1. **Parameterized queries / prepared statements** (best defence)
2. ORM / stored procedures (safely written)
3. **Input validation** (whitelist) & sanitization
4. **Least-privilege DB account** (no admin rights for the web app)
5. Hide detailed error messages
6. **WAF** as an extra layer
7. Regular testing (SAST/DAST, pen-test)

### B) Cross-Site Scripting (XSS)
**Definition:** Attacker injects malicious **client-side script (JavaScript)** into a web page that other users view; script runs in the victim's browser with the site's privileges.

| Type | How it works | Example |
|---|---|---|
| **Reflected** | Payload in URL/request is immediately reflected in response; victim must click crafted link | Search box echoes `<script>…</script>` |
| **Stored (Persistent)** | Payload saved on server (comment, profile, guestbook); runs for **every** visitor | Malicious comment on a blog |
| **DOM-based** | Client-side JS writes untrusted data into the DOM; payload never reaches server | `innerHTML = location.hash` |

```
 STORED XSS:
 Attacker ─► posts <script> in comment ─► DATABASE ─► Victim loads page ─► script runs in victim's browser
                                                                         └─► steals session cookie / redirects / defaces
```
**Impact:** **session cookie theft (session hijacking)**, credential theft via fake forms, defacement, redirect to malware, keylogging.
**Test payload (lab, harmless demo):** `<script>alert('XSS')</script>`

**Prevention:**
1. **Output encoding/escaping** (HTML-encode `<`, `>`, `&`, quotes) — #1 defence
2. **Input validation** (whitelist)
3. **Content Security Policy (CSP)** header
4. **HttpOnly** + **Secure** cookie flags (JS can't read cookie)
5. Use safe APIs (`textContent` not `innerHTML`), modern frameworks that auto-escape
6. WAF

### C) Cross-Site Request Forgery (CSRF)
**Definition:** Attacker tricks an **authenticated** user's browser into sending an unwanted request (transfer money, change email/password) to a trusted site, because the browser **automatically attaches the session cookie**.

```
 1. Victim logs in to bank.com  (browser holds session cookie)
 2. Victim visits evil.com (while still logged in)
 3. evil.com page silently triggers:  POST bank.com/transfer?to=attacker&amt=5000
 4. Browser attaches bank.com cookie ──► bank executes it as the victim ✔ (forged request)
```
**Key point:** the attacker doesn't steal the cookie — they **ride on the victim's session**. Needs a state-changing action + automatic credential (cookie) sending + no unpredictable token.

**Prevention:**
1. **Anti-CSRF tokens** (unique, unpredictable per-session/per-form token validated server-side)
2. **SameSite cookies** (`SameSite=Lax/Strict`)
3. Verify **Origin/Referer** headers
4. Re-authentication / CAPTCHA for sensitive actions
5. Use POST/PUT/DELETE for state changes (not GET) — plus token

### XSS vs CSRF vs SQLi (high-probability comparison)

| | SQLi | XSS | CSRF |
|---|---|---|---|
| Attacks | The **database/back-end** | The **user's browser** (client side) | The **user's authenticated session** |
| Injects | SQL commands | JavaScript | Forged HTTP request |
| Exploits | Unsanitized input in queries | Unescaped output on page | Trust the site has in user's browser/cookies |
| Needs victim action? | No | Yes (visit page/click link) | Yes (be logged in + visit attacker page) |
| Result | Data theft/auth bypass | Cookie theft, defacement | Unauthorized actions as victim |
| Main defence | Parameterized queries | Output encoding + CSP | Anti-CSRF token + SameSite |

### Other OWASP items (one-liners)
- **Broken Access Control:** users act outside their permissions (IDOR: changing `?id=101` to `102` to view someone else's data; privilege escalation). Fix: deny-by-default, server-side checks, least privilege.
- **Cryptographic Failures:** weak/no encryption, plaintext passwords, old TLS, MD5. Fix: TLS, strong algorithms, salted hashing.
- **Security Misconfiguration:** default passwords, open admin pages, verbose errors, unneeded features. Fix: hardening, config review, remove defaults.
- **Insecure Design:** missing threat modelling/secure design. Fix: secure SDLC, threat modelling.
- **Vulnerable/outdated components & supply chain failures:** libraries with known flaws or compromised dependencies (Equifax/Struts, SolarWinds). Fix: SBOM, dependency scanning, patching.
- **Authentication failures:** weak passwords, no MFA, credential stuffing, exposed session IDs.
- **Integrity failures:** unsigned updates, insecure deserialization, CI/CD tampering.
- **Logging & alerting failures:** attacks go undetected; no alerts. Fix: central logging + SIEM alerts.
- **SSRF** (in 2021 list; merged into Broken Access Control in 2025): server tricked into making requests to internal resources.

## 4.2 Web Application Firewalls (WAF)
**Definition:** A WAF filters, monitors and blocks **HTTP/HTTPS traffic to and from a web application** at **Layer 7**, protecting against attacks like SQLi, XSS, CSRF, file inclusion, bot abuse.

```
 Internet ─► [ WAF: inspect HTTP requests ] ─► Web server ─► Database
                 │ rules/signatures/behaviour
                 └─► BLOCK malicious request (e.g., ' OR 1=1, <script>)
```

| | Network Firewall | WAF |
|---|---|---|
| Layer | 3–4 (IP/port) | **7 (HTTP content)** |
| Looks at | Addresses, ports, protocols | URLs, parameters, headers, cookies, payloads |
| Stops | Unauthorized network access | SQLi, XSS, CSRF, bots |

- **Deployment:** reverse proxy, network appliance, host-based/module (ModSecurity), cloud WAF (Cloudflare, AWS WAF).
- **Models:** **Blacklist** (block known bad patterns, e.g., OWASP Core Rule Set), **Whitelist** (allow only known good), **Hybrid**. Modes: detection (log) vs prevention (block).
- **Limitations:** false positives/negatives, can be bypassed, not a substitute for secure coding, needs tuning, can't fix business-logic flaws.

## 4.3 Authentication Flaws & Session Hijacking

### Common authentication flaws
Weak/default passwords · no account lockout/rate limiting (**brute force**) · **credential stuffing** (reused leaked passwords) · plaintext/weakly-hashed password storage · missing MFA · predictable/insecure password reset · exposing session ID in URL · long/never-expiring sessions · no logout invalidation.

**Attacks:** brute force, dictionary attack, credential stuffing, password spraying, phishing, keylogging.

### Session management
**Session:** after login, server issues a **session ID** (stored in a cookie); each request carries it so the server knows who you are. If an attacker gets this ID, they **are** you.

### Session hijacking
**Definition:** Attacker takes over a valid user session by stealing/guessing/forcing the session ID.

| Technique | Explanation |
|---|---|
| **Session sniffing** | Capture cookie on unencrypted (HTTP/public Wi-Fi) traffic |
| **XSS** | Script reads `document.cookie` and sends it to the attacker |
| **Session fixation** | Attacker sets a known session ID before victim logs in, then reuses it |
| **Session prediction** | Guess weak/sequential IDs |
| **MITM** | Intercept traffic between user and server |

**Prevention:** HTTPS everywhere + **HSTS** · cookie flags **Secure**, **HttpOnly**, **SameSite** · **regenerate session ID after login** · random, long session IDs · short timeouts & logout invalidation · bind to context (IP/user-agent, cautiously) · MFA · fix XSS.
**Good authentication practice:** strong password policy, hashing with salt (bcrypt/Argon2), MFA, lockout/rate-limit, secure reset flow.

## 4.4 Logs & SIEM Concepts

### Logs
**Log:** time-stamped record of events in a system/app/device. **Why:** detect attacks, troubleshoot, forensics, compliance, accountability.

| Log type | Examples | Shows |
|---|---|---|
| System/OS | `/var/log/syslog`, Windows Event Log | Boot, errors, service events |
| **Authentication** | `/var/log/auth.log`, Windows Security log | Logins, failures, sudo use |
| Web server/access | Apache/Nginx `access.log`, `error.log` | Requests, IPs, URLs, status codes |
| Firewall/IDS | UFW log, Snort/Suricata alerts | Blocked/allowed traffic, alerts |
| Application/DB | App logs, DB audit | Queries, errors |

**Web access log line (know how to read it):**
```
192.168.1.50 - - [06/Dec/2026:10:15:32 +0530] "GET /login.php?id=1' OR '1'='1 HTTP/1.1" 200 5123
 │ client IP          │ timestamp               │ request (method, URL)           │ status │ bytes
```
**HTTP status codes:** 200 OK · 301/302 redirect · **401** Unauthorized · **403** Forbidden · 404 Not found · **500** Server error (SQLi attempts often cause 500s).

**Signs of attacks in logs:** many 401/403 from one IP (**brute force**) · requests containing `' OR 1=1`, `UNION SELECT`, `--` (**SQLi**) · `<script>`, `%3Cscript%3E` (**XSS**) · very high request rate (**DoS**) · access at odd hours · requests to `/admin`, `/wp-login` from scanners · many 404s in sequence (directory scan).

**Linux log-analysis commands (Lab):**
```bash
sudo grep "Failed password" /var/log/auth.log                                   # all failed SSH logins
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr   # failed attempts per IP
sudo tail -f /var/log/auth.log                                                  # watch live
journalctl -u ssh --since "1 hour ago"                                          # systemd journal for SSH service
sudo lastb | head                                                               # recent failed logins
```
*(On Ubuntu `/var/log/auth.log` is where login events go; on RHEL/CentOS it's `/var/log/secure`.)*

### SIEM — Security Information & Event Management
**Definition:** Platform that **collects, normalizes, correlates, analyzes and alerts** on log/event data from across the organization in near real-time; also stores logs for compliance and forensics.

```
 Firewalls ─┐
 Servers   ─┤                      ┌─► Correlation rules ─► ALERTS ─► SOC analyst
 Endpoints ─┼─► COLLECT ─► NORMALIZE ─► STORE ─┤                          │
 Apps/Web  ─┤   (agents,   (common    (search/  └─► Dashboards/Reports      ▼
 Cloud     ─┘    syslog)    format)    retain)                       Incident Response
```
**Functions:** log collection & aggregation · normalization · **correlation** (e.g., 50 failed logins + success = possible breach) · alerting · dashboards · retention/compliance · forensic search · threat-intel integration.
**Tools:** **Splunk** (free tier available), **ELK/Elastic Stack** (Elasticsearch, Logstash, Kibana — open source), IBM QRadar, Microsoft Sentinel, Wazuh.
**ELK roles:** *Logstash/Beats* collect & parse → *Elasticsearch* stores/indexes → *Kibana* visualizes.
**SIEM vs log management:** log management stores/searches logs; SIEM adds **correlation, alerting and security analytics**.
**Related:** **SOC** (Security Operations Center) uses SIEM; **SOAR** automates response; **IDS/IPS** feed SIEM.
**Challenges:** alert fatigue/false positives, log volume & cost, tuning, skilled analysts.

## 4.5 Basics of Threat Hunting & Forensic Analysis

### Threat hunting
**Definition:** **Proactive**, human-led search through networks/endpoints/logs for threats that **evaded automated defences** — assuming "breach already happened".
- **Hypothesis-driven loop:** Form hypothesis (e.g., "attacker using PowerShell for persistence") → Collect data (logs, EDR, network) → Investigate/analyze → Confirm or reject → Respond & improve detections → repeat.
- **Sources:** SIEM logs, EDR telemetry, DNS/proxy logs, NetFlow, threat intelligence.
- **Indicators:** **IoC** (Indicator of Compromise – malicious IP, hash, domain) vs **IoA** (Indicator of Attack – behaviour). Frameworks: **MITRE ATT&CK** (catalog of attacker tactics & techniques).
- **Reactive vs proactive:** alerts/IDS are reactive; hunting is proactive.

### Digital forensics
**Definition:** Scientific process of **identifying, preserving, collecting, analyzing and presenting digital evidence** in a legally acceptable way.

**Process:** **Identification → Preservation → Collection → Examination → Analysis → Reporting/Presentation.**
- **Chain of custody:** documented record of who handled the evidence, when, and how → keeps evidence admissible.
- **Order of volatility** (collect most volatile first): CPU registers/cache → RAM → network connections/process list → disk → remote logs/backups → archives.
- **Preserve integrity:** work on **forensic copies (bit-by-bit disk images)**, use **write blockers**, compute **hash (SHA-256)** of original & image to prove they're identical.
- **Artifacts examined:** logs, deleted files, browser history, registry, memory dumps, network captures (pcap), timelines, metadata.
- **Types:** disk, memory, network, mobile, cloud forensics.
- **Tools (names):** Autopsy/Sleuth Kit, FTK Imager, Volatility (memory), Wireshark.

| Threat hunting | Forensics |
|---|---|
| Proactive – finds hidden threats | Reactive – investigates after an incident |
| Goal: detect early | Goal: reconstruct what happened, evidence |
| Works on logs/telemetry live | Works on preserved images/evidence |

## 4.6 Incident Response (IR) Phases
**Incident:** event that violates security policy or threatens CIA (malware outbreak, data breach, DDoS, account compromise).
**Incident Response:** organized approach to prepare for, detect, contain and recover from incidents and limit damage/cost.

**NIST SP 800-61 lifecycle (4 phases):**
```
  ┌──────────────┐      ┌─────────────────────────┐      ┌───────────────────────┐      ┌──────────────────┐
  │ 1.PREPARATION│ ───► │ 2.DETECTION & ANALYSIS  │ ───► │ 3.CONTAINMENT,        │ ───► │ 4.POST-INCIDENT  │
  │              │      │                         │      │   ERADICATION &       │      │    ACTIVITY      │
  └──────────────┘      └─────────────────────────┘      │   RECOVERY            │      │ (Lessons learned)│
          ▲                                               └───────────────────────┘      └────────┬─────────┘
          └───────────────────────────── improve ◄───────────────────────────────────────────────┘
```

**SANS 6-step version (very common in syllabi — "PICERL"):**
| # | Phase | Key activities |
|---|---|---|
| 1 | **Preparation** | IR policy & plan, IR team & roles, tools (SIEM, EDR, forensics kit), backups, training, contact lists, playbooks |
| 2 | **Identification (Detection)** | Detect via alerts/logs/users; **validate** (true/false positive); classify type & **severity**; document; notify |
| 3 | **Containment** | Stop spread: isolate host/network segment, disable accounts, block IPs. **Short-term** (quick isolation) & **long-term** (temporary fixes); preserve evidence |
| 4 | **Eradication** | Remove root cause: delete malware/backdoors, close vulnerability, patch, reset credentials |
| 5 | **Recovery** | Restore systems from clean backups, test, monitor closely, return to production |
| 6 | **Lessons Learned** | Post-incident review/report: what happened, timeline, what worked/failed, update plan & controls |

**Remember:** **P-I-C-E-R-L** → *Prepare, Identify, Contain, Eradicate, Recover, Learn.*
**Roles in IR team:** Incident manager/lead, SOC analysts, forensic analysts, IT/network admins, legal, HR, PR/communications, management.
**Severity:** Low / Medium / High / Critical based on impact on CIA, data sensitivity, scope.

### Incident report — what to include (Lab 4 output)
1. **Title, ID, date/time, reporter, handler**
2. **Executive summary**
3. **Incident description & classification** (type, severity, CIA affected)
4. **Timeline** of events (detection → containment → recovery)
5. **Affected assets/systems/users**
6. **Root cause / attack vector** (map to kill chain if possible)
7. **Evidence & indicators** (logs, IPs, hashes)
8. **Actions taken** (containment, eradication, recovery)
9. **Impact assessment** (data, downtime, cost)
10. **Recommendations / lessons learned**
11. **Sign-off**

**Mock scenario example — SSH brute force:** *Detection:* 500+ "Failed password" from one IP in 10 min in `auth.log`, then one success. *Containment:* block IP with `ufw deny from <IP>`, force password reset, disable account. *Eradication:* check for backdoors/new users/cron jobs, patch. *Recovery:* restore if needed, enable key-based auth/fail2ban/MFA. *Lessons:* enforce lockout, disable password auth, monitoring alert threshold.

## 4.7 Hands-On — DVWA & Log Analysis

### DVWA (Damn Vulnerable Web Application)
**What:** Deliberately vulnerable PHP/MySQL web app for **legal, safe** practice of attacks/defences. **Run only inside an isolated VM/lab network — never expose to the internet.** Has security levels **Low / Medium / High / Impossible** (shows how fixes improve).

**Setup (concept):** VM (Kali/Ubuntu) → install web server (Apache) + PHP + MariaDB/MySQL → deploy DVWA → create/reset database from the setup page → log in (default creds are documented on DVWA's page) → set **DVWA Security = Low** → use modules (SQL Injection, XSS Reflected/Stored, CSRF, Brute Force).

**SQLi demo (Low level):**
- Input in "User ID" field: `1' OR '1'='1` → app returns **all users** (instead of one) → proves injection.
- Observe query logic changed; (optional) `UNION`-based extraction of the user table.
- **Log the impact:** which data was exposed (CIA → Confidentiality). Check access logs for the `' OR '1'='1` pattern.
- **Fix:** parameterized queries — see how "Impossible" level behaves.

**XSS demo:**
- Reflected: input `<script>alert('XSS')</script>` in the name box → popup shows script executed.
- Stored: post the same payload in the guestbook → pops for every visitor.
- **Prevention demo:** at higher levels input is encoded/filtered; add output escaping & CSP.

**Log analysis:** open Apache `access.log` (`/var/log/apache2/access.log`) → search suspicious strings:
```bash
grep -i "union\|' or\|%27" /var/log/apache2/access.log     # possible SQLi
grep -i "<script\|%3Cscript" /var/log/apache2/access.log   # possible XSS
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -nr | head   # top client IPs
```
Identify attacker IP, time window, targeted URL, status codes → write findings.

### Splunk Free / ELK (concept for lab)
Ingest log file → index it → search (e.g., failed logins, status=500, specific IP) → build a **dashboard/alert** (e.g., >5 failed logins in 5 minutes) → export findings into incident report.

---

## ❓ UNIT 4 — Q&A

### 🟢 Short Questions (2–3 marks)

**Q1. What is OWASP? What is the OWASP Top 10?**
Open Worldwide Application Security Project — non-profit for software security. The Top 10 is its awareness document listing the ten most critical web application security risks.

**Q2. Define SQL injection.**
An attack where malicious SQL is inserted into input fields so the database runs unintended queries — leading to data theft, authentication bypass or data modification.

**Q3. Give an example of a SQL injection payload and what it does.**
`' OR '1'='1` — makes the WHERE condition always true, bypassing login/returning all rows.

**Q4. Define XSS. Name its types.**
Injection of malicious client-side scripts into pages viewed by other users. Types: Reflected, Stored, DOM-based.

**Q5. What is CSRF?**
Forcing an authenticated user's browser to send an unintended request to a trusted site, using the user's active session (cookie) without their knowledge.

**Q6. How do you prevent SQL injection?**
Parameterized queries/prepared statements, input validation, least-privilege DB accounts, hiding errors, WAF.

**Q7. How do you prevent XSS?**
Output encoding/escaping, input validation, CSP, HttpOnly cookies, safe DOM APIs.

**Q8. How do you prevent CSRF?**
Anti-CSRF tokens, SameSite cookies, Origin/Referer checks, re-authentication for sensitive actions.

**Q9. What is a WAF?**
Web Application Firewall — filters and monitors HTTP traffic at the application layer to block attacks like SQLi and XSS.

**Q10. Differentiate a WAF and a traditional firewall.**
Traditional firewall filters by IP/port (layers 3–4); WAF inspects HTTP content — URLs, parameters, headers (layer 7).

**Q11. What is session hijacking?**
Taking over a valid user session by stealing/guessing/fixing the session ID (via sniffing, XSS, fixation).

**Q12. What is session fixation?**
Attacker forces a known session ID on the victim before login, then uses the same ID after the victim authenticates; prevented by regenerating the session ID on login.

**Q13. What is SIEM?**
Security Information and Event Management — collects, correlates and analyzes logs from many sources to detect threats and generate alerts.

**Q14. Name two SIEM tools.**
Splunk and the ELK stack (also QRadar, Microsoft Sentinel, Wazuh).

**Q15. What is threat hunting?**
Proactive, hypothesis-driven search for hidden threats that evaded automated security tools.

**Q16. What is chain of custody?**
Documented record of who collected, handled, and transferred digital evidence and when — ensures evidence integrity and legal admissibility.

**Q17. What is digital forensics?**
Process of identifying, preserving, collecting, analyzing and presenting digital evidence.

**Q18. List the phases of incident response.**
Preparation, Identification/Detection, Containment, Eradication, Recovery, Lessons learned (SANS); NIST: Preparation, Detection & Analysis, Containment/Eradication/Recovery, Post-incident activity.

**Q19. Differentiate containment and eradication.**
Containment limits the spread/damage (isolate systems); eradication removes the root cause (malware, vulnerability, bad accounts).

**Q20. What is IoC?**
Indicator of Compromise — evidence an attack has occurred, e.g., malicious IP, file hash, domain, unusual registry key.

**Q21. What is DVWA?**
Damn Vulnerable Web Application — an intentionally vulnerable app used in a safe lab to learn and practice web attacks and defences.

**Q22. What is IDOR?**
Insecure Direct Object Reference — access control flaw where changing an identifier (e.g., `?id=101` → `102`) exposes another user's data.

### 🟡 Medium Questions (5 marks)

**Q23. Explain SQL injection with an example, types, impact and prevention.**
Definition → vulnerable query pseudocode → payload `admin' --` / `' OR '1'='1` → diagram → types (in-band, blind, out-of-band) → impact on CIA → prevention (7 points).

**Q24. Explain the types of XSS attacks with prevention.**
Reflected / Stored / DOM table → stored XSS diagram → impact (cookie theft) → prevention (encoding, CSP, HttpOnly).

**Q25. Explain CSRF with a diagram and the countermeasures.**
4-step diagram (log in → visit evil site → forged request → cookie auto-attached) → why it works → anti-CSRF token, SameSite, Origin check.

**Q26. Differentiate XSS, CSRF and SQLi.**
Use the comparison table in 4.1 (target, injects, needs victim action, result, main defence).

**Q27. Explain the working and role of a WAF.**
Definition → diagram → how it inspects (rules/signatures/anomaly) → blacklist vs whitelist models → deployment types → limitations.

**Q28. Explain session hijacking and how to prevent it.**
Session ID concept → techniques (sniffing, XSS, fixation, prediction, MITM) → prevention (HTTPS/HSTS, cookie flags, regenerate ID, timeouts, MFA).

**Q29. Explain common authentication flaws in web applications.**
Weak passwords, no lockout/rate-limit, credential stuffing, plaintext password storage, missing MFA, insecure reset, session IDs in URL → fixes.

**Q30. What is SIEM? Explain its architecture and functions.**
Definition → diagram (sources → collect → normalize → store → correlate → alert → SOC) → functions → tools (Splunk, ELK) → benefits/challenges.

**Q31. Explain the importance of logs and how attacks appear in logs.**
Log types table → access-log line anatomy → attack signatures (brute force = many 401s, SQLi strings, XSS strings, DoS = high request rate, scans = many 404s) → commands (`grep`, `awk`).

**Q32. Explain threat hunting and compare it with digital forensics.**
Definition, hypothesis loop, IoC/IoA, MITRE ATT&CK; forensics process & chain of custody; comparison table.

**Q33. Explain the phases of incident response.**
Six-phase PICERL table with key activities; diagram; roles; end with lessons learned.

**Q34. Explain OWASP Top 10 with brief description of any five risks.**
List all ten (2025 or 2021) → describe Broken Access Control, Injection, Cryptographic Failures, Security Misconfiguration, Authentication Failures in 2–3 lines each with examples & fixes.

### 🔴 Long Questions (10 marks)

**Q35. Explain in detail the OWASP Top 10 focusing on XSS, SQLi and CSRF, with diagrams, examples and preventive measures.**
**Structure:** OWASP intro → Top 10 list (table) → SQLi (definition, example payload, diagram, types, impact, prevention) → XSS (types, stored diagram, impact, prevention) → CSRF (flow diagram, token defence) → comparison table → role of WAF → secure coding practices (validation, parameterized queries, least privilege, patching) → conclusion.

**Q36. Describe the complete incident response lifecycle. Prepare an incident report for a mock attack (e.g., SSH brute force or SQLi on a web app).** *(Lab 4)*
1. Define incident & IR → importance.
2. Lifecycle diagram + six phases with activities.
3. Roles & communication.
4. **Mock incident:** scenario, detection (log evidence), classification & severity, containment, eradication, recovery.
5. **Incident report** with timeline table, root cause (kill chain mapping), impact, actions, recommendations.
6. Lessons learned & improvements (MFA, rate-limit, SIEM alert rule, patching).

**Q37. Explain logging, SIEM, threat hunting and forensic analysis and how they work together in detecting and investigating cyber incidents.**
Logs (sources, types) → SIEM (architecture diagram, correlation) → threat hunting (hypothesis loop, IoC/IoA, ATT&CK) → forensics (process, chain of custody, order of volatility, hashing evidence) → combined workflow: logs → SIEM alert → hunt → IR contain → forensics → report → conclusion.

**Q38. Explain web application attacks and defences in the context of a vulnerable application like DVWA (Lab 4).**
DVWA purpose & safe setup → SQLi demo (payload, observed result, log evidence, prevention) → XSS demo (reflected/stored, prevention) → brute force/CSRF mention → security levels (Low → Impossible) → log analysis (grep access.log) → fixes → ethics (only on authorized lab).

**Q39. Discuss web authentication and session management flaws, session hijacking attacks and a secure design.**
Authentication flaws → attacks (brute force, credential stuffing) → session concept → hijacking techniques → defence (MFA, hashing+salt, lockout, HTTPS/HSTS, cookie flags, session regeneration, timeouts) → logging/monitoring → conclusion.

---
# LAB-BASED & SCENARIO QUESTIONS

## How to answer a scenario question (works for any "A company/user faces X…" question)
Use this 5-part frame (usually parts a–e):
1. **Identify** — what attack/threat/vulnerability is it? (name it + which CIA goal is hit)
2. **Explain how it happened** — root cause / attack vector (map to kill chain stage if possible)
3. **Immediate response** — contain → eradicate → recover (IR phases)
4. **Preventive controls** — technical (patch, firewall, MFA, encryption, WAF) + administrative (policy, training)
5. **Detection/lessons** — logs, SIEM alert, review, update policy

### Quick scenario → answer map
| Scenario clue | Likely answer | First action | Key prevention |
|---|---|---|---|
| Employees' files renamed `.locked`, ransom note | **Ransomware** (Availability) | Isolate infected machines from network | Offline backups, patching, email filtering, EDR |
| Email from "CEO" asks urgent wire transfer | **Spear phishing / BEC / whaling** | Verify via separate channel, report, reset creds | Training, MFA, DMARC/email filter, approval process |
| Login page accepts `' OR '1'='1` | **SQL injection** (Confidentiality/Integrity) | Take page offline/WAF rule, review logs | Parameterized queries, validation, least-privilege DB |
| Comment box runs pop-up script for all visitors | **Stored XSS** | Remove malicious content, invalidate sessions | Output encoding, CSP, HttpOnly |
| User clicks link, money transferred while logged in | **CSRF** | Revoke sessions, check transaction logs | Anti-CSRF token, SameSite |
| Website slow/unreachable, thousands of requests | **DoS/DDoS** (Availability) | Rate-limit, contact ISP/CDN, enable DDoS protection | CDN/WAF, rate limiting, redundancy |
| 500 failed SSH logins then one success | **Brute force → compromise** | Block IP, disable/reset account, check backdoors | Key-based auth, fail2ban/lockout, MFA, disable root login |
| Traffic on Wi-Fi readable, session stolen | **Sniffing / session hijack / MITM** | Reset sessions, force re-login | HTTPS/HSTS, VPN, WPA3 |
| Vendor update contained a backdoor | **Supply-chain attack** | Isolate, revoke trust, hunt for IoCs | Vendor risk mgmt, code signing checks, zero trust |
| Server breached via old unpatched software | **Exploited known vulnerability** (Equifax-like) | Patch, isolate, forensics | Patch management, asset inventory, scanning |
| Employee copies customer data to USB before resigning | **Malicious insider** | Disable access, preserve evidence | DLP, least privilege, offboarding, monitoring |
| Customer data in plaintext found in DB dump | **Cryptographic failure** | Contain, notify per policy | Encrypt at rest/in transit, hashing+salt |
| Anyone can open `/admin` without login | **Broken access control / misconfiguration** | Restrict immediately | Deny-by-default, RBAC, config review |

## LAB 1 (Unit 1) — Threat Mapping & Breach Analysis
**Aim:** Identify threats via CIA, analyze a real breach, map to kill chain, build risk matrix, suggest mitigation.
**Procedure:** pick breach (Equifax/SolarWinds) → read news/research articles → list what was compromised (CIA) → build kill-chain table → create risk matrix (likelihood × impact) → propose mitigations → present.
**Risk matrix example (Equifax):**

| Risk | Likelihood | Impact | Rating | Mitigation |
|---|---|---|---|---|
| Unpatched public web framework | High | High | **Critical** | Patch mgmt, vulnerability scanning |
| Flat network, no segmentation | Medium | High | High | Network segmentation |
| Sensitive data unencrypted | Medium | High | High | Encryption at rest |
| Monitoring tool not inspecting traffic (expired cert) | Medium | Medium | Medium | Cert lifecycle mgmt, health checks |
| Slow detection | High | Medium | High | SIEM, alerting, threat hunting |

## LAB 2 (Unit 2) — Hardening a Personal Linux System
**Aim:** Secure an Ubuntu VM. **Steps:** install VM → `sudo apt update && sudo apt upgrade` → create user & group, set permissions (`chmod`, `chown`) → `ufw default deny incoming`, `ufw allow 22/tcp`, `ufw enable` → disable unused services → check ports (`ss -tuln`, `nmap localhost`) → document changes + impact.
**Observation/Result format:** table of *Change → Command → Security impact* (e.g., "Enabled UFW → blocks unsolicited incoming traffic → reduces attack surface").

## LAB 3 (Unit 3) — Secure Communication & Encryption Basics
**Aim:** OpenSSL symmetric encryption, key pair exchange, HTTPS in Wireshark, hash integrity, certificate analysis. → commands in **3.10**, Wireshark filters in **3.9**.
**Observation:** encrypted file unreadable; decrypt restores; one-char change → totally different SHA-256; HTTP shows plaintext, HTTPS shows TLS handshake + encrypted data; certificate shows issuer, validity, public key.

## LAB 4 (Unit 4) — Vulnerability Testing with OWASP Tools
**Aim:** DVWA setup → SQLi → XSS → log analysis → fixes. → see **4.7**.
**Observation table format:**
| Attack | Input used | Result | Log evidence | Fix |
|---|---|---|---|---|
| SQLi | `1' OR '1'='1` | All users shown | Request with `' OR '1'='1` in access.log | Prepared statements |
| Reflected XSS | `<script>alert('XSS')</script>` | Alert popup | `<script` in URL | Output encoding, CSP |

## CAPSTONE — Designing & Defending a Small Business Network
**Typical design (draw this!):**
```
                      INTERNET
                          │
                  ┌───────┴────────┐
                  │ Router/Firewall │  (default-deny, NAT, logging)
                  └───────┬────────┘
                          │
              ┌───────────┼─────────────┐
              │           │             │
        ┌─────┴────┐ ┌────┴─────┐ ┌─────┴──────┐
        │   DMZ    │ │  Staff   │ │  Internal  │
        │ Web srv  │ │  LAN     │ │  Servers/  │
        │ (WAF)    │ │ endpoints│ │  DB (restricted)
        └──────────┘ └──────────┘ └────────────┘
   + IDS/SIEM logging all zones   + VPN for remote staff   + Guest Wi-Fi isolated
```
**Layers to mention:** perimeter firewall (+ host firewalls/UFW), network segmentation/VLANs/DMZ, hardened endpoints (patching, AV, least privilege), encrypted comms (TLS/VPN), logging & monitoring (SIEM/IDS), backups, policies & training.
**Tools:** `nmap` (scan own network for open ports), Wireshark (traffic analysis), UFW/iptables (firewall).
**Incident simulation:** failed-login **brute force** → collect `auth.log` → detect → contain (block IP) → incident report.
**Preventive vs detective vs corrective controls:** Preventive (firewall, MFA, patches) · Detective (logs, IDS, SIEM, alerts) · Corrective (backups, IR plan, patching after incident).

---

# LAST-NIGHT REVISION

## 🧠 One-page definitions cheat sheet
| Term | One-liner |
|---|---|
| CIA | Confidentiality, Integrity, Availability |
| AAA | Authentication, Authorization, Accounting |
| Vulnerability / Threat / Risk | Weakness / Danger that can exploit it / Likelihood × Impact |
| Kill chain | 7 attack stages: Recon→Weaponize→Deliver→Exploit→Install→C2→Actions |
| Hardening | Reducing attack surface by securing configuration |
| Least privilege | Minimum access needed for the job |
| DAC / MAC / RBAC | Owner decides / System labels decide / Role decides |
| Patch management | Identify → test → deploy → verify updates |
| Zero-day | Exploited before a patch exists |
| Firewall | Rule-based traffic filter (default-deny) |
| Sandbox | Isolated environment for untrusted code |
| Symmetric | One shared secret key (AES) |
| Asymmetric | Public/private key pair (RSA) |
| Hash | One-way fixed-length digest (SHA-256) |
| Digital signature | Hash encrypted with sender's private key → authenticity, integrity, non-repudiation |
| Certificate | Public key bound to identity, signed by a CA |
| PKI | CA + RA + certificates + keys + revocation framework |
| TLS | Encrypts + authenticates + integrity-protects network traffic (HTTPS) |
| VPN | Encrypted tunnel over public network |
| SQLi | Malicious SQL in input |
| XSS | Malicious script runs in victim's browser |
| CSRF | Forged request using victim's logged-in session |
| WAF | Layer-7 HTTP firewall |
| Session hijacking | Stealing/forcing session ID |
| SIEM | Collect + correlate + alert on logs |
| Threat hunting | Proactive search for hidden threats |
| Forensics | Preserve & analyze digital evidence |
| IR phases | Prepare, Identify, Contain, Eradicate, Recover, Learn |

## 🔑 Mnemonics
- **Kill chain:** *Red Wolves Devour Every Idle Chicken Always* (Recon, Weaponization, Delivery, Exploitation, Installation, C2, Actions).
- **IR (PICERL):** *Prepare, Identify, Contain, Eradicate, Recover, Learn* (say it as "PICERL").
- **CIA threats:** Confidentiality→**leak**, Integrity→**tamper**, Availability→**block (DoS)**.
- **Permissions:** r=4, w=2, x=1 → add them (7=rwx, 6=rw-, 5=r-x, 4=r--).
- **Crypto key use:** *Encrypt with THEIR public, Sign with YOUR private.*
- **Hash properties:** *DOAC-F* → Deterministic, One-way, Avalanche, Collision-resistant, Fixed-length.

## ⌨️ Commands cheat sheet
```bash
# PERMISSIONS & USERS
ls -l | chmod 755 f | chown user:group f | sudo adduser u | sudo usermod -aG grp u | id u | sudo passwd -l u
# UPDATES
sudo apt update && sudo apt upgrade
# UFW
sudo ufw default deny incoming; sudo ufw allow 22/tcp; sudo ufw enable; sudo ufw status verbose; sudo ufw delete <num>
# IPTABLES
sudo iptables -L -n --line-numbers; sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT; sudo iptables -P INPUT DROP
# NMAP
nmap <ip> | nmap -sV <ip> | nmap -O <ip> | nmap -p- <ip> | nmap -A -T4 <ip> | nmap -sn 192.168.1.0/24
# HASH
sha256sum f | md5sum f | openssl dgst -sha256 f
# OPENSSL AES
openssl enc -aes-256-cbc -salt -pbkdf2 -in f -out f.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in f.enc -out f.dec
# OPENSSL RSA + SIGN
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem
openssl dgst -sha256 -sign private.pem -out f.sig f
openssl dgst -sha256 -verify public.pem -signature f.sig f
# LOG ANALYSIS
sudo grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr
journalctl -u ssh --since "1 hour ago"
```
**Wireshark filters:** `http` · `tls` · `tcp.port == 443` · `ip.addr == x.x.x.x` · `http.request.method == "POST"` · `tls.handshake.type == 1` · `dns`

## 🎯 Top predicted questions (most likely to appear — prepare these first)
**10-markers (pick 3–4 to master):**
1. Cyber Kill Chain — diagram + stages + defences *(Unit 1)*
2. Explain CIA triad / threat landscape / attackers *(Unit 1)*
3. Harden a Linux system (users, permissions, UFW, services, nmap) *(Unit 2)*
4. Symmetric vs asymmetric (AES vs RSA) + hybrid / hashing / digital signature *(Unit 3)*
5. PKI + certificates + chain of trust *(Unit 3)*
6. SSL/TLS handshake with diagram *(Unit 3)*
7. SQLi / XSS / CSRF with prevention *(Unit 4)*
8. Incident response lifecycle + incident report *(Unit 4)*
9. SIEM + logs + threat hunting/forensics *(Unit 4)*

**5-markers (2 per unit minimum):**
- CIA with examples · Types of malware · Risk matrix · Security policy hierarchy
- File permissions (chmod) · DAC vs MAC vs RBAC · Firewall types/UFW · VM vs sandbox
- AES / RSA / MD5 vs SHA-256 · Digital signature process · VPN · HTTP vs HTTPS in Wireshark
- XSS types · CSRF · WAF · Session hijacking · IR phases

**2-markers (rapid-fire):** definitions of vulnerability/threat/risk · phishing · ransomware · script kiddie · hacktivist · hardening · least privilege · zero-day · EDR · hypervisor · hashing · salt · CA · TLS · SQLi · XSS · CSRF · SIEM · chain of custody · IoC · DVWA.

## ✅ 3-pass study plan (if you have little time)
1. **Pass 1 (diagrams & tables):** redraw kill chain, CIA triangle, TLS handshake, digital signature flow, PKI chain, IR cycle, SIEM flow until you can do each in 60 seconds.
2. **Pass 2 (comparisons):** symmetric vs asymmetric, hash vs encryption, DAC/MAC/RBAC, XSS/CSRF/SQLi, WAF vs firewall, VM vs sandbox, HTTP vs HTTPS, threat hunting vs forensics.
3. **Pass 3 (Q&A):** read only the **Short** answers once, then the **Medium** structures, then outline the **Long** ones from memory.

## ⚠️ Common mistakes to avoid
- Mixing **authentication vs authorization**, **vulnerability vs threat vs risk**.
- Saying "hashing is encryption" — it's one-way with no key.
- Encrypting with the wrong key: **confidentiality = receiver's public key; signature = sender's private key**.
- Writing MD5 as secure — it's **broken**.
- Forgetting `-aG` (without `-a` you *replace* the user's groups).
- Enabling UFW before allowing SSH on a remote machine.
- Forgetting that a digital signature doesn't give confidentiality.
- Writing only the definition in a 10-marker — add diagram, example, prevention, conclusion.

---
**All the best for the exam! 🚀**  *Revise diagrams twice, definitions once, and sleep before the paper.*
