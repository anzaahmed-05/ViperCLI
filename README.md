# ViperCLI — High-Speed Sequential Recon Suite

## Project Overview

**ViperCLI** is a Bash-based cybersecurity reconnaissance and vulnerability assessment tool designed to perform a structured, sequential assessment of a target domain or IP address.

The project combines several commonly used security and network-analysis utilities into a single command-line workflow. Instead of manually running multiple commands, ViperCLI executes the assessment phases in sequence, collects the results into a report, generates remediation recommendations, and can optionally use Google's Gemini API to create a professional HTML vulnerability assessment report.

> **Important:** ViperCLI must only be used against systems that you own or systems for which you have explicit authorization to perform security testing.

---

## Project Information

| Field                 | Details                                                 |
| --------------------- | ------------------------------------------------------- |
| **Project Name**      | ViperCLI — High-Speed Sequential Recon Suite            |
| **Developer**         | Anza Ahmed                                              |
| **Roll Number**       | IT-2K26-18                                              |
| **Project Type**      | Cybersecurity Reconnaissance & Vulnerability Assessment |
| **Language**          | Bash Shell Script                                       |
| **Interface**         | Command Line Interface (CLI)                            |
| **Primary Platform**  | Linux / Kali Linux                                      |
| **Assessment Type**   | Sequential Reconnaissance                               |
| **Reporting**         | TXT + Optional AI-generated HTML                        |
| **AI Integration**    | Google Gemini API                                       |
| **Current Demo Mode** | Enabled by default                                      |

---

## Purpose of the Project

The primary purpose of ViperCLI is to demonstrate how multiple cybersecurity reconnaissance and assessment tools can be integrated into one automated command-line security suite.

The project reduces the need to execute individual commands manually by providing a single workflow that performs:

1. Target identification
2. Host resolution
3. HTTP/HTTPS server profiling
4. Subdomain discovery
5. Port and service discovery
6. Web vulnerability assessment
7. Evidence collection
8. Automated remediation recommendations
9. Optional AI-assisted report generation

The project is particularly useful for **cybersecurity education, laboratory demonstrations, authorized security assessments, and understanding the reconnaissance phase of vulnerability assessment**.

---

# Key Features

## 1. Host Identification

ViperCLI starts by identifying the target and attempting to obtain host-resolution information.

In live mode, the script uses:

```bash
host "$TARGET"
```

This can provide information such as:

* DNS resolution
* IP addresses
* Hostname information
* DNS-related records returned by the system resolver

---

## 2. HTTP/HTTPS Server Profiling

The script checks both HTTP and HTTPS endpoints using `curl`.

Example operations include:

```bash
curl -I -L -s "http://$TARGET"
```

and:

```bash
curl -I -L -s "https://$TARGET"
```

The collected headers can reveal useful information such as:

* HTTP status code
* Web server type
* Server version
* Technology information
* Security headers
* Cookies
* Other HTTP response metadata

For example, a response may contain:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.41
X-Powered-By: PHP/7.4.3
```

---

## 3. Subdomain Discovery

ViperCLI integrates **assetfinder** to identify publicly discoverable subdomains.

The live command is:

```bash
assetfinder --subs-only "$TARGET"
```

Discovered subdomains are saved into:

```text
viper_results/<target>_subs.txt
```

This helps demonstrate the concept of **attack-surface discovery**, where security analysts identify additional hosts associated with a primary domain.

---

## 4. Nmap Port and Service Discovery

ViperCLI uses **Nmap** for network reconnaissance and service identification.

The script currently performs:

```bash
nmap -F \
    -sV \
    -Pn \
    --max-retries 1 \
    --min-rate 1000 \
    "$TARGET"
```

The options provide:

| Option            | Purpose                                             |
| ----------------- | --------------------------------------------------- |
| `-F`              | Fast scan of common ports                           |
| `-sV`             | Detect service/version information                  |
| `-Pn`             | Treat host as online and skip normal host discovery |
| `--max-retries 1` | Reduce retransmission attempts                      |
| `--min-rate 1000` | Request a faster packet transmission rate           |

Nmap results can identify:

* Open ports
* Port states
* Services
* Service versions
* Network attack surface

Example:

```text
PORT      STATE SERVICE VERSION
21/tcp    open  ftp     vsftpd 2.3.4
22/tcp    open  ssh     OpenSSH 7.2p2 Ubuntu
80/tcp    open  http    Apache httpd 2.4.41
443/tcp   open  https   Apache httpd 2.4.41
```

---

## 5. Nikto Web Vulnerability Assessment

ViperCLI integrates **Nikto** for basic web-server security assessment.

The script uses:

```bash
nikto \
    -h "http://$TARGET" \
    -Tuning 1,b \
    -Display V \
    -nointeractive \
    -maxtime 45s \
    -timeout 3
