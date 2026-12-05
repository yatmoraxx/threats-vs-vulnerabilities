# Lab 1 — Threats vs. Vulnerabilities

**Name:** Muhammad Hayat Bin Abdullah
**Class / ID:** L01-B03_52215226009
**Course:** Vulnerability Analysis
**Task:** Classify each scenario as a **Threat** or a **Vulnerability**, and explain why.

---

## 1. Introduction

In information security, the words *threat* and *vulnerability* are often confused,
but they describe two different things. Understanding the difference is the first
step in risk analysis, because a real risk only exists when a **threat** is able to
exploit a **vulnerability**.

This lab lists ten real-world scenarios. Each one is classified as either a threat
or a vulnerability, with a short explanation of the reasoning.

---

## 2. Definitions

### Threat
A **threat** is any *potential danger or malicious action* that could harm a system,
its data, or its users. A threat is the **"who or what could cause harm"** — for
example an attacker, malware, a disgruntled insider, or even a natural disaster.
A threat is **active**: it is the event or actor that tries to cause damage.

> *Examples:* phishing attacks, hackers, viruses, floods, insider sabotage.

### Vulnerability
A **vulnerability** is a *weakness or flaw* in a system, process, or configuration
that a threat can take advantage of. A vulnerability is the **"gap or hole"** that
makes an attack possible. A vulnerability is **passive**: by itself it causes no harm,
but it opens the door for a threat.

> *Examples:* weak passwords, unpatched software, no encryption, no backups.

### Relationship (Risk)
```
RISK = THREAT  ×  VULNERABILITY
```
A threat can only cause damage if there is a vulnerability for it to exploit.
*Example:* a brute-force attack (threat) succeeds **because** an account uses a weak
password (vulnerability). Remove the vulnerability and the same threat fails.

---

## 3. Classification Table

| No | Scenario | Category | Reasoning |
|----|----------|----------|-----------|
| 1 | A fake free Wi-Fi hotspot at a café captures users' login sessions. | **Threat** | A man-in-the-middle (MITM) **attack** actively intercepts traffic between users and the network. |
| 2 | A university login page uses HTTP instead of HTTPS. | **Vulnerability** | Unencrypted traffic is a **weakness** — it lets anyone intercept login credentials. |
| 3 | Employees leave their computers unlocked during lunch. | **Vulnerability** | Weak physical-security **practice** that leaves systems exposed to anyone nearby. |
| 4 | Fake bank SMS messages ask users to click a link to "unblock" an account. | **Threat** | SMS phishing (smishing) is a **malicious action** aimed at stealing banking credentials. |
| 5 | A router still uses the manufacturer's default admin login. | **Vulnerability** | Default/guessable credentials are a **flaw** that lets attackers take control of the device. |
| 6 | A former employee uses an account that was never deactivated to delete company files. | **Threat** | An insider **actively** abusing access to cause harm. *(The un-deactivated account is the vulnerability that enabled it.)* |
| 7 | A mobile banking app stores passwords in plain text on the phone. | **Vulnerability** | Unencrypted storage is a **weakness** — sensitive data can be read if the device is compromised. |
| 8 | Attackers try thousands of passwords per minute against an email login. | **Threat** | An automated brute-force **attack** attempting unauthorized access. |
| 9 | A company keeps no backup of its important business data. | **Vulnerability** | Lack of backups is a **gap** — data cannot be recovered after ransomware, hardware failure, or disaster. |
| 10 | A flood damages a riverside company's server room. | **Threat** | A natural-disaster **event** causing physical damage, downtime, and data loss. |

---

## 4. Detailed Explanation of Each Scenario

**1 — Fake Wi-Fi hotspot (Threat).**
The café hotspot is a deliberate trap set by an attacker to perform a MITM attack.
Because it is an *active malicious action*, it is a threat. The matching vulnerability
would be users connecting to unknown networks without a VPN.

**2 — HTTP login page (Vulnerability).**
HTTP sends data in clear text. This is a *weakness in the system's design*; it does
not attack anyone by itself, but it allows an eavesdropping threat to succeed.

**3 — Unlocked computers at lunch (Vulnerability).**
This is a weak security *habit/configuration*. The computers are not attacking anyone;
they are simply left in an exploitable state.

**4 — Fake bank SMS / smishing (Threat).**
Sending fraudulent messages to trick users is an *active attack technique*. The
vulnerability it relies on is users' lack of security awareness.

**5 — Default router credentials (Vulnerability).**
Default logins are a well-known *flaw*. They do nothing on their own but make the
device trivial for a threat (e.g. a bot) to compromise.

**6 — Former employee deletes files (Threat).**
The *action* of an insider deliberately destroying data is the threat. The
vulnerability is the organisation's failure to deactivate the account (poor
off-boarding / access management).

**7 — Plain-text password storage (Vulnerability).**
Storing passwords unencrypted is a *design weakness*. If a threat (malware, theft)
reaches the device, the data is immediately readable.

**8 — Password brute-forcing (Threat).**
Rapidly guessing passwords is an *active attack*. It succeeds only where a
vulnerability exists (weak passwords, no lockout, no MFA).

**9 — No data backups (Vulnerability).**
Having no backup is a *gap in the recovery process*. It causes no harm by itself but
turns an incident (ransomware, failure) into a disaster.

**10 — Flood damages server room (Threat).**
A flood is an *environmental/natural threat event*. The vulnerability is the poor
site choice (riverside) and lack of flood protection or off-site redundancy.

---

## 5. Summary

| | Threat | Vulnerability |
|---|---|---|
| **What it is** | A potential danger or malicious action | A weakness or flaw that can be exploited |
| **Nature** | Active — causes harm | Passive — enables harm |
| **Question it answers** | "What could go wrong?" | "Where is the gap?" |
| **Examples here** | 1, 4, 6, 8, 10 | 2, 3, 5, 7, 9 |

Of the ten scenarios, **five are threats** (fake Wi-Fi, smishing, malicious insider,
brute-force, flood) and **five are vulnerabilities** (HTTP login, unlocked PCs,
default credentials, plain-text storage, no backups).

The key takeaway is the relationship **Risk = Threat × Vulnerability**: a threat is
only dangerous when a matching vulnerability exists. Good security therefore works on
both sides — reducing threats (awareness, monitoring, defences) **and** closing
vulnerabilities (encryption, patching, strong credentials, backups).
