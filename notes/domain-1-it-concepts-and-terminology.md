# Domain 1: IT Concepts and Terminology (13%)

The vocabulary domain: how a computer handles data, the number systems it uses, the units that measure size, speed and throughput, and the CompTIA troubleshooting order. The ideas come back in every other domain. Items are short: classify an action, convert or compare a value, pick the right unit, or name the troubleshooting step a technician is on.

## 1.1 IT Concepts and Terminology

**Computing basics (input, processing, output, storage)**

| Function   | What it means                             | Examples                                                                        |
| ---------- | ----------------------------------------- | ------------------------------------------------------------------------------- |
| Input      | Data or commands entering the device      | Keystroke, mouse click, touchscreen tap, voice command, sensor reading, scanner |
| Processing | Calculating, comparing, sorting, deciding | CPU running an app, spreadsheet adding a column, tracker totalling steps        |
| Output     | A result presented to a person or device  | Monitor, printer, headphones, a smart light switching on                        |
| Storage    | Data kept for later use                   | Saving to an SSD, HDD, USB drive or the cloud                                   |

- One device usually does all four in sequence. Classify the **single action** described, not the device.
- A fitness tracker: motion sensor = input; totalling steps and checking the saved goal = processing; buzzing at the goal = output; the saved goal = storage.
- **RAM vs storage:** RAM is **volatile** (cleared at power loss) and holds what you are working on now. SSDs, HDDs, USB drives and cloud storage are **non-volatile**.
- Saving writes changes from RAM to storage. A power cut loses only unsaved work.
- **Trap:** what the user sees, hears or holds is output; calculating and deciding are processing.

**Notational systems**

| System      | Base | Digits   | Bits per digit | Where you see it                                  |
| ----------- | ---- | -------- | -------------- | ------------------------------------------------- |
| Binary      | 2    | 0, 1     | 1              | How data is stored and sent inside computers      |
| Octal       | 8    | 0–7      | 3              | Linux/Unix permissions (644, 750)                 |
| Decimal     | 10   | 0–9      | Not even       | Everyday numbers                                  |
| Hexadecimal | 16   | 0–9, A–F | 4              | MAC addresses, web colour codes, memory addresses |

- The highest digit is always one less than the base. Any letter A–F means hexadecimal.
- **Binary place values double from the right:** 1, 2, 4, 8, 16, 32, 64, 128. Add the places holding a 1. `1101` = 8 + 4 + 1 = 13.
- **Decimal to binary:** subtract the largest place value that fits, mark a 1, repeat. 22 → `10110`.
- One byte = 8 bits = 0 to 255 (256 values). `11111111` = 255.
- **Hex is shorthand for binary:** one hex digit = exactly 4 bits, so one byte = two hex digits. Split bits into groups of four from the right: `11010011` → `1101` (D) `0011` (3) = D3.
- A MAC address is six pairs of hex digits = 48 bits. A web colour `#FF8800` is three pairs (red, green, blue), 00 to FF (255).
- Octal permissions: read 4, write 2, execute 1. 6 = read + write, 7 = all three.
- **"10" in any base equals the base:** binary 10 = 2, octal 10 = 8, hex 10 = 16.
- **Comparing bases:** convert everything to one base first. Octal 21 = 17, hex 21 = 33. Octal 120 (80) beats hex 4F (79).
- **Traps:** reading binary left to right (the rightmost bit is worth 1); judging size by digit count or by the presence of letters.

**Units of measure**

| Measures                     | Units                         | Example                |
| ---------------------------- | ----------------------------- | ---------------------- |
| Capacity (amount of data)    | bit, byte, KB, MB, GB, TB, PB | 1 TB SSD, 16 GB RAM    |
| Throughput (data per second) | bps, Kbps, Mbps, Gbps, Tbps   | 500 Mbps internet plan |
| Processing speed (clock)     | MHz, GHz                      | 3.5 GHz CPU            |

- 1 byte = 8 bits. Each storage step (KB → MB → GB → TB → PB) is about 1,000.
- Drive makers use powers of ten (1 GB = 1,000,000,000 bytes); operating systems often count 1,024 (kibibytes, mebibytes). That is why a new drive shows a little less than its label.
- **Read the unit before the number:** 6,000 MB ≈ 6 GB, far smaller than 1 TB.
- Throughput uses lowercase **b** (bits). Each prefix is 1,000× the last: 1 Gbps = 1,000 Mbps. The objectives spell Tbps as "terabytes per second", but the lowercase b means terabits.
- **Mbps ÷ 8 = MB/s.** A 1 Gbps link moves at most about 125 MB/s of file data.
- **Transfer time:** size in bytes × 8 → match prefixes → divide by speed. 5 GB over 500 Mbps: 5,000 MB × 8 = 40,000 Mb ÷ 500 = 80 seconds.
- Forgetting the ×8 makes the estimate eight times too fast.
- Clock speed: 1 GHz = 1,000 MHz, so 2,800 MHz (2.8 GHz) is slower than 3.1 GHz.
- **Quick check:** hertz → processor; bits per second → connection; bytes alone → stored amount.

**The troubleshooting methodology (in order)**

1. **Identify the problem.** Gather information, question the user, identify symptoms, find what changed recently, duplicate the problem if possible.
2. **Establish a theory of probable cause (question the obvious).** Start simple: plugged in, switched on, connected? Research the knowledge base or internet if applicable.
3. **Test the theory to determine the cause.** Confirmed → move on. Not confirmed → new theory, or escalate.
4. **Establish a plan of action and implement the solution.** Pick the least disruptive time and method (for example a maintenance window).
5. **Verify full system functionality and, if applicable, implement preventive measures.** Check everything works, not just the reported symptom.
6. **Document findings/lessons learned, actions and outcomes.** Usually in the help-desk ticket.

- The sub-steps under 1 and 3 (question the user, duplicate, new theory or escalate) come from CompTIA's general methodology as published in its A+ objectives.
- **Confusions:**
  - Reproducing a symptom to see it = **identify**. Trying a change to check a suspected cause = **test**.
  - Suspecting a cause or looking up an error code = **establish a theory**. Running a diagnostic to confirm it = **test**.
  - Fixing the current fault = **implement**. Stopping it recurring (scheduled disk cleanup) = **preventive measures**, with verify.
  - New theory while you still have likely causes; **escalate** when you are out of ideas or lack access or authority.
- **Documentation is always last.** The final three run implement → verify → document.

📖 Full lesson: [CompTIA Tech+ IT Concepts: Computing Basics, Number Systems, Units and Troubleshooting](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-it-concepts-and-terminology/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

[← Back to the study guide](../README.md)
