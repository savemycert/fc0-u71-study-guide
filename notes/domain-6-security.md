# Domain 6: Security (19%)

The second-heaviest domain and the most scenario-driven. It covers the CIA triad, privacy and PII, access control, social engineering, device protection, licensing and software sources, then passwords, encryption and Wi-Fi security. Distractors are near-twins from the same list. Read the exact requirement and qualifiers such as "best", "first" and "most directly".

## 6.1 Security Concepts and Device Security

**CIA triad**

| Goal            | Question           | Broken when                                                | Controls                                                  |
| --------------- | ------------------ | ---------------------------------------------------------- | --------------------------------------------------------- |
| Confidentiality | Who can see it?    | Data read without permission (stolen laptop, leaked sheet) | Encryption, permissions, authentication, privacy settings |
| Integrity       | Can it be trusted? | Data altered without permission                            | Permissions, hashing, digital signatures, change logs     |
| Availability    | Can I reach it?    | Power cut, crashed server, ransomware, traffic flood       | Backups, spare power, redundant hardware, patching        |

- **Seen = confidentiality, changed = integrity, can't reach = availability.** For "most directly affected", match the specific action, not the whole story.
- Authentication and non-repudiation are related concepts but not part of the triad.

**Privacy**

- Privacy on a platform is set by **that platform's** sharing settings. Browser tools and stronger sign-in protect your device or account, not your audience.
- **Social networks:** review privacy settings after joining and after updates; don't post address, birthday, travel dates or live location; accept only people you know.
- **Email:** To and CC show every address; **BCC** hides recipients from each other. Use BCC for groups of strangers. Don't send ID numbers or passwords in plain email.
- **File sharing:** "Anyone with the link" means anyone who gets the link. For sensitive files share with **named people**, view-only, and remove access later.
- **Instant messaging:** messages can be screenshotted, forwarded or backed up. Prefer end-to-end encrypted apps; verify odd requests from "friends" another way.
- **PII:** data that can identify one person alone or combined (name, address, date of birth, email, phone, ID and card numbers, biometrics, a membership number). Aggregated statistics are not PII.

| Regulation | Where / who                                                                                | Protects                                   |
| ---------- | ------------------------------------------------------------------------------------------ | ------------------------------------------ |
| GDPR       | EU; also organizations anywhere that offer goods/services to, or monitor, people in the EU | Personal data of people in the EU          |
| CCPA       | California                                                                                 | California residents' personal information |
| HIPAA      | US                                                                                         | Health information                         |
| FERPA      | US                                                                                         | Student education records                  |

- GDPR requires a lawful basis (such as consent), gives rights to access and erasure, and requires breach reporting. Which law applies depends on **whose** data and **what kind**.
- **Cookie consent:** ask before setting non-essential cookies. **Strictly necessary** cookies (sign-in session, basket, security) still work after "Reject all". Analytics, advertising and social tracking need consent. The banner is a privacy control, not a security warning.

**Access control**

| Concept         | Question         | Example                            |
| --------------- | ---------------- | ---------------------------------- |
| Authentication  | Who are you?     | Password plus a code               |
| Authorization   | What may you do? | Nurse can view charts, not finance |
| Accounting      | What did you do? | Logs of files opened               |
| Non-repudiation | Can you deny it? | Digitally signed contract          |

- Authorization always follows authentication.
- **Logs record the account, not the person.** Shared logins make actions untraceable, and adding MFA to a shared login doesn't fix that. Give each person their own account.
- Non-repudiation goes beyond accounting: digital signatures (only the signer holds the private key) plus logs and timestamps. Integrity shows a document wasn't changed; non-repudiation shows who made or approved it.
- **Factors:** something you know (password, PIN), have (phone code, authenticator app, security key, smart card), are (fingerprint, face). Location and behaviour are sometimes extra factors.
- **Single-factor** = one category. Password plus PIN is still single-factor.
- **MFA** = two or more **different** categories.
- **SSO** = sign in once, open many connected apps. It is about convenience and central control, not factor count. A password manager filling credentials is not SSO.
- **Standard vs administrator accounts:** malware runs with the rights of the account that launched it. Do daily work as a standard user; use admin rights only for the task, tied to one named person.
- **Least privilege:** only the access needed, removed when no longer needed. It is about **how much** access, not when or who approves.

**Social engineering and malicious content**

