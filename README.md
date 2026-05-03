OWASP Top 10 CTF Lab DVWA Vulnerability Exploitation & Remediation
Domain: Application Security | Penetration Testing | Vulnerability Management
Tools: DVWA · Kali Linux · Burp Suite · wfuzz · Apache · MariaDB · PHP
OWASP Coverage: A01, A03, A07 (Injection, Broken Access Control, Auth Failures)
Difficulty: Beginner–Intermediate
Date Completed: May 2, 2026


Project Overview
This project demonstrates hands-on exploitation and remediation of six web application vulnerabilities using Damn Vulnerable Web Application (DVWA) deployed on Kali Linux. Each vulnerability was manually exploited at Low security level to understand the attack mechanism, then analyzed for real-world impact and documented with developer-facing remediation guidance.

The lab follows the same attack-then-defend structure used in professional penetration testing engagements exploit the vulnerability, understand what data or access was gained, and explain how a developer would fix it without slowing the team down.

All exploitation was performed in an isolated local lab environment. No live systems were targeted.


Environment Setup
Component
Details
Host OS
Windows (Personal PC - 32GB DDR5 RAM)
Virtualization
Oracle VirtualBox
Guest OS
Kali Linux (6GB RAM allocated)
Web Server
Apache 2
Database
MariaDB 11.8.6
PHP Version
8.4.20
Vulnerable App
DVWA (Damn Vulnerable Web Application) cloned from GitHub
Proxy Tool
Burp Suite Community Edition 2026.3.2
Fuzzing Tool
wfuzz 3.1.0
Security Level
Low (all defenses disabled for exploitation phase)



Vulnerabilities Exploited
1. SQL Injection - OWASP A03:2021 Injection
What it is: The application passes user input directly into SQL queries without sanitization, allowing an attacker to manipulate the query logic.

How it was exploited:

Confirmed vulnerability with a single apostrophe ' caused a database error and blank page response
Extracted all user records with 1' OR '1'='1 returned every row in the users table
Dumped all usernames and password hashes with 1' UNION SELECT user, password FROM users#

Data extracted: Full credential dump including admin, gordonb, 1337, pablo, and smithy all with MD5 password hashes. The admin hash (5f4dcc3b5aa765d61d8327deb882cf99) instantly resolves to password via any hash lookup tool.

Remediation: Parameterized queries (prepared statements) the query structure and user input are sent to the database separately, preventing input from being interpreted as executable SQL.


2. Brute Force — OWASP A07:2021 Identification and Authentication Failures
What it is: The login form has no rate limiting, account lockout, or CAPTCHA, allowing automated password guessing at machine speed.

How it was exploited:

Used wfuzz with a targeted 8-password wordlist against the brute force login form
Configured session cookie to authenticate the fuzzing requests
wfuzz processed all 8 passwords in 0.023 seconds at 339 requests/second
Successfully identified password as the valid credential: 7 failures filtered, 1 success returned

Remediation: Account lockout after 3–5 failed attempts, rate limiting per IP, and multi-factor authentication. All three together make brute force attacks practically infeasible.


3. Command Injection — OWASP A03:2021 Injection
What it is: The application passes user input directly to OS shell commands without sanitization, allowing an attacker to chain additional commands using shell operators.

How it was exploited:

Confirmed normal functionality with 127.0.0.1 standard ping response
Injected 127.0.0.1 && whoami — server returned www-data (Apache web server account)
Injected 127.0.0.1 && cat /etc/passwd full server user account file dumped including root, all service accounts, and the kali user with home directory and shell path

Remediation: Input validation using a whitelist approach only accepts valid IP address formats (regex: ^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$) and reject any input containing shell operators (&&, ;, |, backticks).


4. Cross-Site Scripting (Reflected) — OWASP A03:2021 Injection
What it is: The application reflects unsanitized user input back in the HTTP response, allowing JavaScript injection that executes in the victim's browser.

How it was exploited:

