# WP Rocket: Critical Unauthenticated RCE Under Active Attack (CVE-2026-125812)

- **What happened:** A critical vulnerability (CVSS 9.8) was discovered in WP Rocket, a premium WordPress caching plugin installed on over 5.5 million websites. It affects versions `3.15` through `3.24.1` when specific optimization features are turned on. The developers patched it on November 19 (`3.24.2`), and automated attacks began hitting unpatched sites less than a week later on November 25.
- **New Concepts & Root Cause:**
  - **Path Traversal (CWE-22):** A flaw where an attacker manipulates file paths to read or write files outside the folder a program is supposed to stay inside.
  - **The Bug:** When *LazyLoad for CSS background images* or *Self-host Google Fonts* is enabled, WP Rocket downloads external files to cache them locally. Weak URL validation lets an unauthenticated attacker trick the plugin into downloading a malicious file from their own server and saving it as an executable PHP file (`wp-media-*.php`) inside the web root. The attacker then visits that file to run code and take over the site.
- **Remediation:**
  1. **Patch:** Update WP Rocket to version **3.24.2** or later.
  2. **Quick Workaround:** Disable both *LazyLoad for CSS background images* and *Self-host Google Fonts* in WP Rocket settings (WP Rocket also released a free helper plugin to turn them off in bulk).
  3. **Hunt for Backdoors:** Updating does not remove files already planted. Admins must check `wp-content/uploads/`, `wp-content/wp-rocket-config/`, and `wp-content/` for rogue `wp-media-*.php` files.
- **Why it caught my attention:** Unlike the core engine memory bugs I studied earlier (PHP2Shell, Java4Shell), this is a classic web app vulnerability. It also highlights a sneaky real-world problem: because WP Rocket is a paid plugin, sites with expired licenses don't get automatic updates and stay exposed even after a fix drops.
- **The Takeaway:** Patching alone isn't enough once active exploitation starts—if a site was exposed after November 25, you have to assume breach and hunt for leftover web shells.

**Source:** [WP Rocket: Security Advisory and Mitigation Steps for CVE-2026-125812](https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/)
