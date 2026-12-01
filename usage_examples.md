# 📖 Detailed Usage Examples

Comprehensive scenarios showing how to execute audits, configure authorized presence, run command-line filters, modify templates, and automate execution via shell tools.

```mermaid
flowchart TD
    Start("[🚀 Start Scan]") --> CheckProfile{📂 profile exists?}
    CheckProfile -- No --> Wizard[🧙 Run Setup Wizard]
    Wizard --> SaveProfile[💾 Save identity.toml]
    CheckProfile -- Yes --> LoadProfile[📖 Load identity.toml]
    SaveProfile --> Choice{🔍 Know usernames?}
    LoadProfile --> Choice
    
    Choice -- Yes --> Scan[🔎 Sweep Platforms]
    Choice -- No (Forgot) --> Guess[🧠 Guess Permutations -g]
    Choice -- No (Clueless) --> Dork[🛰️ Generate Google Dorks --dork]
    
    Guess --> Scan
    Dork --> ClickLink[🌐 Click Search Links]
    ClickLink --> FindURL[📋 Copy Profile URL]
    FindURL --> RegisterURL[📌 Add URL --add-usernames]
    RegisterURL --> Scan
    
    Scan --> Result{⚠️ Exposures found?}
    Result -- Yes --> Draft[⚖️ Draft Erasure Requests]
    Result -- No --> Clean[🎉 Status: Clean]
    Draft --> SaveDb[🗄️ Save to footprint.db]
    Clean --> SaveDb
    SaveDb --> End("[🏁 Finished]")
```

---

## 🟢 Simple Scenarios (Novice)

### 🕵️ Walkthrough: Finding Your Account When You Have No Clue (New User Guide)
If you are new to privacy sweeps and have absolutely no idea what accounts you registered in the past or what usernames you used, follow this step-by-step discovery path.

```mermaid
flowchart LR
    A[🧙 1. Init Profile] --> B[🧠 2. Run Guessing Sweep]
    B --> C[🛰️ 3. Google Dorking]
    C --> D[📌 4. Register Profile URL]
```

#### Step 1: Initialize Your Profile File
First, run the tool to start the setup wizard. Input your first name, last name, and email address. When prompted for **Online Usernames**, simply press `Enter` to skip it since you do not know them:
```bash
$ ./target/release/footprint
```

#### Step 2: Run a Name/Email-Based Guessing Sweep
Instruct Footprint to dynamically generate and scan common handle permutations based on your real name and email prefix across specific target platforms (e.g. Facebook and Meta):
```bash
$ ./target/release/footprint -g -p facebook,meta
```
*Footprint will search for combinations like `rickwalker`, `rwalker`, `walker_rick`, and `ichglauben`.*

#### Step 3: Generate Clickable Google Dork Links
If your username is completely custom and cannot be guessed automatically, generate search engine dorking links:
```bash
$ ./target/release/footprint --dork
```
Click the generated link in your terminal. Google will search for public indexes of your name or email on Facebook/Meta.

#### Step 4: Add the Profile URL Directly
Once you land on your profile in your browser, copy the URL and pass it directly to Footprint. It will auto-extract the username, verify it is live (sending a `200 OK` ping), and register it permanently to your configuration:
```bash
$ ./target/release/footprint --add-usernames https://www.facebook.com/rick.walker.848042 -p facebook
```

---

### Example 1: First-Time Profile Creation & Setup Wizard
Run the executable in a clean folder to start the interactive setup wizard:
```text
$ ./target/release/footprint
=======================================================
    Welcome to Footprint - Privacy Exposure Audit      
=======================================================
No 'identity.toml' profile found.
Let's create your local privacy profile file now.
Please enter your details below. Press Enter to keep defaults.

First Name [Jane]: John
Last Name [Doe]: Smith
Email Address [jane.doe@example.com]: john.smith@protonmail.com
Phone Number (press Enter to skip) []: +15550199
Online Usernames (comma-separated, press Enter to skip) []: jsmith88,john_s
Authorized Platforms where presence is OK (comma-separated, press Enter to skip) []: GitHub

[+] Created local configuration file at 'identity.toml' successfully!
```

