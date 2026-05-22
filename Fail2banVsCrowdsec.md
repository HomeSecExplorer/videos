# CrowdSec vs Fail2ban (Homelab Edition): block bots without breaking your stuff

[Video](https://youtu.be/7ygZ_o2PFzo)

[Fail2Ban](https://github.com/fail2ban/fail2ban)

[Crowdsec](https://www.crowdsec.net/)

---

## Overview

If your server is exposed (SSH, reverse proxy, mail, etc.), it will get hammered.

Fail2ban and CrowdSec both solve the “ban abusive IPs” problem, but they do it differently:

- **Fail2ban** = simple, local log parser that adds firewall bans.
- **CrowdSec** = detection engine + optional community signals + “bouncers” that enforce bans at the firewall or at the reverse proxy.

This guide gives you a clean, copy-paste setup for both on Debian/Ubuntu, then a decision matrix so you can pick fast.

> Goal: get protection in under 15 minutes, and understand what you installed.

---

## What you need

- A Linux server (Debian/Ubuntu recommended)
- SSH already running (`openssh-server`)
- `sudo` access
- A firewall framework in place (nftables or iptables). If you are not sure, we’ll check.

Optional (but common in homelabs):

- Reverse proxy (Traefik / Caddy / NPM)
- Public exposure via port forward or tunnel

---

## Design choices (what we are building)

### 1. One host, two valid approaches

- **Fail2ban**: simplest “ban after N failures” and forget.
- **CrowdSec**: bigger toolbox, better visibility, more integrations.

### 2. Enforce at the right layer

- **Infrastructure services (SSH, DB, SMTP)**: firewall bans are great.
- **Web apps**: you can ban at firewall, but CrowdSec can also enforce at the proxy layer with an HTTP-aware bouncer (more context, better control).

### 3. Keep it boring

- Start with SSH protection only.
- Then expand to web/proxy logs once the basics are proven.

---

## Step 0: Preflight checks (do this once)

Update package lists:

```bash
sudo apt update
```

Check what firewall backend your system uses:

```bash
iptables -V
```

If you see `nf_tables` in the output, your system is using nftables under the hood.

---

## Part A: Fail2ban (simple, local, fast)

### Step 1: Install Fail2ban

```bash
sudo apt install -y fail2ban
```

Enable and start:

```bash
sudo systemctl enable --now fail2ban
```

Quick status:

```bash
sudo systemctl status fail2ban --no-pager
```

---

### Step 2: Configure a safe SSH jail (Debian/Ubuntu)

Do not edit the main config files. Create a drop-in.

Create:

```bash
sudo mkdir -p /etc/fail2ban/jail.d
```

Create `/etc/fail2ban/jail.d/sshd.local`:

```bash
sudo nano /etc/fail2ban/jail.d/sshd.local
```

Paste:

```bash
[sshd]
backend=systemd
enabled = true
port = ssh
filter = sshd
maxretry = 5
findtime = 2h
bantime = 1h
```

Restart:

```bash
sudo systemctl restart fail2ban
```

---

### Step 3: Verify Fail2ban is working

List jails:

```bash
sudo fail2ban-client status
```

Check the sshd jail:

```bash
sudo fail2ban-client status sshd
```

You want to see the sshd jail active, and bans being created when brute force happens.

---

### Step 4: Quick tuning notes (Fail2ban)

- If your SSH is internet-facing, `maxretry = 5` and `bantime = 1h` is a reasonable start.
- If you get false positives, increase `maxretry` or shorten `findtime`.
- If you have a static home IP, add it to `ignoreip`.

---

## Part B: CrowdSec (engine + bouncer enforcement)

### Step 1: Install CrowdSec Security Engine

CrowdSec recommends installing from their official repository.

Add repo (official installer):

```bash
curl -s https://install.crowdsec.net/ | sudo sh
```

Install the engine:

```bash
sudo apt install -y crowdsec
```

Enable and start:

```bash
sudo systemctl enable --now crowdsec
```

Check status:

```bash
sudo systemctl status crowdsec --no-pager
```

---

### Step 2: Install the firewall bouncer (nftables or iptables)

Choose one:

- Option A: nftables bouncer (recommended on modern Debian)

   ```bash
   sudo apt install -y crowdsec-firewall-bouncer-nftables
   ```

- Option B: iptables bouncer

   ```bash
   sudo apt install -y crowdsec-firewall-bouncer-iptables
   ```

Enable and start:

```bash
sudo systemctl enable --now crowdsec-firewall-bouncer
```

Confirm:

```bash
sudo systemctl status crowdsec-firewall-bouncer --no-pager
```

---

### Step 3: Enable collections (the “easy button”)

CrowdSec works by installing parsers and scenarios. Collections bundle common ones.

List installed collections:

```bash
sudo cscli collections list
```

Install SSH collection if not present:

```bash
sudo cscli collections install crowdsecurity/sshd
```

For local testing:

```bash
sudo cscli parsers remove crowdsecurity/whitelists
```

Restart engine:

```bash
sudo systemctl restart crowdsec
```

---

### Step 4: Verify CrowdSec is detecting and enforcing

CrowdSec command line:

```bash
sudo cscli version
```

View recent alerts:

```bash
sudo cscli alerts list
```

View current decisions (bans):

```bash
sudo cscli decisions list
```

See metrics (very useful):

```bash
sudo cscli metrics
```

---

## Comparison: how to choose (without overthinking)

### What they do equally well

- Ban noisy SSH brute force
- Ban obvious scanning patterns (when logs are available)
- Reduce log spam and attack attempts

### Where Fail2ban wins

- You want minimum moving parts
- You only need SSH protection on one box
- You want something you can explain in one sentence

**Pick Fail2ban if:**

- One server, mostly SSH exposed
- You want “set it and forget it”
- You prefer smaller dependency surface

### Where CrowdSec wins

- You want visibility (alerts, decisions, metrics)
- You have multiple services and want better coverage
- You want enforcement at more than one layer (firewall and possibly reverse proxy)
- You want optional community reputation signals

**Pick CrowdSec if:**

- You expose a reverse proxy and multiple apps
- You want structured security signals
- You plan to scale beyond “just SSH”

---

## Practical decision matrix (3 common homelab setups)

### Scenario 1: Single server, only SSH exposed

Pick: **Fail2ban**

Why:

- Fastest setup
- Lowest complexity
- Gets the job done

### Scenario 2: One reverse proxy exposing multiple apps

Pick: **CrowdSec** (engine + firewall bouncer)

Why:

- Better visibility
- Easy expansion to web logs later
- Ban once, enforce broadly

### Scenario 3: Proxmox host + multiple VMs/containers

Pick:

- **CrowdSec** if you want consistency and visibility across services
- **Fail2ban** if you want each VM to be independent and ultra-simple

---

## Quick uninstall (clean rollback)

### Remove Fail2ban

```bash
sudo systemctl disable --now fail2ban
sudo apt remove --purge -y fail2ban
sudo rm -rf /etc/fail2ban
```

### Remove CrowdSec

```bash
sudo systemctl disable --now crowdsec crowdsec-firewall-bouncer
sudo apt remove --purge -y crowdsec crowdsec-firewall-bouncer-nftables crowdsec-firewall-bouncer-iptables
sudo rm -rf /etc/crowdsec /var/lib/crowdsec
```

---

## Next steps (if you want stronger protection)

- Disable SSH password auth and allow keys only
- Restrict SSH users (`AllowUsers`)
- Put admin dashboards behind SSO
- If you run a reverse proxy, consider adding an HTTP-aware CrowdSec bouncer for web apps (especially internet-facing)
