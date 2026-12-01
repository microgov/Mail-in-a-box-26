AG_README
---
 - NEW VERSION IN PROGRESS
 - https://github.com/microgov/Mail-in-a-box-26
 - using this miaB fork as upsteam source
 - https://github.com/LM1337/Mail-in-a-box-26

---
Mail-in-a-box-26 for AWS Cloud Formation
---
  - requires companion "AWS-CloudFormation-template.yaml" file to launch stack.<br>
  Template does not create the s3 buckets nor does it allocate the elastic ip, yet.<br>
  -- However, this is on my TODO list.

---

## AWS EC2 Security Group Port Reference (Hardened)

### 1. Required Public Ports (`0.0.0.0/0` and `::/0`)
These ports must remain open to the internet for mail delivery, webmail/admin access, and SSL certificates.

| Port | Protocol | Service | Purpose |
| :--- | :--- | :--- | :--- |
| **25** | TCP | SMTP | Incoming server-to-server email delivery (and inbound SES forwarding). |
| **80** | TCP | HTTP | Redirects to HTTPS and handles Let's Encrypt ACME HTTP-01 challenges. |
| **443** | TCP | HTTPS | Roundcube webmail, Nextcloud, CardDAV/CalDAV, Z-Push ActiveSync, and Admin Panel. |
| **53** | TCP/UDP | DNS | *Only required if Mail-in-a-Box acts as your authoritative DNS server.* |

---

### 2. Restricted Management & Client Ports (`My IP` or VPN Only)
Restrict these to your static IP/VPN (or set to `192.0.2.0/32` if using Roundcube webmail exclusively) to eliminate botnet password spraying.

| Port | Protocol | Service | Purpose |
| :--- | :--- | :--- | :--- |
| **22** | TCP | SSH | Server administration (update dynamically via AWS CLI or replace with AWS SSM). |
| **993** | TCP | IMAPS | Encrypted IMAP for desktop/mobile mail clients. *(Not needed for Roundcube).* |
| **587** | TCP | Submission | Outgoing client mail submission with STARTTLS. *(Not needed for Roundcube).* |
| **465** | TCP | SMTPS | Outgoing client mail submission over implicit TLS. *(Not needed for Roundcube).* |
| **4190** | TCP | ManageSieve | Remote server-side Sieve filter editing. *(Roundcube uses `127.0.0.1:4190`).* |

---

### 3. Legacy / Disabled Ports (Do Not Open)
Mail-in-a-Box disables plaintext mail protocols in Dovecot and UFW. Keep these removed or pointed to `192.0.2.0/32` as documentation placeholders.

| Port | Protocol | Service | Reason to Block |
| :--- | :--- | :--- | :--- |
| **143** | TCP | IMAP | Unencrypted / STARTTLS legacy IMAP (replaced by port `993`). |
| **110** | TCP | POP3 | Unencrypted POP3 (unused in Mail-in-a-Box). |
| **995** | TCP | POP3S | Encrypted POP3 (disabled by default in Mail-in-a-Box). |

---

### Outbound Rules
* **All Traffic (`0.0.0.0/0` and `::/0`):** Keep default allow-all outbound rules so Postfix can relay mail to Amazon SES (ports `587`/`465`) or external MX servers (port `25`), and `apt`/certbot can fetch updates.

---

