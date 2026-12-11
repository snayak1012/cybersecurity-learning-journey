# Room: Offensive Security Intro (FakeBank) — TryHackMe

## Objective
Identify hidden web directories on the FakeBank application and perform an unauthorized funds transfer.

## Steps Taken
1. **Directory Enumeration:** Used a directory brute-forcing tool (`dirb` / `gobuster`) with a wordlist to discover hidden endpoints on the web server.
2. **Discovery:** Found an unlinked administrative transfer page at `/bank-transfer`.
3. **Exploitation:** Navigated directly to the `/bank-transfer` URL and transferred **$2,000** into the target bank account without requiring authentication.

## Key Security Takeaways
- **Security through Obscurity fails:** Simply hiding a URL or leaving it unlinked from the main navigation does not protect it from automated directory scanners.
- **Remediation:** Sensitive endpoints like `/bank-transfer` must enforce strict server-side authentication and role-based authorization checks before processing requests.
