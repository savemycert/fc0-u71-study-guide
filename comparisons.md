# FC0-U71 Commonly Confused Services and Concepts

Side-by-side comparisons of the FC0-U71 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: IT Concepts and Terminology](#domain-1-it-concepts-and-terminology)
- [Domain 2: Infrastructure](#domain-2-infrastructure)
- [Domain 3: Applications and Software](#domain-3-applications-and-software)
- [Domain 4: Software Development Concepts](#domain-4-software-development-concepts)
- [Domain 5: Data and Database Fundamentals](#domain-5-data-and-database-fundamentals)
- [Domain 6: Security](#domain-6-security)

## Domain 1: IT Concepts and Terminology

### Binary vs Octal vs Decimal vs Hexadecimal

|                | Binary                | Octal                   | Decimal          | Hexadecimal                           |
| -------------- | --------------------- | ----------------------- | ---------------- | ------------------------------------- |
| Base           | 2                     | 8                       | 10               | 16                                    |
| Digits         | 0, 1                  | 0–7                     | 0–9              | 0–9, A–F                              |
| Bits per digit | 1                     | 3                       | Not even         | 4                                     |
| Exam cue       | Data inside computers | Linux permissions (755) | Everyday numbers | MAC addresses, colour codes (#FF8800) |

**Remember:** any letter A–F means hexadecimal, and you compare values only after converting them to one base.

### Storage units vs Throughput units vs Processing speed

|          | Capacity                  | Throughput                   | Processing speed        |
| -------- | ------------------------- | ---------------------------- | ----------------------- |
| Measures | Amount of data            | Data moved per second        | Clock cycles per second |
| Units    | Bytes: KB, MB, GB, TB, PB | Bits per second: bps to Tbps | Hertz: MHz, GHz         |
| Example  | 1 TB SSD                  | 500 Mbps internet plan       | 3.5 GHz CPU             |

**Remember:** uppercase B is bytes, lowercase b is bits. Divide Mbps by 8 to get MB/s.

### RAM vs Storage

|            | RAM (memory)                | Storage (SSD, HDD, USB, cloud) |
| ---------- | --------------------------- | ------------------------------ |
| Role       | What is being worked on now | Data kept for later            |
| Power lost | Contents erased (volatile)  | Contents kept (non-volatile)   |
| Example    | A game level being played   | A game save loaded tomorrow    |

**Remember:** saving copies work from RAM to storage. A power cut loses only what was never saved.

### Identify the problem vs Establish a theory vs Test the theory

|             | Identify the problem                                  | Establish a theory                       | Test the theory                             |
| ----------- | ----------------------------------------------------- | ---------------------------------------- | ------------------------------------------- |
| Goal        | Understand the symptom                                | Propose the likely cause                 | Confirm or rule out that cause              |
| Actions     | Question the user, check recent changes, reproduce it | Question the obvious, research the error | Swap in a known-good part, run a diagnostic |
| If it fails | —                                                     | —                                        | New theory, or escalate                     |

**Remember:** reproducing a fault is identifying, not testing, because no cause is suspected yet.

### Implement the solution vs Verify and prevent vs Document

|         | Plan and implement                       | Verify and prevent                      | Document                          |
| ------- | ---------------------------------------- | --------------------------------------- | --------------------------------- |
| Purpose | Fix the current problem                  | Confirm everything works; stop a repeat | Record cause, actions and outcome |
| Example | Replace the part in a maintenance window | Schedule weekly disk cleanup            | Update the help-desk ticket       |

**Remember:** the last three steps always run implement, then verify, then document.

## Domain 2: Infrastructure

### HDD vs SSD vs NVMe

|           | HDD                            | SATA SSD                         | NVMe SSD                 |
| --------- | ------------------------------ | -------------------------------- | ------------------------ |
| Stores on | Magnetic spinning platters     | Flash memory                     | Flash memory over PCIe   |
| Speed     | Slowest                        | Fast                             | Fastest                  |
| Strength  | Cheapest per GB at large sizes | No moving parts, shock-resistant | Best boot and load times |

**Remember:** an M.2 slot can take SATA or NVMe, so the drive type sets the speed, not the slot.

### NAS vs Cloud storage

|                          | NAS                           | Cloud storage           |
| ------------------------ | ----------------------------- | ----------------------- |
| Location                 | On-site, on the local network | Provider's data centres |
| Works without internet   | Yes                           | No                      |
| Survives a site disaster | No                            | Yes                     |
| Cost                     | One-off hardware              | Ongoing subscription    |

**Remember:** a requirement to keep working when the internet is down points to the NAS. A requirement to survive a fire or theft points to the cloud.

### RJ45 vs SFP

|          | RJ45                                     | SFP                                       |
| -------- | ---------------------------------------- | ----------------------------------------- |
| Medium   | Copper twisted pair                      | Swappable module, usually fiber           |
| Distance | About 100 m per run                      | Hundreds of metres to kilometres          |
| Use      | PCs, printers, access points to a switch | Links between switches, floors, buildings |

**Remember:** PoE adds power to an RJ45 run, not distance.

### NFC vs Bluetooth vs Proprietary RF vs Wi-Fi

|          | NFC                  | Bluetooth               | Proprietary RF                   | 802.11 Wi-Fi                              |
| -------- | -------------------- | ----------------------- | -------------------------------- | ----------------------------------------- |
| Range    | Centimetres          | Several metres          | Several metres                   | Tens of metres                            |
| Connects | Two devices touching | Paired devices directly | A device to its own USB receiver | A device to a network via an access point |
| Example  | Tap-to-pay           | Earbuds, wearables      | Keyboard and mouse set           | Laptop, printer, smart TV                 |

**Remember:** RF with a supplied receiver works on a PC that has no Bluetooth.

### VGA vs DVI vs HDMI vs DisplayPort

|        | VGA                        | DVI (DVI-D)    | HDMI                      | DisplayPort                            |
| ------ | -------------------------- | -------------- | ------------------------- | -------------------------------------- |
| Signal | Analog                     | Digital        | Digital                   | Digital                                |
| Audio  | No                         | Normally no    | Yes                       | Yes                                    |
| Where  | Older monitors, projectors | Older monitors | TVs, projectors, consoles | Monitors, graphics cards; daisy-chains |

**Remember:** picture and sound on one cable to a TV means HDMI. An adapter to VGA or DVI drops the sound.

### USB-C vs Thunderbolt vs Lightning

|         | USB-C                                       | Thunderbolt                           | Lightning                     |
| ------- | ------------------------------------------- | ------------------------------------- | ----------------------------- |
| Shape   | Small oval, reversible                      | USB-C shape (since Thunderbolt 3)     | Small flat, reversible, 8-pin |
| Carries | Data, power, video only on supporting ports | Fast data, multi-display video, power | Data, power                   |
| Typical | Modern laptops and phones                   | Docks, external GPU enclosures        | Older iPhones and iPads       |

**Remember:** a USB-C port without DisplayPort Alt Mode, Thunderbolt or USB4 cannot output video.

### Mirroring vs Casting

|              | Mirroring                     | Casting                           |
| ------------ | ----------------------------- | --------------------------------- |
| On the TV    | Exactly what the device shows | Only the cast video, music or tab |
| Who plays it | The sending device            | The TV or streaming device        |
| Sender free? | No, everything shows          | Yes                               |
| App support  | None needed                   | App must offer a cast option      |

**Remember:** mirror when it must look exactly like the device; cast when the sender should stay free.

### Host OS vs Guest OS vs Hypervisor

|         | Host OS               | Guest OS                 | Hypervisor                  |
| ------- | --------------------- | ------------------------ | --------------------------- |
| Runs on | The physical hardware | Inside a virtual machine | Between hardware and VMs    |
| Example | Windows on the laptop | Linux in a VM on it      | The virtualization software |

**Remember:** a Type 1 hypervisor needs no host OS; a Type 2 runs as an app on one.

### On premises vs Cloud vs Hybrid

|           | On premises                   | Cloud                                                 | Hybrid                            |
| --------- | ----------------------------- | ----------------------------------------------------- | --------------------------------- |
| Where     | Owned equipment, own building | Provider, over the internet                           | Some in-house, some at a provider |
| Trade-off | Control; you maintain it all  | No hardware, scales; depends on provider and internet | Keeps sensitive systems in-house  |

**Remember:** if some systems stay in the building and others run at a provider, it is hybrid.

### IaaS vs PaaS vs SaaS

|                  | IaaS                              | PaaS                     | SaaS                     |
| ---------------- | --------------------------------- | ------------------------ | ------------------------ |
| You get          | Virtual servers, storage, network | A platform for your code | A finished app           |
| Customer manages | OS and everything above           | App code and data only   | Account and content only |
| Example          | Rent VMs, install your own OS     | Upload a web app         | Webmail                  |

**Remember:** patching an OS means IaaS, bringing code without servers means PaaS, just using an app means SaaS.

### Fiber vs Cable vs DSL

|          | Fiber                    | Cable                            | DSL                                |
| -------- | ------------------------ | -------------------------------- | ---------------------------------- |
| Medium   | Light through glass      | TV coaxial network               | Copper phone line                  |
| Upload   | Commonly symmetrical     | Much slower than download        | Slower than download               |
| Weakness | Not available everywhere | Bandwidth shared with neighbours | Slowest wired; slows with distance |

**Remember:** fiber is the one with fast uploads. Cellular is the only type that moves with the user.

### MAC address vs IP address

|             | MAC                    | IP                                   |
| ----------- | ---------------------- | ------------------------------------ |
| Assigned by | Manufacturer           | Network (DHCP) or manually           |
| Format      | 48 bits, six hex pairs | IPv4 dotted decimal; IPv6 hex groups |
| Used by     | Switch, inside the LAN | Router, between networks             |

**Remember:** switches deliver by MAC, routers forward by IP.

### IMAP vs POP3 vs SMTP

|         | IMAP                | POP3                                             | SMTP                   |
| ------- | ------------------- | ------------------------------------------------ | ---------------------- |
| Job     | Read mail, synced   | Read mail, downloaded                            | Send and relay mail    |
| Mailbox | Stays on the server | Moved to one device, usually removed from server | —                      |
| Port    | 143 (993 encrypted) | 110 (995 encrypted)                              | 25 (587 for mail apps) |

**Remember:** a phone and laptop that must show the same mailbox need IMAP.

### Modem vs Router vs Switch vs Access point

|      | Modem                               | Router                                      | Switch                            | Access point |
| ---- | ----------------------------------- | ------------------------------------------- | --------------------------------- | ------------ |
| Job  | Converts the provider's line signal | Joins networks, shares the connection, DHCP | Connects wired devices in the LAN | Adds Wi-Fi   |
| Uses | —                                   | IP addresses                                | MAC addresses                     | —            |

**Remember:** more wired ports means a switch. Sharing one internet connection is the router's job.

### 2.4 GHz vs 5 GHz vs 6 GHz

|             | 2.4 GHz                         | 5 GHz        | 6 GHz                         |
| ----------- | ------------------------------- | ------------ | ----------------------------- |
| Range/walls | Longest, best through walls     | Shorter      | Shortest                      |
| Speed       | Slowest                         | Faster       | Fastest                       |
| Congestion  | Crowded (microwaves, Bluetooth) | Less crowded | Least crowded; needs Wi-Fi 6E |

**Remember:** 802.11ac is 5 GHz only, and 6 GHz needs Wi-Fi 6E at both ends.

### Attenuation vs Interference

|         | Attenuation                                                | Interference                               |
| ------- | ---------------------------------------------------------- | ------------------------------------------ |
| Cause   | Distance and materials (walls, metal, water)               | Other radio energy on the same frequencies |
| Pattern | Steady for a location                                      | Comes and goes with the source             |
| Fix     | Move closer, relocate router, add access point, lower band | Change channel, use 5 or 6 GHz             |

**Remember:** a problem that appears only at certain times is interference.

## Domain 3: Applications and Software

### Application management vs Process management

|            | Application management                 | Task and process management                  |
| ---------- | -------------------------------------- | -------------------------------------------- |
| Deals with | Programs as installed software         | Programs while they are running              |
| Examples   | Install, update, uninstall, app stores | Sharing CPU and RAM, ending a frozen program |

**Remember:** installing is application management; a frozen app is process management.

### Mobile vs Desktop vs Server vs Embedded OS

|         | Mobile               | Desktop/workstation      | Server                    | Embedded                        |
| ------- | -------------------- | ------------------------ | ------------------------- | ------------------------------- |
| Serves  | One user on the move | One user at a computer   | Many users over a network | One dedicated device            |
| Apps    | App store            | General-purpose software | Shared services           | Fixed job; usually no user apps |
| Example | Android, iOS         | Windows, macOS           | Windows Server            | Printer, router, car system     |

**Remember:** ask how many people it serves and whether it is a general platform or a fixed job.

### NTFS vs FAT32 vs exFAT

|             | NTFS                                      | FAT32                 | exFAT                      |
| ----------- | ----------------------------------------- | --------------------- | -------------------------- |
| Home        | Windows drives                            | Older removable media | Flash drives, memory cards |
| Features    | Permissions, EFS, compression, journaling | None of those         | None of those              |
| File size   | Very large                                | 4 GB per file         | Very large                 |
| Mac support | Read only without extra software          | Read and write        | Read and write             |

**Remember:** a drive shared between Windows and Mac with large files is exFAT.

### Compression vs Encryption

|         | Compression                | Encryption                |
| ------- | -------------------------- | ------------------------- |
| Purpose | Save space or bundle files | Keep data confidential    |
| Secret  | None; anyone can expand it | Needs the key             |
| Example | .zip, NTFS compression     | EFS, BitLocker, FileVault |

**Remember:** NTFS stores a file compressed or encrypted, not both.

### File-level vs Full-disk encryption (OS view)

|                  | File-level (EFS)                          | Full-disk (BitLocker, FileVault)         |
| ---------------- | ----------------------------------------- | ---------------------------------------- |
| Covers           | Chosen files, tied to the owner's account | The whole drive                          |
| Protects against | Other users of the same PC                | A lost or stolen device                  |
| Does not         | Fully cover theft                         | Stop other users once the PC has started |

**Remember:** the threat decides: another user means file-level, theft means full-disk.

### Permissions vs Attributes

|            | Permissions                | Attributes                                      |
| ---------- | -------------------------- | ----------------------------------------------- |
| Applies to | Specific users or groups   | Everyone                                        |
| Examples   | Read, Modify, Full control | Read-only, hidden, system, archive              |
| Security?  | Yes, access control        | No; hidden files open for anyone who shows them |

**Remember:** to stop someone reading a file, change permissions, not attributes.

### Read vs Modify vs Full control

|                                    | Read | Modify | Full control |
| ---------------------------------- | ---- | ------ | ------------ |
| View files                         | Yes  | Yes    | Yes          |
| Change and delete                  | No   | Yes    | Yes          |
| Change permissions, take ownership | No   | No     | Yes          |

**Remember:** least privilege: Read to view, Modify to save edits, Full control only for people who manage permissions.

### Online workspace vs Shared network folder vs Emailed copies

|                   | Online workspace | Shared network folder | Emailed copies         |
| ----------------- | ---------------- | --------------------- | ---------------------- |
| Copies            | One              | One                   | Many                   |
| Editors at once   | Many, live       | One (file locks)      | Each on their own copy |
| Version conflicts | No; history kept | No, but others wait   | Yes                    |

**Remember:** live co-editing of one copy means an online workspace.

### Private window vs Browser profile

|                  | Private window                   | Browser profile                             |
| ---------------- | -------------------------------- | ------------------------------------------- |
| Kept after close | No history, cookies or form data | Own bookmarks, passwords, history, kept     |
| Syncs            | No                               | Yes, to its signed-in account               |
| Best for         | One-off session leaving nothing  | Ongoing separate space for a person or role |

**Remember:** downloads and bookmarks survive a private window, and the network still sees the traffic.

### Disable vs Remove an extension

|           | Disable                    | Remove                |
| --------- | -------------------------- | --------------------- |
| Installed | Yes                        | No                    |
| Settings  | Kept                       | Deleted               |
| Use       | Troubleshooting, temporary | Unwanted or malicious |

**Remember:** disable one at a time to find a misbehaving extension.

### Clear cache vs Pop-up exception vs Compatible browser

|         | Clear the cache                           | Allow pop-ups for the site         | Use a supported browser                |
| ------- | ----------------------------------------- | ---------------------------------- | -------------------------------------- |
| Symptom | Outdated or broken layout after an update | One new-window button does nothing | App lists browsers; many features fail |

**Remember:** add a per-site pop-up exception rather than turning the blocker off everywhere.

### AI chatbot vs AI assistant vs Generative AI vs Predictions

|         | Chatbot           | Assistant                   | Generative AI               | Predictions and suggestions    |
| ------- | ----------------- | --------------------------- | --------------------------- | ------------------------------ |
| Does    | Answers questions | Carries out tasks           | Creates new content or code | Recommends from past behaviour |
| Trigger | You ask           | You tell it to do something | A prompt                    | Unprompted                     |

**Remember:** predictions recommend existing items; generative AI makes new ones.

## Domain 4: Software Development Concepts

### Compiled vs Interpreted

|             | Compiled                         | Interpreted                       |
| ----------- | -------------------------------- | --------------------------------- |
| Translation | Once, before running             | Every run, statement by statement |
| Speed       | Usually faster                   | Usually slower                    |
| User needs  | Nothing extra                    | The interpreter                   |
| Portability | One platform; rebuild for others | Anywhere the interpreter exists   |
| Errors      | Many caught at compile time      | Only when the faulty line runs    |

**Remember:** standalone executable and speed mean compiled; edit-and-run and portability mean interpreted.

### HTML vs XML

|      | HTML                              | XML                                    |
| ---- | --------------------------------- | -------------------------------------- |
| Tags | Predefined (`<h1>`, `<p>`, `<a>`) | Author-defined (`<isbn>`, `<author>`)  |
| Job  | Structure web pages for browsers  | Describe data for storage and exchange |

**Remember:** both are markup languages with no program logic.

### Assembly vs Machine code

|      | Assembly                          | Machine code              |
| ---- | --------------------------------- | ------------------------- |
| Form | Readable mnemonics (`MOV`, `ADD`) | Binary instructions       |
| Runs | After an assembler converts it    | Directly on the processor |

**Remember:** both are tied to one processor family.

### Char vs String

|         | Char                  | String                |
| ------- | --------------------- | --------------------- |
| Holds   | Exactly one character | Text of any length    |
| Example | Size code `'M'`       | `"Flat 4B, Elm Road"` |

**Remember:** pick the type that allows only valid values.

### Integer vs Float

|         | Integer        | Float                          |
| ------- | -------------- | ------------------------------ |
| Holds   | Whole numbers  | Numbers with a fractional part |
| Example | Seats on a bus | Body temperature 36.6          |

**Remember:** storing 2.75 as an integer loses the .75.

### Variable vs Constant vs Identifier

|         | Variable                       | Constant                          | Identifier            |
| ------- | ------------------------------ | --------------------------------- | --------------------- |
| What    | Storage whose value can change | Storage whose value cannot change | The name used in code |
| Example | Running total                  | Minutes in an hour                | `totalPrice`          |

**Remember:** the identifier is the name, not the stored value.

### Parameter vs Return value

|           | Parameter         | Return value                       |
| --------- | ----------------- | ---------------------------------- |
| Direction | Into the function | Out of the function, to the caller |

**Remember:** values supplied at the call are arguments; the function receives them as parameters.

### Property vs Method

|         | Property / attribute       | Method                     |
| ------- | -------------------------- | -------------------------- |
| What    | Data describing the object | Action the object performs |
| Example | balance                    | `deposit()`                |

**Remember:** describes it is a property; does it is a method.

### Pseudocode vs Flowchart

|       | Pseudocode              | Flowchart               |
| ----- | ----------------------- | ----------------------- |
| Form  | Plain English-like text | Shapes joined by arrows |
| Runs? | No                      | No                      |

**Remember:** both plan logic before real code exists.

### Branching vs Looping

|          | Branching           | Looping                       |
| -------- | ------------------- | ----------------------------- |
| Does     | Picks a path once   | Goes back and repeats a block |
| Keywords | IF / ELSE IF / ELSE | FOR, WHILE                    |

**Remember:** in an ELSE IF chain only the first true branch runs.

### FOR loop vs WHILE loop

|       | FOR                           | WHILE                                            |
| ----- | ----------------------------- | ------------------------------------------------ |
| Runs  | A known number of times       | While a condition is true                        |
| Check | Counter steps through a range | Before each pass                                 |
| Risk  | —                             | Infinite loop if the condition never turns false |

**Remember:** after a WHILE loop, the variable holds the first value that failed the test.

## Domain 5: Data and Database Fundamentals

### Data vs Information

|         | Data                | Information                              |
| ------- | ------------------- | ---------------------------------------- |
| What    | Raw facts           | Data processed and put in context        |
| Example | Each gym-card swipe | A chart of busiest hours for staff rotas |

**Remember:** information supports a decision; data on its own does not.

### Data as an asset vs Data monetization

|         | Asset view                                  | Monetization                                       |
| ------- | ------------------------------------------- | -------------------------------------------------- |
| Focus   | Valuing and protecting data                 | Earning revenue from data                          |
| Example | Backing up and securing the member database | Licensing anonymized traffic data; targeted offers |

**Remember:** storing and protecting data creates no revenue by itself.

### Critical vs Non-critical data

|                           | Critical             | Non-critical        |
| ------------------------- | -------------------- | ------------------- |
| Business stops without it | Yes                  | No                  |
| Re-creatable              | No, or at great cost | Yes                 |
| Backup priority           | First                | Later or not at all |

**Remember:** an installer you can download again is non-critical.

### Data capture vs Analytics vs Correlation

|         | Capture and collection      | Analytics                         | Correlation                        |
| ------- | --------------------------- | --------------------------------- | ---------------------------------- |
| Does    | Records data at the source  | Finds patterns, trends and causes | Shows two data sets move together  |
| Example | Card reader logging entries | Studying a year of bookings       | Spin-class members buy café drinks |

**Remember:** correlation is not causation. Prove a cause with a matched, unchanged comparison group.

### Query vs Report

|         | Query                               | Report                                   |
| ------- | ----------------------------------- | ---------------------------------------- |
| Does    | Finds records that match conditions | Presents data in a formatted summary     |
| Example | Members expiring this month         | Quarterly attendance summary with charts |

**Remember:** a report is often built on a query's results.

### Flat file vs Database

|                    | Flat file (CSV, single spreadsheet) | Database                                 |
| ------------------ | ----------------------------------- | ---------------------------------------- |
| Strength           | Simple, portable, opens anywhere    | Concurrency, relationships, scale, speed |
| Simultaneous edits | Can overwrite each other            | Built for concurrent users               |
| Relationships      | Not enforced                        | Enforced with keys                       |

**Remember:** a bigger spreadsheet is still a flat file.

### Structured vs Semistructured vs Non-structured

|         | Structured                     | Semistructured                  | Non-structured           |
| ------- | ------------------------------ | ------------------------------- | ------------------------ |
| Shape   | Fixed columns for every record | Labelled fields that may differ | No predefined fields     |
| Example | Payroll table                  | JSON, XML files                 | Photos, audio, free text |

**Remember:** "relational" is a database design, not a data shape.

### Primary key vs Foreign key

|         | Primary key                               | Foreign key                           |
| ------- | ----------------------------------------- | ------------------------------------- |
| Role    | Uniquely identifies a record in its table | Points at another table's primary key |
| Unique? | Yes                                       | No; many rows can share a value       |
| Example | MemberID in Members                       | MemberID in Bookings                  |

**Remember:** a system-assigned ID makes a better primary key than personal details.

### Unique vs Required vs Foreign key constraint

|          | Unique           | Required (NOT NULL) | Foreign key                                               |
| -------- | ---------------- | ------------------- | --------------------------------------------------------- |
| Prevents | Duplicate values | Empty fields        | Links to missing records; deleting a parent with children |

**Remember:** a spreadsheet does not enforce referential integrity.

### Relational vs Key/value vs Document

|            | Relational                           | Key/value                | Document                                  |
| ---------- | ------------------------------------ | ------------------------ | ----------------------------------------- |
| Structure  | Tables with a fixed schema           | Value under a unique key | Self-contained documents, flexible fields |
| Look up by | Any field, joined across tables      | The key only             | Any field inside documents                |
| Fits       | Same required fields, enforced links | Cart by cart ID, caches  | Reports with varying sections             |

**Remember:** only ever fetched by one ID means key/value; varying shape plus searching inside means document.

### File backup vs System backup

|          | File backup              | System image                               |
| -------- | ------------------------ | ------------------------------------------ |
| Copies   | Chosen files and folders | The whole drive: OS, apps, settings, files |
| Restores | Individual files         | The whole computer                         |

**Remember:** copying files, however it is done, cannot bring back the OS or installed programs.

### External drive vs Cloud backup

|                          | External hard drive      | Cloud storage                              |
| ------------------------ | ------------------------ | ------------------------------------------ |
| Survives a fire or theft | No (same site)           | Yes (off-site)                             |
| Ransomware               | Exposed while plugged in | Versioning allows restoring earlier copies |
| Restores                 | Fast, no internet        | Slower for large restores; needs internet  |

**Remember:** type decides what comes back; location decides which disasters it survives. Test restores either way.

## Domain 6: Security

### Confidentiality vs Integrity vs Availability

|           | Confidentiality              | Integrity                        | Availability                     |
| --------- | ---------------------------- | -------------------------------- | -------------------------------- |
| Broken by | Data seen without permission | Data changed without permission  | Data or service unreachable      |
| Controls  | Encryption, permissions      | Hashing, signatures, change logs | Backups, spare power, redundancy |

**Remember:** seen, changed or unreachable. Match the specific action in the question.

### Authentication vs Authorization vs Accounting vs Non-repudiation

|           | Authentication | Authorization    | Accounting       | Non-repudiation    |
| --------- | -------------- | ---------------- | ---------------- | ------------------ |
| Question  | Who are you?   | What may you do? | What did you do? | Can you deny it?   |
| Mechanism | Passwords, MFA | Permissions      | Logs             | Digital signatures |

**Remember:** logs name the account, not the person, so shared logins defeat accounting even with MFA.

### Single-factor vs Multifactor vs Single sign-on

|         | Single-factor       | Multifactor                      | Single sign-on                        |
| ------- | ------------------- | -------------------------------- | ------------------------------------- |
| Meaning | One factor category | Two or more different categories | Sign in once, use many apps           |
| Example | Password plus PIN   | Password plus phone code         | One sign-in to console, wiki, tickets |

**Remember:** count categories, not prompts. SSO says nothing about how many factors are used.

### Strictly necessary vs Optional cookies

|                    | Strictly necessary                | Analytics, advertising, social tracking |
| ------------------ | --------------------------------- | --------------------------------------- |
| Consent needed     | No                                | Yes                                     |
| After "Reject all" | Still set                         | Blocked                                 |
| Example            | Sign-in session, basket, security | Visitor statistics, ad targeting        |

**Remember:** the consent banner is a privacy control, not a security warning.

### GDPR vs CCPA vs HIPAA vs FERPA

|          | GDPR                                     | CCPA                 | HIPAA              | FERPA                     |
| -------- | ---------------------------------------- | -------------------- | ------------------ | ------------------------- |
| Region   | EU (and anyone serving people in the EU) | California           | US                 | US                        |
| Protects | Personal data                            | Personal information | Health information | Student education records |

**Remember:** whose data and what kind decide the law, not only where the company is based.

### Phishing vs Spam vs Spyware vs Ransomware

|      | Phishing                                        | Spam              | Spyware                | Ransomware                      |
| ---- | ----------------------------------------------- | ----------------- | ---------------------- | ------------------------------- |
| What | Deceptive message seeking clicks or credentials | Unwanted bulk ads | Secretly collects data | Encrypts files, demands payment |

**Remember:** a phishing message can be the delivery route for the others.

### Anti-malware vs Firewall vs Patching vs VPN

|          | Anti-malware          | Host firewall        | Patching                | VPN                                 |
| -------- | --------------------- | -------------------- | ----------------------- | ----------------------------------- |
| Stops    | Known malicious files | Unwanted connections | Known vulnerabilities   | Eavesdropping on untrusted networks |
| Does not | Fix OS or app flaws   | Stop a file you open | Protect until installed | Fix device flaws                    |

**Remember:** each layer covers a different gap; more of one does not replace another.

### Subscription vs One-time purchase vs Perpetual

|            | Subscription                     | One-time purchase | Perpetual                |
| ---------- | -------------------------------- | ----------------- | ------------------------ |
| Describes  | How you pay and how long you use | How you pay       | How long the right lasts |
| Stops when | Payments stop                    | —                 | Never, for that version  |

**Remember:** pay once and use indefinitely means perpetual.

### OEM website vs App store vs Third-party download site

|       | OEM / developer site                  | Official app store     | Third-party site                      |
| ----- | ------------------------------------- | ---------------------- | ------------------------------------- |
| Trust | Genuine; right drivers for your model | Screened; auto-updates | Bundled extras, tampered or old files |

**Remember:** the padlock means an encrypted connection, not a trustworthy publisher.

### Password history vs Expiration vs Lockout

|          | History                        | Expiration                        | Lockout                     |
| -------- | ------------------------------ | --------------------------------- | --------------------------- |
| Controls | Reuse of recent passwords      | Maximum password age              | Response to failed sign-ins |
| Stops    | Cycling back to old favourites | A stolen password lasting forever | Online guessing             |

**Remember:** expiration forces a change; history makes sure it is new.

### Valid vs Invalid certificate

|        | Valid                                  | Invalid                                              |
| ------ | -------------------------------------- | ---------------------------------------------------- |
| Shows  | Site identity confirmed; HTTPS enabled | Expired, wrong name, untrusted issuer or revoked     |
| Action | Still check the address carefully      | Leave without signing in; reach the site another way |

**Remember:** a valid certificate does not prove the site is honest or malware-free.

### Data at rest vs Data in transit

|       | At rest                                   | In transit                                  |
| ----- | ----------------------------------------- | ------------------------------------------- |
| Where | Disk, phone, USB drive, server            | Moving across a network                     |
| Tools | File-level, disk-level, mobile encryption | HTTPS, VPN, email and end-to-end encryption |

**Remember:** each needs its own protection; one does not cover the other.

### File-level vs Disk-level encryption

|              | File-level                             | Disk-level                 |
| ------------ | -------------------------------------- | -------------------------- |
| Covers       | Chosen files                           | Everything on the drive    |
| Best against | Other users; files that will be shared | Device loss or theft       |
| Weak spot    | Unselected files readable              | Transparent once signed in |

**Remember:** a sign-in password without disk encryption doesn't protect a removed drive.

### HTTPS vs VPN vs Email encryption vs End-to-end encryption

|                | HTTPS                                 | VPN                             | Email encryption                     | End-to-end app encryption          |
| -------------- | ------------------------------------- | ------------------------------- | ------------------------------------ | ---------------------------------- |
| Covers         | Browser to one website                | All traffic to the VPN endpoint | The message, including on servers    | Messages device to device          |
| Does not cover | Other apps; data stored on the server | Traffic beyond the endpoint     | Files at rest on the sender's device | Messages on a lost, unlocked phone |

**Remember:** ask which part of the journey each one covers.

### Router admin password vs Wi-Fi passphrase vs SSID

|          | Admin password             | Wi-Fi passphrase            | SSID                            |
| -------- | -------------------------- | --------------------------- | ------------------------------- |
| Protects | The router's settings page | Who joins; seeds encryption | Nothing; it is the network name |

**Remember:** change the admin password first. Changing or hiding the SSID doesn't secure anything.

### WPA vs WPA2 vs WPA3

|            | WPA             | WPA2               | WPA3         |
| ---------- | --------------- | ------------------ | ------------ |
| Encryption | TKIP            | AES (CCMP)         | AES with SAE |
| Status     | Outdated; avoid | Minimum acceptable | Strongest    |

**Remember:** use WPA3, or WPA2/WPA3 mixed mode when older devices need WPA2.

[← Back to the study guide](README.md)
