# 🎄 Day 4: /home Alone

**Storyline:** With Wareville deserted, McSkidy inventories the Wareville Data Centre and discovers a dusty, forgotten Linux test machine (`ECTO1-WEB`) running quietly in the corner. By navigating the Linux CLI, inspecting system health, and checking background services, we uncover an old keyword-matching chatbot project McSkidy left behind—and a secret flag hidden inside its script.

**Room Link:** [Day 4: /home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg)

---

### 🎯 Objectives
- Navigate the Linux filesystem and inspect files using foundational terminal commands (`pwd`, `ls`, `cd`, `cat`, `less`).
- Identify system details and assess machine health using OS, uptime, memory, and disk utilities.
- Investigate active background services with `systemctl` to spot forgotten web applications running on the network.

---

### 🔍 McSkidy's Linux Investigation Checklist

| Step | Command | Purpose / What to Look For |
| :--- | :--- | :--- |
| **1. Orient & Identify** | `pwd`, `whoami`, `hostname`, `uptime -p` | Confirm your current directory (`/home/mcskidy`), logged-in user, machine name (`ECTO1-WEB`), and how long it has been running. |
| **2. Explore Files** | `ls -la`, `cd`, `cat`, `less` | List visible and hidden files (`ls -a`), read `notes.txt` for context, and navigate to `/var/www/ecto1` to inspect `call-ecto1.sh`. |
| **3. Check System Health** | `lsb_release -a`, `free -h`, `df -h` | Identify the OS version (Ubuntu 24.04) and check human-readable RAM and disk usage (spotting a disk at 88% capacity). |
| **4. Audit Services** | `systemctl status`, `systemctl status apache2` | Check overall system state and verify if web servers like Apache are actively serving forgotten apps. |

---

### 🧠 Key Concepts Covered
- **Linux Filesystem Navigation:** Moving through directories (`cd`) and listing permissions or hidden dot-files (`ls -la`) to map out unfamiliar machines.
- **Service & Asset Enumeration:** Using `systemctl` and web directories (`/var/www/`) to audit what is actually running and exposed on a host.
- **Shadow IT / Forgotten Assets:** Unmanaged test servers left running in the background create blind spots and potential entry points for attackers.

---

### 🚩 Flags & Answers
- **Secret revealed in the script file (`call-ecto1.sh`):** `THM{REDACTED}`

---

### 💡 Key Takeaway
Organizations often focus heavily on securing primary production servers while overlooking old test environments. Maintaining a complete inventory and auditing running services via the Linux CLI ensures forgotten machines don't turn into easy targets.
