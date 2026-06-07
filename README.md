# Lab-11---TryHackMe-Phishing-Emails-in-Action

# 🎣 TryHackMe Walkthrough: Phishing Emails in Action
<img width="975" height="157" alt="image" src="https://github.com/user-attachments/assets/8cf2c3ac-5419-4d45-8f7b-68fe5a7be781" />

> **Room:** Phishing Emails in Action  
> **Platform:** TryHackMe  
> **Module:** SOC Level 1 - Phishing Analysis  
> **Difficulty:** Easy  
> **Goal:** Analyze real-world phishing email samples to identify social engineering tactics, spoofed addresses, malicious links, tracking pixels, and credential harvesting attempts.

---

## 📋 Table of Contents

- [Task 1: Introduction](#task-1-introduction)
- [Task 2: Cancel Your Order](#task-2-cancel-your-order)
- [Task 3: Your Package Cannot Be Delivered](#task-3-your-package-cannot-be-delivered)
- [Task 4: You Have a Fax](#task-4-you-have-a-fax)
- [Task 5: Your Account Is on Hold](#task-5-your-account-is-on-hold)
- [Task 6: Your Recent Purchase](#task-6-your-recent-purchase)
- [Task 7: DHL Courier Shipment](#task-7-dhl-courier-shipment)
- [Task 8: Conclusion](#task-8-conclusion)
- [IOC Summary](#ioc-summary)
- [Lessons Learned](#lessons-learned)

---

## Task 1: Introduction

### Overview
This room transitions from theory to practice by examining real phishing email samples. You will learn to identify tactics attackers use to mirror legitimate communications, including:

- Social engineering tactics
- Email header red flags
- Link manipulation and tracking pixels
- Credential harvesting and attachment manipulation

### Answer

| Question | Answer |
|----------|--------|
| I am ready to analyze phishing emails! | `No answer needed` |

---

## Task 2: Cancel Your Order

### Scenario
An email designed to mimic an official transaction receipt from PayPal.

### Phishing Techniques Used
| Technique | Description |
|-----------|-------------|
| Spoofed email address | Mimicking `service@paypal.com` |
| URL shortening | Hiding malicious destination |
| Branded HTML | Impersonating PayPal imagery |

### Red Flags Identified
| # | Red Flag | Details |
|---|----------|---------|
| 1 | Subject line | Creates urgency with fake transaction |
| 2 | From address | Display says `service@paypal.com` but actual sender is `gtbberish@sultanbogor.com` |
| 3 | To address | Unusual recipient address (not normal Yahoo domain) |

### Email Body Analysis
- Receipt for $120.00 USD gift card purchase
- Contains "Cancel the order" button (only interactive element)
- No attachments

### Key Takeaways
> The From address mismatch is the primary red flag. Always verify the actual sender domain, not just the display name.

### Answer
*No explicit answer questions for this task - observational only.*

---

## Task 3: Your Package Cannot Be Delivered

### Scenario
An email impersonating a distribution center with package tracking issues.

### Phishing Techniques Used
| Technique | Description |
|-----------|-------------|
| Spoofed email address | Mimicking "Distribution Center" |
| Pixel tracking | Invisible images to notify sender when email is opened |
| Link manipulation | Masking malicious destination with fake tracking number |

### Red Flags Identified
| # | Red Flag | Details |
|---|----------|---------|
| 1 | Subject line | Fake tracking number to create urgency |
| 2 | From address | "Distribution Center" display name but actual sender `contact@beginpro.club` |
| 3 | Hyperlink | Link matches subject line, but destination unknown |
| 4 | Images blocked | Yahoo blocked images automatically (suspected tracking pixels) |

### Hyperlink Tracking Analysis
Email contains tracking pixels that send information back to spammer's server. This is why many email providers block images by default.

### Answer

| Question | Answer (Defanged) |
|----------|-------------------|
| What root domain does the hyperlink in the above example point to? | `devret[.]xyz` |

> **Note:** "Defanging" a URL means replacing dots `[.]` and `http://` with `hxxp://` to prevent accidental clicks.

---

## Task 4: You Have a Fax

### Scenario
An email claiming a fax document is available for download, using multiple brand impersonations.

### Phishing Techniques Used
| Technique | Description |
|-----------|-------------|
| Artificial urgency | Document expires same day |
| Brand impersonation | Layering Microsoft and Adobe brands |
| Link redirection | Chain of URLs to hide final destination |
| Credential harvesting | Fake login portal to capture credentials |

### Red Flags Identified
| # | Red Flag | Details |
|---|----------|---------|
| 1 | Send date | Thursday, July 15th, 2021 |
| 2 | Expiration date | Same-day expiration creates urgency |
| 3 | "Download Document Here" button | Action required |

### Attack Chain

User clicks "Download Document Here"
↓
Redirected to fake OneDrive share page
↓
Second redirection to fake Adobe site
↓
Final trap: Credential harvesting portal


### Answer

| Question | Answer |
|----------|--------|
| The attacker deployed a fake portal to capture and exfiltrate user credentials. What is this type of attack called? | `Credential Harvesting` |

---

## Task 5: Your Account Is on Hold

### Scenario
An email impersonating Netflix billing, claiming account suspension.

### Phishing Techniques Used
| Technique | Description |
|-----------|-------------|
| Spoofed email address | Display name set to "Netflix billing" |
| Sense of urgency | Suspended account notification |
| Brand impersonation | HTML templates with Netflix logos |
| Poor grammar/typos | Misspellings of "Netflix" |
| Attachments | PDF attachment hiding malicious URL |

### Red Flags Identified
| # | Red Flag | Details |
|---|----------|---------|
| 1 | Subject | Account suspended - must act quickly |
| 2 | From address | Display name doesn't match actual domain |
| 3 | Brand impersonation | HTML designed to look like Netflix |
| 4 | Phone number | Atypical format is a red flag |
| 5 | Legitimate domain | Uses real Netflix help center URL to build false trust |

### Email Body Excerpt
> "We're having some trouble with your current billing information. Please open the PDF to update your account."

### Answer

| Question | Answer |
|----------|--------|
| What is the actual sender email address hidden behind the Netflix billing display name? | `z99@musacombi.online` |

---

## Task 6: Your Recent Purchase

### Scenario
An email masquerading as Apple Support billing notification with **completely blank email body**.

### Phishing Techniques Used
| Technique | Description |
|-----------|-------------|
| Spoofed email address | Display name "Apple Support" |
| BCC recipient | Victim not directly emailed |
| Urgency | "Action Required" and fake purchase notification |
| Poor grammar/typos | Spelling errors in email header |
| Attachments | `.dot` file (Microsoft Word Template) - unusual for a receipt |

### Red Flags Identified
| # | Red Flag | Details |
|---|----------|---------|
| 1 | Subject | Unauthorized purchase requiring immediate action |
| 2 | From address | "Apple Support" display name doesn't match actual domain (typos present) |
| 3 | BCC | Recipient was Blind Carbon Copied, not directly addressed |

### Key Takeaways
- A blank email body is highly suspicious
- BCC means you weren't the intended direct recipient
- `.dot` files are not standard for receipts

### Answer
*No explicit answer question shown in the document - observational focus on BCC and attachment techniques.*

---

## Task 7: DHL Courier Shipment

### Scenario
Email impersonating DHL Express with Excel attachment containing malicious macro.

### Phishing Techniques Used
| Technique | Description |
|-----------|-------------|
| Spoofed email address | Display name "DHL Express" |
| Brand impersonation | HTML templates with DHL logos |
| Attachments | Excel document triggering executable code |

### Red Flags Identified
| # | Red Flag | Details |
|---|----------|---------|
| 1 | Subject | DHL shipping notification |
| 2 | From address | "DHL Express" display name doesn't match actual domain |
| 3 | Brand impersonation | HTML designed to look like DHL |

### The Executable Payload
When the link within the Excel document is clicked:
- Downloads and attempts to run `regasms.exe`
- System error prevented execution in the analysis environment

### Potential Attacker Capabilities if Executed

| Capability | Description |
|------------|-------------|
| 🔐 Establish Persistence | Create backdoor or scheduled task to maintain access |
| 📤 Exfiltrate Data | Steal files, credentials, browser-stored passwords |
| 💰 Deploy Ransomware | Encrypt system and demand payment for recovery |

### Answer

| Question | Answer |
|----------|--------|
| What is the name of the executable that the Excel attachment attempts to run? | `regasms.exe` |

---

## Task 8: Conclusion

### Summary
You analyzed multiple phishing attempts and developed skills to distinguish legitimate communications from malicious ones, including:

- ✅ Email headers
- ✅ Body content
- ✅ Links
- ✅ Attachments
- ✅ Red flags (spoofed senders, suspicious domains, social engineering)

### Further Learning Rooms
| Room | Focus |
|------|-------|
| Phishing Analysis Tools | Tools for email investigation |
| Phishing Prevention | Defensive strategies |
| The Greenholt Phish | Walkthrough challenge |
| Snapped Phish-ing Line | Advanced challenge |

### Answer

| Question | Answer |
|----------|--------|
| Complete the room and continue on your cyber learning journey! | `No answer needed` |

---

## 📊 IOC Summary Table

| Task | Indicator Type | Value |
|------|----------------|-------|
| Task 2 | Spoofed Sender | `gtbberish@sultanbogor.com` (masquerading as `service@paypal.com`) |
| Task 3 | Malicious Domain | `devret[.]xyz` |
| Task 3 | Spoofed Sender | `contact@beginpro.club` (masquerading as Distribution Center) |
| Task 5 | Spoofed Sender | `z99@musacombi.online` (masquerading as Netflix billing) |
| Task 7 | Malicious Executable | `regasms.exe` |
| Task 7 | Spoofed Sender | DHL Express impersonation (domain not specified in document) |

---

## ✅ Lessons Learned

| # | Lesson |
|---|--------|
| 1 | **Always verify From addresses** - Display names can be spoofed; check the actual envelope sender |
| 2 | **BCC is a red flag** - Legitimate services address you directly, not via BCC |
| 3 | **Tracking pixels** explain why email clients block images by default |
| 4 | **Urgency + action button = suspicion** - Attackers rush you into mistakes |
| 5 | **Unusual attachments** (.dot, .exe, .xlsm) should never be opened from untrusted sources |
| 6 | **Brand impersonation chains** - Attackers may use multiple trusted brands to build false confidence |
| 7 | **Defang URLs** when sharing indicators: `[.]` instead of `.`, `hxxp://` instead of `http://` |
| 8 | **Blank email bodies** are highly suspicious - legitimate services provide context |

---

## 🛠️ Recommended Tools for Phishing Analysis

| Tool | Purpose |
|------|---------|
| **VSCode / Sublime Text** | View raw email headers and MIME encoding |
| **Mozilla Thunderbird** | Safely render emails for visual context |
| **DomainTools / `nslookup`** | Perform reverse DNS lookups |
| **URL2PNG** | Take safe screenshots of malicious URLs |
| **VirusTotal** | Check URLs, domains, and attachments against antivirus engines |
| **Urlscan.io** | Analyze website behavior without visiting |

---
<img width="575" height="236" alt="image" src="https://github.com/user-attachments/assets/611ee7fd-d5a0-4dc8-be5f-12454ceea538" />
<img width="575" height="236" alt="image" src="https://github.com/user-attachments/assets/59a852c8-4ef5-4e27-aae7-f9514d5b1925" />

