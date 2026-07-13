# 🚀 Getting Started

Quick guide to configuring and running your local `footprint` audit.

---

## 📦 1. Compiling the Executable
Generate the optimized release executable `./footprint` in your working directory using the native compiler toolchain.

---

## ⚡ 2. First-Time Setup Wizard
If no local profile file is present in the current working directory, running the application launches an interactive wizard:
```bash
./footprint
```
You will be prompted for:
1.  **First Name** (e.g. `Jane`)
2.  **Last Name** (e.g. `Doe`)
3.  **Email Address** (e.g. `jane.doe@example.com`)
4.  **Phone Number** (Optional, press `Enter` to skip)
5.  **Online Usernames** (Comma-separated, e.g. `janedoe,jane_d`)
6.  **Authorized Platforms** (Optional, platforms where your presence is expected, e.g. `GitHub`)

Once completed, a pretty-printed TOML config is generated automatically.

*Note: Headless TTY detection checks if stdin is a terminal. In automated/CI scripts, it bypasses prompt loops and populates default placeholder profiles.*

---

## ⚙️ 3. Reconfiguring / Updating Your Details
To update your profile handles or email without editing configuration files manually, run the wizard in reconfigure mode:
```bash
./footprint --reconfigure
```
*   Your current profile settings will be loaded as defaults in the prompts.
*   Simply press `Enter` to keep existing settings, or type a new value to update that specific field.

Alternatively, you can **directly append details** without entering the wizard by using the direct update flags:
```bash
# Add handles to identity.toml directly and immediately run the audit
./footprint --add-usernames handle1,handle2

# Add allowed platforms to identity.toml directly
./footprint --add-allowed twitter,instagram
```

*Note: You can also pass full profile URLs (e.g. `https://github.com/rickw`) to `--add-usernames` or `--guess-usernames`. Footprint will automatically extract the username, verify the URL is active, and register/use it.*

---

## 👥 4. Multi-Target Audits (Auditing Someone Else)
To scan another target (like a family member or a client) without changing your main profile, pass the custom profile filename as an argument:
```bash
./footprint someone_else.toml
```
If the file does not exist, the interactive wizard initializes a profile specifically for that filename.

---

## 🔍 5. Smarter Audits (Username Guessing)
If you don't remember your exact handles or only have a partial name, you can run Footprint with the `-g` / `--guess-usernames` flag:
```bash
# Run permutations using your name and email prefix as seeds
./footprint --guess-usernames

# Run permutations with custom command line seed guesses (e.g. rick, walker)
./footprint --guess-usernames rick,walker

# Run numerical suffix range sweeps (e.g. searching for rick.walker.848000 through rick.walker.848100)
./footprint --guess-usernames rick.walker.[848000-848100] -p facebook
```
This dynamically generates and sweeps common permutations of your name, email prefix, and custom seeds across the web (e.g. `rickwalker`, `rwalker`, `ichglauben`), supporting bracketed range expressions (`[min-max]`) to sweep numerical handles you might have forgotten.
