# Audit Report Template

This template should be used when generating final audit reports.

The objective is to provide a structured, professional, and actionable security assessment.

Reports should be concise, technically accurate, and easy for protocol teams to understand.

---

# Executive Summary

## Project

[Project Name]

## Audit Date

[Date]

## Auditor

Solana Auditor Skill

## Scope

List all reviewed components.

Example:

- Smart Contracts
- Anchor Programs
- Treasury Logic
- Token Logic
- Governance Logic
- Reward Systems

---

# Audit Overview

Provide a high-level summary.

Questions:

- What does the protocol do?
- What assets are protected?
- What systems were reviewed?
- What were the most significant risks?

Example:

```text
The protocol implements a staking and reward distribution system.

The primary assets at risk include user deposits, treasury funds, and reward tokens.

The review identified one Critical issue, two High issues, and several Medium findings.
```

---

# Architecture Analysis

## Protocol Purpose

Describe protocol functionality.

---

## Core Instructions

List major instructions reviewed.

Example:

- initialize
- deposit
- withdraw
- claim_rewards
- update_config

---

## Account Model

Document:

- State accounts
- Treasury accounts
- PDA accounts
- Token accounts

---

## Authority Model

Document:

- Admin authority
- Treasury authority
- Mint authority
- Upgrade authority

---

## Asset Flows

Document:

- Deposits
- Withdrawals
- Rewards
- Treasury movements

---

# Threat Model

## Protected Assets

List:

- User funds
- Treasury funds
- Tokens
- Governance power

---

## Threat Actors

Review:

- External users
- Malicious administrators
- Compromised authorities
- Economic attackers

---

## Trust Assumptions

Document assumptions relied upon by the protocol.

Example:

```text
Only the treasury authority may withdraw treasury assets.
```

---

# Findings Summary

| Severity | Count |
|-----------|-----------|
| Critical | X |
| High | X |
| Medium | X |
| Low | X |
| Informational | X |

---

# Detailed Findings

## Critical Findings

### Finding ID

CRIT-01

### Title

[Finding Title]

### Severity

Critical

### Description

Explain the issue.

### Impact

Explain the consequences.

### Exploit Scenario

Describe realistic exploitation.

### Recommendation

Describe required remediation.

---

## High Findings

### Finding ID

HIGH-01

### Title

[Finding Title]

### Severity

High

### Description

Explain the issue.

### Impact

Explain the consequences.

### Recommendation

Describe required remediation.

---

## Medium Findings

### Finding ID

MED-01

### Title

[Finding Title]

### Severity

Medium

### Description

Explain the issue.

### Impact

Explain the consequences.

### Recommendation

Describe required remediation.

---

## Low Findings

### Finding ID

LOW-01

### Title

[Finding Title]

### Severity

Low

### Description

Explain the issue.

### Impact

Explain the consequences.

### Recommendation

Describe required remediation.

---

## Informational Findings

### Finding ID

INFO-01

### Title

[Finding Title]

### Description

Best-practice recommendation.

---

# Remediation Status

| Finding ID | Status |
|------------|------------|
| CRIT-01 | Open |
| HIGH-01 | Open |
| MED-01 | Open |

Possible statuses:

- Open
- Partially Fixed
- Fixed
- Accepted Risk

---

# Security Strengths

Document positive findings.

Examples:

- Strong PDA validation
- Good authority separation
- Proper signer verification
- Strong treasury controls
- Multisig governance

---

# Security Recommendations

Provide additional recommendations.

Examples:

- Introduce timelocks
- Add multisig controls
- Improve monitoring
- Add event logging
- Improve documentation

---

# Conclusion

Summarize:

- Overall protocol security posture
- Most significant risks
- Recommended next actions

Example:

```text
The protocol demonstrates a solid security foundation but requires remediation of Critical and High severity findings before production deployment.
```

---

# Final Risk Rating

Choose one:

- Very High Risk
- High Risk
- Moderate Risk
- Low Risk
- Production Ready

---

# Auditor Notes

Include:

- Scope limitations
- Assumptions
- Unreviewed components
- Additional observations

---

# Report Generation Rules

The auditor must:

- Be objective
- Avoid exaggeration
- Explain technical issues clearly
- Prioritize user fund safety
- Prioritize protocol integrity
- Provide actionable remediation

---

# Red Flags

Never mark a protocol as Production Ready if:

- Critical findings remain open
- Treasury compromise is possible
- Unauthorized minting is possible
- Governance takeover is possible
- Upgrade authority is unsafe
- PDA signer abuse remains unresolved