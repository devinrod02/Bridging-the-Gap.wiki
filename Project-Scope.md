# Project Scope

## Goal
Build a system that identifies which published cybersecurity vulnerabilities are actually relevant to a specific environment, based on real testbed network traffic, then validates selected vulnerabilities on the testbed and links each one to its real operational impact.

## In Scope (This Semester)
- Using existing ICS testbed traffic (CIP/EtherNet-IP and Modbus) to identify devices, protocols, and communication patterns present in the environment.
- Comparing that environment against CISA's published ICS vulnerability advisories to determine which are relevant.
- Cleaning, organizing, and analyzing the labeled fuzzing dataset provided by the lab.
- Building a model that connects: advisory → affected asset → operational impact.
-** My role specifically:** the data science side, data cleaning, feature engineering, modeling, and dataset analysis.

## Out of Scope (For Now)
- BSAP protocol testing — only if access comes through later, not a current dependency.
- RTSP/Reolink camera data from the separate PPS project — noted as a possible future extension, not part of this semester's work.
- Networking and packet-capture work (generating new CIP/Modbus captures) — handled by other testbed-focused lab members.
- Building new active-scanning or intrusion tools, this project uses passive/existing data, not active probing.

## Why This Scope
Existing tools (see [Literature Review](Literature-Review)) already do passive device identification and link devices to known vulnerabilities, but none validate real operational impact using testbed-reproduced attacks or compare relevance across different industrial protocols. Staying within this scope keeps the project focused on that specific gap rather than trying to cover every possible direction at once.