```

Nikto can identify potentially interesting web-server observations such as:

* Missing security headers
* Insecure configurations
* Server information disclosure
* Potentially outdated software
* Web-server configuration issues

The output is incorporated into the main ViperCLI report.

---

# 6. Automated Remediation Engine

One of the important features of ViperCLI is its basic rule-based remediation engine.

After collecting scan evidence, the script searches the report for specific indicators.

For example:

### HTTP Detection

If port 80 is detected:

```text
HIGH: HTTP service detected. Enforce HTTPS and redirect HTTP traffic to TLS.
```

### SSH Detection

If port 22 is detected:

```text
HIGH: SSH service exposed. Restrict access and prefer key-based authentication.
```

### FTP Detection

If port 21 is detected:

```text
HIGH: Plain FTP service detected. Replace FTP with SFTP or another encrypted transfer mechanism.
```

### Web Security Headers

The script can also recommend improvements relating to:

* X-Frame-Options
* Content-Security-Policy
* HttpOnly cookies
* Server banner disclosure

This demonstrates how raw reconnaissance data can be converted into actionable security recommendations.

---

# 7. Gemini AI Report Generation

ViperCLI optionally integrates the **Google Gemini API** to transform the collected evidence into a professional HTML security assessment report.

The API key is read from the environment:

```bash
GEMINI_API_KEY="${GEMINI_API_KEY:-}"
```

This is preferable to hard-coding an API key directly into the script.

The configured model is:

```bash
GEMINI_MODEL="gemini-3.6-flash"
```

The AI prompt instructs the model to:

* Analyze only collected evidence
* Avoid inventing vulnerabilities
* Distinguish confirmed findings from potential risks
* Assign conservative severity levels
* Explain evidence
* Describe impact
* Provide remediation
* Explain scan limitations
* Generate standalone HTML
* Embed CSS
* Avoid external dependencies
* Produce a professional security-assessment layout

The generated report can include:

* Executive summary
* Overall security posture
* Attack-surface summary
* Open ports
* Services
* Web observations
* Subdomain findings
* Vulnerability findings
* Severity ratings
* Evidence
* Impact
* Remediation
* Hardening recommendations
* Scan limitations
* Conclusion

---

# 8. Demo Mode

ViperCLI includes a dedicated classroom demonstration mode:

```bash
DEMO_MODE=true
```

When enabled, the script does not perform the corresponding live reconnaissance operations. Instead, it generates simulated findings.

For example:

```text
21/tcp    open  ftp     vsftpd 2.3.4
22/tcp    open  ssh     OpenSSH 7.2p2 Ubuntu
80/tcp    open  http    Apache httpd 2.4.41
443/tcp   open  https   Apache httpd 2.4.41
```

Demo mode is useful when presenting the project in a classroom or laboratory environment because the workflow can be demonstrated without scanning an external system.

To perform an authorized live assessment:

```bash
DEMO_MODE=false
```

---

# Tools and Technologies Used

## Bash

**Bash** is the primary programming language used to build ViperCLI.

Bash is responsible for:

* User input
* Control flow
* Conditional logic
* File handling
* Tool execution
* Report generation
* Environment variables
* Automation

---

## Host

The `host` utility is used for basic DNS and hostname resolution.

Purpose:

```text
Host/DNS identification
```

---

## cURL

`curl` is used for HTTP and HTTPS communication.

Purpose:

```text
HTTP/HTTPS server profiling
HTTP header collection
API communication
```

It is also used to communicate with the Gemini API.

---

## Assetfinder

**assetfinder** is used for subdomain discovery.

Purpose:

```text
Subdomain enumeration
Attack-surface discovery
```

---

## Nmap

**Nmap** is used for network and service discovery.

Purpose:

```text
Port scanning
Service detection
Version identification
Network reconnaissance
```

---

## Nikto

**Nikto** is used for web-server security assessment.

Purpose:

```text
Web-server assessment
Security-header observations
Configuration checks
Potential vulnerability identification
```

---

## jq

`jq` is used to process JSON returned by the Gemini API.

Example:

```bash
jq -r '.steps[]?
```

Purpose:

```text
JSON parsing
API response extraction
HTML report extraction
```

---

## Python 3

Python is used for constructing a JSON request payload for the Gemini API.

The script uses Python to safely encode the AI prompt into JSON rather than manually constructing JSON strings.

---

## Google Gemini API

The Gemini API provides optional AI-assisted report generation.

Purpose:

```text
Evidence analysis
Security report generation
Finding organization
Severity classification
Remediation recommendations
HTML report generation
```

---

# System Workflow

The overall ViperCLI workflow can be represented as:

```text
                 ┌──────────────────────┐
                 │      User Input      │
                 │ Domain / IP Address  │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Target Normalization │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Host Identification  │
                 │       host           │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ HTTP/HTTPS Profiling │
                 │        curl          │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Subdomain Discovery  │
                 │     assetfinder      │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Port/Service Scan   │
                 │        Nmap          │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Web Assessment       │
                 │       Nikto          │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Evidence Collection  │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Remediation Engine   │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Gemini AI Reporting  │
                 │      Optional        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ TXT + HTML Reports   │
                 └──────────────────────┘
