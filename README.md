# 🕵️‍♂️ Pentester
> A minimalist, security-focused Slack bot that brings essential SecOps and penetration testing tools right into your chat channels.

Built using **Node.js**, **Slack Bolt**, and **Socket Mode** for secure, real-time communication.

---

## ⚡ Core Sub-routines

Every command is explicitly isolated with a `/pentester-` prefix to guarantee zero collision within shared workspaces.

* **`/pentester-help`** Launches an interactive, block-rendered control panel outlining all system features.
* **`/pentester-payload [xss | sqli | reverse-shell]`** Instantly pulls common defensive check-strings and attack syntax cheat sheets.
* **`/pentester-decode [base64_string]`** Quickly translates obfuscated Base64 strings back into plaintext for safe analysis.
* **`/pentester-shodan [IP_address]`** Runs a localized asset triage to check external targets for dangerous open ports.
