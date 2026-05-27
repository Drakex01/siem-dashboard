# SentinelOps SIEM Dashboard

A fully reactive, real-time Security Information and Event Management (SIEM) dashboard built with pure HTML, CSS, and JavaScript. No frameworks, no backend required — runs entirely in the browser with live simulated threat data.

## Features

### Live Panels
- **Event Stream** — New security events every ~900ms with real IP addresses, attack types, source/destination routing, and raw JSON payloads
- **KPI Cards** — Events/sec, Critical Alerts, Blocked IPs, Active Sessions, Threat Level — all updating independently with trend indicators and per-metric sparklines
- **Event Timeline Chart** — Scrolling 30-minute window switchable between All / Critical / High / Network views
- **Severity Donut Chart** — Accumulates real counts from the live event stream
- **Top Threat Sources** — Ranked by hit count with country flags, severity badges, and progress bars
- **Alert Queue** — Auto-generated from critical and high events with Ack / Escalate / Dismiss actions
- **14-Node Health Grid** — Realistic CPU loads with animated status indicators (ok / warn / crit)
- **Threat Origin Chart** — Horizontal bar chart showing events by country of origin
- **7-Day × 24h Activity Heatmap** — Color-coded by event density with hover tooltips
- **10 Correlation Rules** — Tracked trigger counts, active/idle status, and trend deltas
- **IOC Intelligence Feed** — Streaming IP, hash, domain, URL, and email threat indicators with scores
- **CSV Export** — Downloads the last 200 events as a real `.csv` file

### Interactive Controls
- Filter events by severity and category
- Free-text search across the live event stream
- Auto-scroll toggle (pause/resume feed)
- Alert mute toggle
- Per-alert Ack / Escalate / Dismiss
- Ack All button
- Click any event row for a detailed modal with raw JSON
- Click any source IP for threat intelligence modal
- Click any network node for diagnostics modal

---

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, grid, animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Charts | Chart.js 4.4.1 |
| Fonts | JetBrains Mono, Sora (Google Fonts) |
| Backend | None — fully client-side |

---

## Getting Started

### Option 1 — Open directly
Just download `siem-dashboard.html` and open it in any modern browser. No install needed.

### Option 2 — Clone and run
```bash
git clone https://github.com/YOUR_USERNAME/siem-dashboard.git
cd siem-dashboard
# Open in browser
open siem-dashboard.html          # macOS
start siem-dashboard.html         # Windows
xdg-open siem-dashboard.html      # Linux
```

### Option 3 — Local dev server (recommended)
```bash
# Using Python
python3 -m http.server 8080

# Using Node.js
npx serve .

# Then visit
http://localhost:8080/siem-dashboard.html
```

---

## Project Structure

```
siem-dashboard/
├── siem-dashboard.html    # Complete dashboard (single file)
└── README.md              # This file
```

Everything is self-contained in one HTML file — styles, scripts, and markup.

---

## Event Types Simulated

| Type | Category | Severity |
|---|---|---|
| SSH_BRUTE_FORCE | Auth | CRITICAL |
| SQL_INJECTION | Web | CRITICAL |
| DDOS_DETECTED | Network | CRITICAL |
| MALWARE_EXEC | Malware | CRITICAL |
| C2_BEACON | Malware | CRITICAL |
| RANSOMWARE_DETECT | Malware | CRITICAL |
| PORT_SCAN | Network | HIGH |
| LATERAL_MOVEMENT | Network | HIGH |
| PRIVESC_ATTEMPT | Auth | HIGH |
| XSS_ATTEMPT | Web | HIGH |
| DATA_EXFIL | Network | HIGH |
| CREDENTIAL_STUFF | Auth | HIGH |
| FAILED_LOGIN | Auth | MEDIUM |
| SUSPICIOUS_TRAFFIC | Network | MEDIUM |
| CONFIG_CHANGE | System | MEDIUM |
| POLICY_VIOLATION | System | LOW |
| DNS_ANOMALY | Network | LOW |
| FILE_ACCESS | System | LOW |
| USER_LOGIN | Auth | INFO |
| NETFLOW_UPDATE | Network | INFO |

---

## Correlation Rules

The dashboard tracks 10 built-in detection rules:

- SSH Brute Force Detected (5 attempts / 60s)
- Port Scan Sweep (200 ports / 10s)
- Multiple Failed Logins (10 fails / 5min)
- C2 Beacon Pattern (periodic beacon detection)
- Data Exfiltration > 10MB (DNS tunnel)
- Lateral Movement Detected (3 hosts / 10min)
- Privilege Escalation (sudo exploit)
- DDoS Threshold Exceeded (50k pps)
- Anomalous Login Hours (outside 8–18h)
- TLS 1.0 Policy Violation

---

## Threat Intelligence Sources (Simulated)

The IOC feed generates live indicators across five types:

| IOC Type | Example |
|---|---|
| IP | 185.220.101.47 |
| HASH | a3f2c1d9e4b7... |
| DOMAIN | malware-c2.net |
| URL | http://bad.ru/A1B2C3 |
| EMAIL | abc@phish.net |

Each indicator carries a threat score (0–100) and an age timestamp.

---

## Network Nodes Monitored

| Node | Role | IP |
|---|---|---|
| FW-CORE-01 | Firewall | 10.0.0.1 |
| IDS-EDGE-01 | IDS/IPS | 10.0.0.2 |
| WEB-01/02 | Web Servers | 10.0.1.10–11 |
| DB-PRIMARY | Database | 10.0.2.10 |
| DB-REPLICA | Database | 10.0.2.11 |
| MAIL-01 | Mail Server | 10.0.3.10 |
| VPN-GW-01 | VPN Gateway | 10.0.4.1 |
| DC-01 | Domain Controller | 10.0.5.1 |
| PROXY-01 | Proxy | 10.0.6.1 |
| SIEM-01 | SIEM Node | 10.0.7.1 |
| LOG-AGGR | Log Aggregator | 10.0.7.2 |
| DNS-01 | DNS Server | 10.0.8.1 |
| BACKUP-01 | Backup | 10.0.9.1 |

---

## Live on GitHub Pages

After pushing to GitHub, enable Pages under **Settings → Pages → Source: main** to get a public URL:

```
https://YOUR_USERNAME.github.io/siem-dashboard/siem-dashboard.html
```

---

## Browser Support

| Browser | Support |
|---|---|
| Chrome 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Opera 76+ | ✅ Full |

---

## License

MIT — free to use, modify, and distribute.

---

## Author

Built with ❤️ using Claude (Anthropic) — SentinelOps SIEM v4.2