```

---

# Project Phases

ViperCLI is divided into seven major phases.

### Phase 1 — Host Target Identification

Determines basic information about the supplied target.

### Phase 2 — Web Server Identity Analysis

Collects HTTP/HTTPS response headers and server information.

### Phase 3 — Subdomain Surface Evaluation

Attempts to discover subdomains using assetfinder.

### Phase 4 — Nmap Port & Service Detection

Identifies accessible network services and versions.

### Phase 5 — Web Vulnerability Assessment

Uses Nikto to assess the HTTP service.

### Phase 6 — Automated Remediation

Analyzes collected evidence and generates basic security recommendations.

### Phase 7 — AI Vulnerability Report

Optionally sends the collected evidence to Gemini to generate a professional HTML report.

---

# Output Files

ViperCLI creates a directory:

```text
viper_results/
```

The main output files are:

```text
viper_results/
├── <target>_viper_report.txt
├── <target>_subs.txt
├── <target>_viper_report.html
└── <target>_gemini_debug.json
```

## Raw Text Report

The TXT report contains the complete collected evidence and remediation recommendations.

Example:

```text
viper_results/example.com_viper_report.txt
```

## Subdomain File

The discovered subdomains are stored separately:

```text
viper_results/example.com_subs.txt
```

## AI HTML Report

When Gemini reporting is enabled and successful:

```text
viper_results/example.com_viper_report.html
```

## Gemini Debug File

If Gemini returns an unexpected response, the raw API response can be stored for troubleshooting:

```text
viper_results/example.com_gemini_debug.json
```

## Prerequisites

Before running ViperCLI, make sure the following requirements are available on the Kali Linux system.

### Operating System

ViperCLI is designed primarily for:

* Kali Linux
* Debian-based Linux distributions
* Ubuntu and other Linux distributions with Bash support

Kali Linux is recommended because most cybersecurity tools required by the project are readily available.

### Required Software

The following tools are required for the complete ViperCLI workflow:

| Tool            | Purpose                                           |
| --------------- | ------------------------------------------------- |
| **Bash**        | Main scripting language and execution environment |
| **host**        | DNS and host resolution                           |
| **curl**        | HTTP/HTTPS requests and Gemini API communication  |
| **assetfinder** | Subdomain discovery                               |
| **Nmap**        | Port and service discovery                        |
| **Nikto**       | Web-server vulnerability assessment               |
| **jq**          | JSON response parsing                             |
| **Python 3**    | Gemini API JSON payload generation                |

### Check Prerequisites

You can verify whether the required commands are installed by running:

```bash
command -v bash
command -v host
command -v curl
command -v assetfinder
command -v nmap
command -v nikto
command -v jq
command -v python3
```

You can also check the installed versions:

```bash
bash --version
curl --version
nmap --version
nikto -Version
jq --version
python3 --version
```

### Installing Common Kali Linux Dependencies

Update the package repository:

```bash
sudo apt update
```

Install the standard dependencies:

```bash
sudo apt install -y bash curl dnsutils nmap nikto jq python3
```

> **Note:** `host` is provided by the `dnsutils` package on Debian/Kali systems.

### Assetfinder

ViperCLI requires `assetfinder` for subdomain discovery.

Verify that it is available:

```bash
assetfinder --help
```

If it is not installed, install it according to the current assetfinder project instructions or your preferred Kali-compatible installation method.

### Python Requirement

Python 3 is required by the Gemini report-generation component to safely create the JSON request payload.

Verify:

```bash
python3 --version
```

### Gemini API Requirement

Gemini AI report generation is optional.

If you want to use the AI-generated HTML report, you need:

1. A valid Gemini API key.
2. Internet connectivity.
3. `curl`.
4. `jq`.
5. Python 3.

Set the API key as an environment variable:

```bash
export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

