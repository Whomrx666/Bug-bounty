# Bug Bounty Assistant v4.0.4
![bug-bounty preview](Bug-bounty.jpg)

<p align="center">
  <strong>35-Module Automated Recon & Vulnerability Assessment Framework – Cyberpunk Neon Edition</strong><br>
  <em>"Automate the hunt, illuminate the attack surface, secure the web." – Mr.X</em>
</p>

## Introduction
**Bug Bounty Assistant v4.0.4** is a modular, automated reconnaissance and vulnerability assessment tool built for ethical hackers and bug bounty hunters. It features **35 modular security checks** covering HTTP status, security headers, SSL/TLS, self-contained subdomain enumeration, directory discovery, open redirect, XSS, SQLi, CORS, clickjacking, cookie flags, DNS records, WHOIS, HTTP methods, directory traversal, LFI/RFI, backup files, rate limiting, API endpoints, JS analysis, port scanning, CMS checks, and more. With its cyberpunk box-art terminal UI, built-in vulnerability database, weighted risk scoring (`0–100`), and multi-format reporting (TXT, JSON, HTML, CSV), it runs smoothly on **Termux (Android)**, Linux, and Windows—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Bug-bounty.git
$ cd Bug-bounty
$ python3 install.py
```

## Run manually
```bash
$ python3 bug-bounty.py
```

> **Note:** `dnspython` is optional for basic checks, but required for full DNS enumeration, DNS record inspection (`F17`), and self-contained subdomain brute-force/AXFR (`F05`).

## Update Highlights (v4.0.4)
- **v4.0.2** – Auto-clear screen after each Enter, automatic banner + menu refresh.
- **v4.0.3** – Subdomain enumeration is now **100% self-contained** (no crt.sh or third-party API dependency).
- **v4.0.4** – Bugfix pack: `dnspython` 1.x/2.x compatibility, guarded Geo-DNS lookup, corrected `security.txt` semantics, multi-`Set-Cookie` parsing, DNS-guarded port scanner, and hostname guards.

## Features
- **35 Modular Security Checks** – Independent scan modules with color-coded severity and live execution timers.
- **Self-Contained Subdomain Enumeration** – 115+ built-in subdomain wordlist, multithreaded DNS brute-force, wildcard DNS false-positive filtering, and AXFR zone transfer attempt.
- **Vulnerability Database** – Built-in risk explanations and remediation/mitigation guidance for every module.
- **Weighted Risk Scoring Engine** – Calculates an overall security score (`0–100`) using severity weights (`CRITICAL: 30`, `HIGH: 15`, `MEDIUM: 8`, `LOW: 3`, `INFO: 0`).
- **Quick Scan & Full Scan** – Run all 35 modules or the top 15 critical checks in one go.
- **Multi-Format Reporting** – Export findings as detailed **TXT**, structured **JSON**, neon-styled **HTML**, or **CSV** summary.
- **Smart Risk Status Classification** – Automatically categorizes findings as `SAFE`, `VERIFY`, or `UNKNOWN`.
- **Resilient Networking** – Rotating User-Agents, retry logic, and graceful fallbacks when optional services or DNS fail.
- **Cyberpunk Box-Art UI** – ANSI neon colors via `colorama`, animated loading screen, matrix-style progress bar, and auto-clear terminal flow.
- **Termux Optimized** – Lightweight, pure Python, works on Android without root.

## Menu Options
| #  | Command / Option | Description |
|----|------------------|-------------|
| 01–35 | Individual Modules | Run any specific security check from the 35-module list |
| 36 | Run All Modules (1–35) | Execute the complete security assessment suite |
| 37 | Quick Scan (Top 15 Checks) | Run the 15 highest-priority security checks |
| 38 | View Vulnerability Database | Display the built-in vulnerability reference summary |
| 39 | Export Report | Save results as TXT, JSON, HTML, or CSV |
| 00 | Exit | Disconnect gracefully from the Matrix |

## Modules Overview
| #  | Module | Key | Severity | Description |
|----|--------|-----|----------|-------------|
| 01 | HTTP Status | `F1_HTTP_STATUS` | INFO | Check response status code and availability |
| 02 | Server Header | `F2_SERVER_HEADER` | LOW | Inspect exposed `Server` banner/version |
| 03 | Security Headers | `F3_SECURITY_HEADERS` | MEDIUM | Audit HSTS, CSP, X-Frame-Options, NoSniff, Referrer, Permissions |
| 04 | SSL/TLS Info | `F4_SSL_TLS_INFO` | MEDIUM | Certificate expiry, issuer, and HTTPS validation |
| 05 | Subdomains | `F5_SUBDOMAINS` | INFO | Self-contained DNS brute-force, wildcard filter, and AXFR |
| 06 | Dir/File Discovery | `F6_DIR_BRUTE` | HIGH | Probe sensitive paths (admin, .env, .git, backup, etc.) |
| 07 | Open Redirect | `F7_OPEN_REDIRECT` | HIGH | Test common redirect parameters (`next`, `url`, `goto`, etc.) |
| 08 | Reflected XSS | `F8_XSS_REFLECTED` | HIGH | Inject reflected XSS vectors into query parameters |
| 09 | SQLi Error | `F9_SQLI_ERROR` | HIGH | Test error-based SQL injection payloads |
| 10 | CORS Config | `F10_CORS` | MEDIUM | Check `Access-Control-Allow-Origin` misconfigurations |
| 11 | Clickjacking | `F11_CLICKJACKING` | MEDIUM | Verify `X-Frame-Options` and CSP `frame-ancestors` |
| 12 | Cookie Flags | `F12_COOKIES` | MEDIUM | Inspect all `Set-Cookie` headers for `Secure`, `HttpOnly`, `SameSite` |
| 13 | robots/sitemap | `F13_ROBOTS_SITEMAP` | INFO | Discover `/robots.txt` and `/sitemap.xml` |
| 14 | Tech Stack | `F14_TECH_STACK` | INFO | Fingerprint CMS, frameworks, and web servers |
| 15 | Email Harvest | `F15_EMAIL_HARVEST` | LOW | Extract email addresses from page content |
| 16 | IP & Geo | `F16_IP_GEO` | INFO | Resolve IP and fetch geolocation/ISP data |
| 17 | DNS Records | `F17_DNS_RECORDS` | INFO | Enumerate A, AAAA, MX, NS, TXT, and CNAME records |
| 18 | WHOIS | `F18_WHOIS` | INFO | Domain registry / IANA WHOIS lookup |
| 19 | HTTP Methods | `F19_HTTP_METHODS` | MEDIUM | Inspect `Allow` methods and flag dangerous verbs |
| 20 | Dir Traversal | `F20_DIR_TRAVERSAL` | HIGH | Test path traversal payloads for `/etc/passwd` |
| 21 | File Inclusion | `F21_LFI_RFI` | CRITICAL | Test LFI and RFI vectors |
| 22 | Backup Files | `F22_BACKUP_FILES` | HIGH | Search for exposed archives, SQL dumps, and config backups |
| 23 | Rate Limit | `F23_RATE_LIMIT` | MEDIUM | Detect HTTP 429 / throttling behavior |
| 24 | API Endpoints | `F24_API_DISCOVERY` | LOW | Discover REST/GraphQL/Swagger/OpenAPI endpoints |
| 25 | JS Files | `F25_JS_FILES` | MEDIUM | Extract script sources, API keys, and potential secrets |
| 26 | Form Params | `F26_FORM_PARAMS` | LOW | Enumerate visible and hidden form fields |
| 27 | Header Leaks | `F27_HEADER_LEAKS` | LOW | Identify info-disclosure headers (`X-Powered-By`, etc.) |
| 28 | HTTP/2 | `F28_HTTP2_CHECK` | INFO | Check ALPN HTTP/2 support over TLS |
| 29 | MIME Sniffing | `F29_MIME_SNIFFING` | LOW | Verify `X-Content-Type-Options: nosniff` |
| 30 | Cache Control | `F30_CACHE_CONTROL` | LOW | Audit `Cache-Control` on main and sensitive paths |
| 31 | security.txt | `F31_SECURITY_TXT` | INFO | Check `/.well-known/security.txt` presence |
| 32 | WAF Detection | `F32_WAF_DETECT` | INFO | Detect WAF signatures, blocks, and headers |
| 33 | Port Scan | `F33_PORT_SCAN` | MEDIUM | Scan top 20 TCP ports on resolved host |
| 34 | Parameter Discovery | `F34_PARAM_DISCOVERY` | LOW | Extract query, form, and JS-derived parameters |
| 35 | CMS Specific | `F35_CMS_SPECIFIC` | INFO | Fingerprint CMS versions and exposed readme files |

## Instructions
1. **Install** dependencies using the commands above.
2. **Run** `python3 bug-bounty.py` to start the assistant.
3. **Enter target URL** when prompted (e.g., `https://example.com`).
4. **Select a module** (`01–35`) to run a single check, or choose:
   - `36` for a **Full Scan** of all 35 modules.
   - `37` for a **Quick Scan** of the top 15 critical checks.
   - `38` to view the **Vulnerability Database**.
   - `39` to **Export** the current report.
