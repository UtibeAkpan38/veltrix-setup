# Veltrix

**A simulated fintech bank built to practice vulnerability scanning, penetration testing, and SOC detection with Wazuh.**

![Veltrix logo](screenshots/01-veltrix-logo.png)

Veltrix is a self-hosted, deliberately vulnerable banking application, run inside a private home lab. We're Utibe Anthony and Ayomikun Ashogbon, and we built this together to practice both sides of security work: breaking in and catching the break-in. We take turns attacking and defending, swapping roles on a rotating schedule, and every attack produces a real alert in Wazuh that the defender has to investigate.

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

Veltrix is a mobile money and bill payment platform. Customers log in, view their wallet balance, request loans, transfer money to other customers, and view a statement of their account activity. Staff log in separately through an admin console, where tellers can view pending loans and admins can approve or reject them and manage staff accounts.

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
- Wrote a custom decoder and six detection rules specifically for Veltrix's bank log: brute force login attempts, IDOR (viewing another customer's account statement), unauthorized staff actions, large transfers, and privilege escalation via a new admin account being created: ![Wazuh detection rules](screenshots/14-wazuh-detection-rules-xml.png)

### Attacking it and watching it get caught

With the detection rules live, we ran real attacks against the bank and confirmed each one fired a genuine alert in Wazuh:

- A Hydra brute force attack against the login page, caught by the brute force rule: ![Brute force attack and alert](screenshots/15-bruteforce-attack-and-alert.png)
- An IDOR attack, one customer manually changing the account number in the statement page's address bar to view another customer's transactions, caught and visible in the Wazuh dashboard: ![Wazuh dashboard IDOR alert](screenshots/16-wazuh-dashboard-idor-alert.png)
- A least-privilege test: a teller account attempting to create a new staff account, correctly blocked by the application with "Only administrators can create staff accounts": ![Least privilege staff account block](screenshots/12-least-privilege-staff-blocked.png)

We also tested and confirmed alerts for large transfers over 500,000 and for privilege escalation, where a teller tampered with a hidden form field to try to create themselves an admin account. Both produced a genuine, logged, detected event.

### Private networking

We needed to reach the same lab from different physical locations, so we used Tailscale to build a private network between our machines, without opening anything to the public internet. Each machine gets a stable private address, and only invited accounts can join the network:

![Tailscale machines connected](screenshots/02-tailscale-machines-connected.png)

---

## How we work

We split the three core jobs of a real security team between us, and swap every cycle so both of us practice attacking and defending:

- **Vulnerability management** — scanning the lab for weaknesses before attacking it.
- **Penetration testing** — attacking Veltrix, documenting exactly how and what was exploited.
- **SOC and incident response** — watching Wazuh, catching the attack, investigating it, and writing it up.

No vulnerability in Veltrix gets fixed. That's intentional. We test the same weaknesses repeatedly, from both sides, so both of us build real experience catching and causing the same classes of attacks a real bank would face.

---

## What's next

- A weekly attacker-versus-defender schedule, with a specific task assigned to each role each day.
- Expanding the detection rule set as new attack scenarios are added.
- Publishing write-ups of each attack and its detection as a running portfolio.

---

## Full planning document

For the original thinking behind this project, how we decided what to build, the network layout we first planned, and the safety rules we agreed to before starting, see:

📄 [`docs/Veltrix_Simulated_Startup_Plan.pdf`](docs/Veltrix_Simulated_Startup_Plan.pdf)