Do **not** place your API key directly inside `README.md` or commit it to a public Git repository.

### Minimum Requirements

For the basic ViperCLI workflow:

```text
Kali Linux
Bash
host
curl
assetfinder
Nmap
Nikto
jq
Python 3
```

For AI-powered HTML reporting:

```text
Internet connection
Gemini API key
curl
jq
Python 3
```

### Authorization Requirement

ViperCLI is a cybersecurity reconnaissance and assessment tool.

Before using live mode, ensure that you have explicit authorization to assess the target.

For classroom demonstrations, the project provides:

```bash
DEMO_MODE=true
```

For an authorized live assessment:

```bash
DEMO_MODE=false
```

Never scan systems, domains, or IP addresses without appropriate authorization.


---

# Installation

ViperCLI requires a Linux-based environment with Bash and the required security utilities installed.

Recommended environments include:

* Kali Linux
* Ubuntu
* Debian
* Other compatible Linux distributions

Install the major dependencies using the appropriate package manager for your operating system.

Typical tools required are:

```text
bash
host
curl
assetfinder
nmap
nikto
jq
python3
```

---

# Configuration

## Demo Mode

The script contains:

```bash
DEMO_MODE=true
```

For classroom demonstration:

```bash
DEMO_MODE=true
```

For an authorized live assessment:

```bash
DEMO_MODE=false
```

---

## Gemini API Configuration

The API key should be supplied through an environment variable.

Example:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

Then execute ViperCLI.

Do **not** commit API keys into GitHub or other public repositories.

---

# Running the Project

Make the script executable:

```bash
chmod +x vipercli.sh
```

Run it:

```bash
./vipercli.sh
```

The program asks:

```text
[?] Enter Target Domain Name or IP Address:
```

Enter an authorized target.

For example, in a controlled laboratory environment:

```text
example.local
```

The program then executes the assessment phases sequentially.

---

# Example Execution

A typical execution looks like:

```text
[*] Verifying tool installations...

[+] host found
[+] curl found
[+] assetfinder found
[+] nmap found
[+] nikto found

[?] Enter Target Domain Name or IP Address: example.local

[+] ViperCLI scan initiated for: example.local

[->] Phase 1: Host Target Identification...
[->] Phase 2: Web Server Identity Analysis...
[->] Phase 3: Subdomain Surface Evaluation...
[->] Phase 4: Nmap Port & Service Detection...
[->] Phase 5: Web Vulnerability Assessment...
[->] Phase 6: Compiling Mitigation Recommendations...
[->] Phase 7: Generating AI Vulnerability Assessment Report...

[✓] ViperCLI assessment completed.
```

---

# Security Methodology

ViperCLI follows a simplified reconnaissance-to-reporting methodology:

```text
Reconnaissance
      ↓
Information Collection
      ↓
Attack Surface Identification
      ↓
Service Discovery
      ↓
Web Assessment
      ↓
Evidence Collection
      ↓
Risk Interpretation
      ↓
Remediation
      ↓
Security Report
```

The objective is not simply to find open ports or technologies, but to demonstrate how reconnaissance evidence can be converted into security observations and defensive recommendations.

---

# Severity Model

The AI reporting instructions use five severity categories:

| Severity          | Meaning                                                               |
| ----------------- | --------------------------------------------------------------------- |
| **Critical**      | Extremely serious security issue with potentially severe consequences |
| **High**          | Significant security risk requiring prompt attention                  |
| **Medium**        | Security weakness that should be addressed                            |
| **Low**           | Lower-impact security issue or hardening opportunity                  |
| **Informational** | Observation that may be useful for security awareness                 |

