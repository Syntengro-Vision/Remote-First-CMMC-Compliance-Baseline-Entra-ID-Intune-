Author: Alejandro Cortez
Role: Systems Administrator | Security & AI
Project Date: April 2026


Project Overview
This repository contains the architecture and implementation logic for a CMMC Level 2-aligned security baseline. It is designed specifically for remote-first organizations utilizing Microsoft Entra ID and Intune to manage a distributed workforce of government consultants.

The core objective is to move away from "static" security (constant prompts and instant lockouts) towards "Risk-Based" Identity Protection and Adaptive Device Compliance.

Architecture Components
1. Identity Protection (Conditional Access)
Consolidated 10+ legacy/conflicting policies into a streamlined "Core Four" logic stack.

CA004 (Risk-Based MFA): Automated remediation. Triggers mandatory password reset and MFA only when User Risk or Sign-in Risk is flagged as Medium/High.

CISA-Admins (Phish-Resistant): Enforces FIDO2 (YubiKey) or Windows Hello for Business for privileged accounts. Currently in Report-Only for telemetry gathering.

Perimeter Defense: Integrated Named Locations to block verified malicious IPs and unauthorized Geo-locations.

2. Endpoint Compliance (Microsoft Intune)
Established a hardware-rooted trust model for all remote Windows endpoints.

Hardware Requirements: TPM 2.0, Secure Boot, and BitLocker (keys escrowed to Entra ID).

OS Baseline: Minimum Windows 11 (22H2) to ensure modern security patch support.

The "Warn & Remediate" Logic: Implemented a 30-day Grace Period for non-compliance. This allows consultants to maintain productivity while providing the security team with 100% visibility into the "Nudge" list for patching.

Implementation Logic
Code snippet
// Audit Query: Monitor 'Report-Only' Phishing-Resistant MFA failures
SigninLogs
| where ConditionalAccessStatus == "reportOnlyFailure"
| where ConditionalAccessPolicies has "CISA-PhishingResistentMFA-Admins"
| project TimeGenerated, UserPrincipalName, IPAddress, ResultDetails
Key Benefits
Zero-Day Productivity: Eliminates "instant-brick" lockouts for remote users.

Reduced Helpdesk Overhead: Automated password resets for phished accounts via Entra ID P2 Identity Protection.

Audit Readiness: Provides a clear, documented path for CMMC auditors to verify identity and encryption controls.
