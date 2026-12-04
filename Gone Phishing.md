# 🎄 Day 3: Gone Phishing

> **Storyline:** Everyone in Wareville received the same suspicious holiday email—except McSkidy. By analyzing sender domains, destination URLs, and psychological triggers, we uncover how the GET Bandits tricked the elves and how to spot phishing before clicking.

**Room Link:** [Day 3: Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet)


---

## 🎯 Objectives
* Understand how **social engineering** exploits human trust rather than technical software flaws.
* Recognize common psychological persuasion triggers such as **urgency**, authority, and curiosity.
* Apply McSkidy's **3-Step Phishing Checklist** to classify real vs. malicious emails in the Wareville Inbox simulator.

---

## 🔍 McSkidy's 3-Step Phishing Checklist

| Step | Action | What to Look For |
| :--- | :--- | :--- |
| **1. Verify the Source** | Expand the sender's display name to reveal the actual email address. | Typosquatting / lookalike domains (e.g., `warevillle.tm` with three `l`s instead of `wareville.tm`) or free public webmail domains pretending to be official services. |
| **2. Verify the Destination** | Hover over buttons and hyperlinks without clicking to preview the target URL. | Mismatched domains, suspicious subdomains, or redirects leading away from the legitimate organization. |
| **3. Verify the Request** | Pause when asked for credentials, money, or immediate action. | Confirm unusual requests via a **second trusted channel** (phone call or direct chat) rather than replying to the email thread. |

---

## 🧠 Key Concepts Covered
* **Social Engineering:** Manipulating people into divulging sensitive information or performing unsafe actions.
* **Urgency:** Artificial deadlines (*"Act within 2 hours or lose access"*) designed to rush victims into skipping verification checks.
* **Human Layer:** Phishing targets **humans** rather than machines—bypassing firewalls and antivirus tools by convincing the user to hand over access voluntarily.

---

## 🚩 Flags & Answers
* **General category of attack:** `social engineering`
* **Persuasion lever created by time pressure:** `urgency`
* **Phishing targets ______ rather than machines:** `humans`
* **Wareville Inbox Simulator Flag:** `THM{REDACTED}`

---

## 💡 Key Takeaways
* **Never trust display names alone:** Always inspect the full email address after the `@` symbol.
* **Hover before you click:** Anchor text on a button can say anything; the URL preview reveals where it actually goes.
* **Break the urgency loop:** When an email demands immediate action, slow down and verify out-of-band.
