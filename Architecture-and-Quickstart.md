# System Memory Manager Wiki — Architecture & Quickstart

## Architecture & Exclusion Shield

- **Privilege Escalation:** Supports User, Administrator, SYSTEM, and TrustedInstaller token acquisition for protected system working sets.
- **Zero-Eviction Guarantee:** Before global cache/standby flushes, excluded processes are shielded from passive `SystemFileCache` aging and working-set trimming.
- **Download:** [Latest Permanent Release](https://github.com/ShinraBanshouNoRyuushin/System-Memory-Manager/releases/latest).

