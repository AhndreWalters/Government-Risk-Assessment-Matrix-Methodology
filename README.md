# Government-Risk-Assessment-Matrix-Methodology

## Overview

This repository contains a comprehensive risk assessment conducted on the Ministry of
Education, Youth, Sports & Culture of Grenada. Building directly on findings from a
prior OSINT investigation, this assessment identifies critical assets, analyzes threats,
calculates risk scores, and presents the results through a Risk Matrix and Risk Severity
Heatmap. The project was completed as the Risk Assessment Capstone for the Cyber Nation
x Protexxa Cybersecurity Bootcamp.

## Ministry Investigated

- **Ministry:** Ministry of Education, Youth, Sports & Culture
- **Government:** Government of Grenada
- **Based On:** OSINT findings from the preceding capstone assignment

## Objectives

- Analyze threats identified through OSINT and assess their potential impact on the
  Ministry.
- Identify and classify critical assets based on sensitivity and operational importance.
- Calculate risk scores using a Likelihood x Impact formula and justify each rating.
- Present risks visually using a structured Risk Matrix.
- Summarize risk severity using a Risk Severity Heatmap.
- Provide actionable recommendations to improve the Ministry's cybersecurity posture.

## What is a Risk Assessment?

A risk assessment is a structured process used to identify, analyze, and prioritize
potential threats to an organization's assets. In cybersecurity, it helps organizations
understand where they are most vulnerable, how likely those vulnerabilities are to be
exploited, and what the consequences of a successful attack would be.

Risk is typically calculated as:

**Risk Score = Likelihood x Impact**

The resulting score determines whether a risk is classified as Low, Medium, High, or
Critical, which in turn guides where an organization should focus its resources and
remediation efforts first.

## Threats Identified

Each threat was drawn directly from OSINT findings gathered during the preceding
investigation.

**Social Engineering Attack**
Threat actors posed as a courier to bypass physical security and deliver a malicious
USB drive. A lack of staff awareness allowed the attack to succeed.

**Malware Deployment (Zero-Day Ransomware)**
The USB device contained ransomware capable of lateral movement across the network,
encrypting files and exfiltrating sensitive data.

**Poor Endpoint Protection**
Outdated or misconfigured endpoint protection tools failed to detect or stop the
malware at the point of entry.

**Poor Network Segmentation**
The Ministry's flat network architecture allowed malware to spread freely from a
single infection point to other connected systems.

**Policy and Budgetary Failures**
Delays in cybersecurity training, the disabling of USB-port blocking software, and
failures to strengthen visitor access controls created compounding vulnerabilities
across the Ministry.

## Critical Assets

| Asset | Classification | Reason for Priority |
|---|---|---|
| Citizen Data Records | Highly Sensitive | Loss would cause severe privacy violations, reputational harm, and legal consequences |
| Minister's Official Communications | Highly Sensitive | Exposure could lead to diplomatic and national security consequences |
| Internal Financial Records | Sensitive | Compromise could enable fraud and erode stakeholder trust |
| IT Infrastructure (Servers, Workstations) | Critical Operational Asset | Essential for daily operations; disruption causes significant service outages |
| Staff Personal Information | Sensitive | Could enable identity theft or facilitate future targeted attacks |

## Risk Prioritization

| Threat | Likelihood (1-5) | Impact (1-5) | Risk Score | Risk Level |
|---|---|---|---|---|
| Social Engineering Attack | 5 - Almost Certain | 4 - Major | 20 | Critical |
| Malware Deployment | 4 - Likely | 5 - Severe | 20 | Critical |
| Poor Endpoint Protection | 4 - Likely | 4 - Major | 16 | High |
| Poor Network Segmentation | 3 - Possible | 4 - Major | 12 | High |
| Policy and Budgetary Failures | 5 - Almost Certain | 3 - Moderate | 15 | High |

## Risk Matrix

The matrix below maps each threat by Likelihood (horizontal) against Impact (vertical).
Color coding indicates severity level.

Color Key: Red = Critical, Orange = High, Yellow = Medium, Green = Low

| Impact / Likelihood | Rare (1) | Unlikely (2) | Possible (3) | Likely (4) | Almost Certain (5) |
|---|---|---|---|---|---|
| Severe (5) | 5 | 10 | 15 | **20 - Malware** | 25 |
| Major (4) | 4 | 8 | **12 - Network** | **16 - Endpoint** | **20 - Social Eng.** |
| Moderate (3) | 3 | 6 | 9 | 12 | **15 - Policy** |
| Minor (2) | 2 | 4 | 6 | 8 | 10 |
| Insignificant (1) | 1 | 2 | 3 | 4 | 5 |

## Risk Severity Heatmap

| Severity Level | Threats |
|---|---|
| Critical | Social Engineering Attack, Malware Deployment |
| High | Poor Endpoint Protection, Poor Network Segmentation, Policy and Budgetary Failures |
| Medium | None Identified |
| Low | None Identified |

## Evidence Integration

OSINT findings from publicly available sources were used to validate each identified
threat and risk.

- Public procurement documents and budget statements revealed planned but later
  cancelled cybersecurity infrastructure upgrades, including endpoint protection
  improvements and network segmentation projects.
- A local Grenadian news report highlighted financial constraints that led to the
  postponement of USB-port blocking software deployment across Ministry systems.
- Publicly available staff notices and press releases indicated minimal emphasis on
  cybersecurity training, with only annual workshops reported and low staff attendance.
- Photos published on the Ministry's official website showed reception areas without
  visible visitor management controls such as sign-in systems, security personnel, or
  monitored entry points.

## Key Recommendations

**Implement Mandatory Cybersecurity Awareness Training**
Equip staff to recognize and respond to phishing, social engineering, and physical
intrusion attempts through regular, structured training programs.

**Enforce Physical Security Controls**
Introduce strict visitor management procedures including sign-ins, staff escorts, and
inspection of external devices before they are permitted into the building.

**Strengthen Technical Defenses**
Re-enable USB-port blocking measures and upgrade endpoint protection to next-generation
antivirus or Endpoint Detection and Response (EDR) solutions.

**Improve Network Architecture**
Deploy internal firewalls and segmented VLANs to restrict lateral movement in the event
of a future compromise.

**Review and Reinforce Policy Decisions**
Integrate cybersecurity considerations into the Ministry's annual budget planning
process and prioritize IT infrastructure upgrades as a non-negotiable operational need.

## License

This project is for academic purposes only and is not affiliated with the Government of
Grenada or the Ministry of Education, Youth, Sports & Culture. All findings are based
on publicly available information and theoretical analysis created for educational use.

<strong>[&copy; 2025 Ahndre Walters](https://github.com/AhndreWalters/Government-Risk-Assessment-Matrix-Methodology/blob/main/LICENSE) · Created as part of the Cyber Nation x Protexxa Cybersecurity Bootcamp (Cohort 1 - Grenada) · Risk Assessment Capstone Assignment · Ministry of Education, Youth, Sports & Culture</strong>
