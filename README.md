# IAM Risk and Control Case Study: Applying the RMF to WatchGuard

![Version](https://img.shields.io/badge/version-2.0-1F385F)
![Status](https://img.shields.io/badge/status-complete-1240e0)
![Framework](https://img.shields.io/badge/framework-NIST%20RMF-1F385F)
![Controls](https://img.shields.io/badge/controls-AC%20%7C%20IA%20%7C%20AU-1240e0)

An identity-focused walkthrough of the NIST Risk Management Framework for a Moderate-impact system. Version 2.0 refocuses the original RMF case study on IAM risk and control: 7 identity risks were mapped to 12 NIST SP 800-53 Rev. 5 controls, each control was tested with SP 800-53A methods, and 4 findings were carried through a POA&M to an Authority to Operate (ATO) with conditions.

**[View this project on my portfolio website](https://shaneebanks.com/#projects)**

> **Fictional scenario.** Winterfell Cyber Solutions, WatchGuard, and all people, findings, and dates in this project are fictional and created for training purposes.

---

## Read the documents

| Document | Pages | Description |
|---|---|---|
| [IAM Risk and Control Case Study (v2.0)](IAM_Risk_and_Control_Case_Study_v2.pdf) | 11 | The full case study, from categorization through continuous monitoring |
| [System Security Plan (Identity Controls)](WatchGuard_SSP_Identity_Controls.pdf) | 4 | Implementation statements and parameters for the 12 identity controls |
| [Security Assessment Report (Identity Controls)](WatchGuard_SAR_Identity_Controls.pdf) | 5 | Test results, findings F-01 to F-04, and the assessor's recommendation |
| [ATO Letter](WatchGuard_ATO_Letter.pdf) | 1 | Authority to Operate with conditions, signed by the Authorizing Official |
| [Identity Risk Register](WatchGuard_Identity_Risk_Register.xlsx) | Excel | 7 identity risks with likelihood, impact, control test results, owners, and key risk indicators |
| [Identity POA&M](WatchGuard_Identity_POAM.xlsx) | Excel | 4 open items with milestones and due dates, plus 1 closed item carried from version 1.0 |

---

## Results at a glance

| Measure | Result |
|---|---|
| Identity risks identified | 7 (3 High, 4 Moderate) |
| Controls tested | 12 (8 Satisfied, 4 Other Than Satisfied) |
| Findings tracked in the POA&M | 4 |
| Authorization decision | ATO with conditions, valid until December 1, 2029 |
| Ongoing monitoring | 7 identity key risk indicators with escalation thresholds |

## Scenario

| Item | Detail |
|---|---|
| Organization | Winterfell Cyber Solutions (fictional) |
| System | WatchGuard: Azure-hosted virtual machines and web applications with on-premises network components |
| Identity provider | Microsoft Entra ID, synchronized from on-premises Active Directory |
| Security categorization | Moderate (FIPS 199) |
| Control families | AC (Access Control), IA (Identification and Authentication), AU (Audit and Accountability) |
| Frameworks | NIST SP 800-37 Rev. 2, SP 800-53 Rev. 5, SP 800-53A Rev. 5, SP 800-30 Rev. 1, FIPS 199 |

## RMF lifecycle

| Step | What happened |
|---|---|
| 1. Categorize | Rated WatchGuard and each identity component Moderate under FIPS 199 |
| 2. Select | Chose 12 controls from the SP 800-53B Moderate baseline so every identity risk has a control that reduces it |
| 3. Implement | Documented a system-specific implementation statement for each control in the SSP |
| 4. Assess | Tested each control with SP 800-53A examine, interview, and test methods |
| 5. Authorize | Packaged the SSP, SAR, identity risk register, and POA&M for an ATO with conditions |
| 6. Monitor | Defined 7 identity key risk indicators that escalate to the System Owner when breached |

## Identity risks and controls

| ID | Identity risk | Rating | NIST SP 800-53 controls |
|---|---|---|---|
| IR-01 | Excessive access privileges: users keep permissions from past roles | High | AC-2, AC-6, AC-6(7) |
| IR-02 | Leaver accounts stay enabled after termination | High | AC-2, AC-2(3), AC-2(4) |
| IR-03 | Standing administrator rights with no approval or time limit | High | AC-6(5), IA-2(1) |
| IR-04 | MFA not enforced on every sign-in path | Moderate | IA-2, IA-2(1) |
| IR-05 | Separation of duties conflict: users can approve their own access | Moderate | AC-5 |
| IR-06 | Service account passwords never rotate or expire | Moderate | IA-4, IA-5 |
| IR-07 | Privileged activity logs are collected but not reviewed | Moderate | AC-2(4), AU-6 |

## Findings and POA&M

| Finding | Control | Issue | Risk | Due |
|---|---|---|---|---|
| F-01 | AC-2(3) | 3 of 25 terminated contractors stayed enabled 4 to 11 days | High | 12/20/2026 |
| F-02 | AC-5 | 2 administrators could approve their own admin access | Moderate | 02/18/2027 |
| F-03 | AC-6(7) | A privilege review closed with 6 entitlements never reviewed | High | 12/20/2026 |
| F-04 | IA-5 | 3 of 9 service accounts had non-expiring passwords outside the vault | Moderate | 02/18/2027 |

## Version history

| Version | Date | Summary |
|---|---|---|
| 2.0 | December 2026 | Refocused on IAM risk and control. Merged the NIST SP 800-30 risk assessment into one deliverable, replaced SC and IR controls with IA controls, retired the Nessus scan section, and added an identity risk register, control test plan, identity POA&M, and identity key risk indicators |
| 1.0 | February 2025 | General RMF walkthrough for WatchGuard with AC, AU, SC, and IR controls and Nessus scan comparisons ([view version 1.0](https://github.com/Sebanks1/RMF-Process-Case-Study)) |

## Related project

[Identity Risk Assessment Plan (v2.0)](https://github.com/Sebanks1/Identity-Risk-Assessment) defines the NIST SP 800-30 approach behind the identity risks in this case study.

## Author

**Shane Ebanks**, IAM Risk and Control Lead, DraeDreams LLC

[LinkedIn](https://www.linkedin.com/in/shaneebanks)
