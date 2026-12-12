<div align="center">

<img src="assets/banner.svg" alt="WAPT Arsenal" width="100%">

<br>

<img src="https://img.shields.io/badge/TOOLS-160%2B-06B6D4?style=for-the-badge&labelColor=0B1020" alt="Tools">
<img src="https://img.shields.io/badge/MODULES-6-6366F1?style=for-the-badge&labelColor=0B1020" alt="Modules">
<img src="https://img.shields.io/badge/FOCUS-WEB%20APP%20PENTEST-A855F7?style=for-the-badge&labelColor=0B1020" alt="Focus">
<img src="https://img.shields.io/badge/LICENSE-MIT-22D3EE?style=for-the-badge&labelColor=0B1020" alt="License">

<br>

<a href="https://github.com/msaadraj/WAPT-Arsenal/stargazers"><img src="https://img.shields.io/github/stars/msaadraj/WAPT-Arsenal?style=flat-square&logo=github&color=6366F1&labelColor=0B1020" alt="Stars"></a>
<a href="https://github.com/msaadraj/WAPT-Arsenal/network/members"><img src="https://img.shields.io/github/forks/msaadraj/WAPT-Arsenal?style=flat-square&logo=git&color=06B6D4&labelColor=0B1020" alt="Forks"></a>
<a href="https://github.com/msaadraj/WAPT-Arsenal/issues"><img src="https://img.shields.io/github/issues/msaadraj/WAPT-Arsenal?style=flat-square&color=A855F7&labelColor=0B1020" alt="Issues"></a>
<a href="https://github.com/msaadraj/WAPT-Arsenal/commits/main"><img src="https://img.shields.io/github/last-commit/msaadraj/WAPT-Arsenal?style=flat-square&color=22D3EE&labelColor=0B1020" alt="Last commit"></a>
<img src="https://img.shields.io/badge/PRs-welcome-6366F1?style=flat-square&labelColor=0B1020" alt="PRs welcome">
<img src="https://img.shields.io/badge/maintained-yes-06B6D4?style=flat-square&labelColor=0B1020" alt="Maintained">
<img src="https://img.shields.io/badge/made%20in-Pakistan-A855F7?style=flat-square&labelColor=0B1020" alt="Made in Pakistan">

<br><br>

**One page. Every tool. From recon to exploitation.**

<sub>A curated, module-wise reference for web application penetration testers.<br>Each tool is tagged, described in one line, and linked to its official source.</sub>

<br>

<a href="#module-1">🔭 Recon</a> &nbsp;·&nbsp;
<a href="#module-2">📡 Scanning</a> &nbsp;·&nbsp;
<a href="#module-3">🧭 Discovery</a> &nbsp;·&nbsp;
<a href="#module-4">🎯 Vulnerabilities</a> &nbsp;·&nbsp;
<a href="#module-5">💥 Exploitation</a> &nbsp;·&nbsp;
<a href="#module-6">📚 Wordlists</a> &nbsp;·&nbsp;
<a href="#quick-start">⚡ Quick Start</a>

</div>

<img src="assets/divider.svg" alt="" width="100%">

## 📖 About

WAPT Arsenal follows the order of a real engagement. You start at reconnaissance, narrow down to endpoints and parameters, hunt for vulnerabilities, then validate and exploit. Every module is a set of small tables, so you can scan a category in seconds and jump straight to the tool you need.

<img src="assets/workflow.svg" alt="Workflow: recon, scan, discover, hunt, exploit" width="100%">

### 🏷️ How to read the tables

| Tag | Meaning |
|-----|---------|
| `PRIMARY` | Recommended default. Actively maintained and the first tool to reach for. |
| `OPTIONAL` | Alternative, situational, or complementary option. |

## 🗂️ Contents

