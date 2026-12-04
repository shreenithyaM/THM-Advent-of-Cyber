# 🎄 Day 1: Who's Home?

> **Storyline:** McSkidy isn't alone in Wareville. By auditing local user accounts and Windows Event Logs, she needs to identify and lock out an unauthorized intruder.

**Room Link:** [Day 1: Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)


---

## 🎯 Objectives
* Inspect local user accounts and privileged groups using **Local Users and Groups** (`lusrmgr.msc`).
* Audit account creation and authentication events in **Windows Event Viewer**.
* Cross-reference system activity with internal communications to verify user alibis.
* Remediate unauthorized access by disabling the rogue account.

---

## 🔍 Investigation Walkthrough

### 1. Auditing Privileged Groups
Opened **Local Users and Groups** (`lusrmgr.msc`) and navigated to **Groups → Administrators** to check which accounts held elevated privileges on the Wareville Workstation:
* `Administrator` (Built-in)
* `McSkidy_Admin`
* `vihari`
* `betti_user` *(Suspicious)*

### 2. Analyzing Windows Security Logs
Opened **Event Viewer** (`eventvwr.msc`) → **Windows Logs → Security** and filtered for key authentication and account management events:

| Event ID | Description | Key Findings |
| :--- | :--- | :--- |
| **4720** | A user account was created | `betti_user` was created on **Nov 29 at 23:47** by the built-in `Administrator` account (normally disabled/inactive). |
| **4624** | An account was successfully logged on | `betti_user` authenticated remotely (**Logon Type 10** - RemoteInteractive) at **03:12 AM** while Wareville was closed. |

### 3. Verifying Alibis
Reviewed the local **Mail** client and **Notice Board** to rule out legitimate administrative activity:
* **`vihari`:** Confirmed as the IT Lead (Employee of the Month) scheduled for remote holiday monitoring—cleared.
* **`betti_user`:** No record of authorization or valid business reason for remote late-night access—confirmed rogue account.

---

## 🛡️ Remediation
1. Navigated to **Local Users and Groups → Users**.
2. Opened properties for **`betti_user`**.
3. Checked **Account is disabled** and clicked **Apply** to immediately revoke access.

---

## 🚩 Flag
```text
THM{REDACTED}
```

---

## 💡 Key Takeaways
* **Least Privilege:** Regularly audit the local `Administrators` group for unauthorized additions.
* **Event Monitoring:** Monitor **Event ID 4720** (account creation) and **Event ID 4624** (specifically **Logon Type 10** for RDP/remote sessions) to spot persistence and lateral movement early.
* **Built-in Accounts:** Activity originating from the default `Administrator` account is a high-confidence indicator of compromise when standard admin accounts are used for daily operations.
