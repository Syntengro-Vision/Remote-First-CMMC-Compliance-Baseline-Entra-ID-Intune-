# Remote-First CMMC Compliance Baseline (Entra ID + Intune)

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Microsoft Intune](https://img.shields.io/badge/Microsoft%20Intune-0078D4?style=flat-square) ![Conditional Access](https://img.shields.io/badge/Conditional%20Access-0078D4?style=flat-square) ![KQL](https://img.shields.io/badge/KQL-0078D4?style=flat-square) ![CMMC Level 2](https://img.shields.io/badge/CMMC%20Level%202-2E3440?style=flat-square)

A **CMMC Level 2-aligned security baseline** for remote-first organizations that manage a distributed workforce with Microsoft Entra ID and Intune.

The goal is to move away from static security, with constant prompts and instant lockouts, toward **risk-based identity protection** and **adaptive device compliance**.

## Architecture

### 1. Identity protection (Conditional Access)

I consolidated 10+ legacy and conflicting policies into a streamlined **"Core Four"** policy stack.

| Policy | Behavior |
|---|---|
| **CA004: Risk-based MFA** | Automated remediation. It requires a password reset and MFA only when user risk or sign-in risk is *Medium* or *High*. |
| **Phishing-resistant MFA for admins** | Enforces FIDO2 security keys or Windows Hello for Business on privileged accounts. Deployed in *Report-only* first to gather telemetry. |
| **Perimeter defense** | Named locations block known-malicious IPs and unauthorized geographies. |

### 2. Endpoint compliance (Intune)

A hardware-rooted trust model for every remote Windows endpoint:

- **Hardware:** TPM 2.0, Secure Boot and BitLocker, with recovery keys escrowed to Entra ID
- **OS baseline:** Windows 11 22H2 or later
- **"Warn &amp; remediate":** a 30-day grace period for non-compliance keeps people productive while giving the security team full visibility into the patching "nudge" list

## Monitoring

Watch report-only phishing-resistant MFA results before enforcement:

```kusto
// Monitor 'Report-only' phishing-resistant MFA failures
SigninLogs
| where ConditionalAccessStatus == "reportOnlyFailure"
| where ConditionalAccessPolicies has "CISA-PhishingResistentMFA-Admins"
| project TimeGenerated, UserPrincipalName, IPAddress, ResultDetails
```

## Outcomes

- **No "instant-brick" lockouts** for remote users
- **Lower help-desk load:** compromised accounts self-remediate through Entra ID P2 Identity Protection
- **Audit readiness:** a documented path for CMMC assessors to verify identity and encryption controls

## Compliance mapping

| Control | How it's addressed |
|---|---|
| IA.L2-3.5.3: Multifactor authentication | Risk-based MFA; phishing-resistant MFA for privileged roles |
| AC.L2-3.1.1: Authorized access control | Conditional Access with named locations |
| SC.L2-3.13.16: Protect CUI at rest | BitLocker enforced through Intune compliance |

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
