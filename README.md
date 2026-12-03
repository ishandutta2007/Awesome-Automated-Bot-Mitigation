# Awesome-Automated-Bot-Mitigation

# Awesome Automated Bot Mitigation [![Awesome](https://awesome.re)](https://awesome.re)

Top Automated Bot Mitigation (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source automated bot mitigation software, proof-of-work & cryptographic AI scraper firewalls (Anubis / ALTCHA / Cloudflare Bot Fight Mode alternatives), Web Application Firewalls (WAFs) & behavioral IPS engines (CrowdSec / BunkerWeb / SafeLine), browser fingerprinting & headless browser detection libraries (FingerprintJS / BotD), rate-limiting & honeypot tarpits, and commercial SaaS bot protection platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Proof-of-Work Firewalls, AI Scraper Blockers & Privacy-First CAPTCHAs](#proof-of-work-firewalls-ai-scraper-blockers--privacy-first-captchas)
  - [Behavioral IPS, Web Application Firewalls (WAFs) & Reverse Proxies](#behavioral-ips-web-application-firewalls-wafs--reverse-proxies)
  - [Browser Fingerprinting & Headless Automation Detection Libraries (BotD / FingerprintJS)](#browser-fingerprinting--headless-automation-detection-libraries-botd--fingerprintjs)
  - [AI Crawler Traps, Tarpits & Honeypot Defense Tools](#ai-crawler-traps-tarpits--honeypot-defense-tools)
  - [Distributed Rate Limiting, L7 Throttling & DDoS Protection](#distributed-rate-limiting-l7-throttling--ddos-protection)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Proof-of-Work Firewalls, AI Scraper Blockers & Privacy-First CAPTCHAs

* [Anubis](https://github.com) - Open-source Web AI firewall utility that weighs the soul of your connection using SHA-256 proof-of-work challenges to stop aggressive AI crawlers and scrapers.
* [ALTCHA](https://altcha.org) - Self-hosted, GDPR-compliant, open-source proof-of-work CAPTCHA alternative with zero cookies or tracking to block spam, credential stuffing, and automated bots. ([Source Code](https://github.com))
* [Cap (Cap.js)](https://js.org) - Lightweight, modern open-source proof-of-work CAPTCHA designed for high performance, privacy, and seamless integration into web forms and APIs. ([Source Code](https://github.com))
* [mCaptcha](https://mcaptcha.org) - Free, open-source proof-of-work-based anti-spam and rate-limiting system protecting web endpoints without invasive user tracking. ([Source Code](https://github.com))
* [Friendly Captcha (Open-Source Client/Widgets)](https://friendlycaptcha.com) - Privacy-first crypto-puzzle bot protection widgets integrated across web frameworks. ([Source Code](https://github.com))

### Behavioral IPS, Web Application Firewalls (WAFs) & Reverse Proxies

* [CrowdSec](https://crowdsec.net) - Collaborative, open-source behavioral Intrusion Prevention System (IPS) and WAF engine that analyzes access logs in real time to block credential stuffing, scrapers, and malicious bots using crowdsourced threat intelligence. ([Source Code](https://github.com))
* [BunkerWeb](https://bunkerweb.io) - Next-generation open-source WAF and reverse proxy built on NGINX featuring automated antibot challenges (JS/Cookie/CAPTCHA), rate limiting, ModSecurity CRS, and bad-behavior banning. ([Source Code](https://github.com))
* [SafeLine WAF (Chaitin)](https://chaitin.com) - Self-hosted open-source Web Application Firewall powered by semantic analysis algorithms with built-in dynamic HTML/JS encryption and bot defense. ([Source Code](https://github.com))
* [Coraza WAF](https://coraza.io) - Enterprise-grade open-source Web Application Firewall written in Go, 100% compatible with OWASP ModSecurity Core Rule Set (CRS) for blocking automated scanner and bot signatures. ([Source Code](https://github.com))
* [open-appsec (Check Point)](https://openappsec.io) - Open-source machine-learning-based preemptive WAF and API security engine that adapts automatically to block zero-day attacks and automated bots. ([Source Code](https://github.com))

### Browser Fingerprinting & Headless Automation Detection Libraries (BotD / FingerprintJS)

* [BotD (Fingerprint)](https://github.com) - Open-source JavaScript library for detecting browser automation tools (Puppeteer, Playwright, Selenium, PhantomJS) and headless browsers in real time.
* [FingerprintJS (Open Source)](https://github.com) - Popular open-source browser fingerprinting library that queries browser attributes to generate a visitor identifier for spotting multi-accounting and bot farms.
* [CreepJS](https://github.com) - Advanced open-source browser fingerprinting and lie-detection test suite identifying spoofed canvas, WebGL, audio, and navigator attributes used by stealth bots.
* [ja4 / ja3 (TLS & HTTP/2 Fingerprinting)](https://github.com) - Open-source network fingerprinting methods for identifying bot clients, Python `requests`, Go `net/http`, and headless browsers at the TLS/HTTP handshake layer.

### AI Crawler Traps, Tarpits & Honeypot Defense Tools

* [Nepenthes](https://zadzmo.org) - Open-source HTTP tarpit and endless labyrinth generator designed specifically to trap and waste the compute of aggressive AI web scrapers.
* [Quixotic / Endlessh](https://github.com) - Classic open-source tarpit concept extended across HTTP/SSH services to tie up automated scanners and crawler threads indefinitely.
* [ai.robots.txt](https://github.com) - Community-maintained open-source list of AI scraper user-agents and IP ranges with ready-to-use NGINX, Apache, Caddy, and HAProxy blocking rules.

### Distributed Rate Limiting, L7 Throttling & DDoS Protection

* [Envoy Rate Limit Service](https://github.com) - Open-source Go/gRPC distributed rate-limiting service for throttling high-velocity API and scraping traffic behind Envoy or Kong.
* [HAProxy (Stick Tables)](https://haproxy.org) - High-performance TCP/HTTP load balancer utilizing in-memory stick tables to detect and tarpit abusive bot request rates and HTTP error spikes. ([Source Code](https://github.com))
* [Fail2Ban](https://fail2ban.org) - Proven open-source intrusion prevention framework that scans web/auth logs for brute-force bots and updates firewall rules dynamically. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Cloudflare Bot Management & Super Bot Fight Mode](https://cloudflare.com) - Global edge bot mitigation platform combining machine learning, behavioral analysis, TLS fingerprinting, and Turnstile invisible challenges to block automated abuse.
* [DataDome](https://datadome.co) - Real-time AI-powered bot and online fraud protection platform safeguarding mobile apps, websites, and APIs against scraping, credential stuffing, scalping, and DDoS.
* [HUMAN Security (formerly PerimeterX & White Ops)](https://humansecurity.com) - Enterprise cyber defense platform protecting organizations from sophisticated bot attacks, account takeover (ATO), scraping, and digital ad fraud.
* [Arkose Labs](https://arkoselabs.com) - Bot management and account security platform combining continuous behavioral telemetry with interactive enforcement challenges to bankrupt automated attacks.
* [Kasada](https://kasada.io) - Modern anti-bot and scraper defense platform using client-side cryptographic proof-of-work and dynamic obfuscation with zero CAPTCHAs.
* [Imperva Advanced Bot Protection (Thales)](https://imperva.com) - Cloud WAAP and automated bot mitigation solution defending web, mobile, and API channels against account takeover, scraping, and business-logic abuse.
* [Akamai Bot Manager](https://akamai.com) - Enterprise edge bot management solution identifying and mitigating sophisticated credential-stuffing, scraping, and inventory-hoarding bots at global scale.
* [Radware Bot Manager](https://radware.com) - AI-driven bot management platform leveraging intent-based deep behavioral analysis to distinguish human users from automated threats.
* [Netacea](https://netacea.com) - Agentless server-side bot detection and mitigation platform utilizing Intent Analytics™ machine learning to stop credential stuffing, scraping, and carding.
* [F5 Distributed Cloud Bot Defense](https://f5.com) - Enterprise multi-cloud bot mitigation service analyzing telemetry across networks to block automated fraud and account takeover attacks.
* [AWS WAF Bot Control](https://amazon.com) - Managed AWS edge rule group providing visibility and control over common and targeted bots, headless browsers, and scrapers.
* [Fastly Bot Management](https://fastly.com) - Edge cloud security solution combining client-side and server-side signal analysis to detect and block automated abuse in real time.
* [Cloudflare Turnstile](https://cloudflare.com) - Smart, privacy-preserving, frustration-free CAPTCHA replacement verifying real human visitors without visual puzzles.
* [hCaptcha Enterprise](https://hcaptcha.com) - Privacy-focused anti-bot and human verification platform protecting login, signup, and checkout flows against automated abuse.
* [Castle.io](https://castle.io) - Account takeover and user-behavior security API analyzing device fingerprints and session telemetry to stop automated signup and login abuse.

---

## Contributing
