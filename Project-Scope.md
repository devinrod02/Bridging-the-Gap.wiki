# Project Scope

## Goal
Build a system that identifies which published cybersecurity vulnerabilities are actually relevant to a specific environment, based on real testbed network traffic, then validates selected vulnerabilities on the testbed and links each one to its real operational impact. That impact consists of helping smaller organizations, like a rural water utility, that can't afford a full analytics / security team.

## Terminology
A few terms that come up a lot in this project, explained simply:

- **ICS (Industrial Control System)** : the computer systems that run physical infrastructure, like water treatment plants, power grids, or food/agriculture facilities.
- **SCADA** : a type of ICS setup used to monitor and control equipment across a large area.
- **PLC** : a small industrial computer that directly controls physical equipment (like a pump or valve).
- **CIP / Modbus** : two different "languages" industrial devices use to talk to each other over a network.
- **Testbed** : a small, safe, lab-built version of a real industrial system, used for research without risking actual infrastructure.
- **CISA advisory** : a public warning published by the federal Cybersecurity and Infrastructure Security Agency about a known security vulnerability.
- **Vulnerability triage** : the process of deciding which security threats to deal with first, since you usually can't fix everything at once.

## In Scope (This Semester)
- Using existing ICS testbed data to identify devices, protocols, and communication patterns present in the industry control system environment.
- Comparing that environment against CISA's published ICS vulnerability advisories to determine which are relevant.
- Cleaning, organizing, and analyzing data labeled fuzzing dataset provided by the lab.
- Building a model with the data that connects: advisory → affected asset → operational impact.
- My role specifically: the **data science** side, data cleaning, modeling, and dataset analysis.

## Out of Scope (For Now)
- Generating new network traffic captures — collecting raw packet data from the testbed is handled by other lab members on the networking side; I work with the data once it's collected, not the capture process itself.
- BSAP protocol data — not part of my analysis pipeline unless/until access comes through and it's explicitly added to the dataset.
- RTSP/Reolink camera data — belongs to a separate project (PPS); not part of this semester's dataset or modeling work.

## Why This Scope
Existing tools (see [Literature Review](Literature-Review)) already do passive device identification and link devices to known vulnerabilities, but none validate real operational/observable impact using testbed-reproduced attacks or compare relevance across different industrial protocols. Staying within this scope keeps the project focused on that specific gap rather than trying to cover every possible direction at once.