| Module | Covers | |
|:------:|--------|:-:|
| **01** 🔭 | Information Gathering: subdomains, DNS, takeover, WHOIS/ASN, OSINT, dorking | [Open](#module-1) |
| **02** 📡 | Scanning: ports, tech fingerprinting, WAF detection, screenshots | [Open](#module-2) |
| **03** 🧭 | Content & Endpoint Discovery: directories, URLs, JavaScript, parameters | [Open](#module-3) |
| **04** 🎯 | Vulnerability Discovery: templates, XSS, SQLi, SSRF, CORS/TLS, CMS, proxies | [Open](#module-4) |
| **05** 💥 | Exploitation & Validation: auth attacks, JWT, out-of-band, exploit search | [Open](#module-5) |
| **06** 📚 | Wordlists: SecLists, Assetnote, payload and password lists | [Open](#module-6) |

<details>
<summary><b>Full index of sub-modules</b></summary>

<br>

**01 Information Gathering**
[Subdomain Enumeration](#11-subdomain-enumeration) · [DNS Resolving](#12-dns-resolving) · [Subdomain Takeover](#13-subdomain-takeover) · [WHOIS / ASN / IP Ranges](#14-whois--asn--ip-ranges) · [OSINT / Leaks](#15-osint--leaks) · [Google Dorking](#16-google-dorking) · [Shared Utilities](#shared-utilities)

**02 Scanning**
[Port Scanning](#port-scanning) · [Tech Fingerprinting](#tech-fingerprinting) · [WAF Detection](#waf-detection) · [Screenshots](#screenshots)

**03 Content & Endpoint Discovery**
[Directory / File Brute Force](#directory--file-brute-force) · [URL Harvesting](#url-harvesting) · [JS Analysis](#js-analysis) · [Parameter Discovery](#parameter-discovery)

**04 Vulnerability Discovery**
[Template Based Scanning](#template-based-scanning) · [XSS](#xss) · [SQL Injection](#sql-injection) · [SSRF / Open Redirect / LFI](#ssrf--open-redirect--lfi) · [CORS / Headers / TLS](#cors--headers--tls) · [CMS Scanning](#cms-scanning) · [Web Proxy](#web-proxy)

**05 Exploitation & Validation**
[Auth / Brute Force](#auth--brute-force) · [JWT Attacks](#jwt-attacks) · [Out-of-Band (OOB)](#out-of-band-oob) · [Exploit Search](#exploit-search)

**06 Wordlists**
[Wordlists](#module-6)

</details>

<img src="assets/divider.svg" alt="" width="100%">

## ⚡ Quick Start

New to the list? This is a lean default stack that covers a full engagement with a handful of tools.

| Stage | Recommended stack |
|-------|-------------------|
| 🔭 Recon | Subfinder, Amass, DNSx, httpx |
| 📡 Scan | Naabu, Nmap, wafw00f, Gowitness |
| 🧭 Discover | Katana, GAU, FFUF, Arjun |
| 🎯 Hunt | Nuclei, Dalfox, SQLmap, Corsy |
| 💥 Validate | Interactsh, jwt_tool, Hydra, SearchSploit |
| 📚 Wordlists | SecLists, Assetnote |

<details>
<summary><b>Install the core Go tools</b></summary>

<br>

Requires [Go](https://go.dev/dl/) 1.21 or newer.

```bash
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest
go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest
go install -v github.com/projectdiscovery/katana/cmd/katana@latest
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install -v github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest
go install -v github.com/ffuf/ffuf/v2@latest
go install -v github.com/lc/gau/v2/cmd/gau@latest
go install -v github.com/hahwul/dalfox/v2@latest
go install -v github.com/tomnomnom/waybackurls@latest
go install -v github.com/tomnomnom/anew@latest
go install -v github.com/tomnomnom/qsreplace@latest
```

</details>

<details>
<summary><b>Example pipeline: from domain to findings</b></summary>

<br>

```bash
# Run only against targets you are authorized to test
subfinder -d example.com -silent | anew subs.txt
httpx -l subs.txt -silent | anew live.txt
katana -list live.txt -silent | anew urls.txt
nuclei -l live.txt -severity medium,high,critical -o findings.txt
```

</details>

<img src="assets/divider.svg" alt="" width="100%">

<a name="module-1"></a>
<img src="assets/module-1.svg" alt="Module 1: Information Gathering (Recon)" width="100%">


### 1.1 Subdomain Enumeration

#### Passive

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Subfinder | `PRIMARY` | Fast passive subdomain discovery using many public sources | [GitHub](https://github.com/projectdiscovery/subfinder) |
| Amass | `PRIMARY` | In-depth attack surface mapping; use passive mode for quiet enumeration | [GitHub](https://github.com/owasp-amass/amass) |
| Assetfinder | `PRIMARY` | Finds domains and subdomains related to a target | [GitHub](https://github.com/tomnomnom/assetfinder) |
| Findomain | `PRIMARY` | Fast cross-platform subdomain enumerator with monitoring support | [GitHub](https://github.com/Findomain/Findomain) |
| crt.sh | `PRIMARY` | Certificate Transparency search; query via web or JSON API | [Website](https://crt.sh) |
| tlsx | `PRIMARY` | TLS grabber; extracts subdomains from certificate SANs | [GitHub](https://github.com/projectdiscovery/tlsx) |
| Chaos | `OPTIONAL` | ProjectDiscovery's public dataset of subdomains | [GitHub](https://github.com/projectdiscovery/chaos-client) |
| github-subdomains | `OPTIONAL` | Finds subdomains by searching GitHub code | [GitHub](https://github.com/gwen001/github-subdomains) |
| Uncover | `OPTIONAL` | Queries Shodan, Censys, FOFA and others for exposed hosts | [GitHub](https://github.com/projectdiscovery/uncover) |
| gau | `OPTIONAL` | Fetches known URLs from archives; useful to extract subdomains | [GitHub](https://github.com/lc/gau) |
| waybackurls | `OPTIONAL` | Pulls URLs from the Wayback Machine; useful to extract subdomains | [GitHub](https://github.com/tomnomnom/waybackurls) |

#### Active / DNS Bruteforce

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| PureDNS | `PRIMARY` | Fast domain resolver and subdomain bruteforcing with wildcard filtering | [GitHub](https://github.com/d3mondev/puredns) |
| DNSx | `PRIMARY` | Multi-purpose DNS toolkit for resolving and bruteforcing | [GitHub](https://github.com/projectdiscovery/dnsx) |
| ShuffleDNS | `PRIMARY` | MassDNS wrapper for bruteforce with wildcard handling | [GitHub](https://github.com/projectdiscovery/shuffledns) |
| MassDNS | `OPTIONAL` | High-performance bulk DNS resolver | [GitHub](https://github.com/blechschmidt/massdns) |
| Gobuster | `OPTIONAL` | Brute-force tool; `dns` mode for subdomains | [GitHub](https://github.com/OJ/gobuster) |
| DNSRecon | `OPTIONAL` | DNS enumeration, zone transfer checks, bruteforce | [GitHub](https://github.com/darkoperator/dnsrecon) |

#### Permutation / Alteration

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| AlterX | `PRIMARY` | Fast, customizable subdomain wordlist generator using patterns | [GitHub](https://github.com/projectdiscovery/alterx) |
| Gotator | `PRIMARY` | Generates DNS wordlists through permutations | [GitHub](https://github.com/Josue87/gotator) |
| DNSGen | `OPTIONAL` | Generates domain name combinations from input domains | [GitHub](https://github.com/ProjectAnte/dnsgen) |
| AltDNS | `OPTIONAL` | Subdomain discovery through alterations and permutations | [GitHub](https://github.com/infosec-au/altdns) |

### 1.2 DNS Resolving

#### DNS Resolution

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| DNSx | `PRIMARY` | Resolves large host lists and filters live domains | [GitHub](https://github.com/projectdiscovery/dnsx) |
| PureDNS | `PRIMARY` | Bulk resolution with reliable wildcard detection | [GitHub](https://github.com/d3mondev/puredns) |
| MassDNS | `OPTIONAL` | Very high-speed raw resolution engine | [GitHub](https://github.com/blechschmidt/massdns) |

#### DNS Record Enumeration

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| dig | `PRIMARY` | Standard DNS lookup utility (BIND) | [Website](https://www.isc.org/bind/) |
| DNSRecon | `PRIMARY` | Enumerates A, MX, TXT, NS, SRV records and tests zone transfers | [GitHub](https://github.com/darkoperator/dnsrecon) |
| dnsenum | `OPTIONAL` | Multithreaded DNS enumeration script | [GitHub](https://github.com/fwaeytens/dnsenum) |
| fierce | `OPTIONAL` | DNS reconnaissance tool for locating non-contiguous IP space | [GitHub](https://github.com/mschwager/fierce) |

### 1.3 Subdomain Takeover

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Subzy | `PRIMARY` | Subdomain takeover vulnerability checker | [GitHub](https://github.com/PentestPad/subzy) |
| Nuclei (takeover templates) | `PRIMARY` | Template-based takeover detection | [GitHub](https://github.com/projectdiscovery/nuclei-templates) |
| dnsReaper | `OPTIONAL` | Finds dangling DNS records and takeover candidates | [GitHub](https://github.com/punk-security/dnsReaper) |

### 1.4 WHOIS / ASN / IP Ranges

#### WHOIS Lookup

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| whois | `PRIMARY` | Classic domain registration lookup client | [GitHub](https://github.com/rfc1036/whois) |
| RDAP | `PRIMARY` | Modern, structured successor to WHOIS | [Website](https://about.rdap.org) |
| Amass intel | `OPTIONAL` | Reverse WHOIS and related-domain discovery | [GitHub](https://github.com/owasp-amass/amass) |

#### ASN Enumeration

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| ASNmap | `PRIMARY` | Maps organization names, ASNs and domains to CIDR ranges | [GitHub](https://github.com/projectdiscovery/asnmap) |
| bgpq4 | `OPTIONAL` | Builds prefix lists from BGP/IRR data | [GitHub](https://github.com/bgp/bgpq4) |
| Metabigor | `OPTIONAL` | OSINT-based ASN and IP range enumeration | [GitHub](https://github.com/j3ssie/metabigor) |
| BGPView API | `OPTIONAL` | Free API for ASN, prefix and IP information | [Docs](https://bgpview.docs.apiary.io) |

#### IP Range / CIDR Discovery

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| mapcidr | `PRIMARY` | CIDR manipulation: expand, aggregate, split, filter | [GitHub](https://github.com/projectdiscovery/mapcidr) |
| ASNmap | `PRIMARY` | Resolve ASN to CIDR ranges | [GitHub](https://github.com/projectdiscovery/asnmap) |
| Amass intel | `OPTIONAL` | Discover address ranges tied to an organization | [GitHub](https://github.com/owasp-amass/amass) |

### 1.5 OSINT / Leaks

#### OSINT & Info Gathering

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| theHarvester | `PRIMARY` | Gathers emails, subdomains, hosts and names from public sources | [GitHub](https://github.com/laramies/theHarvester) |
| BBOT | `PRIMARY` | Recursive, modular OSINT and attack surface scanner | [GitHub](https://github.com/blacklanternsecurity/bbot) |
| Recon-ng | `OPTIONAL` | Modular reconnaissance framework with a Metasploit-like interface | [GitHub](https://github.com/lanmaster53/recon-ng) |
| Metabigor | `OPTIONAL` | OSINT tool that needs no API keys | [GitHub](https://github.com/j3ssie/metabigor) |

#### GitHub Recon & Secret Leaks

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| TruffleHog | `PRIMARY` | Finds and verifies leaked credentials in repos and more | [GitHub](https://github.com/trufflesecurity/trufflehog) |
| Gitleaks | `PRIMARY` | Fast secret detection in git repos and files | [GitHub](https://github.com/gitleaks/gitleaks) |
| ggshield | `OPTIONAL` | GitGuardian CLI for secret detection | [GitHub](https://github.com/GitGuardian/ggshield) |
| GitDorker | `OPTIONAL` | Uses GitHub dorks to find sensitive data for a target | [GitHub](https://github.com/obheda12/GitDorker) |

### 1.6 Google Dorking

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Dork-list generator (custom) | `PRIMARY` | Target-based Google dork lists, built per engagement from a reference list | [Gist](https://gist.github.com/sundowndev/283efaddbcf896ab405488330d1bbc06) |
| pagodo | `PRIMARY` | Automates Google dork searching using the GHDB | [GitHub](https://github.com/opsdisk/pagodo) |
| GitHub dork lists | `OPTIONAL` | Curated GitHub search dorks for secrets | [GitHub](https://github.com/techgaun/github-dorks) |
| Shodan dork lists | `OPTIONAL` | Curated Shodan queries | [GitHub](https://github.com/jakejarvis/awesome-shodan-queries) |
| Censys | `OPTIONAL` | Internet-wide host and certificate search | [Website](https://search.censys.io) |

### Shared Utilities

*Glue tools used across many sub-modules.*

| Tool | Description | Link |
|------|-------------|------|
| GF | Pattern-based grep wrapper to filter URLs for bug classes | [GitHub](https://github.com/tomnomnom/gf) |
| Anew | Appends only new lines to a file (dedupe while piping) | [GitHub](https://github.com/tomnomnom/anew) |
| QSReplace | Replaces query string values in URL lists | [GitHub](https://github.com/tomnomnom/qsreplace) |
| Uro | Declutters URL lists by removing similar and junk URLs | [GitHub](https://github.com/s0md3v/uro) |
| Unfurl | Pulls out and analyzes URL components | [GitHub](https://github.com/tomnomnom/unfurl) |
| httpx | Fast HTTP probing toolkit for live host detection | [GitHub](https://github.com/projectdiscovery/httpx) |

<img src="assets/divider.svg" alt="" width="100%">

<a name="module-2"></a>
<img src="assets/module-2.svg" alt="Module 2: Scanning" width="100%">


### Port Scanning

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Naabu | `PRIMARY` | Fast port scanner built for pipeline use | [GitHub](https://github.com/projectdiscovery/naabu) |
| Nmap | `PRIMARY` | Industry-standard network and service scanner with NSE scripts | [Website](https://nmap.org) |
| Masscan | `PRIMARY` | Internet-scale asynchronous port scanner | [GitHub](https://github.com/robertdavidgraham/masscan) |
| RustScan | `PRIMARY` | Very fast scanner that hands results to Nmap | [GitHub](https://github.com/RustScan/RustScan) |
| ZMap | `OPTIONAL` | Single-packet internet-wide scanner | [GitHub](https://github.com/zmap/zmap) |
| Hping3 | `OPTIONAL` | Custom TCP/IP packet crafting and probing | [GitHub](https://github.com/antirez/hping) |
| Smap | `OPTIONAL` | Passive Nmap alternative powered by Shodan data | [GitHub](https://github.com/s0md3v/Smap) |

### Tech Fingerprinting

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| httpx (tech-detect) | `PRIMARY` | Technology detection built into httpx | [GitHub](https://github.com/projectdiscovery/httpx) |
| WhatWeb | `PRIMARY` | Identifies CMS, frameworks, servers and libraries | [GitHub](https://github.com/urbanadventurer/WhatWeb) |
| Wappalyzer CLI | `PRIMARY` | Technology profiler (project is no longer open source; use community forks) | [GitHub](https://github.com/wappalyzer/wappalyzer) |
| Webanalyze | `OPTIONAL` | Go port of Wappalyzer for bulk scanning | [GitHub](https://github.com/rverton/webanalyze) |
| webtech | `OPTIONAL` | Identifies web technologies on a site | [GitHub](https://github.com/ShielderSec/webtech) |
| CMSeeK | `OPTIONAL` | CMS detection and basic exploitation suite | [GitHub](https://github.com/Tuhinshubhra/CMSeeK) |

### WAF Detection

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| wafw00f | `PRIMARY` | Fingerprints the Web Application Firewall protecting a site | [GitHub](https://github.com/EnableSecurity/wafw00f) |
| WhatWaf | `PRIMARY` | Detects and fingerprints WAF/IPS protection | [GitHub](https://github.com/Ekultek/WhatWaf) |
| Nuclei (waf-detect) | `OPTIONAL` | Template-based WAF detection | [GitHub](https://github.com/projectdiscovery/nuclei-templates) |

### Screenshots

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Gowitness | `PRIMARY` | Web screenshot utility written in Go | [GitHub](https://github.com/sensepost/gowitness) |
| EyeWitness | `PRIMARY` | Screenshots, server header info and default credential detection | [GitHub](https://github.com/RedSiege/EyeWitness) |
| shot-scraper | `OPTIONAL` | CLI for automating website screenshots | [GitHub](https://github.com/simonw/shot-scraper) |
| Pageres | `OPTIONAL` | Captures screenshots at multiple resolutions | [GitHub](https://github.com/sindresorhus/pageres) |

<img src="assets/divider.svg" alt="" width="100%">

<a name="module-3"></a>
<img src="assets/module-3.svg" alt="Module 3: Content & Endpoint Discovery" width="100%">


### Directory / File Brute Force

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Feroxbuster | `PRIMARY` | Fast, recursive content discovery written in Rust | [GitHub](https://github.com/epi052/feroxbuster) |
| FFUF | `PRIMARY` | Fast, flexible web fuzzer | [GitHub](https://github.com/ffuf/ffuf) |
| Gobuster | `PRIMARY` | Directory, file, vhost and DNS brute-forcer | [GitHub](https://github.com/OJ/gobuster) |
| Dirsearch | `OPTIONAL` | Advanced web path scanner | [GitHub](https://github.com/maurosoria/dirsearch) |
| Wfuzz | `OPTIONAL` | Python web application fuzzer | [GitHub](https://github.com/xmendez/wfuzz) |

### URL Harvesting

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| GAU | `PRIMARY` | Fetches known URLs from AlienVault OTX, Wayback, Common Crawl | [GitHub](https://github.com/lc/gau) |
| Waybackurls | `PRIMARY` | Fetches all Wayback Machine URLs for a domain | [GitHub](https://github.com/tomnomnom/waybackurls) |
| Katana | `PRIMARY` | Next-generation crawling and spidering framework | [GitHub](https://github.com/projectdiscovery/katana) |
| Gospider | `PRIMARY` | Fast web spider written in Go | [GitHub](https://github.com/jaeles-project/gospider) |
| waymore | `OPTIONAL` | Extended archive URL collection beyond waybackurls | [GitHub](https://github.com/xnl-h4ck3r/waymore) |
| Cariddi | `OPTIONAL` | Crawls and hunts for endpoints, secrets and API keys | [GitHub](https://github.com/edoardottt/cariddi) |
| URLFinder | `OPTIONAL` | Passive URL discovery | [GitHub](https://github.com/projectdiscovery/urlfinder) |
| Hakrawler | `OPTIONAL` | Simple, fast web crawler | [GitHub](https://github.com/hakluke/hakrawler) |
| Meg | `OPTIONAL` | Fetches many paths across many hosts | [GitHub](https://github.com/tomnomnom/meg) |

### JS Analysis

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| SecretFinder | `PRIMARY` | Finds sensitive data (keys, tokens) in JavaScript files | [GitHub](https://github.com/m4ll0k/SecretFinder) |
| LinkFinder | `PRIMARY` | Extracts endpoints from JavaScript files | [GitHub](https://github.com/GerbenJavado/LinkFinder) |
| Subjs | `PRIMARY` | Fetches JavaScript file URLs from domains | [GitHub](https://github.com/lc/subjs) |
| GetJS | `PRIMARY` | Extracts all JavaScript files a site references | [GitHub](https://github.com/003random/getJS) |
| jsluice | `PRIMARY` | Extracts URLs, paths and secrets from JavaScript | [GitHub](https://github.com/BishopFox/jsluice) |
| xnLinkFinder | `OPTIONAL` | Extended endpoint, parameter and wordlist extraction | [GitHub](https://github.com/xnl-h4ck3r/xnLinkFinder) |
| js-beautify | `OPTIONAL` | Beautifies minified JavaScript for manual review | [GitHub](https://github.com/beautifier/js-beautify) |
| TruffleHog | `OPTIONAL` | Verified secret detection in JS content | [GitHub](https://github.com/trufflesecurity/trufflehog) |
| Gitleaks | `OPTIONAL` | Regex-based secret detection | [GitHub](https://github.com/gitleaks/gitleaks) |
| Retire.js | `OPTIONAL` | Detects vulnerable JavaScript libraries | [GitHub](https://github.com/RetireJS/retire.js) |
| Nuclei | `OPTIONAL` | Exposure and token templates for JS files | [GitHub](https://github.com/projectdiscovery/nuclei) |

### Parameter Discovery

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Arjun | `PRIMARY` | HTTP parameter discovery suite | [GitHub](https://github.com/s0md3v/Arjun) |
| ParamSpider | `PRIMARY` | Mines parameters from web archives | [GitHub](https://github.com/devanshbatham/ParamSpider) |
| x8 | `PRIMARY` | Hidden parameter discovery written in Rust | [GitHub](https://github.com/Sh1Yo/x8) |
| ParamMiner | `PRIMARY` | Burp extension for finding hidden parameters | [GitHub](https://github.com/PortSwigger/param-miner) |
| GF | `OPTIONAL` | Filters URLs by vulnerable parameter patterns | [GitHub](https://github.com/tomnomnom/gf) |
| QSReplace | `OPTIONAL` | Replaces parameter values for payload injection | [GitHub](https://github.com/tomnomnom/qsreplace) |
| Uro | `OPTIONAL` | Deduplicates URLs before testing | [GitHub](https://github.com/s0md3v/uro) |
| Unfurl | `OPTIONAL` | Extracts keys and values from URLs | [GitHub](https://github.com/tomnomnom/unfurl) |
| kxss | `OPTIONAL` | Finds reflected parameters and unfiltered characters | [GitHub](https://github.com/Emoe/kxss) |
| Nuclei | `OPTIONAL` | Parameter-based fuzzing templates | [GitHub](https://github.com/projectdiscovery/nuclei) |

<img src="assets/divider.svg" alt="" width="100%">

<a name="module-4"></a>
<img src="assets/module-4.svg" alt="Module 4: Vulnerability Discovery" width="100%">


### Template Based Scanning

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Nuclei | `PRIMARY` | Fast, template-driven vulnerability scanner | [GitHub](https://github.com/projectdiscovery/nuclei) |
| Nikto | `PRIMARY` | Classic web server scanner for misconfigurations and outdated software | [GitHub](https://github.com/sullo/nikto) |
| Jaeles | `OPTIONAL` | Signature-based web application testing framework | [GitHub](https://github.com/jaeles-project/jaeles) |
| Wapiti | `OPTIONAL` | Black-box web vulnerability scanner | [GitHub](https://github.com/wapiti-scanner/wapiti) |
| OWASP ZAP | `OPTIONAL` | Full-featured scanner with automation support | [Website](https://www.zaproxy.org) |
| Nmap NSE | `OPTIONAL` | Scripting engine for service-level checks | [Docs](https://nmap.org/nsedoc/) |
| Sn1per | `OPTIONAL` | Automated attack surface and recon framework | [GitHub](https://github.com/1N3/Sn1per) |

### XSS

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Dalfox | `PRIMARY` | Powerful XSS scanner and parameter analyzer | [GitHub](https://github.com/hahwul/dalfox) |
| XSStrike | `PRIMARY` | Advanced XSS detection suite with fuzzing | [GitHub](https://github.com/s0md3v/XSStrike) |
| Gxss | `PRIMARY` | Checks which parameters reflect input | [GitHub](https://github.com/KathanP19/Gxss) |
| kxss | `OPTIONAL` | Identifies reflected special characters | [GitHub](https://github.com/Emoe/kxss) |
| bxss | `OPTIONAL` | Blind XSS payload injector | [GitHub](https://github.com/ethicalhackingplayground/bxss) |
| DOMDig | `OPTIONAL` | DOM XSS scanner using a headless browser | [GitHub](https://github.com/fcavallarin/domdig) |

### SQL Injection

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| SQLmap | `PRIMARY` | Automatic SQL injection detection and exploitation | [GitHub](https://github.com/sqlmapproject/sqlmap) |
| Ghauri | `PRIMARY` | Advanced SQLi detection and exploitation tool | [GitHub](https://github.com/r0oth3x49/ghauri) |
| NoSQLMap | `OPTIONAL` | NoSQL database injection auditing | [GitHub](https://github.com/codingo/NoSQLMap) |
| BBQSQL | `OPTIONAL` | Blind SQL injection framework | [GitHub](https://github.com/Neohapsis/bbqsql) |
| Blisqy | `OPTIONAL` | Time-based blind SQLi in HTTP headers | [GitHub](https://github.com/JohnTroony/Blisqy) |

### SSRF / Open Redirect / LFI

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Interactsh | `PRIMARY` | Out-of-band interaction server for blind SSRF and more | [GitHub](https://github.com/projectdiscovery/interactsh) |
| SSRFmap | `PRIMARY` | Automatic SSRF fuzzer and exploitation tool | [GitHub](https://github.com/swisskyrepo/SSRFmap) |
| Nuclei | `PRIMARY` | SSRF, redirect and LFI templates | [GitHub](https://github.com/projectdiscovery/nuclei) |
| Oralyzer | `PRIMARY` | Open redirect analyzer | [GitHub](https://github.com/r0075h3ll/Oralyzer) |
| OpenRedireX | `PRIMARY` | Asynchronous open redirect fuzzer | [GitHub](https://github.com/devanshbatham/OpenRedireX) |
| Gopherus | `OPTIONAL` | Generates gopher payloads for SSRF exploitation | [GitHub](https://github.com/tarunkant/Gopherus) |
| DotDotPwn | `OPTIONAL` | Directory traversal fuzzer | [GitHub](https://github.com/wireghoul/dotdotpwn) |

### CORS / Headers / TLS

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Corsy | `PRIMARY` | CORS misconfiguration scanner | [GitHub](https://github.com/s0md3v/Corsy) |
| testssl.sh | `PRIMARY` | Tests TLS/SSL ciphers, protocols and known flaws | [GitHub](https://github.com/testssl/testssl.sh) |
| SSLyze | `PRIMARY` | Fast SSL/TLS configuration analyzer | [GitHub](https://github.com/nabla-c0d3/sslyze) |
| Nuclei | `OPTIONAL` | Header and misconfiguration templates | [GitHub](https://github.com/projectdiscovery/nuclei) |
| httpx | `OPTIONAL` | Bulk response header inspection | [GitHub](https://github.com/projectdiscovery/httpx) |
| shcheck | `OPTIONAL` | Security headers checker | [GitHub](https://github.com/santoru/shcheck) |
| Nikto | `OPTIONAL` | Checks for missing and insecure headers | [GitHub](https://github.com/sullo/nikto) |

### CMS Scanning

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| WPScan | `PRIMARY` | WordPress vulnerability scanner | [GitHub](https://github.com/wpscanteam/wpscan) |
| CMSeeK | `PRIMARY` | CMS detection and scanning suite | [GitHub](https://github.com/Tuhinshubhra/CMSeeK) |
| Droopescan | `PRIMARY` | Scanner for Drupal, SilverStripe and more | [GitHub](https://github.com/SamJoan/droopescan) |
| JoomScan | `PRIMARY` | OWASP Joomla vulnerability scanner | [GitHub](https://github.com/OWASP/joomscan) |
| CMSmap | `OPTIONAL` | Scanner for WordPress, Joomla, Drupal | [GitHub](https://github.com/dionach/CMSmap) |
| Nuclei | `OPTIONAL` | CMS-specific vulnerability templates | [GitHub](https://github.com/projectdiscovery/nuclei) |
| WhatWeb | `OPTIONAL` | CMS fingerprinting | [GitHub](https://github.com/urbanadventurer/WhatWeb) |

### Web Proxy

> **Note:** Burp, ZAP and Caido are GUI-based proxies. They are used for manual testing and are launched or checked rather than run as fully automated CLI scanners.

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Burp Suite | `PRIMARY` | Industry-standard intercepting proxy and testing platform (Community / Pro) | [Website](https://portswigger.net/burp) |
| OWASP ZAP | `PRIMARY` | Free, open-source intercepting proxy and scanner | [Website](https://www.zaproxy.org) |
| mitmproxy | `OPTIONAL` | Interactive, scriptable HTTPS proxy | [Website](https://mitmproxy.org) |
| Caido | `OPTIONAL` | Lightweight modern web security auditing toolkit | [Website](https://caido.io) |
| Proxify | `OPTIONAL` | Portable proxy for capturing and manipulating traffic | [GitHub](https://github.com/projectdiscovery/proxify) |
| HTTP Toolkit | `OPTIONAL` | Intercept, inspect and mock HTTP(S) traffic | [Website](https://httptoolkit.com) |

<img src="assets/divider.svg" alt="" width="100%">

<a name="module-5"></a>
<img src="assets/module-5.svg" alt="Module 5: Exploitation & Validation" width="100%">


> SQLi exploitation reuses the [SQL Injection](#sql-injection) tools (SQLmap, Ghauri) from Module 4.

### Auth / Brute Force

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Hydra | `PRIMARY` | Fast, parallelized login cracker for many protocols | [GitHub](https://github.com/vanhauser-thc/thc-hydra) |
| FFUF | `PRIMARY` | Web login and parameter brute-forcing | [GitHub](https://github.com/ffuf/ffuf) |
| Medusa | `OPTIONAL` | Parallel, modular login brute-forcer | [GitHub](https://github.com/jmk-foofus/medusa) |
| Hashcat | `OPTIONAL` | GPU-accelerated password recovery | [Website](https://hashcat.net/hashcat/) |
| John the Ripper | `OPTIONAL` | Versatile password cracker | [GitHub](https://github.com/openwall/john) |

### JWT Attacks

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| jwt_tool | `PRIMARY` | Toolkit for testing, tampering and cracking JWTs | [GitHub](https://github.com/ticarpi/jwt_tool) |
| jwt-hack | `OPTIONAL` | JWT decode, encode, crack and payload generation | [GitHub](https://github.com/hahwul/jwt-hack) |
| Hashcat | `OPTIONAL` | Cracks HS256/384/512 secrets (mode 16500) | [Website](https://hashcat.net/hashcat/) |
| John the Ripper | `OPTIONAL` | Alternative JWT secret cracking | [GitHub](https://github.com/openwall/john) |
| Nuclei | `OPTIONAL` | JWT misconfiguration templates | [GitHub](https://github.com/projectdiscovery/nuclei) |

### Out-of-Band (OOB)

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| Interactsh | `PRIMARY` | Open-source OOB interaction gathering (DNS, HTTP, SMTP) | [GitHub](https://github.com/projectdiscovery/interactsh) |
| Burp Collaborator | `OPTIONAL` | Burp's built-in OOB service | [Docs](https://portswigger.net/burp/documentation/collaborator) |
| Canarytokens | `OPTIONAL` | Generates tripwire tokens that alert on use | [Website](https://canarytokens.org) |
| DNSLog | `OPTIONAL` | Simple DNS/HTTP log service for blind testing | [Website](http://dnslog.cn) |
| RequestBin | `OPTIONAL` | Collects and inspects incoming HTTP requests | [Website](https://requestbin.com) |
| webhook.site | `OPTIONAL` | Instant unique URL for inspecting requests | [Website](https://webhook.site) |

### Exploit Search

| Tool | Tier | Description | Link |
|------|------|-------------|------|
| SearchSploit | `PRIMARY` | Offline CLI search for Exploit-DB | [GitLab](https://gitlab.com/exploit-database/exploitdb) |
| Nuclei | `PRIMARY` | CVE-based templates for validating known vulnerabilities | [GitHub](https://github.com/projectdiscovery/nuclei) |
| Metasploit Framework | `OPTIONAL` | Exploitation framework with a large module library | [GitHub](https://github.com/rapid7/metasploit-framework) |
| CVE-Search | `OPTIONAL` | Local CVE database search | [GitHub](https://github.com/cve-search/cve-search) |
| PoC-in-GitHub | `OPTIONAL` | Automatically indexed CVE proof-of-concepts on GitHub | [GitHub](https://github.com/nomi-sec/PoC-in-GitHub) |
| Vulners | `OPTIONAL` | Vulnerability intelligence database and CLI/API | [Website](https://vulners.com) |
| VulnCheck | `OPTIONAL` | Vulnerability intelligence and exploit data (API key required) | [Website](https://vulncheck.com) |

<img src="assets/divider.svg" alt="" width="100%">

<a name="module-6"></a>
<img src="assets/module-6.svg" alt="Wordlists" width="100%">


| Resource | Tier | Description | Link |
|----------|------|-------------|------|
| SecLists | `PRIMARY` | The security tester's companion: usernames, passwords, URLs, fuzzing payloads | [GitHub](https://github.com/danielmiessler/SecLists) |
| Assetnote Wordlists | `PRIMARY` | Automatically updated, real-world wordlists | [Website](https://wordlists.assetnote.io) |
| rockyou | `PRIMARY` | Classic leaked-password list (included in SecLists) | [SecLists](https://github.com/danielmiessler/SecLists/tree/master/Passwords/Leaked-Databases) |
| PayloadsAllTheThings | `OPTIONAL` | Payloads and bypass cheat sheets per vulnerability class | [GitHub](https://github.com/swisskyrepo/PayloadsAllTheThings) |
| FuzzDB | `OPTIONAL` | Attack patterns and discovery primitives | [GitHub](https://github.com/fuzzdb-project/fuzzdb) |
| OneListForAll | `OPTIONAL` | Merged mega wordlists for web fuzzing | [GitHub](https://github.com/six2dez/OneListForAll) |
| Commonspeak2 | `OPTIONAL` | Wordlists generated from real-world data | [GitHub](https://github.com/assetnote/commonspeak2) |
| Bo0oM fuzz.txt | `OPTIONAL` | Potentially dangerous files wordlist | [GitHub](https://github.com/Bo0oM/fuzz.txt) |
| Probable-Wordlists | `OPTIONAL` | Password wordlists sorted by popularity | [GitHub](https://github.com/berzerk0/Probable-Wordlists) |
| xato-net-10-million-passwords | `OPTIONAL` | 10 million real-world passwords | [SecLists](https://github.com/danielmiessler/SecLists/blob/master/Passwords/xato-net-10-million-passwords.txt) |

---

<img src="assets/divider.svg" alt="" width="100%">

## 🤝 Contributing

Contributions are welcome. To add a tool:

1. Fork the repository.
2. Add a row to the correct module table: `| Tool | Tier | Description | Link |`
3. Keep the description to one line and link the official repository or website.
4. Add only tools that are actively maintained and relevant to web application testing.
5. Open a Pull Request.

<a href="https://github.com/msaadraj/WAPT-Arsenal/graphs/contributors"><img src="https://contrib.rocks/image?repo=msaadraj/WAPT-Arsenal" alt="Contributors"></a>

## ⭐ Support

If WAPT Arsenal saves you time, a star helps other testers find it.

<a href="https://star-history.com/#msaadraj/WAPT-Arsenal&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=msaadraj/WAPT-Arsenal&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=msaadraj/WAPT-Arsenal&type=Date" alt="Star history" width="100%">
  </picture>
</a>

## ⚠️ Disclaimer

This repository is for **authorized security testing and educational purposes only**. Test only systems you own or have explicit written permission to assess. The maintainers are not responsible for misuse or damage. Every listed tool has its own license and terms; review them before use.

## 📄 License

Released under the [MIT License](LICENSE).

<br>

<div align="center">

<img src="assets/logo.svg" alt="WAPT Arsenal" width="340">

<br>

<sub>Created with care by <b>Muhammad Saad</b> · <a href="https://github.com/msaadraj">@msaadraj</a></sub>

<br><br>

<a href="#">⬆ Back to top</a>

</div>
