# Domain 5: Data and Database Fundamentals (13%)

Why data has value, what a database does that a file does not, how relational and non-relational databases organise data, and how backups keep it safe. No database code is required. Items are everyday scenarios (a store, clinic, school or home user) where you pick the term, database type or backup choice that fits. Harder ones combine two requirements, and only one option meets both.

## 5.1 Data and Database Fundamentals

**The value of data**

- **Data** = raw facts (each gym-card swipe). **Information** = data processed and given context so it supports a decision (a chart of busiest hours).
- **Data as an asset:** the organization values it like equipment or cash, so it records its worth, spends to protect it and plans its use.
- **Critical vs non-critical:**

| Ask                                    | Critical                                 | Non-critical                                      |
| -------------------------------------- | ---------------------------------------- | ------------------------------------------------- |
| Does the business stop without it?     | Yes                                      | No                                                |
| Can it be re-created or re-downloaded? | No, or only at great cost                | Yes                                               |
| Backup priority                        | First, most often, most copies           | Later or not at all                               |
| Examples                               | Ledgers, payroll, contracts, shift rotas | Brochures, event photos, cached pages, installers |

- **Data monetization** = earning revenue from data.
  - **Direct:** selling or licensing data, usually anonymized and aggregated.
  - **Indirect:** using it internally to earn more (recommendations, targeted offers, pricing, cutting waste). The data never leaves the company.
- **Trap:** protecting or storing data is the asset view, not monetization. Selling data carries privacy duties.
- **The chain:** capture and collection (recording at the source: card readers, forms, sensors, tills) → **analytics** (patterns, trends, causes) → **correlation** (two data sets move together) → **meaningful reporting** → **data-driven decision**.
- **Correlation is not causation.** Umbrella sales and minor accidents both rise with rain, a **confounding factor**. More of the same data does not fix it. Test a cause with a **controlled comparison**: change one group, leave a matching group unchanged.
- **Big Data:** too large, fast or varied for traditional tools. Defined by its characteristics, not one size: **volume, velocity, variety, veracity**.
- **Meaningful reporting:** relevant to the reader's decision and summarised. A raw export or internal record IDs are data, not a report.

| Reader wants                            | Format           |
| --------------------------------------- | ---------------- |
| Trend over time                         | Line chart       |
| How a total splits at one moment        | Pie chart        |
| Comparison between categories           | Bar/column chart |
| Key numbers kept current for monitoring | Dashboard        |
| Exact values to look up                 | Summary table    |

**Database concepts and purpose**

- **Uses:** create (database, table, record), import/input (bring data in from a source or by typing), query (find records matching conditions), report (formatted summary with totals or charts).
- **Confusions:** import brings data in, export sends it out. A query finds data; a report presents it (often built on a query).
- **Characteristics:**
  - **Persistence:** saved data survives program close, restart or power loss.
  - **Multiple concurrent users:** many read and write at once without conflicting (two receptionists can't both book the last place).
  - **Scalability:** grows with more data and users.
  - **Speed:** indexes and query engines find records fast.
  - **Variety of data:** text, numbers, dates, images, documents.
  - **Availability:** authorized users can reach it when needed.
- **Flat file vs database:** a flat file (CSV, text file, single spreadsheet) is simple and portable and opens anywhere, but simultaneous edits overwrite each other, there are no enforced relationships, and big files search slowly. **A bigger spreadsheet is still a flat file.**
- **Cloud vs local database:** local runs on owned hardware (buy, secure, maintain; remote access only if exposed safely). Cloud is provider-hosted and reachable wherever there's internet, for an ongoing fee.
- **Online vs offline:** online reads and writes the shared database live. Offline stores locally and **synchronizes** later, the fit for an app used in basements or rural sites with no signal.

**Database structures**

| Data shape     | Looks like                                      | Examples                                                |
| -------------- | ----------------------------------------------- | ------------------------------------------------------- |
| Structured     | Fixed fields; every record has the same columns | Payroll table, timetable                                |
| Semistructured | Labelled fields (tags/keys), records may differ | JSON, XML files                                         |
| Non-structured | No predefined fields                            | Photos, audio, scanned letters, free text, email bodies |

- "Relational" is a database design, not a data shape.
- **Relational vocabulary:** **schema** (blueprint: tables, fields, types, constraints, relationships; holds no data), **table** (records about one kind of thing), **row/record** (one entry), **field/column** (one attribute for every record).
- **Primary key:** uniquely identifies each record in its own table. Unique, always present, never changes; a system-assigned ID beats personal details.
- **Foreign key:** a field holding another table's primary key, linking them. MemberID is the primary key in Members and a foreign key in Bookings, where many rows share one value.

| Constraint                          | Prevents                                                                                                        |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Primary key                         | Duplicate or missing identifiers                                                                                |
| Unique                              | Two rows with the same value (duplicate email)                                                                  |
| Required (NOT NULL)                 | An empty field on save                                                                                          |
| Foreign key (referential integrity) | Rows pointing at missing records; by default, deleting a parent that still has children (unless set to cascade) |

- A spreadsheet can limit cell input but does **not** enforce referential integrity.
- **Non-relational (NoSQL):**

|               | Key/value                                          | Document                                                 |
| ------------- | -------------------------------------------------- | -------------------------------------------------------- |
| Stores        | A value under a unique key; contents opaque        | Self-contained documents (often JSON), fields can differ |
| Finds data by | The key only, very fast                            | Any field inside the documents                           |
| Fits          | Cart contents by cart ID, caches, feature switches | Inspection reports, recipes with varying details         |

- **Decide by lookup:** only ever by one ID → key/value. Varying shape **and** searching inside → document. Same required fields and enforced links → relational.

**Backups**

|          | File backup              | System backup (system image)                                              |
| -------- | ------------------------ | ------------------------------------------------------------------------- |
| Copies   | Chosen files and folders | Whole drive: OS, apps, settings, files                                    |
| Restores | Individual files         | The entire computer to its earlier state                                  |
| Size     | Smaller, faster          | Larger, slower                                                            |
| Fits     | Work and personal files  | Running again after a drive failure or corrupted OS, without reinstalling |

- **Restoring data is the point.** Test restores on a schedule. A "success" job report only proves the copy ran.

| Location            | Strength                                          | Limit                                                          |
| ------------------- | ------------------------------------------------- | -------------------------------------------------------------- |
| Flash drive         | Cheap, small, portable                            | Limited capacity, easily lost                                  |
| External hard drive | Large, fast restores, no internet                 | Lost with the building; exposed to ransomware while plugged in |
| SD card             | Tiny; cameras, some phones                        | Small capacity, easily lost                                    |
| Cloud storage       | Off-site automatically, anywhere, often versioned | Needs internet, ongoing cost, slower large restores            |

- Keep at least one copy **off-site**. Keep one out of ransomware's reach: **rotated, unplugged drives** (someone must swap them) or **versioned cloud storage** (automatic).
- **Combine the two choices:** the type decides what comes back; the location decides which disasters it survives.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Data and Database Fundamentals — Value of Data, Database Structures and Backups](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-data-database-fundamentals-backups/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

[← Back to the study guide](../README.md)
