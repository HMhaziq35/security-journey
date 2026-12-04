# Security Journey

## Completed
- **30 May 2026:** TryHackMe Pre Security learning path (certificate THM-IPERILQMHL)
- **13 July 2026:** TryHackMe Cyber Security 101 learning path (certificate THM-DIICIITAOO)

## In progress
- Junior Penetration Tester path, 85% complete, up to the LLM pentesting room

## Python projects
Seven beginner security tools: banner grabber, DNS lookup, HTTP status checker, IP tracker, port scanner, vulnerability checker, and web header analyzer.

See the [python-projects](https://github.com/HMhaziq35/python-projects) repo.

## Daily log

## 4 December 2026
- Completed the Python Building Scripts room on TryHackMe
- DVWA (medium): bypassed a command injection filter that blocked `;` by using `|` instead
- DVWA (medium): brute-forced the admin password with Hydra; the login delay slowed the attack but did not stop it
- OWASP Juice Shop: accessed the hidden admin section by typing its address (Admin Section challenge)
- OWASP Juice Shop: viewed another user's basket by changing a basket ID (View Basket challenge)
- Metasploitable: connected to an open NFS share and read its folders without logging in

## 3 December 2026
- Completed the Python Core Concepts room on TryHackMe
- DVWA: bypassed a Content Security Policy by loading a script from an allowed trusted domain (CSP Bypass)
- DVWA: generated the required token in the browser console (JavaScript challenge)
- OWASP Juice Shop: logged in as admin using a SQL injection in the login form (Login Admin)
- OWASP Juice Shop: logged in as admin using a weak password (Password Strength)
- Metasploitable: used the open Java RMI service on port 1099 to run code and get a session on the machine

## 2 December 2026
- Completed the DevSecOps Basics room on TryHackMe
- Practised reflected and stored XSS in DVWA
- Found the hidden `/ftp` folder in OWASP Juice Shop (Confidential Document challenge) and opened `acquisitions.md`
- Triggered an error page in OWASP Juice Shop's search with a single quote (Error Handling challenge)
- Accessed a VNC service (port 5900) on Metasploitable using a weak password, found with a password scanner

## 1 December 2026
- Completed the Blue Team Perspective room on TryHackMe
- Practised weak session IDs in DVWA
- Practised DOM-based XSS in OWASP Juice Shop and found the hidden challenge list on the Score Board
- Gained a command shell on Metasploitable through a distcc vulnerability using Metasploit, after fixing the callback address and switching to a simpler method on the second attempt

## 30 November 2026
- Completed the LLM Pentesting room on TryHackMe (Junior Penetration Tester path, now 85%+)
- Practised insecure CAPTCHA vulnerabilities on a DVWA lab
- Completed the admin section and confidential document challenges in OWASP Juice Shop
- Ran Metasploit's PostgreSQL login scanner against a lab VM and found a valid login with default credentials
