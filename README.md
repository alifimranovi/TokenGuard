# 🛡️ TokenGuard

**TokenGuard** is a lightweight desktop utility to detect exposed Discord tokens and automatically revoke leaked credentials before they can be abused.

> **📦 Release Archive Password:** **`1`**

---

## 📥 Download & Release Setup (`.zip`)

1. **Download:** Grab `TokenGuard.zip` from the official release link:
   - **Download Link:** `[Download TokenGuard.zip](https://your-download-link-here)`
2. **Extract:** Right-click `TokenGuard.zip` and extract it to a clean folder (for example, `C:\Tools\TokenGuard\`).
3. **Enter Password:** When prompted during extraction, enter:
   ```text
   1
   ```
4. **Launch:** Open the extracted folder and run the **TokenGuard** executable.

---

## 🔐 How It Works & Token Security

* **Can a Discord token be stolen?** Yes—anyone with a valid token can access the associated bot or account within its permissions. Common exposure points include logs, screenshots, `.env` or config files, public repositories, and untrusted scripts.
* **Leak Check:** Scans selected folders, logs, and configuration files to identify exposed Discord tokens.
* **Auto-Revoke:** Automatically triggers revocation when a leaked token is detected so exposed credentials stop working immediately. *(Always regenerate your token in the Discord Developer Portal or update your password and active sessions after any leak.)*

---

## 🛡️ Antivirus & Build Status

* **Why temporarily turning off antivirus carries risk:** Pausing real-time protection leaves your system exposed to threats that can target **leaked tokens**, **session data**, **BitLocker recovery keys**, and personal files while protection is off.
* **Recommended workflow:** Only pause antivirus briefly if your scanner flags a trusted build by mistake, verify the source and file first, and **turn real-time protection back on** right away after setup or scanning.
* **Build Status:** **`[Obfuscated / Non-Obfuscated — update to match your build]`**

---

## ⚙️ Usage & Verification

1. *(Optional)* Pause antivirus temporarily if it blocks the release, then extract `TokenGuard.zip` using password **`1`**.
2. Open **TokenGuard** and choose the folders, logs, or config files you want to scan.
3. Run the scan to detect exposed tokens and auto-revoke any leaks.
4. Re-enable your antivirus, replace any revoked token with a fresh one, and restart your app or bot.

**How to verify it worked:**
* The scan finishes with **0 exposed tokens** remaining in your checked paths.
* Any old or leaked token fails authentication (`401 Unauthorized` or invalid token error) when tested.

---

## 👥 Credits

* **Developer:** `avsft (charlie)`
* **Testers:** `[pixu](https://youtube.com/@your-link-here)`, `shimul`, and community testers

---

## 💬 Support

Need help or found a bug? Post in **#support** on our Discord server.