# Literature Review

This page tracks prior work relevant to AI-assisted vulnerability triage for industrial control systems, and where the gaps are that this project addresses.

## ANDVI: Automated Network Device and Vulnerability Identification in SCADA/ICS by Passive Monitoring
**Citation:** Al Ghazo, A. T., & Kumar, R. (2024). *IEEE Transactions on Systems, Man, and Cybernetics: Systems*, 54(4), 2539–2550.
https://doi.org/10.1109/TSMC.2023.3345254

**What it is:** A passive network-monitoring approach that identifies ICS devices (PLCs, HMIs, SCADA stations) and automatically links them to known vulnerabilities.

**What they did:**
- Identifies devices passively (only listening to traffic) since active scanning has previously crashed PLCs and disrupted physical operations.
- Fingerprints devices using control hierarchy (who talks to whom) plus consistent features.
- Automatically cross-references identified devices against the CVE database and the NVD to produce a ranked list of known vulnerabilities per device.
- Validated on a real water treatment testbed and a simulated Siemens PLC network, with 100% device identification accuracy.

**Limitations relevant to our project:**
- Stops at identification and severity scoring — does not validate whether a matched vulnerability causes real operational impact when triggered.
- Relevance is based on device identity alone, not on observed traffic behavior or reproduced attack outcomes.
- Does not compare vulnerability relevance across different industrial protocols (e.g., CIP/EtherNet-IP vs. Modbus).

**Why it matters:** ANDVI (Automated Network Device and Vulnerability Identification) shows traffic analysis can identify devices and known vulnerabilities for them but stops short of testing real-world impact. This project builds on that by validating selected vulnerabilities on the testbed and linking advisory, device, network behavior, and actual operational impact.

---

## ICS Advisory Project
**What it is:** A cleaned, structured dataset of CISA's ICS vulnerability advisories.

**Relevance:** Provides a ready-made source of advisory data, but on its own it's just a dataset; it doesn't connect advisories to a specific environment or verify real impact. This project uses advisory data like this as one input, not the end product.

---

## Still to review
- Recent work on AI/LLM-based vulnerability prioritization
- Asset-aware vulnerability management approaches
- ICS testbed dataset papers (beyond iTrust)
