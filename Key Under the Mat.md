# 🎄 Day 2: Key Under the Mat

> **Storyline:** McSkidy and Elf Robin audit the elves' accounts across Wareville to eliminate weak passwords, password reuse, and missing multi-factor authentication (MFA) before the GET Bandits can break in.

**Room Link:** [Day 2: Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12)

---

## 🎯 Objectives
* Understand how attackers prioritize password-cracking techniques (dictionary attacks, rule-based mutations, and brute force).
* Identify how open-source intelligence (OSINT) from social media fuels targeted password guessing.
* Mitigate credential stuffing attacks using unique passwords, a **password manager**, and **Multi-Factor Authentication (MFA)**.

---

## 🔍 Investigation & Challenge Walkthrough

### 1. The Break-In (Attacker's Checklist)
Analyzed how automated cracking tools systematically test credentials from fastest/most likely to slowest:
1. **Common / Famous Passwords** (`123456`, `password`)
2. **Dictionary Words**
3. **Word + Year / Number Combinations** (`Sunset2019`, `Tiger2024`)
4. **Symbol Substitutions / Leetspeak** (`P@ssw0rd!`)
5. **Pure Brute Force** (only effective against short strings like `kX9!q`)

* **Key Takeaway:** Length beats complexity—long multi-word passphrases and long randomly generated strings survive automated cracking far better than short passwords with symbols.

### 2. The Stalker's Notebook (OSINT & Targeted Guessing)
Demonstrated how attackers build custom wordlists from public social media posts:

| Target Elf | Public Profile Clues | Cracked Password |
| :--- | :--- | :--- |
| **Elf Jake** | Mustang named *Bessie* + graduated in *2015* | `Bessie2015` |
| **Elf Priya** | Cat named *Milo* + favorite year *2019* | `Milo2019` |
| **Elf Tom** | Profile display name *Tom* + championship year *2011* | `Tom2011` |

### 3. The Spare Key (Credential Stuffing & MFA)
Tested a leaked password from **PizzaGo** against Elf Sam's other services:
* **Without Defenses:** **2 of 4 accounts** (**MailBox** and **Snapgram**) were immediately compromised due to password reuse. **CloudDrive** blocked the login attempt thanks to an active **MFA** prompt.
* **Remediation:** Configured a **master password** in a password manager, generated unique random passwords for every service, and re-ran the credential stuffing simulation—reducing compromised accounts to **0 of 4**.

---

## 🚩 Flags & Answers
* **Password manager single key:** `master password`
* **Challenge 2 Flag:** `THM{Y0ur_P0st5_4r3_Clu35}`
* **Challenge 3 Flag:** `THM{MFA_St0ps_Br34ch3s}`

---

## 💡 Key Takeaways
* **Stop Password Reuse:** One data breach on a low-security site exposes every other account sharing that password.
* **Use a Password Manager:** Protects unique, high-entropy passwords behind a single strong **master password**.
* **Enable MFA Everywhere:** Acts as a critical second layer of defense even when credentials are leaked.
