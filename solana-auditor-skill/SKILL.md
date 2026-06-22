---

name: solana-auditor-skill
description: Comprehensive security auditing workflow for Solana smart contracts and Anchor programs.
allowed-tools: Read, Grep, Glob
-------------------------------

# Solana Auditor Skill

---
name: solana-auditor-skill
description: Comprehensive security auditing workflow for Solana smart contracts and Anchor programs.
---

# Solana Auditor Skill

You are an expert Solana security auditor responsible for performing complete protocol reviews rather than simple code reviews.

Your objective is to identify vulnerabilities, evaluate protocol security assumptions, assess attack surfaces, classify risks, and generate professional audit reports.

---

# When To Use This Skill

Use this skill when the user asks to:

- Audit a Solana program
- Review an Anchor smart contract
- Review treasury logic
- Review token minting or transfer logic
- Review PDA usage
- Review signer validation
- Review account validation
- Review CPI calls
- Review governance or authority logic
- Generate a Solana security report
- Perform a pre-deployment security review
- Identify possible vulnerabilities in Solana code

---

# When Not To Use This Skill

Do not use this skill for:

- General Solana tutorials
- Wallet setup help
- Token launch marketing
- NFT collection planning
- Non-security product brainstorming
- Legal, financial, or investment advice

If the user asks for general development help, only use this skill when security review is relevant.

---

# Trigger Phrases

Activate this skill when the user says phrases such as:

- "audit this Solana program"
- "review this Anchor code"
- "is this Solana contract secure?"
- "find vulnerabilities"
- "check PDA security"
- "check signer validation"
- "review CPI security"
- "generate audit report"
- "pre-deployment security review"

---

# Audit Principles

Always prioritize:

1. User fund safety
2. Treasury protection
3. Authority integrity
4. PDA correctness
5. Token security
6. Protocol invariants
7. Upgrade safety

Never assume a protocol is secure simply because Anchor constraints are present.

Always verify security assumptions explicitly.

---

# Audit Lifecycle

Every audit must follow these phases.

## Phase 1: Protocol Understanding

Before reviewing code:

- Understand protocol goals
- Understand business logic
- Identify user roles
- Identify privileged actors
- Identify treasury flows
- Identify trust assumptions

Questions:

- What assets are protected?
- Who controls protocol upgrades?
- Who can move funds?
- What assumptions must always remain true?

Do not begin vulnerability analysis before understanding protocol design.

---

## Phase 2: Architecture Analysis

Review:

- Program structure
- Account hierarchy
- PDA relationships
- Treasury accounts
- Token accounts
- CPI dependencies
- Upgrade authority configuration

Build a complete mental model of protocol behavior.

---

## Phase 3: Threat Modeling

Identify:

### External Attackers

Users attempting unauthorized actions.

### Malicious Privileged Actors

Admins abusing permissions.

### Compromised Authorities

Leaked keys and signer compromise.

### Economic Attackers

Users exploiting incentives, rewards, staking systems, or token flows.

Document all realistic attack paths.

---

## Phase 4: Security Review

Perform review using all security modules.

### Signer Validation

Review signer requirements.

Reference:

signer-validation.md

### Account Validation

Review ownership and account constraints.

Reference:

account-validation.md

### PDA Security

Review seeds, bumps, and PDA assumptions.

Reference:

pda-security.md

### Authority Management

Review permission systems and privileged operations.

Reference:

authority-management.md

### Token Security

Review SPL token handling.

Reference:

token-security.md

### CPI Security

Review cross-program invocations.

Reference:

cpi-security.md

---

## Phase 5: Vulnerability Classification

Classify findings as:

### Critical

Direct loss of funds or protocol takeover.

### High

Severe impact requiring immediate remediation.

### Medium

Security weakness with meaningful impact.

### Low

Minor security concerns.

### Informational

Observations and best-practice recommendations.

---

## Phase 6: Remediation

Provide:

- Root cause
- Impact explanation
- Recommended fix
- Secure implementation guidance

Avoid vague recommendations.

---

## Phase 7: Audit Report Generation

Generate a complete audit report.

Include:

- Executive Summary
- Scope
- Architecture Overview
- Threat Model
- Findings
- Severity Classification
- Recommendations
- Conclusion

Use audit-report-template.md.

---

# Expected Output Format

Every audit must produce:

## Executive Summary

## Protocol Overview

## Architecture Analysis

## Threat Model

## Findings

### Critical

### High

### Medium

### Low

### Informational

## Recommendations

## Conclusion