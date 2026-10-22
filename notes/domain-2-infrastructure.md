# Domain 2: Infrastructure (24%)

The heaviest Tech+ domain. It covers the hardware people use, the parts inside it, storage, peripherals and the ports that connect them, then virtualization, cloud, internet service and networking up to a small Wi-Fi network. Most items are everyday scenarios where a user states a need or a symptom. The distractors are real items from the same family, so you have to know what each one does and what it cannot do.

## 2.1 Computing Devices, Internal Components and Storage

**Common devices and their purposes**

| Device         | Built for                                         | Trade-off / tell                                                         |
| -------------- | ------------------------------------------------- | ------------------------------------------------------------------------ |
| Smartphone     | Calls, messaging, apps, camera, GPS anywhere      | Small screen, no physical keyboard                                       |
| Tablet         | Touch browsing, video, reading, drawing           | Mobile OS and apps, not full desktop software                            |
| E-reader       | Long reading on an E Ink screen                   | Glare-free, battery lasts weeks; single purpose, slow, usually greyscale |
| Laptop         | Full desktop OS and apps on the move              | Built-in keyboard; heavier, shorter battery than an e-reader             |
| Workstation    | One person's demanding work (video, 3D, analysis) | Strong CPU, lots of RAM, dedicated GPU, fast storage                     |
| Server         | Services to many clients over a network           | Redundant power and drives, remote management, often in a rack           |
| Gaming console | Games and streaming on a TV                       | Strong GPU, closed platform (approved apps only)                         |

- **Workstation vs server is about role, not power:** one person at the keyboard vs many clients over the network.
- **VR vs AR:** VR replaces the whole view (enclosed headset; simulators, immersive games, training). AR overlays digital content on the real view (phone camera, smart glasses; navigation arrows, furniture previews, guided repairs). Ask: can the user still see the room?
- **IoT:** everyday objects with sensors, a small computer and a network connection, usually controlled from a phone app.
  - Smart thermostat: schedules heating and cooling, can learn routines or sense an empty house.
  - Video doorbell: camera, mic and speaker; alerts the phone and lets you see and talk to a visitor.
  - Smart deadbolt: unlocks by app, code or schedule, issues temporary codes, logs entries. It controls access; it does not show who is outside.
  - Security system: cameras, door/window and motion sensors, alarms.
  - Home assistant: smart speaker or display that answers questions and controls other devices by voice. It cannot sense or act where it has no hardware of its own.
  - Appliances (fridge, washer, robot vacuum) and connected vehicles (infotainment, GPS, telematics, over-the-air updates).
- IoT devices are networked computers: change default passwords and keep firmware current.

**Internal components**

- **Motherboard (system board):** the main board. CPU socket, RAM slots, storage connectors and expansion slots all connect through it. The PSU powers it and the case holds it, but neither links components.
- **Firmware (BIOS, and its successor UEFI):** runs first at power-on, before any OS. It runs **POST**, initialises hardware, then follows the **boot order** to hand over to an OS. UEFI adds graphical setup, Secure Boot and very large boot drives.
- Boot order, system clock and enabling or disabling onboard devices are changed in **BIOS/UEFI setup**, not in the OS.
- **CPU** runs general instructions. **GPU** renders graphics with many small parallel cores (also used for AI). **RAM** is working memory for the OS, running programs and open files.

| Symptom                                         | Bottleneck |
| ----------------------------------------------- | ---------- |
| 3D games stutter, office apps fine              | GPU        |
| Everything slows with many apps and tabs open   | RAM        |
| Heavy calculations slow even with few apps open | CPU        |

- **Trap:** a bigger drive adds storage, not working memory. It does not fix slowdowns from too many open programs.
- **NIC:** wired (Ethernet; most stable, lowest latency) or wireless (Wi-Fi; mobility, no cable).
- **Onboard vs expansion card:** onboard is built into the board or CPU and uses no slot. A card (usually PCIe) adds, upgrades or replaces a function. A failed onboard Ethernet port can be replaced by a NIC card without changing the board.
- **Trap:** after adding a graphics card, plug the monitor into the **card's** ports, not the motherboard's video port.

**Storage types**

| Type                 | How it stores              | Speed                  | Strength                                        |
| -------------------- | -------------------------- | ---------------------- | ----------------------------------------------- |
| HDD                  | Magnetic spinning platters | Slowest internal drive | Lowest cost per GB at large sizes               |
| SATA SSD             | Flash memory               | Fast                   | No moving parts, silent, shock-resistant        |
| NVMe SSD             | Flash over PCIe            | Fastest                | Best boot and load times                        |
| Optical              | Laser (CD/DVD/Blu-ray)     | Slowest                | Cheap distribution; needs a drive many PCs lack |
| External flash drive | Flash over USB             | Varies                 | Pocket-sized, rewritable, no network needed     |

