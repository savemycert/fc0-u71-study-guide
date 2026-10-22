# Domain 3: Applications and Software (18%)

What the operating system does and what sits on top of it: OS functions and types, file systems and file management, then productivity and communication software, web browser settings and the common uses of AI. Questions describe a user's need or a symptom and offer short, parallel options from one family: OS functions, file systems, attributes, browser settings or AI uses. Look for the one detail that separates them.

## 3.1 Operating Systems

**Purpose of an OS**

- The OS sits **between applications and hardware**. Apps ask the OS to open files, draw windows or use the network; the OS does the hardware work through **drivers**. That makes apps portable across supported hardware.
- Boot order: firmware (BIOS/UEFI) runs POST, then hands control to the OS loader. Apps run **on top of** the OS and are not part of it.

| Function                    | Question it answers                             | Examples                                           |
| --------------------------- | ----------------------------------------------- | -------------------------------------------------- |
| Disk management             | How is storage prepared?                        | Partitioning, volumes, formatting                  |
| Task and process management | How are CPU and RAM shared by running programs? | Scheduling, allocating memory, ending a frozen app |
| Application management      | Which programs are installed and current?       | Install, update, uninstall, app stores             |
| Device management           | How does the OS use hardware?                   | Plug and play, drivers, print jobs, USB            |
| Access control              | Who is the user and what may they do?           | Sign-in, accounts, permissions, admin rights       |

- **Confusions:** application management = programs as installed software; process management = programs while running. Device management controls hardware; access control controls people. Requiring an admin password to install software is **access control**.

**OS types**

| Type                | Serves                                  | Examples / devices                                                 |
| ------------------- | --------------------------------------- | ------------------------------------------------------------------ |
| Mobile              | One user, touch, app store, battery     | Android, iOS, iPadOS                                               |
| Desktop/workstation | One user, general-purpose software      | Windows, macOS, desktop Linux, ChromeOS                            |
| Server              | Many users and computers over a network | Windows Server, server Linux                                       |
| Embedded            | One dedicated device, fixed job         | Thermostats, printers, routers, smart TVs, car and medical systems |

- Deciding questions: one user or many over a network? General platform or a fixed job? Users rarely touch an embedded OS and usually can't install apps on it.

**Interfaces**

- **CLI** (Command Prompt, PowerShell, Terminal with bash or zsh): fast for experts, scriptable, low resources, works over text-only remote links. Weakness: you must know the commands.
- **GUI** (File Explorer, Finder, Settings): easy to learn and discover. Slower for repetitive jobs, more resources.
- Servers are often installed **without a desktop** to save resources and reduce attack surface. They are managed from the console or a remote command line.

**File systems**

| File system | Native home                | Key features                                                     | Compatibility                                      |
| ----------- | -------------------------- | ---------------------------------------------------------------- | -------------------------------------------------- |
| NTFS        | Windows                    | Permissions, EFS encryption, compression, journaling, huge files | macOS reads but can't write without extra software |
| FAT32       | Older removable media      | Simple; no permissions or encryption; **4 GB per-file limit**    | Almost everything, including cameras and consoles  |
| exFAT       | Flash drives, memory cards | Very large files; no permissions or encryption                   | Native in Windows and macOS (and current Linux)    |
| ext4        | Linux                      | Linux permissions, journaling                                    | Not native on Windows or macOS                     |
| APFS        | macOS, iOS                 | SSD-optimised, built-in encryption, snapshots                    | Not native on Windows                              |
| HFS Plus    | Older macOS                | Journaling, designed for spinning drives                         | Current macOS reads/writes; not Windows            |

- Choose by: which systems must read **and** write it, and which features or file sizes it needs. A drive moving between Windows and Mac with large video files → exFAT.

**Files, folders and file management**