| Attack                        | How                                                                   |
| ----------------------------- | --------------------------------------------------------------------- |
| Phishing                      | Email posing as a trusted sender, pushing a link, attachment or login |
| Spear phishing                | Phishing tailored to a person or organization                         |
| Smishing / vishing            | By SMS / by voice call                                                |
| Pretexting / impersonation    | An invented story to get access or a reset                            |
| Shoulder surfing / tailgating | Watching a PIN typed / following someone through a door               |

- **Warning signs:** urgency, authority, requests for credentials or payment, mismatched addresses or links, unexpected attachments.
- **Defence:** verify through a channel you **already trust** (directory number, typed address). Details the requester supplies prove nothing.
- Phishing is not spam (bulk ads), spyware (secret data collection) or ransomware (encrypts and demands payment), though it may deliver them.
- Malicious content: macro documents, fake sites, fake infection pop-ups, malicious ads, fake download buttons, QR codes, found USB drives, and even **compromised legitimate sites**. Report suspicious messages to IT.

**Securing devices**

| Control                                     | Protects against                    | Does not                               |
| ------------------------------------------- | ----------------------------------- | -------------------------------------- |
| Authentication (lock, PIN, biometrics, MFA) | Use of a lost or unattended device  | Stop malware you run yourself          |
| Anti-malware                                | Known malicious files and behaviour | Fix OS or app flaws                    |
| Host firewall                               | Unwanted network connections        | Stop a file you open yourself          |
| Patching / updating                         | Known vulnerabilities               | Protect before the update is installed |
| VPN                                         | Eavesdropping on untrusted networks | Fix device vulnerabilities             |

- Once a fix is published, attackers target unpatched devices. Turn on automatic updates. More of one layer doesn't cover a missing layer.
- **Cable lock** stops the device being carried away. **USB lock** (port lock or blocker) stops devices being plugged in, for kiosk PCs. A privacy filter or screen lock stops neither.
- **Best practices:** lock the screen when away (Windows key + L), short auto-lock, remote locate-and-wipe, standard account, no unknown USB drives or charging ports, VPN on public Wi-Fi.

**Licensing and software sources**

| Model             | Meaning                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| Open source       | Code published; view, change, share under its licence (GPL, MIT). "Open" is about code, not price |
| Proprietary       | Vendor keeps the code; you buy use rights under a EULA                                            |
| Subscription      | Recurring fee; stops when payments stop; updates usually included                                 |
| One-time purchase | Pay once (how you pay)                                                                            |
| Perpetual         | Right to use that version never expires (how long it lasts)                                       |

