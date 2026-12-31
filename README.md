# Veltrix

**A simulated fintech bank built to practice vulnerability scanning, penetration testing, and SOC detection with Wazuh.**

![Veltrix logo](screenshots/01-veltrix-logo.png)

Veltrix is a self-hosted, deliberately vulnerable banking application, run inside a private home lab. We're Utibe Anthony (Smart) and Ayomikun, and we built this together to practice both sides of security work: breaking in and catching the break-in. We take turns attacking and defending, swapping roles on a rotating schedule, and every attack produces a real alert in Wazuh that the defender has to investigate.

This is not a tutorial we followed. We planned it, built it, broke it, fixed our own mistakes, and documented the whole thing as we went.

---

## The original idea

Before any of this was built, we sat down and planned it on paper first: what the company would be, what it would sell, how the network would be laid out, who would host what. The first name we picked was ZentraPay, but we discovered a real company already uses that name, so we renamed everything to Veltrix before building anything.

The full original planning document, including the network layout, the machine inventory, the build checklist, and the safety rules we agreed to follow, is here:

📄 [**Veltrix Simulated Startup Plan (PDF)**](docs/Veltrix_Simulated_Startup_Plan.pdf)

The actual build that followed diverged from that first plan in a few places, mainly around hosting, explained below. The plan document is kept as the historical record of how we thought about it first.

---

## What we actually built

### The company

Veltrix is a mobile money and bill payment platform. Customers log in, view their wallet balance, request loans, transfer money to other customers or to an external bank, and view a statement of their account activity. Staff log in separately through an admin console, where tellers can view pending loans and admins can approve or reject them and manage staff accounts.

### The hosting decision

The original plan called for two separate laptops, one hosting the web server and database, the other hosting Wazuh and the attacker tools. We explored a few free cloud hosting options along the way, including Google Cloud's free tier, Aiven, and Render, but each one had a blocker: card verification issues, free-tier limits being retired, or servers that go to sleep and wipe state. We settled on running everything on one Ubuntu Server VM instead, hosted locally, which turned out simpler to secure and to monitor.

### The stack

| Component | Tool |
|---|---|
| Operating system | Ubuntu Server 24.04 LTS |
| Web server | Apache2 |
| Backend | PHP 8.3 |
| Database | MariaDB |
| Base application | DVWA (Damn Vulnerable Web Application), rebranded |
| Fake customer data | Python Faker, 200 generated customers |
| Monitoring / SIEM | Wazuh |
| Attacker machine | Kali Linux |
| Private networking | Tailscale |

### Setting it up

We started from DVWA because it gave us a working, intentionally vulnerable PHP and MariaDB application from day one, then rebranded and extended it into a working bank.

- Installed Apache2, PHP, and MariaDB on the Ubuntu Server VM: ![Apache2 installed and active](screenshots/03-apache2-installed-active.png)
- Created the database, the application's database user, and granted it the right privileges: ![MariaDB database setup](screenshots/04-mariadb-dvwa-database-setup.png)
- Cloned DVWA from GitHub and ran it through its setup check until every requirement passed: ![DVWA setup check all green](screenshots/05-dvwa-setup-check-all-green.png)
- Replaced every DVWA reference with Veltrix branding, including a custom shield logo, so the site looks like a real company, not a labeled vulnerability scanner: ![Veltrix rebranded login page](screenshots/06-veltrix-rebrand-login-page.png)
- Used Faker to generate 200 fake Nigerian customers with names, emails, phone numbers, account numbers, wallet balances, and intentionally weak passwords stored as MD5 hashes, confirmed loaded into the database: ![200 fake customers confirmed](screenshots/07-fake-customers-200-confirmed.png)

### Building the actual bank

DVWA alone has no concept of customers, wallets, loans, or admin roles, so we built a custom PHP application on top of it: a real login system backed by the customer table, a dashboard showing balance and recent activity, a transfer page, a loan request and approval workflow, an account statement page, and an admin console for staff to manage loans and create or delete staff accounts.

