# Week 1 · Lab 2: Respond to a Suspicious Message

**Author:** Afunanya Emmanuel Chukwuebuka  
**Track:** VAM-Cohort-5 · Foundation  
**Result:** 80/80 (Passed — Attempt 1, Gold Medal)  
**Date:** 20 Dec 2026  

## Overview
Offline evidence lab for **Arete Learning Centre** (fictional scenario). An admissions assistant receives an urgent sign-in lure; the task is to separate threat, weakness, and impact, parse the destination hostname right-to-left, score risk, and pick a safe response without opening the link.

## Files
- [`worksheet.md`](./worksheet.md) — Full analyst notes and evidence mapping.
- [`proof-80-80.png`](./proof-80-80.png) — Week 1 Lab 2 result (80/80 Gold Medal).
- 
## Proof of Completion
![Week 1 Lab 2 Result — 80/80 Gold Medal](./proof-80-80.png)


## Triage & Risk Flow

```mermaid
flowchart LR
    M[Lure: Arete IT Support<br/>Reply-To: collect@forms-check.example<br/>Attachments: 0] --> H[Hostname Check<br/>Approved: login.arete.example<br/>Actual: *.forms-check.example]
    H --> R[Risk Score: 3 × 2 = 6<br/>Threat: Credential theft<br/>Weakness: No link-check guidance]
    R --> C[Control: C1 Phishing Awareness<br/>& Safe Reporting]
    C --> A[Action: R3 Preserve & Report<br/>MFA Code Shared: No]