- Folders nest from the drive **root**. Windows paths use a drive letter and backslashes (`C:\Users\Sam\...`); macOS and Linux start at `/` with forward slashes.
- **Copy** makes a second independent file. **Move** (cut and paste) relocates it. **Delete** usually goes to the Recycle Bin or Trash until emptied.
- **Windows naming restrictions:** no `\ / : * ? " < > |`; reserved names CON, PRN, AUX, NUL, COM1, LPT1. Spaces, digits, hyphens and periods are fine.
- Linux forbids `/` and is **case-sensitive** (`Report.txt` ≠ `report.txt`). The macOS Finder rejects the colon.
- **Extensions:** the characters after the **last** period. .txt, .csv (plain-text table), .docx/.xlsx/.pptx, .pdf, .jpg/.png/.gif, .mp3/.mp4, .zip, .exe/.msi/.bat (these run), .lnk (shortcut).
- **Double extensions:** `statement.docx.exe` is a program. Windows hides known extensions by default, so turn on showing them.
- Renaming an extension doesn't convert the contents. It only changes which program the OS tries.

**Compression, encryption, permissions and attributes**

- **Compression** saves space or bundles files. Lossless (.zip, NTFS compression) restores exactly. Lossy (JPEG, MP3, MP4) drops detail. Zipping already-compressed media saves little.
- **Encryption** keeps data unreadable without a key.
  - **File-level** (EFS on NTFS, Windows Pro and higher): chosen files, tied to the owner's account. Protects against other users of the same PC.
  - **Full-disk** (BitLocker, FileVault): whole drive. Protects a lost or stolen device, but once started, the drive is unlocked for every account that signs in.
- **Permissions** decide which users may do what. Apply **least privilege**.

| NTFS permission      | Allows                                          |
| -------------------- | ----------------------------------------------- |
| List folder contents | See what is in a folder                         |
| Read                 | Open and view; no changes                       |
| Read & execute       | Read plus run programs and scripts              |
| Write                | Create files and change contents                |
| Modify               | Read, write, delete; not change permissions     |
| Full control         | Everything, including permissions and ownership |

- View-only → Read. Saving edits in practice usually needs **Modify** (apps save by replacing the original).
- Linux and macOS use read (r), write (w), execute (x) for owner, group and others.
- **Attributes** apply to everyone: read-only, hidden, system, archive (changed since last backup), compressed or encrypted (one or the other, not both).
- **Trap:** hidden and read-only are not security. Anyone who shows hidden items can open the file.
- **Properties** (Properties / Get Info): name, type, location, size, dates, owner, and the Security tab with permissions.

**Processes, services, drivers and utilities**

| Kind             | Starts                           | Window?           | After sign-out                  |
| ---------------- | -------------------------------- | ----------------- | ------------------------------- |
| Process / app    | When opened                      | Usually           | Closes                          |
| Startup app      | When the user signs in           | Often a tray icon | Closes                          |
| Service (daemon) | At boot or on demand, no sign-in | No                | Keeps running; can auto-restart |

- To stop a service for good, set its startup type to Manual or Disabled. Stopping it once doesn't change its next start.
- **Drivers** let the OS talk to a device; **firmware** runs inside the device. Windows inbox drivers are correct for standard devices (USB storage, keyboards). **Microsoft Basic Display Adapter** means the graphics card's own driver is missing.

| Windows utility | Use                                                      | macOS equivalent                         |
| --------------- | -------------------------------------------------------- | ---------------------------------------- |
| Task Manager    | End processes, check CPU/memory, manage startup apps     | Activity Monitor                         |
| Device Manager  | Install, update, roll back drivers; flag problem devices | System Information (lists hardware only) |
| Disk Cleanup    | Delete temporary and leftover files to free space        | Storage settings                         |
| Disk Management | Create, resize, format, letter partitions                | Disk Utility                             |
| Services        | Start, stop, set startup type                            | —                                        |