- The custom Veltrix Bank login page, separate from the DVWA practice modules: ![Veltrix Bank login page](screenshots/10-veltrix-bank-login-page.png)
- A logged-in customer's dashboard, showing a real loan disbursement and a transfer in the activity feed: ![Customer dashboard activity](screenshots/11-customer-dashboard-activity.png)

Every meaningful action in the app, a login, a failed login, a transfer, a loan request, a loan approval, a staff account being created, gets written to a dedicated security log:

![Bank security log event chain](screenshots/13-bank-log-event-chain.png)

### Connecting it to Wazuh

- Installed the Wazuh agent on the Ubuntu Server VM and pointed it at the Wazuh manager: ![Wazuh agent install](screenshots/08-wazuh-agent-install.png)
- Confirmed the agent came up active and connected: ![Wazuh agent active and running](screenshots/09-wazuh-agent-active-running.png)
- Wrote a custom decoder and detection rules specifically for Veltrix's bank log: brute force login attempts, IDOR (viewing another customer's account statement), unauthorized staff actions, large transfers, privilege escalation via a new admin account being created, and an anomalous-login rule described further below: ![Wazuh detection rules](screenshots/14-wazuh-detection-rules-xml.png)

### Attacking it and watching it get caught

With the detection rules live, we ran real attacks against the bank and confirmed each one fired a genuine alert in Wazuh:

- A Hydra brute force attack against the login page, caught by the brute force rule: ![Brute force attack and alert](screenshots/15-bruteforce-attack-and-alert.png)
- An IDOR attack, one customer manually changing the account number in the statement page's address bar to view another customer's transactions, caught and visible in the Wazuh dashboard: ![Wazuh dashboard IDOR alert](screenshots/16-wazuh-dashboard-idor-alert.png)
- A least-privilege test: a teller account attempting to create a new staff account, correctly blocked by the application with "Only administrators can create staff accounts": ![Least privilege staff account block](screenshots/12-least-privilege-staff-blocked.png)

We also tested and confirmed alerts for large transfers over 500,000 and for privilege escalation, where a teller tampered with a hidden form field to try to create themselves an admin account. Both produced a genuine, logged, detected event.

### Private networking

We needed to reach the same lab from different physical locations, so we used Tailscale to build a private network between our machines, without opening anything to the public internet. Each machine gets a stable private address, and only invited accounts can join the network:

![Tailscale machines connected](screenshots/02-tailscale-machines-connected.png)

The bank and the staff console both work identically over Tailscale as they do on the local network, which is what actually makes remote, simultaneous attack and defense work possible between two laptops in different locations:

![Staff console reached over Tailscale](screenshots/19-staff-console-via-tailscale.png)

---

## Veltrix Mail

DVWA has no concept of email, but a believable phishing scenario needs somewhere for a phishing email to land and somewhere for a stolen password to actually matter. Rather than standing up a real mail server, which runs into blocked outbound ports, spam filtering, and deliverability problems that have nothing to do with the actual training goal, we built Veltrix Mail: a self-contained internal webmail application, with its own login, separate entirely from the bank login.

Every staff member and every customer gets two separate credentials: one for the bank, one for Veltrix Mail, exactly as real people have a different password for their email than for their banking app. Veltrix Mail has a full folder system, not a stripped-down inbox:

![Veltrix Mail folders: Inbox, Sent, Spam, Trash, Compose](screenshots/17-veltrix-mail-folders.png)

Messages can be composed and sent between any two mailboxes, replied to, marked as spam, moved to trash, restored, or permanently deleted, and support file attachments, the same set of actions a real webmail client offers.

---

## The phishing scenarios

With mail in place, we built the actual attack path: a believable phishing email, sent from a spoofed sender, with a link to a cloned Veltrix login page that captures whatever gets typed into it instead of logging anyone in.