> [!NOTE]
> Setting the "Authorized Platforms" tells Footprint which platforms you intentionally use. Footprint will not flag these platforms as unauthorized exposures.

### Example 2: Running a Standard Exposure Scan
Expose alerts and generate remediation request letters for any detected exposures:
```text
$ ./target/release/footprint
Loaded identity profile for John Smith.
[*] Active Network Link: wlp0s20f3 (Local IP: 192.168.1.57, Gateway: 192.168.1.1, Subnet: 192.168.1.0/24)

Scanning exposures...

[+] Authorized presence on source: GitHub
    Details: PII exposure detected. Usernames matched online profile(s): https://github.com/jsmith88
    
[!] EXPOSURE DETECTED on source: GitLab
    Details: PII exposure detected. Usernames matched online profile(s): https://gitlab.com/jsmith88
    --- Generated GDPR Remediation Draft ---
    | SUBJECT: Article 17 Erasure Request - John Smith
    | 
    | Dear Privacy Officer at GitLab,
    | 
    | Under Article 17 of the GDPR (Right to Erasure), I request that you delete all personal data associated with John Smith and my registered email address (john.smith@protonmail.com).
    | 
    | Please confirm execution of this request within 30 days.
    | 
    | Sincerely,
    | John Smith
    ----------------------------------------

[+] Clean: Pinterest
Audit complete. 1 exposures found. Remediation drafts generated above.
```

---

## 🟡 Intermediate Scenarios (Practitioner)

### Example 3: Modifying Details Interactively
Reconfigure details using the `-r` or `--reconfigure` flag. Hitting `Enter` keeps the current value:
```text
$ ./target/release/footprint --reconfigure
=======================================================
    Welcome to Footprint - Privacy Exposure Audit      
=======================================================
Reconfiguring your profile at 'identity.toml'.
Please enter your details below. Press Enter to keep defaults.

First Name [John]: 
Last Name [Smith]: 
Email Address [john.smith@protonmail.com]: john.smith.new@outlook.com
Phone Number (press Enter to skip) [+15550199]: 
Online Usernames (comma-separated, press Enter to skip) [jsmith88,john_s]: 
Authorized Platforms where presence is OK (comma-separated, press Enter to skip) [GitHub]: GitHub,GitLab

[+] Created local configuration file at 'identity.toml' successfully!
```

### Example 4: Auditing Specific Platforms (Filtering)
If you only want to audit specific platforms from the command line, use the `-p` or `--platforms` flags:
```bash
# Scan ONLY GitHub and GitLab
./target/release/footprint -p github,gitlab

# Exclude Pinterest from the sweep
./target/release/footprint --exclude pinterest
```

### Example 4b: Username Guessing / OSINT Candidate Sweeps
If you do not remember your exact online handles, you can instruct Footprint to automatically generate and scan common username permutations based on your first name, last name, and email prefix.

#### Custom Guess Seeds:
```bash
# Provide custom partial handle seeds to guess combinations for (e.g. rick, walker)
./target/release/footprint -g rick,walker

# Combine with filters to scan only specific platforms
./target/release/footprint --guess-usernames rick,walker --platforms facebook,pinterest
```

#### Numerical Suffix Range Sweeps:
If you know your handle but forgot the numerical suffix (e.g. `rick.walker.XXXXXX`), you can specify a dynamic range `[min-max]`. Footprint will automatically expand the range and scan each candidate:
```bash
# Sweeps and audits rick.walker.848040 through rick.walker.848050 on Facebook
./target/release/footprint -g rick.walker.[848040-848050] -p facebook
```

### Example 4c: Direct Profile Updates (No Wizard)
To quickly add new handles or authorized platforms to your profile config without running through the interactive setup wizard, use the direct update flags. The profile is saved instantly and then audited:
```bash
# Append new usernames to your profile and immediately run the sweep
./target/release/footprint --add-usernames rick_w99,rwalker_new -p facebook

# Append new authorized platforms to your profile
./target/release/footprint --add-allowed twitter,instagram
```

