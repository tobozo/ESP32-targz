# Security Policy

## Supported Versions

We actively patch security vulnerabilities in the latest release of **ESP32-targz**—everything older has been **deflated** and is no longer maintained.

| Version | Supported | Status |
| :--- | :--- | :--- |
| Latest (`main` / latest tag) | ✅ | Actively **inflating** features & security fixes |
| Older versions | ❌ | **Compressed** into history (upgrade required) |

---

## Reporting a Vulnerability

Found a way to make our buffers **burst** or **over-inflate**? No need to keep your lips **zipped** 🥁 full disclosure is welcome! Feel free to **unpack** the details right out in the open so everyone can see the pressure drop while we **pack** up a fix.

### How to Report
1. **Open a standard GitHub Issue** (or submit a Pull Request with a fix!). No need to fuss with private vulnerability reporting, we prefer our bugs **decompressed** in plain sight.
2. **Include the essentials** so we don't have to **extract** a mystery:
   * Target microcontroller (ESP32, ESP8266, RP2040) and filesystem (`LittleFS`, `SD`, `FFat`, etc.).
   * Steps to reproduce or a minimal proof-of-concept sketch.
   * Any malformed `.tar`, `.gz`, or `.tar.gz` payload that triggers the issue (e.g., zip bombs, path traversal, or heap exhaustion).

### What to Expect
* **Initial Response:** You will hear back within a few days 🤞 we won't leave your report **archived** in limbo.
* **Triage & Fix:** Once verified, we will work on a patch to relieve the pressure and push a new release.
* **Credit:** We happily credit researchers and contributors who help keep our streams safe (unless you prefer to stay **tarred** and anonymous).

---

## Security Best Practices for Users

Because embedded devices run with tight RAM and flash limits, keep these precautions in mind when handling untrusted archives:

* **Watch out for Zip Bombs:** Always call `setupFSCallbacks(targzTotalBytesFn, targzFreeBytesFn)` to stop an **inflating** archive from exhausting your partition.
* **Validate Paths:** Be cautious when unpacking archives from untrusted streams (HTTP/HTTPS/UDP) to avoid unintended file overwrites.
* **Check Memory Limits:** Pre-allocate your 36KB dictionary buffer early on memory-constrained boards (especially ESP8266) to avoid heap fragmentation crashes.