- **Volatile vs non-volatile:** RAM is volatile. ROM, SSDs, HDDs and flash are non-volatile.
- **ROM** holds instructions that rarely change, such as firmware. Today it is usually rewritable flash, but it behaves as read-only in normal use.
- M.2 is a form factor. An M.2 slot may take SATA, NVMe or both, so the drive type sets the speed, not the slot shape.
- **Network and cloud storage:**

|                          | NAS                              | File server                    | Cloud storage         | External drive     |
| ------------------------ | -------------------------------- | ------------------------------ | --------------------- | ------------------ |
| Where data lives         | On-site, on the network          | On-site, on the network        | Provider data centres | Attached to one PC |
| Works without internet   | Yes (LAN)                        | Yes (LAN)                      | No                    | Yes                |
| Survives a site disaster | No                               | No                             | Yes                   | No                 |
| Maintained by            | You (simple appliance, web page) | You (full server OS)           | The provider          | You                |
| Cost model               | One-off hardware                 | Hardware, licences, admin time | Ongoing subscription  | One-off            |

- Decide **where** data lives from the hard constraints (stay on premises? survive a disaster? who maintains it?), then pick **drives** by use (HDD for cheap capacity, SSD for speed).

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Computing Devices, Internal Components and Storage Types](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-computing-devices-components-storage/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

## 2.2 Peripheral Devices and Input/Output Interfaces

**Installing peripherals**

- **Plug-and-play:** the OS detects the device and loads a generic driver it already has. Works for any user. Typical: mouse, keyboard, flash drive, external drive, most webcams and headsets.
- **Driver installation:** run the maker's driver or software package to unlock all features (graphics tablet pressure and buttons, a multifunction printer's scanner and utilities).
- Installing a driver normally needs **administrator rights**. On a managed work PC, a standard user asks IT or uses the approved software portal.
- If basic functions work but extras are missing, suspect the driver, not the hardware.
- A **firmware update** replaces software inside the device. It is maintenance, not installation.
- **Device-specific steps:** pair wireless devices; allow camera access in privacy settings; set the printer as default; select the headset as the playback/recording device; format a new external drive and eject it safely; choose duplicate or extend for a display.

**IP-based peripherals (IP cameras, network printers)**

