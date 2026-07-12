# Email Deliverability Plan — PowerMTA & DNS Authentication

## Overview
This outlines the DNS authentication setup, IP warming strategy, and monitoring
plan for sending high-volume newsletters via PowerMTA for Dexter CyberLab's
fintech platform (transactional emails, KYC notifications, newsletters).

---

## 1. DNS Authentication Setup

### SPF (Sender Policy Framework)
Declares which mail servers are authorised to send email on behalf of the domain.

```dns
dextercyberlab.com. IN TXT "v=spf1 ip4:<POWERMTA_IP> include:amazonses.com ~all"
```

- `ip4` — the dedicated PowerMTA sending IP
- `~all` — softfail for unauthorised senders (use `-all` once fully validated)
- Keep the DNS lookup count under 10 to avoid permerror

---

### DKIM (DomainKeys Identified Mail)
Cryptographically signs outgoing mail so receivers can verify it hasn't been tampered with.

**Steps:**
1. Generate a 2048-bit RSA key pair on the PowerMTA server:
```bash
   openssl genrsa -out dkim_private.key 2048
   openssl rsa -in dkim_private.key -pubout -out dkim_public.key
```
2. Publish the public key in DNS:
```dns
   mail._domainkey.dextercyberlab.com. IN TXT "v=DKIM1; k=rsa; p=<BASE64_PUBLIC_KEY>"
```
3. Configure PowerMTA to sign outgoing mail with the private key using the
   `mail` selector and `dextercyberlab.com` domain.
4. Rotate keys every 6–12 months.

---

### DMARC (Domain-based Message Authentication, Reporting & Conformance)
Tells receiving servers what to do when SPF or DKIM checks fail, and where to
send aggregate reports.

**Start in monitor mode — never enforce on day one:**
```dns
_dmarc.dextercyberlab.com. IN TXT "v=DMARC1; p=none; rua=mailto:dmarc-reports@dextercyberlab.com; ruf=mailto:dmarc-forensic@dextercyberlab.com; fo=1; adkim=s; aspf=s"
```

**Progressive enforcement timeline:**
| Week | Policy | Action |
|------|---------|--------|
| 1–2  | `p=none` | Monitor reports, fix alignment issues |
| 3–4  | `p=quarantine; pct=25` | Quarantine 25% of failing mail |
| 5–6  | `p=quarantine; pct=100` | Quarantine all failing mail |
| 7+   | `p=reject` | Reject all unauthenticated mail |

---

## 2. PowerMTA Configuration Highlights

```conf
# /etc/pmta/config

<source 0.0.0.0>
  process-x-jobs yes
</source>

<domain dextercyberlab.com>
  dkim-sign yes
  dkim-domain dextercyberlab.com
  dkim-selector mail
  dkim-private-key /etc/pmta/dkim_private.key
</domain>

<virtual-mta warm-ip>
  smtp-source-host <POWERMTA_IP>
  max-msg-per-connection 50
  max-smtp-out 5
</virtual-mta>
```

Key settings:
- **max-smtp-out** — controls concurrent connections per domain during warmup
- **retry-after** — exponential backoff on soft bounces
- **bounce-handling** — automatic suppression of hard bounces

---

## 3. IP Warming Plan

A fresh IP has no sending reputation. Mailbox providers (Gmail, Yahoo, Outlook)
throttle or block unknown IPs sending high volume from day one. Warmup builds
trust gradually.

| Day | Max Emails/Day | Notes |
|-----|---------------|-------|
| 1–3 | 200 | Highly engaged users only (recent opens/clicks) |
| 4–7 | 500 | Expand to confirmed subscribers |
| 8–14 | 2,000 | Monitor bounce and spam rates daily |
| 15–21 | 8,000 | Pause if spam rate > 0.3% |
| 22–30 | 25,000 | Ramp to target volume |
| 31+ | Full volume | Maintain suppression list hygiene |

**Rules during warmup:**
- Send to highest-engagement segments first
- Hard bounce rate must stay below 2%
- Spam complaint rate must stay below 0.1% (Gmail threshold)
- Pause and investigate immediately if either threshold is breached

---

## 4. Monitoring Plan

### Real-time metrics to track
| Metric | Healthy threshold | Action if breached |
|--------|----------------|--------------------|
| Delivery rate | > 95% | Check blacklists, review content |
| Bounce rate (hard) | < 2% | Purge invalid addresses immediately |
| Spam complaint rate | < 0.1% | Pause campaign, audit list quality |
| Inbox placement | > 85% | Review DKIM/SPF alignment |

### Tooling
- **PowerMTA accounting files** — per-message delivery logs parsed into a
  dashboard (e.g. Grafana + CSV/JSON pipeline)
- **Google Postmaster Tools** — domain reputation, spam rate, delivery errors
  for Gmail (largest mailbox provider)
- **MXToolbox** — blacklist monitoring across 100+ RBLs; alert on first listing
- **DMARC report parsing** — tools like dmarcian or parsedmarc to process
  aggregate XML reports and surface alignment failures
- **Alerting** — PagerDuty or email alert if spam rate exceeds 0.08% (buffer
  before Google's 0.1% threshold)

### Blacklist response
1. Identify the listing RBL from MXToolbox
2. Check which IP/domain is listed
3. Review sending logs for the volume spike or complaint pattern that triggered it
4. Submit delisting request with remediation evidence
5. Implement suppression to prevent recurrence

---

## 5. List Hygiene (ongoing)
- Double opt-in for all new subscribers
- Automatic suppression of hard bounces after first occurrence
- Unsubscribe processing within 10 seconds (CAN-SPAM / GDPR requirement)
- Monthly re-engagement campaign to inactive subscribers;
  suppress non-openers after 6 months
- Never purchase or scrape email lists

---

## Summary
Authentication (SPF + DKIM + DMARC) establishes identity and trust.
IP warming builds reputation gradually. Monitoring catches problems before
mailbox providers penalise the sending domain. Together they keep
deliverability consistently above 95% at scale.
