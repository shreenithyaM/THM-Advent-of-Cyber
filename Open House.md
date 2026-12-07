# 🎄 Day 5: Open House

**Storyline:** Every personalized phishing email begins with public details left out in the open. Investigating the Wareville Gazette website like an attacker, we uncover exposed staff directories, an unlinked `/archive/` folder via `robots.txt`, and hidden document metadata that reveal how attackers gather intel for spear-phishing.

**Room Link:** [Day 5: Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)

---

### 🎯 Objectives
- Understand Open Source Intelligence (OSINT) and why attackers start with passive reconnaissance.
- Discover unlinked web directories using `robots.txt`.
- Extract hidden author metadata from downloadable files using `exiftool`.
- Pivot from a discovered username to identify a specific target for spear-phishing.

---

### 🔍 McSkidy's OSINT Investigation Checklist

| Step | Action / Tool | What to Look For |
| :--- | :--- | :--- |
| **1. Map Public Info** | Browse the **Our Team** page | Collect staff names, roles, and email patterns (e.g., `firstname.lastname@gazette.thm`). |
| **2. Check `robots.txt`** | Visit `/robots.txt` in the browser | Read `Disallow:` directives to spot hidden or unlinked directories like `/archive/`. |
| **3. Inspect Metadata** | `exiftool WarevilleGazetteAnnualReport2025.pdf` | Check fields like `Author` or `Creator` for internal usernames left inside public files. |
| **4. Pivot & Correlate** | Cross-reference username with staff bio | Match the discovered handle (`jfrostwood`) back to a real person (`Jamie Frostwood`) and their personal details. |

---

### 🧠 Key Concepts Covered
- **Open Source Intelligence (OSINT):** Collecting and analyzing publicly accessible information—such as websites, directories, and public documents—without touching internal systems.
- **`robots.txt` Exposure:** A publicly readable file meant to guide search engine crawlers, not enforce access control; listing sensitive paths there often points attackers straight to unlinked pages.
- **File Metadata Leakage:** Office documents and PDFs frequently store creator usernames, software versions, and file paths that leak internal naming conventions.

---

### 🚩 Flags & Answers
- **File that tells search engines which pages to skip:** `robots.txt`
- **Username stored in the report's metadata (`Author` field):** `jfrostwood`
- **Member of Gazette staff that username belongs to:** `Jamie Frostwood`

---

### 💡 Key Takeaway
OSINT exposure cannot be fixed with a software patch. Organizations must audit public web pages, avoid relying on `robots.txt` to hide sensitive directories, and strip metadata from documents before publishing them online.
