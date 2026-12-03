# Rejetto HFS: Weak Randomness Leads to Admin Takeover & CISA KEV (CVE-2026-61500)

- **What happened:** On November 30, 2026, CISA added a critical flaw (CVSS 9.8) in Rejetto HTTP File Server (HFS) versions `3.0.0` through `3.2.0` to its Known Exploited Vulnerabilities (KEV) catalog, giving federal agencies until December 3 to patch. Even though Rejetto fixed the bug back in July (`3.2.1`), attackers are actively exploiting unpatched servers to gain Remote Code Execution (RCE) and pivot into internal networks—including targeting Check Point Security Management servers.
- **New Concepts & Root Cause:**
  - **Cryptographically Weak PRNG (CWE-338):** Computers generate "random" numbers using math formulas called Pseudo-Random Number Generators (PRNGs). Basic ones (like JavaScript's `Math.random()`) are predictable and should never be used for security.
  - **The Bug:** By default, HFS used `Math.random()` to generate the secret key that signs administrator session cookies—and it also leaked outputs from that same generator during normal login requests. An attacker with no password can observe those outputs, figure out the secret key, forge their own admin cookie, and run arbitrary code using HFS's `server_code` feature.
- **Remediation:**
  1. **Patch:** Upgrade Rejetto HFS to version **3.2.1** or later (the latest release is **3.4.2**).
  2. **Temporary Workaround:** If you cannot patch immediately, manually set a strong, explicit `COOKIE_SIGN_KEYS` value so HFS stops falling back to `Math.random()`.
  3. **Forensic Triage:** Because CISA's KEV entry requires forensic triage, any internet-exposed HFS server running an older version should be checked for signs of compromise and lateral movement.
- **Why it caught my attention:** This is a completely different bug class from memory corruption—it's a cryptography failure. It also shows how a small, lightweight file-sharing tool can become an easy stepping stone for attackers to reach high-value enterprise infrastructure like firewall management servers.
- **The Takeaway:** Never use standard, non-cryptographic randomness for passwords, tokens, or session keys—and never ignore "minor" utility servers sitting on the edge of your network.

**Source:** [The Hacker News: Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html)