ViperCLI instructs the AI to use conservative severity ratings and avoid claiming exploitation unless evidence explicitly demonstrates it.

---

# Important Limitations

ViperCLI is a reconnaissance and assessment automation project, not a complete penetration-testing framework.

Important limitations include:

* Nmap currently uses a fast/common-port scan rather than a full `-p-` scan.
* Subdomain discovery depends on assetfinder's available sources.
* Nikto primarily evaluates the HTTP endpoint configured by the script.
* Automated remediation is rule-based and limited to recognized evidence patterns.
* AI-generated findings depend on the quality and completeness of collected evidence.
* AI output should be reviewed by a qualified security professional.
* A detected service does not automatically mean the service is vulnerable.
* A missing security header does not necessarily represent an exploitable vulnerability.
* ViperCLI does not perform exploitation.
* Results can vary depending on network configuration, firewall rules, DNS configuration, and target availability.

---

# Responsible Use

ViperCLI is intended for:

* Cybersecurity education
* Authorized penetration-testing laboratories
* Security research
* Defensive assessments
* Classroom demonstrations
* Systems owned by the tester
* Systems for which explicit authorization has been obtained

Never use ViperCLI against unauthorized targets.

Unauthorized scanning can violate organizational policies, terms of service, or applicable laws.

---

# Project Structure

A recommended project structure is:

```text
ViperCLI/
│
├── vipercli.sh
│
├── README.md
│
└── viper_results/
    ├── target_viper_report.txt
    ├── target_subs.txt
    ├── target_viper_report.html
    └── target_gemini_debug.json
```

---

# Educational Objectives

This project demonstrates practical understanding of several cybersecurity concepts:

### Linux Security Tools

Students learn how security utilities can be automated from Bash.

### Network Reconnaissance

The project demonstrates how open ports and services contribute to an organization's attack surface.

### Web Security

HTTP headers, server banners, cookies, and web-server configuration are examined.

### Subdomain Enumeration

The project demonstrates how additional internet-facing hosts can expand an organization's attack surface.

### Vulnerability Assessment

Nikto results demonstrate how automated security tools can identify potential web-server weaknesses.

### Automation

Multiple independent security tools are combined into a single sequential workflow.

### Security Reporting

Raw technical evidence is converted into a structured security report.

### AI-Assisted Cybersecurity

Gemini is used to organize evidence into a professional report while being instructed not to invent vulnerabilities.

---

# Future Improvements

Possible future versions of ViperCLI could include:

* Full TCP port scanning
* Optional UDP scanning
* More advanced service detection
* HTTPS certificate analysis
* TLS configuration assessment
* WhatWeb integration
* SSLScan integration
* More advanced subdomain enumeration
* DNS record enumeration
* Automatic evidence packaging
* CVE correlation
* CVSS-based scoring
* JSON output
* CSV output
* Improved HTML dashboards
* Parallelized scanning
* Configurable scan profiles
* Better error handling
* Scan timestamps and unique session IDs
* More advanced remediation rules
* Historical scan comparison
* Authentication-aware web testing
* Modular plugin architecture

---

# Disclaimer

ViperCLI is provided as an educational and defensive security assessment project.

The developer is not responsible for misuse of the tool. Users are responsible for ensuring that they have appropriate authorization before scanning or assessing any target.

**Only scan systems that you own or have explicit permission to test.**

---

# Author

**Anza Ahmed**
**Roll Number:** IT-2K26-18

**Project:** ViperCLI — High-Speed Sequential Recon Suite

---

# Conclusion

ViperCLI demonstrates how a collection of standard cybersecurity tools can be integrated into a single Bash-based reconnaissance workflow.

The project combines **host identification, HTTP/HTTPS profiling, subdomain discovery, Nmap service discovery, Nikto web assessment, automated remediation, and optional Gemini AI reporting** into one sequential command-line application.

Its main educational value is showing the complete flow from **target identification → reconnaissance → evidence collection → security analysis → remediation → professional reporting**.

ViperCLI therefore serves as a practical demonstration of cybersecurity automation, Linux scripting, network reconnaissance, web security assessment, and AI-assisted security reporting.