Injected <script>alert('XSS')</script>  browser executed the script and displayed an alert box
Injected <script>alert(document.cookie)</script> browser displayed the full session cookie: PHPSESSID=38d0a30d832ae99e8c66bfb2d078a029; security=low

Real-world impact: In a live attack, the script would silently send the session cookie to an attacker-controlled server using document.location, enabling session hijacking without the victim ever knowing.

Remediation: Output encoding (convert < to &lt; and > to &gt; before rendering in HTML) and the HttpOnly flag on session cookies to prevent JavaScript from accessing cookie values.


5. Cross-Site Scripting (Stored) — OWASP A03:2021 Injection
What it is: Malicious scripts are permanently stored in the application database and execute automatically for every user who loads the affected page no link-clicking required.

How it was exploited:

Submitted <script>alert(document.cookie)</script> as a guestbook message
Script was stored in the database and executed immediately on page load
Every subsequent visitor would have their session cookie exposed automatically

Key difference from Reflected XSS: Reflected XSS requires tricking each victim into clicking a crafted link — one victim at a time. Stored XSS executes for every visitor automatically and persistently until the entry is deleted from the database. One injection, unlimited victims.

Remediation: Input validation before database storage, output encoding on render, HttpOnly cookie flag, and a Content Security Policy (CSP) header restricting which scripts the browser is permitted to execute.


6. Local File Inclusion (LFI) — OWASP A01:2021 Broken Access Control
What it is: The application uses a user-supplied parameter to determine which file to load without validating the input, allowing an attacker to traverse the directory structure and read arbitrary files.

How it was exploited:

Normal functionality observed: ?page=file1.php loads legitimate content
Replaced with path traversal payload: ?page=../../../../../../etc/passwd
Full /etc/passwd file returned all system user accounts, home directories, shell types, and service accounts exposed

Note: Remote File Inclusion (RFI) was not exploitable in this environment because allow_url_include is disabled in PHP 8.4 a correct security configuration documented as a positive finding.

Remediation: Whitelist approach — only permit specific known filenames and reject all other input. Never pass raw user-supplied values to file system functions. Implement path canonicalization checks to detect traversal sequences.


Troubleshooting Log
This section documents every issue encountered during setup and exploitation included deliberately to demonstrate real-world problem-solving and lab debugging skills.
Issue 1 — DVWA not available as apt package
Error: sudo apt install dvwa returned command not found
Cause: DVWA is not packaged in Kali's apt repositories
Fix: Manually installed dependencies (Apache, PHP, MariaDB) then cloned DVWA directly from GitHub: sudo git clone https://github.com/digininja/DVWA /var/www/html/dvwa
Issue 2 — Kali VM RAM exhaustion / complete freeze
Error: Kali Linux became completely unresponsive during Burp Suite Intruder attack with rockyou.txt
Cause: Default VirtualBox RAM allocation was 2048MB (2GB) insufficient to run Apache, MariaDB, Firefox, Burp Suite, and a 14-million-entry wordlist iteration simultaneously
Fix: Powered off VM (lost saved state), increased RAM allocation to 6144MB (6GB) in VirtualBox settings, restarted fresh. Confirmed with free -h: 5.8Gi total, 4.0Gi free
Lesson: Kali Linux needs minimum 4GB RAM for security tooling. 6–8GB recommended when running Burp Suite alongside a local web server.
Issue 3 — Burp Suite proxy not intercepting Firefox traffic
Error: Firefox requests were not appearing in Burp Suite's Intercept or HTTP History tabs
Cause: Firefox bypasses proxy settings for localhost addresses by default
Fix: Navigated to about:config in Firefox, set network.proxy.allow_hijacking_localhost to true. Also disabled captive portal checks (network.captive-portal-service.enabled and network.connectivity-service.enabled set to false) to prevent background Firefox requests from clogging the intercept queue
Issue 4 — DVWA security level reset to Impossible after database reset
Error: After resetting the database to clear a lockout, DVWA security level changed from Low to Impossible
Cause: Database reset wipes all session and configuration data including the security level setting
Fix: After every database reset, log back in and manually navigate to DVWA Security to re-set the level to Low
Issue 5 — Hydra false positives on brute force
Error: Hydra reported 8–16 valid passwords found when only 1 correct password exists
Cause: Without a properly authenticated session cookie, DVWA redirects unauthenticated requests to the login page instead of showing the "Username and/or password incorrect" failure message. Hydra never sees the failure string and treats every redirect as a success
Fix: Switched to wfuzz which handles session cookies more cleanly via the -b flag, allowing correct failure string matching and accurate single-result output
Issue 6 — Burp Suite Intruder rate limited (Community Edition)
Observation: Burp Suite Community Edition throttles Intruder attacks significantly compared to the Pro version
Lesson: For production penetration testing, Burp Suite Pro is the industry standard. Community Edition is sufficient for lab learning but not professional engagements.