- Pay once and keep using indefinitely → **perpetual**. Always-current features at a predictable monthly cost → **subscription**. Trial licences expire; volume licensing covers many installs; PC-maker preinstalls are OEM software.
- **Product key** activates licensed software. **Serial number** identifies a specific copy or device (some publishers call the activation code a serial number). Not the same as a model number, version number or checksum.
- **Sources:** the OEM or developer website (drivers by exact model) or the official app store. Third-party sites may bundle extras or tampered files. Sideloading skips store screening.
- **Validating:** type the address or use a trusted link (ads can lead to look-alikes); the padlock only means encryption; site-displayed popularity proves nothing; check the publisher and compare checksums; choose custom install and untick bundled offers.
- **Removing unwanted software (PUPs, bloatware):** use the OS uninstaller (Settings > Apps; long-press > uninstall on mobile), one entry per program. Deleting files by hand or disabling startup leaves it installed. Then run a full anti-malware scan and check browser extensions and home page.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Security Concepts and Device Security](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-security-concepts-device-security/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

## 6.2 Passwords, Encryption and Wireless Security

**Password best practices**

- **Length adds the most strength.** Each extra character multiplies cracking work; a long passphrase of unrelated words beats a short symbol-laden password.
- **Complexity** (mix of character types) helps less when predictable. A capitalised first letter, 0 for o, @ for a, and a year or ! at the end are what cracking tools try first.
- Weak: short, personal details, dictionary words, or **used before anywhere**.
- NIST SP 800-63B-4 favours length and breached-password checks and no longer recommends forced composition rules.

| Setting    | Controls                             | Addresses                         |
| ---------- | ------------------------------------ | --------------------------------- |
| Length     | Minimum characters                   | Quick-to-crack short passwords    |
| Complexity | Required character mix               | Small character sets              |
| History    | Earlier passwords blocked from reuse | Cycling back to old favourites    |
| Expiration | Maximum age before change            | A stolen password working forever |
| Lockout    | Response to repeated failed sign-ins | Online guessing                   |

- Expiration forces a change; history makes sure it's new. Lockout reacts to failed attempts, not to the password.
- **Reuse across sites:** one breach exposes every account sharing it (credential stuffing). Only a different password per site fixes it.
- **Password manager:** encrypted vault behind one strong master password (with MFA); generates and fills unique passwords; fills only on the saved site, which helps against look-alike phishing.
- **Password privacy:** never share, not with coworkers or "IT". Someone needing access gets their own account.
- **Reset process:** verify identity first; set a single-use temporary password. Secure self-service = a link to the address already on file that works once and expires. Revealing the old password or relying on guessable security questions is weak.
- **Change default usernames and passwords** on routers, cameras and printers; defaults are published and shared across units.
- **Enable passwords:** make sure the device asks at startup and on wake. Every other protection depends on it.
- **Accounting and privacy data:** browser history and location tracking help investigations but expose users. On shared PCs use private browsing or clear history and sign out; limit app location access; strip location from photos.
- **Certificates:** issued by a trusted CA; a **valid** one confirms site identity and enables HTTPS, **not** honesty or safety. **Invalid** = expired, wrong name, untrusted or self-signed issuer, or revoked. Leave without signing in and reach the organization another way. The visitor can't fix it.
- **Software piracy** (cracked copies, key generators) is illegal, spreads malware, and gets no security updates.
- **AI tools:** prompts go to the provider and may be stored or used for training. Never paste passwords, PII, health or confidential data; use only approved tools.

**Encryption use cases**

- **Plain text** + key → **ciphertext**; decryption reverses it with the right key. A **hash** is one-way; **compression** uses no secret.
- Encryption protects **confidentiality**. **Data at rest** and **data in transit** each need their own protection.

|              | File-level                                | Disk-level (BitLocker, FileVault)                |
| ------------ | ----------------------------------------- | ------------------------------------------------ |
| Encrypts     | Chosen files or folders                   | The whole drive, including system and temp files |
| Best against | Other users of the PC; files to be shared | Loss or theft of the device or drive             |
| Unlocked     | Each time the file is opened              | Once at startup or sign-in (transparent)         |
| Weak spot    | Unselected files stay readable            | Running, signed-in system shows plain text       |

- A sign-in password alone is not encryption; the drive can be read in another PC.
- **Mobile devices** encrypt storage by default, keyed to the passcode, so a strong passcode makes it effective. Find-my-device tools are not encryption.

| In transit                     | Protects                                       | Does not protect                                        |
| ------------------------------ | ---------------------------------------------- | ------------------------------------------------------- |
| HTTPS (TLS)                    | Browser to one website                         | Other apps; plain-HTTP sites; data stored on the server |
| VPN                            | All traffic from device to the VPN endpoint    | Traffic beyond the endpoint; stolen sign-ins            |
| Email encryption (S/MIME, PGP) | The message itself, including on servers       | Files at rest on the sender's device                    |
| End-to-end app encryption      | Messages device to device; provider can't read | Messages on a lost, unlocked phone                      |

**Securing a small wireless network**

- **Change the router admin password first.** It protects the settings page and is separate from the Wi-Fi passphrase.
- **Change the default SSID:** defaults reveal the maker or model. Don't use personal details. Changing or hiding the SSID doesn't encrypt anything.
- Keep router firmware updated.

| Mode | Encryption           | Status                                                                             |
| ---- | -------------------- | ---------------------------------------------------------------------------------- |
| Open | None (traditional)   | Avoid for private networks                                                         |
| WEP  | Weak                 | Obsolete                                                                           |
| WPA  | TKIP, an interim fix | Outdated; avoid                                                                    |
| WPA2 | AES (CCMP)           | Minimum acceptable today                                                           |
| WPA3 | AES with SAE         | Strongest; resists offline guessing, protects past traffic if the passphrase leaks |

- **Pre-shared key (Personal):** one passphrase for every device; it controls joining and seeds encryption. **Enterprise** mode: per-user credentials checked by an authentication server.
- Choose **WPA3**; if older devices only do WPA2, use **WPA2/WPA3 mixed (transition) mode**. Never bring back original WPA.
- The objectives spell WPA "Wireless Protected Access"; it is the same Wi-Fi Protected Access.
- **Traps:** hiding the SSID (connecting devices still reveal it) and MAC filtering (addresses can be copied) don't secure or encrypt anything.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Password Best Practices, Encryption Use Cases and Wi-Fi Security](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-passwords-encryption-wifi-security/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

[← Back to the study guide](../README.md)