5. **Review results** – Each module prints its status (`SAFE` / `VERIFY` / `UNKNOWN`), severity level, risk explanation, and mitigation advice.
6. **Export Report** – Choose TXT (detail), JSON, HTML (cyberpunk styled), or CSV summary. Files are saved with the `cyberbb_<timestamp>` prefix.
7. **Exit** – Select `00` or press `Ctrl+C` to terminate safely.

## Scoring & Classification
- **SAFE** – Check passed or no issue detected.
- **VERIFY** – Requires manual verification / potential finding.
- **UNKNOWN** – Check errored or could not complete.
- **Security Score** – Starts at `100`, deducting weighted severity points for every `VERIFY` finding.

## Observation
This tool is intended for **educational and authorized security testing purposes only**. Always obtain explicit written permission before scanning or testing any domain, server, or application you do not own. The author assumes no responsibility for any misuse, service disruption, legal consequences, or damage arising from the use of this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)<br>
[![Bot](https://img.shields.io/badge/BOT-VISIT-red?style=for-the-badge&logo=probot)](https://whomrx-bot.pages.dev)<br>
[![Market](https://img.shields.io/badge/MARKET-VISIT-red?style=for-the-badge&logo=shopify)](https://whomrx-market.pages.dev)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Bug%20Bounty-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>