#### Profile URL Auto-Resolving:
If you copy a full profile URL from a web search or browser, you can pass the URL directly to `--add-usernames` or `-g`. Footprint will automatically identify the platform, extract the username, send a request to verify the URL responds with `200 OK`, and register it:
```bash
# Automatically extracts 'rick.walker.848042', verifies the URL is live, and registers it to identity.toml
./target/release/footprint --add-usernames https://www.facebook.com/rick.walker.848042 -p facebook
```

### Example 5: Handling Allowed Platforms directly in TOML
You can manually customize [/identity.toml](file:///home/emhcet/private/projects/desktop/rust/footprint/identity.toml) using any text editor:
```toml
first_name = "John"
last_name = "Smith"
email = "john.smith@protonmail.com"
usernames = ["jsmith88"]
allowed_platforms = ["GitHub", "GitLab"]
```
When Footprint runs, any presence discovered on **GitHub** or **GitLab** will be reported as authorized, suppressing remediation draft generation and avoiding telemetry warnings.

---

## 🔴 Advanced Scenarios (Power User)

### Example 6: Shell Redirection & Pipeline Extraction
Extract exposed endpoints or write drafts directly to text files:
```bash
# Save only the remediation drafts to a file
./target/release/footprint | grep -A 10 "Remediation Draft" > generated_drafts.txt

# Extract list of exposed databases/registries
./target/release/footprint | grep "EXPOSURE DETECTED" | awk '{print $5}'
```

### Example 7: Daily Automated Exposure Audits via Cron
Schedule footprint scans to run every morning at 8:00 AM and log findings:
```bash
# Open user crontab
crontab -e

# Schedule daily scan
00 08 * * * cd /path/to/footprint && ./target/release/footprint >> /var/log/footprint_audit.log 2>&1
```

### Example 8: Non-Interactive Pipelines
Force configuration fallback in automated CI/CD pipelines by redirecting standard input:
```bash
echo -e "\n\n\n\n\n" | ./target/release/footprint
```

---

## 🏛️ Database Logging & Compliance (Enterprise)

### Example 9: Exporting Audit History & Logs
All scanner runs are automatically persisted to the local SQLite file `footprint.db` mapping your profiles, usernames, and histories. You can query the database and export these historical records directly without running a new scan. The `-e` / `--export` flag supports two styles:

#### Style A: Convenient (Auto-Detect Format)
Passing only a file path with a supported extension (`.csv`, `.json`, or `.jsonl`) will automatically infer the format:
```bash
# Export historical results to a CSV file
./target/release/footprint --export audit_history.csv

# Export historical results to formatted JSON arrays
./target/release/footprint --export audit_history.json
```

#### Style B: Explicit (Define Format & File)
If your output file path does not end in standard extensions, or if you prefer specifying it explicitly, pass both the format type and the output file path:
```bash
# Export historical results explicitly to a CSV file
./target/release/footprint --export csv audit_history.csv

# Export historical results explicitly to JSON Lines stream
./target/release/footprint --export jsonl audit_history.jsonl
```

### Example 10: Drafting Non-Compliance Warnings (Second Notices)
If a data broker or registry re-lists your PII after you previously requested deletion, you can generate a formal **Notice of Non-Compliance** (Second Notice) under GDPR or CCPA citing their legal violation. 
The decoupled `footprint-legal` crate handles this compilation programmatically or via integration, generating a structured legal cease-and-desist letter or filing complaint:
*   **Second Notice:** Formally warns the platform's Privacy Officer of statutory violations and demands deletion within 7 days.
*   **DPA Complaint (GDPR):** Drafts a structured complaint statement ready to submit to regulatory bodies (like the UK Information Commissioner's Office - ICO).
*   **CPPA Complaint (CCPA):** Drafts a violation report ready to submit to the California Privacy Protection Agency (CPPA) for enforcement fines.
