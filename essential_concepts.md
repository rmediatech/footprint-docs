# Footprint: Essential Concepts & User Guide

Welcome to **Footprint**! This guide details fundamental privacy concepts, digital exposure risks, and step-by-step usage workflows for operators.

---

## 🧐 1. Core Concepts: What is a "Digital Footprint"?

Whenever you sign up for a service, download an app, or fill out a form online, you leave a trail of **PII (Personally Identifiable Information)**, such as your:
* Name
* Email Address
* Phone Number
* Usernames

**Data Brokers** and search platforms crawl the internet, gather these pieces of information, and package them together into a "profile" about you. Bad actors can buy or find this data to target you for phishing emails, spam calls, or identity fraud.

**Footprint** is a tool that runs locally on your computer to:
1. **Find** where your usernames or emails are active on the public web.
2. **Draft** formal legal letters (like GDPR Erasure Requests) to demand that these platforms delete your data.

---

## 🛠️ 2. How Footprint Works under the Hood

Unlike other tools that send your personal information to a server in the cloud, Footprint is **local-first**. This means your profile details are stored *only* on your machine in a file called `identity.toml`.

```text
[ How Footprint Protects You ]
1. Setup -> You enter your Name, Email, and Usernames.
2. Store -> Stored locally on your machine in `identity.toml`.
3. Scan  -> Footprint queries websites (like GitHub or Pinterest) directly from your computer.
4. Draft -> Footprint writes a customized legal letter demanding erasure.
```

---

## 🚀 3. Step-by-Step Usage Guide

### Step 1: Run the Tool
Open your terminal and run the command:
```bash
cargo run
```

### Step 2: Fill Out Your Profile (Interactive Wizard)
If it's your first time running Footprint, it will ask you a few simple questions:
```text
First Name: John
Last Name: Smith
Email Address: john.smith@protonmail.com
Phone Number (press Enter to skip): [Press Enter]
Online Usernames (comma-separated): jsmith88,john_s
Authorized Platforms where presence is OK: GitHub
```
This information is saved to `identity.toml`.

### Step 3: View Scan Results
Footprint will immediately check if those usernames exist on public sites and print the results:
* `[+] Clean`: The username was not found on that platform.
* `[+] Authorized presence`: The username was found on a platform you explicitly authorized (e.g. GitHub). No remediation draft is generated.
* `[!] EXPOSURE DETECTED`: The username was found on an unauthorized platform!

### Step 4: Reclaim Your Privacy (Remediation)
For every platform where an exposure is detected, Footprint automatically drafts a legal erasure request:
```text
--- Generated GDPR Remediation Draft ---
| SUBJECT: Article 17 Erasure Request - John Smith
| 
| Dear Privacy Officer at GitHub,
| 
| Under Article 17 of the GDPR (Right to Erasure), I request that you delete all personal data associated with John Smith and my registered email address (john.smith@protonmail.com).
```
Simply copy this text, paste it into an email, and send it to the platform's support or privacy team (e.g. `privacy@github.com`).

---

## ⚙️ 4. Managing Your Setup

* **Want to change your profile details?**
  Run:
  ```bash
  cargo run -- --reconfigure
  ```
* **Want to guess or generate username combinations automatically?**
  Run name/email based guessing:
  ```bash
  cargo run -- --guess-usernames
  ```
  Or pass custom seed guesses (e.g. `rick,walker`):
  ```bash
  cargo run -- --guess-usernames rick,walker
  ```
  Or run numerical range sweeps (e.g. `rick.walker.[848040-848050]`):
  ```bash
  cargo run -- --guess-usernames rick.walker.[848040-848050]
  ```
* **Want to quickly append new handles to your profile without the wizard?**
  Run (accepts raw usernames or full profile URLs):
  ```bash
  cargo run -- --add-usernames https://github.com/rickw,rick_w99
  ```
* **Want to audit a family member's details?**
  Run:
  ```bash
  cargo run -- family_member.toml
  ```

---

## 🛡️ 5. Why is this Secure?
Because Footprint is **open-source** and **local-first**, it does not track you, share your details, or send your data to any third-party company. It is just your local machine asserting your right to be forgotten.