![The phishing email as the victim sees it](screenshots/18-phishing-email-in-inbox.png)

**Staff phishing:** a phishing email landed in a teller's mailbox. The link was clicked, real bank credentials were entered on the clone page, and those credentials were then used to log into the real bank from a different network address than that staff member normally uses, triggering the anomalous-login detection rule below.

**Customer phishing and fraud:** the same mechanism, aimed at a customer account instead. The phishing email led to stolen bank credentials, a login from an unfamiliar address, and a transfer of funds out of the account, both to another Veltrix customer and to an external bank account, giving the defender a genuine fraud case to investigate, not just an alert.

---

## Detecting the unexpected

Each account, staff and customer alike, establishes a known, expected login location the first time it's used (trust-on-first-use). A login from any other address afterward is logged as a distinct, anomalous event and fires its own Wazuh rule, the same pattern real SIEM platforms use for "impossible travel" or "new location" alerts. This is what actually caught both phishing scenarios above: the stolen credentials worked, but logging in from somewhere other than the real owner's usual address didn't go unnoticed.

---

## Incident response tooling

Catching the alert is only the first half of a real incident. The staff console includes a dedicated Investigate page for any account, staff or customer, with its login history, its current status, and the actual response actions a SOC analyst would take:

![Investigate page: status, suspend, force reset, trace transactions, enable two-factor](screenshots/20-incident-response-investigate-page.png)

- **Suspend / reactivate** an account immediately, blocking further logins.
- **Login history**, so the anomalous login is visible and confirmable, not just inferred from the alert.
- **Trace transactions**, following money as it moves from account to account, and marking where it leaves Veltrix entirely through an external transfer.
- **Force a password reset**, which sends a reset link through Veltrix Mail rather than resetting it directly, so the real account owner regains access through a channel the attacker doesn't control.

Customers and staff can also request their own password reset without an admin's involvement:

![Self-service "Forgot your password?" on the login page](screenshots/21-forgot-password-login-page.png)

This works safely specifically because a phished bank password never gives an attacker access to the victim's mailbox, the reset link always lands somewhere only the real owner can read, and the reset page shows the same message whether or not a given username exists, so the form can't be used to check which usernames are real.

---

## Two-factor authentication

Two-factor authentication exists in Veltrix but is off by default on every account. It's meant to be turned on deliberately by an admin as part of responding to an incident, suspend the compromised account, reset its password, then enable two-factor, rather than being switched on proactively everywhere. When enabled, logging in sends a one-time 6-digit code to the account's Veltrix Mail inbox, valid for 10 minutes with a limited number of attempts, rather than a code generated by an authenticator app. We chose email-based codes over a stored authenticator secret deliberately: a phished bank password still can't read the victim's mailbox, which is exactly the protection two-factor is meant to add.

---

## How we work

We split the three core jobs of a real security team between us, and swap every cycle so both of us practice attacking and defending:

- **Vulnerability management** — scanning the lab for weaknesses before attacking it.
- **Penetration testing** — attacking Veltrix, documenting exactly how and what was exploited.
- **SOC and incident response** — watching Wazuh, catching the attack, investigating it, and writing it up.

Once both of us have tested a weakness, attacker and defender, we patch it and move to the next one. When we run out of known weaknesses, we intentionally introduce new ones or research real-world attack techniques to add, so the lab keeps producing fresh signal instead of going stale.

---

## What's next

- A weekly attacker-versus-defender schedule, with a specific task assigned to each role each day.
- Expanding the detection rule set as new attack scenarios are added.
- Publishing write-ups of each attack and its detection as a running portfolio.

---

## Full planning document

For the original thinking behind this project, how we decided what to build, the network layout we first planned, and the safety rules we agreed to before starting, see:

📄 [`docs/Veltrix_Simulated_Startup_Plan.pdf`](docs/Veltrix_Simulated_Startup_Plan.pdf)