1. Connect to the network (Ethernet, or Wi-Fi via the maker's app).
2. Find its IP address (router device list, device display, app) and open it in a browser.
3. Sign in and **change the default admin password immediately**. Defaults are published.
4. Give it a **stable address**: DHCP reservation in the router, or a static IP.
5. Update firmware, then set device options.

- **Why step 4:** DHCP addresses are leased. After a power cut a printer can return on a new address, and PCs report it offline although it works. The fix is set in the router's DHCP settings.

**Displays, media devices, power and wearables**

| Device                 | What it does                               | Needs / fits                                           |
| ---------------------- | ------------------------------------------ | ------------------------------------------------------ |
| Monitor                | Shows a computer's output                  | A source; readable in daylight                         |
| Projector              | Very large image on a wall or screen       | A video source; dim rooms (washes out in bright light) |
| Smart TV               | Runs streaming apps itself, receives casts | Power and network only; any room                       |
| Streaming media device | Adds apps and casting to a screen via HDMI | A screen with a free HDMI input, plus Wi-Fi            |

- A self-contained lobby screen with no computer → smart TV. A monitor has no apps; a streaming stick has no screen.
- Cameras are **input** even when they capture a document; displays are **output**.
- **UPS:** a battery that takes over within milliseconds so equipment keeps running for a few minutes; often signals the OS over USB to shut down. A **surge protector** only blocks spikes. A **power strip** only adds outlets.
- **Wearables** (fitness bands, smartwatches) sync over Bluetooth. **Connected exercise equipment** is a machine you use, not wear; usually Wi-Fi plus an account. **Home medical devices** pair by Bluetooth with the maker's app; keep firmware current and pair only with your own devices.

**Wired network connectors and tools**

- **RJ45:** 8-pin plug on twisted-pair copper Ethernet, about **100 m** per run.
- **SFP:** a switch or router slot for a swappable transceiver, usually **fiber**, for hundreds of metres to kilometres (joining buildings).
- **RJ11:** telephone and DSL; smaller than RJ45; not Ethernet.
- **PoE** sends power over the RJ45 cable. It adds power, **not distance**.
- **Crimper** fixes an RJ45 plug onto a cable. **Cable tester** checks each wire connects end to end in the right order.
- **Confusions:** a punchdown tool seats wires in a patch panel or wall jack; a toner probe traces which cable is which.

**Wireless interfaces**

| Interface      | Range             | Connects                                | Uses                                                        |
| -------------- | ----------------- | --------------------------------------- | ----------------------------------------------------------- |
| NFC            | A few centimetres | Two devices touching                    | Tap-to-pay, badge entry, tap-to-pair                        |
| Bluetooth      | Several metres    | Device to device, after pairing         | Earbuds, headsets, speakers, wearables, keyboards           |
| Proprietary RF | Several metres    | Device to its own USB receiver          | Wireless keyboard/mouse sets, even on PCs without Bluetooth |
| 802.11 Wi-Fi   | Tens of metres    | Device to a network via an access point | Laptops, phones, printers, TVs                              |

- Cellular connects a phone to the carrier, not to a nearby accessory.

**Display ports**

| Port        | Signal                             | Audio?      | Where                                          |
| ----------- | ---------------------------------- | ----------- | ---------------------------------------------- |
| VGA         | Analog, 15-pin                     | No          | Older monitors and projectors                  |
| DVI         | Digital (DVI-D); DVI-I also analog | Normally no | Older monitors                                 |
| HDMI        | Digital                            | Yes         | TVs, projectors, consoles, laptops             |
| DisplayPort | Digital                            | Yes         | Monitors, desktop graphics cards; daisy-chains |
| USB-C       | Digital, only on supporting ports  | Yes         | Modern laptops, tablets, monitors              |

- HDMI and DVI-D share the same digital video, so a simple cable joins them (picture only).
- Picture **and** sound on one cable to a TV or projector → HDMI.
- A USB-C port outputs video only with **DisplayPort Alt Mode, Thunderbolt or USB4**. Otherwise no USB-C video adapter helps.
- An adapter also needs the matching input on the screen.

**Peripheral ports**

- **USB-A:** flat rectangle into computers, chargers, hubs. **USB-B:** square, into printers and scanners. A printer cable is usually USB-A to USB-B.
- **USB-C:** small, oval, reversible; data, power, and video on supporting ports.
- **Thunderbolt** (USB-C shape since Thunderbolt 3): fast data, multi-display video and power on one cable. Docks, fast external drives, external GPU enclosures.
- **Lightning:** Apple's proprietary 8-pin reversible connector on older iPhones and iPads. iPhone moved to USB-C from the iPhone 15.
- **Mirroring vs casting:** mirroring copies the whole screen (any app; everything you do shows). Casting hands a stream to the TV, which plays it while the sender stays free (the app needs a cast option). **Extend** gives a presenter a separate second screen.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Peripheral Devices and Input/Output Interfaces](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-peripherals-io-interfaces/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

## 2.3 Virtualization, Cloud, Internet Services and Networking

**Virtualization**

- A **hypervisor** creates and runs **virtual machines** and shares out CPU, memory, storage and network.
- **Host OS** = installed on the physical hardware. **Guest OS** = installed inside a VM. A Linux VM on a Windows laptop: Windows host, Linux guest.
- **Type 1 (bare metal):** runs directly on hardware, common on servers. **Type 2 (hosted):** an app on a host OS, common on desktops.
- Benefits: fewer physical servers, easy copies and snapshots, testing another OS without a second PC. Cloud services are built on it.

**Deployment and service models**

| Deployment  | Where it runs                                          | Trade-off                                                    |
| ----------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| On premises | Equipment the organization owns, in its building       | Full control; it buys, powers and secures everything         |
| Cloud       | Provider infrastructure over the internet, pay as used | No hardware, easy to scale; depends on provider and internet |
| Hybrid      | Some systems on premises, others in the cloud          | Keeps sensitive systems in-house                             |

- Public cloud = shared by many customers; private cloud = dedicated to one organization. Hybrid = combining environments.

| Service | You get                           | Customer manages           | Example                       |
| ------- | --------------------------------- | -------------------------- | ----------------------------- |
| IaaS    | Virtual servers, storage, network | OS and everything above it | Rent VMs, install your own OS |
| PaaS    | Managed platform for your code    | Only the app code and data | Upload a web app              |
| SaaS    | A finished application            | Account, settings, content | Webmail, online office suite  |

- **Two questions:** bringing your own code? No → SaaS. Must install or patch an OS? Yes → IaaS; code but no servers → PaaS.
- **Trap:** deployment model (where data must stay) and service model (what you manage) are separate choices. A scenario can need both.

**Internet service types**

| Type                | Medium                                    | Strength                                | Limit                                                |
| ------------------- | ----------------------------------------- | --------------------------------------- | ---------------------------------------------------- |
| Fiber optic         | Light through glass fiber                 | Fastest wired; commonly **symmetrical** | Needs new lines; not everywhere                      |
| Cable               | TV coaxial network                        | Fast downloads, widely available        | Slow upload; bandwidth **shared** with neighbours    |
| DSL                 | Existing copper **phone lines**           | Uses a line most homes have             | Usually slowest wired; slows with distance           |
| Satellite           | Dish to satellite                         | Reaches remote places                   | Limited upload; higher latency; weather and sky view |
| Cellular            | Carrier towers (4G/5G)                    | Works on the move                       | Coverage; data caps                                  |
| Fixed wireless (RF) | Antenna at a fixed site to a nearby tower | Rural areas without cable               | Fixed location, usually line of sight                |

- A mobile hotspot shares a phone's cellular connection over Wi-Fi.
- Low-Earth-orbit satellite has much lower latency than traditional satellite, so don't apply one latency figure to all satellite.

**Network identifiers, ports and services**

|             | MAC address                | IP address                                      |
| ----------- | -------------------------- | ----------------------------------------------- |
| Assigned by | Manufacturer               | The network (router DHCP) or manually           |
| Format      | 48 bits, six hex pairs     | IPv4 four numbers 0–255; IPv6 longer hex groups |
| Used by     | **Switch**, inside the LAN | **Router**, between networks                    |

- The IP address finds the device; the **port** finds the service on it. A hostname is a readable name that DNS maps to an IP.

| Service              | Protocol (default port)      | Note                                                 |
| -------------------- | ---------------------------- | ---------------------------------------------------- |
| Web                  | HTTP (80)                    | Unencrypted                                          |
| Secure web browsing  | HTTPS (443)                  | TLS encryption, certificate, padlock                 |
| Send mail            | SMTP (25; 587 for mail apps) | Sends and relays, does not retrieve                  |
| Read mail, synced    | IMAP (143; 993 encrypted)    | Mailbox stays on server, all devices match           |
| Read mail, download  | POP3 (110; 995 encrypted)    | Downloads to one device, usually deletes from server |
| File transfer        | FTP (20/21)                  | Credentials and files unencrypted                    |
| Secure file transfer | SFTP (22)                    | Inside an encrypted SSH session                      |
| Simple file transfer | TFTP (69)                    | No login, no encryption                              |

- **Client/server:** central server, central accounts, permissions and backups; higher cost; the server is a single point of failure. **Peer-to-peer:** every PC shares and uses, no server; cheap; hard to manage as it grows; files vanish when their PC is off.

**Networking devices and network types**

- **Modem:** converts the provider's line signal (cable or DSL; on fiber the box is an ONT).
- **Router:** connects networks, forwards by IP, shares the internet connection, usually runs DHCP.
- **Switch:** connects wired devices in the LAN by MAC address; adds wired ports.
- **Access point:** lets wireless devices join.
- **Firewall:** allows or blocks traffic by rules.
- A home "wireless router" combines router, small switch, access point and basic firewall (sometimes a modem too). The jobs stay separate.
- **LAN** = one building or site. **WAN** = networks joined over long distances; the internet is the largest. WLAN = LAN over Wi-Fi. PAN = devices around one person.

**Small wireless networks**

| Standard | Name         | Bands                            | Note                            |
| -------- | ------------ | -------------------------------- | ------------------------------- |
| 802.11n  | Wi-Fi 4      | 2.4 and 5 GHz                    | Oldest of the three; MIMO       |
| 802.11ac | Wi-Fi 5      | **5 GHz only**                   | Faster than n                   |
| 802.11ax | Wi-Fi 6 / 6E | 2.4 and 5 GHz; **6 GHz with 6E** | Fastest; best in crowded places |

- Backward compatible, but each link runs at the best standard **both ends** support. A 6 GHz network needs a Wi-Fi 6E (or newer) adapter too.
- Box speeds are theoretical and shared. Internet speed can't exceed the plan, but LAN transfers aren't limited by it.

| Band    | Range and walls             | Speed and congestion                                      |
| ------- | --------------------------- | --------------------------------------------------------- |
| 2.4 GHz | Longest; best through walls | Slowest; crowded (microwaves, cordless phones, Bluetooth) |
| 5 GHz   | Shorter                     | Faster, more channels                                     |
| 6 GHz   | Shortest                    | Fastest, least crowded; needs Wi-Fi 6E                    |

- **Attenuation** = weakening with distance and materials (walls, metal, water); steady for a spot. Fix: move closer, relocate the router, add an access point or mesh node, use a lower band.
- **Interference** = other radio energy on the same frequencies; comes and goes. Fix: change channel, move to 5 or 6 GHz.
- **Trap:** problems only at certain times → interference.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Virtualization, Cloud, Internet Services, Networking and Wi-Fi](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-virtualization-cloud-networking-wifi/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

[← Back to the study guide](../README.md)