Key Technical Takeaways
SQL Injection remains the most critical web vulnerability — a single unsanitized input field can expose an entire database including hashed credentials
MD5 is not a secure hashing algorithm — the admin password hash cracked instantly via lookup table. Bcrypt, Argon2, or scrypt should be used for password storage
Session cookies without HttpOnly are trivially stealable — both Reflected and Stored XSS demonstrated live cookie theft in a single script tag
Stored XSS is categorically more dangerous than Reflected XSS — persistent storage in the database means every future visitor is a victim without any attacker interaction
File format matters for LFI — path traversal with ../../ sequences can reach any file the web server process has permission to read, well outside the intended web root
Tool configuration errors produce misleading results — Hydra's false positives demonstrated that incorrect failure string configuration is a real-world analyst pitfall, not just a lab inconvenience
RAM allocation is a real operational constraint — security tooling is resource-intensive. Proper VM sizing is part of lab design, not an afterthought


Repository Structure
owasp-top10-dvwa-lab/

│

├── README.md                                          ← This file

├── Bryan_Sykes_OWASP_Top10_Lab_Documentation.docx    ← Full technical report

│

└── screenshots/

    ├── 01-dvwa-homepage.png

    ├── 02-dvwa-security-low.png

    ├── 03-sqli-error-confirmation.png

    ├── 04-sqli-data-extraction.png

    ├── 05-sqli-password-hash-dump.png

    ├── 06-bruteforce-wfuzz-success.png

    ├── 07-command-injection-normal-ping.png

    ├── 08-command-injection-whoami.png

    ├── 09-command-injection-passwd-dump.png

    ├── 10-xss-reflected-alert.png

    ├── 11-xss-reflected-cookie-theft.png

    ├── 12-xss-stored-normal-entry.png

    ├── 13-xss-stored-cookie-theft.png

    └── 14-lfi-passwd-file-read.png


Skills Demonstrated
Manual web application vulnerability exploitation (no automated scanners)
SQL injection error-based confirmation, OR-based data extraction, UNION-based credential dumping
Brute force attack configuration and session-authenticated fuzzing with wfuzz
OS command injection via shell operator chaining
Reflected and Stored XSS with live session cookie theft proof of concept
Local File Inclusion via path traversal
Burp Suite proxy configuration and HTTP traffic interception
Lab environment troubleshooting RAM allocation, proxy configuration, tool false positive analysis
Developer-facing vulnerability remediation documentation


Notes
All exploitation conducted in an isolated local lab environment, no live systems were targeted
DVWA intentionally contains these vulnerabilities for educational purposes
Remote File Inclusion (RFI) was not exploitable, PHP 8.4's allow_url_include is disabled by default, which is documented as a correct security configuration
Security level was set to Low throughout to demonstrate raw vulnerability mechanics



Part of an ongoing cybersecurity portfolio. Additional projects cover AWS GuardDuty cloud threat detection, AI model supply chain risk assessment, Security Onion SIEM detection engineering, and GRC framework assessments.

