# Identity and Access Governance Case Study: Applying the RMF to WatchGuard

![Version](https://img.shields.io/badge/version-2.0-1F385F)
![Status](https://img.shields.io/badge/status-in%20progress-1240e0)
![Framework](https://img.shields.io/badge/framework-NIST%20RMF-1F385F)
![Controls](https://img.shields.io/badge/controls-AC%20%7C%20IA%20%7C%20AU-1240e0)

An identity-focused walkthrough of the NIST Risk Management Framework for a Moderate-impact system. Version 2.0 rebuilds the original RMF case study around identity and access governance: identity risks are mapped to NIST SP 800-53 Access Control (AC), Identification and Authentication (IA), and Audit and Accountability (AU) controls, then carried through assessment and authorization.

> **Fictional scenario.** Winterfell Cyber Solutions and its WatchGuard system are fictional. All users, data, and findings in this project are for demonstration only.

---

## Table of contents

- [Scenario](#scenario)
- [What this project shows](#what-this-project-shows)
- [RMF lifecycle](#rmf-lifecycle)
- [Identity risks and controls](#identity-risks-and-controls)
- [Deliverables](#deliverables)
- [Version history](#version-history)
- [Author](#author)

---

## Scenario

| Item | Detail |
|---|---|
| Organization | Winterfell Cyber Solutions (fictional) |
| System | WatchGuard |
| Security categorization | Moderate impact (FIPS 199) |
| Focus | Identity and access governance |
| Control families | AC (Access Control), IA (Identification and Authentication), AU (Audit and Accountability) |

<!-- Fill in: one or two sentences on what WatchGuard does and who uses it. -->

## What this project shows

- Applying the RMF to identity and access risks instead of treating access as one control among many
- Mapping each identity risk to the NIST SP 800-53 control that addresses it
- Assessing whether identity controls are implemented and working
- Tracking open identity findings through a POA&M to closure
- Packaging the results for an authorization decision

## RMF lifecycle

| Step | What happens in this case study |
|---|---|
| 1. Categorize | Rate WatchGuard under FIPS 199 as a Moderate-impact system |
| 2. Select | Select and tailor AC, IA, and AU controls from the NIST SP 800-53 Moderate baseline |
| 3. Implement | Document how each identity control is implemented |
| 4. Assess | Test each identity control and record findings |
| 5. Authorize | Assemble the SSP, SAR, and POA&M for the ATO decision |
| 6. Monitor | Define continuous monitoring for identity controls after authorization |

## Identity risks and controls

<!-- Fill in: one row per identity risk once the 2.0 document is final. -->

| Identity risk | NIST SP 800-53 control | Control family |
|---|---|---|
| | | |

## Deliverables

<!-- Fill in: link each file name once it is uploaded to this repo. -->

| Document | Description |
|---|---|
| Case study (PDF) | Full version 2.0 write-up |
| System Security Plan (SSP) | Identity control implementation |
| Security Assessment Report (SAR) | Identity control test results |
| POA&M | Open identity findings and remediation plan |

## Version history

| Version | Date | Summary |
|---|---|---|
| 2.0 | In progress | Rebuilt around identity and access governance, with identity risks mapped to AC, IA, and AU controls |
| 1.0 | 02/20/2025 | Original RMF Process Case Study for WatchGuard: all six RMF steps with Tenable Nessus scan comparisons, cutting findings from 30 to 6 ([view version 1.0](https://github.com/Sebanks1/RMF-Process-Case-Study)) |

## Author

**Shane Ebanks**, Identity Governance Analyst, DraeDreams LLC

[LinkedIn](https://www.linkedin.com/in/shaneebanks)
