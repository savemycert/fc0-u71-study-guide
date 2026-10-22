# Domain 4: Software Development Concepts (13%)

The building blocks of programming, at recognition level: language categories, data types, the pieces a program is made from, and how logic is planned and traced. You will not write real code. You will pick a concept from a short description and trace a few lines of pseudocode with IF, AND/OR/NOT, FOR or WHILE.

## 4.1 Software Development Concepts

**Programming language categories**

- A processor runs only **machine code**. Code is translated ahead of time (compiled), while running (interpreted), or not at all because it is not a program (markup).

| Category    | What it does                                            | Examples                             |
| ----------- | ------------------------------------------------------- | ------------------------------------ |
| Compiled    | Whole program translated to machine code before running | C, C++, Go, Rust                     |
| Interpreted | Translated and run statement by statement at run time   | Python, JavaScript, Ruby             |
| Scripting   | Short programs that automate tasks; usually interpreted | PowerShell, Bash, Python, JavaScript |
| Markup      | Tags that label document or data structure; no logic    | HTML, XML                            |
| Query       | Retrieve and change data in a database                  | SQL (and dialects like Transact-SQL) |
| Assembly    | Mnemonics mapping almost 1:1 to machine instructions    | x86, ARM assembly                    |

- Categories overlap (Python is interpreted and a scripting language). Answer from the property the scenario stresses.

|                    | Compiled                                       | Interpreted                                      |
| ------------------ | ---------------------------------------------- | ------------------------------------------------ |
| Translation        | Once, before running                           | Every run, statement by statement                |
| Run speed          | Usually faster                                 | Usually slower                                   |
| User needs         | Nothing extra; the executable runs alone       | The interpreter installed                        |
| Portability        | Built for one processor/OS; rebuild for others | Same source runs wherever the interpreter exists |
| Making a change    | Edit, recompile, run                           | Edit and run again                               |
| When errors appear | Many at compile time                           | Only when the faulty line runs                   |

- Tech+ tests the classic model; real implementations blur it (Python bytecode, JavaScript engines compiling hot code).
- **Scripting:** bulk user creation, scheduled backups, clearing old logs. PowerShell for Windows admin, Bash for Linux/Unix.
- **Markup:** HTML = predefined tags browsers understand (`<h1>`, `<p>`, `<a>`). XML = author-defined tags (`<isbn>`) to describe data. **HTML is not a programming language.**
- **Query:** `SELECT title FROM books WHERE year > 2020` returns matching rows. A script can send a query, but the query is in a query language.
- **Assembly:** `MOV`, `ADD`; tied to one processor family; an **assembler** converts it. Precise and fast but slow to write; used for small hardware-specific parts (boot code, interrupt handlers). Most firmware is written in a higher-level language such as C.
- **Trap:** assembly is readable mnemonics; machine code is the binary the CPU runs.

**Data types**

| Type    | Holds                               | Examples              |
| ------- | ----------------------------------- | --------------------- |
| Char    | Exactly one character               | `'K'`, `'3'`, `'#'`   |
| String  | Text of any length                  | `"Flat 4B, Elm Road"` |
| Integer | Whole numbers, positive or negative | `42`, `-3`, `0`       |
| Float   | Numbers with a fractional part      | `36.6`, `2.75`        |
| Boolean | `true` or `false` only              | Door sensor open?     |

- "Numbers" is the umbrella for integer and float.
- **Integer** for counts (seats, pages, goals). **Float** when the fraction matters (temperature, distance, exchange rate); an integer would drop the .75 of 2.75.
- **Boolean** for two-state values and for the **result of a comparison**: `temperature > 30` is a Boolean even though temperature is a number.
- **Char** for a value that is always one character (size code S/M/L, middle initial). **String** for addresses and names.
- The best type is the one that allows **only valid values**.
- **Concatenation trap:** `12 + 5` = 17, but `"12" + "5"` = `"125"`. Form input and file data arrive as strings; unconverted, "adding" joins the digits.

**Programming concepts**

| Need                                            | Concept    |
| ----------------------------------------------- | ---------- |
| The name used to refer to something in code     | Identifier |
| A value that changes as the program runs        | Variable   |
| A value that must not change during the run     | Constant   |
| Many related values under one name, by position | Array      |
| A reusable named block of code                  | Function   |

- Good identifiers describe what they name (`totalPrice`, `calculateTax`).
- A constant catches an accidental change as an error; a variable would allow it.
- **Arrays are zero-based in most languages:** in `days` = Mon…Fri, `days[0]` = Mon, `days[4]` = Fri. The last index is one less than the count. `days[5]` is out of range.
- **Functions:** values passed in are **parameters** (the values supplied at the call are **arguments**); the value sent back is the **return value**. Write once, call anywhere; a fix fixes every caller.
- Functions hold code; variables, constants and arrays hold data.

**Objects**

| Term                 | Meaning                    | Bank account example      |
| -------------------- | -------------------------- | ------------------------- |
| Class                | Template                   | `BankAccount`             |
| Object               | One instance of the class  | `savings`, `checking`     |
| Property / attribute | Data describing the object | owner, balance            |
| Method               | Action the object performs | `deposit()`, `withdraw()` |

- **Test:** describes it → property/attribute. It does it → method.
- Object-oriented methods organise code: data and behaviour together (encapsulation), new classes extending old ones (inheritance).

**Organizational techniques**

- **Pseudocode:** plain English-like logic; follows no language's rules; cannot run.
- **Flowchart:** the same logic with shapes and arrows.
- **Comments:** notes **inside** the code, ignored at run time (`//`, `#`).
- **Documentation:** written material **outside** the code (manuals, setup guides, API references, release notes).

| Shape             | Meaning           |
| ----------------- | ----------------- |
| Oval (terminator) | Start or end      |
| Rectangle         | Process step      |
| Parallelogram     | Input or output   |
| Diamond           | Yes/no decision   |
| Arrow             | Direction of flow |

**Logic: sequence, branching, looping**

- **Sequence:** statements run in order, each once.
- **Branching:** `IF … THEN … ELSE`. In an `IF / ELSE IF / ELSE` chain the **first** true condition runs and the rest are skipped; `ELSE` runs only if none was true.
- **Operators:** AND (both true), OR (at least one), NOT (reverses). Comparisons (`>`, `<`, `>=`, `<=`, `=`, `!=` or `<>`) each produce a Boolean.
- **Looping:** a FOR loop runs a known number of times (`FOR i = 1 TO 3` → 1, 2, 3). A WHILE loop checks **before** each pass and stops at the first false check. A condition that never turns false is an infinite loop.
- **Tracing:** write each variable after every pass. After a WHILE loop, the variable holds the **first value that failed** the test (n doubling from 2 while `n < 30` ends at 32).
- `MOD` gives the remainder; `i MOD 2 = 0` means i is even.
- **Common tracing mistakes:** ignoring an IF inside the loop, stopping one pass early, overwriting a total instead of adding to it.

📖 Full lesson: [CompTIA Tech+ (FC0-U71): Software Development Concepts — Languages, Data Types and Program Logic](https://www.savemycert.com/revision/comptia-tech-plus/comptia-tech-plus-software-development-concepts/?utm_source=github&utm_medium=readme&utm_campaign=fc0-u71-study-guide)

[← Back to the study guide](../README.md)