- **Trap:** Disk Cleanup removes files to free space; Disk Management changes partitions and volumes.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Operating Systems, File Systems and File Management](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-operating-systems-file-management/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

## 3.2 Software, Web Browsers and Artificial Intelligence

**Productivity, communication and collaboration software**

| Need                                                            | Software               |
| --------------------------------------------------------------- | ---------------------- |
| Formatted documents, TOC, footnotes                             | Word processing        |
| Numbers that recalculate, sorting, charts                       | Spreadsheet            |
| Slides, speaker notes, slide-show mode                          | Presentation           |
| Flowcharts, network diagrams, org charts (stencils, connectors) | Visual diagramming     |
| Several people editing one live copy                            | Online workspace       |
| Give access to a stored file with a permission                  | Document sharing       |
| Quick real-time text with presence                              | Instant messaging      |
| Several mail accounts, folders, attachments in one app          | Email client           |
| Live audio/video meeting, screen sharing                        | Conferencing           |
| See and control another PC, even unattended                     | Remote support         |
| Team chat channels, shared files and task boards together       | Collaboration software |

- Ask what the **finished product** is. A spreadsheet can list network devices but can't draw how they connect.
- **Online workspace vs shared network folder:** a shared folder keeps one copy but desktop apps lock the file, so one editor at a time. Emailing copies creates conflicting versions.
- **Sharing permissions:** view-only, comment, edit. Share a link instead of attaching large files; links keep one original and can be revoked. Give the least access needed.
- **Email client vs webmail:** a client is a separate app that gathers several accounts; webmail is the provider's site in a browser.
- **Remote support:** attended (user approves, often by reading a code) or unattended (agent installed in advance). Allow only expected connections; scammers pose as tech support.
- The web browser is also on the list: it requests and displays pages and runs most online workspaces and webmail.

**Web browser features**

- **Private browsing** (Incognito, InPrivate, Private Window) discards history, cookies, site data, cache and form entries when closed.
  - **Still kept:** downloads, bookmarks, settings changes.
  - It protects the computer, not the connection. Sites, the school or work network and the ISP still see traffic. No malware or phishing protection.
  - Starts with an empty cache and usually no extensions, so it is a quick troubleshooting test.
- **Extensions:** **add** only from the official store, checking publisher, reviews and permissions. **Disable** to troubleshoot (stays installed with settings). **Remove** when unwanted or malicious (settings deleted). A browser reset is a broad clean-up.
- **Profiles:** each holds its own bookmarks, passwords, cookies, history, extensions and settings. **Sync** signs a profile in so its data follows you to other devices (per profile in Chrome, Edge, Firefox; Safari syncs through the one Apple Account). Deletions sync too. Don't sync on shared computers.
- Profiles are not a security barrier; separate OS accounts are.
- **Organizing:** bookmarks and folders (long-term), bookmarks bar, history (automatic), tab groups. The cache is not an organizing feature.

| Symptom                                               | Cause                | Fix                              |
| ----------------------------------------------------- | -------------------- | -------------------------------- |
| Outdated or broken layout after a site update         | Stale cached files   | Clear the cache                  |
| One button that should open a new window does nothing | Pop-up blocker       | Allow pop-ups for that site only |
| App lists supported browsers; many features fail      | Incompatible browser | Use a supported browser/version  |
| Browser slow after installing add-ons                 | An extension         | Disable extensions one at a time |

- **Default search engine** = address-bar searches; separate from the **home/start-up page**. Unwanted extensions sometimes change it.
- **Password management:** generates, stores encrypted and autofills unique passwords; syncs with the profile. Protect the browser account with MFA; don't save passwords on a shared PC.
- **Accessibility:** zoom and font size (bigger text), high contrast (stand-out text), caret browsing, screen readers, live captions. **Appearance:** themes, dark mode, toolbar, bookmarks bar.

**Common uses of AI**

| AI use                         | What it does                                      | Example                                                    |
| ------------------------------ | ------------------------------------------------- | ---------------------------------------------------------- |
| AI chatbot                     | Answers questions in a conversation               | Bank website chat window                                   |
| AI assistant                   | Carries out tasks you request                     | Set a reminder, send a text, control lights                |
| Generative AI                  | Creates new text, images, audio, video or code    | Draft an email, image from a prompt                        |
| AI-generated content           | The output generative AI produces                 | Drafted article, generated logo, synthetic voice           |
| AI-generated code              | Code written from a description                   | Spreadsheet formula, small web page, inline suggestions    |
| AI predictions and suggestions | Predicts from past data and behaviour, unprompted | Recommendations, autocomplete, spam filtering, route times |

- **Ask and it answers** = chatbot. **Tell it to do something** = assistant. Predictions recommend **existing** items; generative AI creates **new** ones.
- **Responsible use:** generative AI can be confidently wrong (**hallucination**), invent sources, reflect bias or raise copyright questions. Check facts, test AI code on copies or test data, keep confidential or personal data out of public tools, and follow your organization's AI rules.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Productivity Software, Web Browser Features and Common Uses of AI](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-software-web-browsers-ai/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

[← Back to the study guide](../README.md)
