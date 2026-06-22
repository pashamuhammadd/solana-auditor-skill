# Solana Auditor Skill

An AI-powered security auditing framework for Solana smart contracts and Anchor programs.

Solana Auditor Skill helps AI coding agents perform structured security reviews across the entire audit lifecycle, from protocol architecture analysis and threat modeling to vulnerability detection, remediation guidance, and professional audit report generation.

---

## Table of Contents

- [Disclaimer](#disclaimer)
- [Why This Skill Exists](#why-this-skill-exists)
- [Problem Statement](#problem-statement)
- [What Makes This Different](#what-makes-this-different)
- [When To Use This Skill](#when-to-use-this-skill)
- [When Not To Use This Skill](#when-not-to-use-this-skill)
- [Key Capabilities](#key-capabilities)
- [Audit Philosophy](#audit-philosophy)

- [Audit Methodology](#audit-methodology)
  - [Phase 1: Protocol Understanding](#phase-1-protocol-understanding)
  - [Phase 2: Architecture Analysis](#phase-2-architecture-analysis)
  - [Phase 3: Threat Modeling](#phase-3-threat-modeling)
  - [Phase 4: Security Review](#phase-4-security-review)
  - [Phase 5: Risk Classification](#phase-5-risk-classification)
  - [Phase 6: Remediation](#phase-6-remediation)
  - [Phase 7: Audit Report Generation](#phase-7-audit-report-generation)

- [Security Modules](#security-modules)
- [Supported Vulnerability Classes](#supported-vulnerability-classes)
- [Severity Classification](#severity-classification)
- [Repository Structure](#repository-structure)
- [File Reference Guide](#file-reference-guide)

- [Example Audit Workflow](#example-audit-workflow)
- [Example Findings](#example-findings)
- [Example Audit Report](#example-audit-report)
- [Prompt Library](#prompt-library)

- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Who This Skill Is For](#who-this-skill-is-for)
- [Design Principles](#design-principles)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)
- [License](#license)

---

# Disclaimer

This skill provides a first-pass security review workflow for Solana smart contracts and Anchor programs.

It is designed to help developers, auditors, and AI coding agents identify common vulnerabilities, architectural weaknesses, authorization flaws, treasury risks, and protocol-level security issues before deployment.

This skill is not a replacement for a professional third-party audit performed by dedicated security firms such as:

- OtterSec
- Zellic
- Halborn
- Neodyme
- Sec3
- Trail of Bits

Production systems that manage real user funds should still undergo independent security review before mainnet deployment.

---

# Why This Skill Exists

Most AI code reviews focus on:

- Syntax correctness
- Code style
- Refactoring
- Performance optimization
- General bug detection

However, security audits require a completely different mindset.

Professional auditors do not simply read code.

They build a mental model of the protocol.

They identify:

- Protected assets
- Trust assumptions
- Privileged actors
- Attack surfaces
- Economic risks
- Authorization boundaries

Only after understanding the protocol do they begin identifying vulnerabilities.

This skill exists to teach AI agents to follow that same process.

---

# Problem Statement

Many Solana vulnerabilities occur because developers focus on implementation details while overlooking protocol-level security assumptions.

Common examples include:

- Missing signer validation
- Missing authority validation
- PDA spoofing
- Treasury account substitution
- Unauthorized token minting
- Unsafe CPI execution
- Governance privilege escalation
- Reward farming exploits

These issues often survive code review because reviewers only inspect functions instead of reviewing the complete protocol architecture.

Solana Auditor Skill addresses this problem by enforcing a structured audit methodology.

---

# What Makes This Different

Traditional AI Review:

```text
Read function
↓
Look for bug
↓
Generate findings
```

Solana Auditor Skill:

```text
Understand Protocol
↓
Analyze Architecture
↓
Build Threat Model
↓
Review Security Controls
↓
Identify Vulnerabilities
↓
Score Risk
↓
Generate Audit Report
```

The objective is to emulate how professional Solana security auditors think.

---

# When To Use This Skill

Use this skill when reviewing:

- Solana smart contracts
- Anchor programs
- Treasury systems
- Vault systems
- Escrow systems
- Staking protocols
- Reward systems
- NFT protocols
- DAO governance systems
- Token economies
- GameFi protocols
- DeFi protocols
- CPI-heavy applications

Common prompts include:

```text
Audit this Solana program.
```

```text
Review this Anchor contract for security issues.
```

```text
Check this code for PDA vulnerabilities.
```

```text
Generate a complete Solana audit report.
```

```text
Review treasury withdrawal logic.
```

---

# When Not To Use This Skill

This skill is not intended for:

- Wallet setup
- Token marketing
- NFT marketing
- General Solana tutorials
- Trading advice
- Financial advice
- Legal advice

Use this skill only when security review is relevant.

---

# Key Capabilities

| Capability | Description |
|------------|------------|
| Architecture Analysis | Understand protocol structure and trust assumptions |
| Threat Modeling | Identify attack surfaces and threat actors |
| Signer Validation Review | Detect authorization weaknesses |
| Account Validation Review | Detect account ownership and relationship issues |
| PDA Security Review | Detect PDA spoofing and signer abuse |
| Authority Management Review | Detect privilege escalation risks |
| Token Security Review | Detect token-related vulnerabilities |
| CPI Security Review | Detect unsafe cross-program interactions |
| Risk Classification | Assign severity levels |
| Remediation Guidance | Recommend secure fixes |
| Audit Report Generation | Produce professional audit reports |

---

# Audit Philosophy

This skill follows three core principles.

## 1. User Funds First

Protection of user assets always takes priority.

## 2. Trust Nothing

Every account, signer, PDA, authority, and CPI target must be validated.

## 3. Understand Before Judging

No vulnerability analysis should begin before architecture analysis and threat modeling are complete.

# Audit Methodology

Solana Auditor Skill follows a structured seven-phase security review methodology.

The methodology is intentionally designed to mirror how professional security auditors approach protocol reviews.

The objective is not simply to identify bugs.

The objective is to understand how the protocol works, what assets require protection, what assumptions exist, and how attackers may violate those assumptions.

---

## Methodology Overview

```text
Phase 1
Protocol Understanding
        ↓
Phase 2
Architecture Analysis
        ↓
Phase 3
Threat Modeling
        ↓
Phase 4
Security Review
        ↓
Phase 5
Risk Classification
        ↓
Phase 6
Remediation
        ↓
Phase 7
Audit Report Generation
```

Every phase depends on the previous phase.

Skipping earlier phases often leads to incomplete findings and incorrect risk assessments.

---

# Phase 1: Protocol Understanding

## Objective

Understand what the protocol does before attempting to identify vulnerabilities.

Security analysis performed without protocol understanding is often incomplete and produces false positives.

---

## Key Questions

The auditor should answer:

* What problem does the protocol solve?
* Who are the users?
* What assets exist?
* What actions can users perform?
* What actions can administrators perform?
* What assumptions must remain true?
* What would constitute a protocol failure?

---

## Examples

### Staking Protocol

Protected Assets:

* User deposits
* Reward pool
* Treasury funds

Key Assumptions:

* Rewards are distributed fairly
* Users cannot claim rewards twice
* Treasury withdrawals require authorization

---

### NFT Protocol

Protected Assets:

* NFT ownership
* Collection authority
* Metadata integrity

Key Assumptions:

* Only authorized entities may update metadata
* Ownership cannot be forged

---

## Output

Phase 1 should produce:

* Protocol Overview
* Asset Inventory
* User Roles
* Authority Roles
* Core Assumptions

---

# Phase 2: Architecture Analysis

## Objective

Understand how the protocol is constructed.

This phase identifies:

* Account structures
* PDA relationships
* Authority hierarchies
* Asset flows
* External dependencies

---

## Review Areas

### Program Structure

Review:

* Instructions
* State transitions
* Program responsibilities

---

### Account Model

Review:

* State accounts
* PDA accounts
* Token accounts
* Treasury accounts

Questions:

* Who owns the account?
* Who can modify the account?
* Who can close the account?

---

### Authority Model

Review:

* Admin authorities
* Treasury authorities
* Mint authorities
* Upgrade authorities

Questions:

* What powers exist?
* How are powers validated?
* How are powers transferred?

---

### Asset Flows

Review:

* Deposits
* Withdrawals
* Transfers
* Rewards
* Minting
* Burning

Questions:

* Where do assets originate?
* Where do assets move?
* What protections exist?

---

## Output

Phase 2 should produce:

* Architecture Diagram
* Account Inventory
* Authority Map
* Asset Flow Documentation
* External Dependency List

---

# Phase 3: Threat Modeling

## Objective

Identify who may attack the protocol and what they may attempt to achieve.

Threat modeling converts architecture into attack scenarios.

---

## Threat Actors

Review:

### External Users

Potential Goals:

* Steal assets
* Escalate privileges
* Manipulate rewards

---

### Malicious Administrators

Potential Goals:

* Abuse authority
* Drain treasury
* Modify protocol rules

---

### Compromised Authorities

Potential Goals:

* Perform unauthorized actions
* Abuse privileged access

---

### Economic Attackers

Potential Goals:

* Exploit incentives
* Manipulate token economics
* Extract value unfairly

---

## Attack Surfaces

Review:

* Public instructions
* Administrative instructions
* Treasury logic
* Reward systems
* CPI interactions
* Governance systems

---

## Output

Phase 3 should produce:

* Threat Actor Inventory
* Attack Surface Inventory
* Abuse Cases
* Trust Assumptions
* High-Risk Areas

---

# Phase 4: Security Review

## Objective

Perform detailed technical review of protocol security controls.

This phase contains the majority of vulnerability discovery.

---

## Review Categories

### Signer Validation

Verify:

* Required signers
* Authorization logic
* Signer ownership

---

### Account Validation

Verify:

* Ownership
* Initialization state
* Account relationships

---

### PDA Security

Verify:

* Seeds
* Bumps
* Ownership
* Signer usage

---

### Authority Management

Verify:

* Access controls
* Authority rotation
* Governance protections

---

### Token Security

Verify:

* Mint validation
* Authority validation
* Reward protections

---

### CPI Security

Verify:

* Program IDs
* Dependency assumptions
* External execution paths

---

## Output

Phase 4 should produce:

* Findings
* Security Notes
* Vulnerability Inventory

---

# Phase 5: Risk Classification

## Objective

Assign severity levels consistently.

Every finding must receive a severity classification.

---

## Severity Levels

### Critical

Examples:

* Treasury compromise
* Unauthorized minting
* Protocol takeover

---

### High

Examples:

* Authority escalation
* Reward theft
* CPI abuse

---

### Medium

Examples:

* Weak validation logic
* Incomplete protections

---

### Low

Examples:

* Minor security weaknesses
* Defense-in-depth improvements

---

### Informational

Examples:

* Documentation improvements
* Best-practice recommendations

---

## Output

Phase 5 should produce:

* Severity Ratings
* Risk Summary
* Prioritized Findings

---

# Phase 6: Remediation

## Objective

Provide actionable fixes.

The auditor should explain:

* What is wrong
* Why it is dangerous
* How to fix it

---

## Remediation Principles

Recommendations should be:

* Specific
* Actionable
* Testable
* Practical

Avoid vague guidance.

---

## Output

Phase 6 should produce:

* Root Cause Analysis
* Fix Recommendations
* Hardening Suggestions

---

# Phase 7: Audit Report Generation

## Objective

Generate a professional audit report.

The report should be understandable by:

* Developers
* Security teams
* Investors
* Grant reviewers
* Protocol operators

---

## Report Components

Include:

* Executive Summary
* Architecture Analysis
* Threat Model
* Findings
* Recommendations
* Risk Rating

---

## Output

Phase 7 should produce:

* Complete Security Report
* Findings Summary
* Final Risk Assessment

---

# Methodology Benefits

This methodology provides:

* Consistent reviews
* Reproducible findings
* Better vulnerability coverage
* Better documentation
* Better communication

Most importantly, it encourages AI agents to think like auditors rather than code linters.


# Security Modules

The skill is divided into specialized security review modules.

Each module focuses on a specific class of vulnerabilities commonly found in Solana smart contracts and Anchor programs.

Together, these modules provide comprehensive protocol coverage.

---

## Module Overview

| Module                   | Purpose                                             |
| ------------------------ | --------------------------------------------------- |
| architecture-analysis.md | Understand protocol structure and trust assumptions |
| threat-modeling.md       | Identify attackers, assets, and attack surfaces     |
| signer-validation.md     | Review signer verification logic                    |
| account-validation.md    | Review account ownership and relationships          |
| pda-security.md          | Review PDA derivation and signer usage              |
| authority-management.md  | Review privileged roles and permissions             |
| token-security.md        | Review SPL token and Token-2022 security            |
| cpi-security.md          | Review Cross Program Invocation security            |
| audit-checklist.md       | Standardized review checklist                       |
| risk-scoring.md          | Severity classification framework                   |
| attack-scenarios.md      | Threat simulation framework                         |
| remediation-guide.md     | Vulnerability remediation guidance                  |
| audit-report-template.md | Final report generation template                    |

---

# architecture-analysis.md

## Purpose

Understand how the protocol is designed.

The auditor should understand:

* Program structure
* Account hierarchy
* Asset flows
* PDA relationships
* Authority hierarchy
* Upgradeability

---

## Key Questions

* What assets exist?
* Where are assets stored?
* Who controls them?
* How do assets move?
* Which accounts are critical?

---

## Expected Output

* Architecture Overview
* Account Inventory
* Authority Map
* Asset Flow Documentation

---

# threat-modeling.md

## Purpose

Identify realistic attack opportunities.

Threat modeling transforms architecture knowledge into security analysis.

---

## Key Questions

* Who may attack the protocol?
* What assets may be targeted?
* What assumptions exist?
* How could assumptions fail?

---

## Expected Output

* Threat Actors
* Protected Assets
* Attack Surfaces
* Abuse Cases

---

# signer-validation.md

## Purpose

Review authorization logic.

Many critical vulnerabilities originate from improper signer validation.

---

## Common Issues

* Missing signer validation
* Incorrect signer validation
* Authorization bypass
* Privilege escalation

---

## Expected Output

* Signer Findings
* Authorization Findings

---

# account-validation.md

## Purpose

Review account ownership and account relationships.

Many Solana exploits rely on malicious account substitution.

---

## Common Issues

* Missing ownership validation
* Missing account relationship validation
* Unchecked accounts
* Arbitrary account injection

---

## Expected Output

* Ownership Findings
* Account Relationship Findings

---

# pda-security.md

## Purpose

Review Program Derived Address security.

PDAs are among the most critical components in Solana protocols.

---

## Common Issues

* PDA spoofing
* Missing bump validation
* User-controlled seeds
* PDA signer abuse

---

## Expected Output

* PDA Findings
* Signer Abuse Findings

---

# authority-management.md

## Purpose

Review privileged access controls.

---

## Common Issues

* Missing authority validation
* Authority escalation
* Governance abuse
* Treasury control risks

---

## Expected Output

* Authority Findings
* Governance Findings

---

# token-security.md

## Purpose

Review SPL Token and Token-2022 security assumptions.

---

## Common Issues

* Missing mint validation
* Unauthorized minting
* Reward manipulation
* Treasury token substitution

---

## Expected Output

* Token Findings
* Reward Findings

---

# cpi-security.md

## Purpose

Review Cross Program Invocation security.

---

## Common Issues

* Unvalidated program IDs
* Malicious CPI targets
* Dependency abuse
* Unsafe invoke_signed usage

---

## Expected Output

* CPI Findings
* Dependency Findings

---

# audit-checklist.md

## Purpose

Provide a repeatable review process.

The checklist ensures that major security categories are not overlooked.

---

## Coverage

* Signers
* Accounts
* PDAs
* Authorities
* Tokens
* CPIs
* Governance
* Economics

---

# risk-scoring.md

## Purpose

Assign consistent severity levels.

---

## Supported Ratings

* Critical
* High
* Medium
* Low
* Informational

---

# attack-scenarios.md

## Purpose

Simulate realistic attack paths.

---

## Example Scenarios

* Treasury theft
* Authority escalation
* Reward farming
* PDA abuse
* Governance takeover

---

# remediation-guide.md

## Purpose

Generate actionable fixes.

---

## Expected Output

* Root Cause
* Required Fix
* Hardening Recommendations

---

# audit-report-template.md

## Purpose

Generate professional security reports.

---

## Report Sections

* Executive Summary
* Architecture Analysis
* Threat Model
* Findings
* Recommendations
* Risk Rating

---

# Supported Vulnerability Classes

The skill supports detection and analysis of the following vulnerability categories.

---

## Authorization Vulnerabilities

Examples:

* Missing signer validation
* Missing authority validation
* Privilege escalation
* Unauthorized administration

---

## Account Validation Vulnerabilities

Examples:

* Account substitution
* Missing ownership validation
* Missing relationship validation
* Unchecked account usage

---

## PDA Vulnerabilities

Examples:

* PDA spoofing
* Missing bump validation
* User-controlled PDA derivation
* PDA signer abuse

---

## Treasury Vulnerabilities

Examples:

* Unauthorized withdrawals
* Treasury account substitution
* Treasury authority abuse

---

## Token Vulnerabilities

Examples:

* Unauthorized minting
* Mint authority abuse
* Reward theft
* Token account substitution

---

## CPI Vulnerabilities

Examples:

* Unvalidated CPI targets
* Program ID spoofing
* Dependency abuse
* Malicious external execution

---

## Governance Vulnerabilities

Examples:

* Governance capture
* Proposal abuse
* Upgrade authority abuse
* Emergency authority abuse

---

## Economic Vulnerabilities

Examples:

* Reward farming
* Infinite reward loops
* Sybil attacks
* Incentive manipulation

---

## Oracle Vulnerabilities

Examples:

* Stale prices
* Oracle manipulation
* Incorrect market assumptions

---

## Upgradeability Vulnerabilities

Examples:

* Unsafe upgrade authority
* Hidden upgrade paths
* Centralized control risks


# Severity Classification

The skill uses a structured severity classification model to ensure findings are reported consistently.

Severity is determined using two primary factors:

* Impact
* Likelihood

---

## Critical

Critical findings may result in:

* Direct loss of user funds
* Treasury compromise
* Unauthorized token minting
* Governance takeover
* Complete protocol compromise

Examples:

* Missing authority validation leading to treasury theft
* PDA signer abuse resulting in unauthorized transfers
* Unauthorized mint authority access

Expected Action:

Immediate remediation before deployment.

---

## High

High findings may result in:

* Significant protocol disruption
* Privilege escalation
* Unauthorized reward claims
* Unsafe external execution

Examples:

* Missing signer validation
* Unvalidated CPI target
* Reward theft opportunities

Expected Action:

Fix before production deployment.

---

## Medium

Medium findings weaken security assumptions but may require additional conditions to exploit.

Examples:

* Incomplete validation
* Weak authority separation
* Missing defense-in-depth controls

Expected Action:

Fix before major protocol growth.

---

## Low

Low findings represent minor weaknesses.

Examples:

* Inconsistent validation
* Minor hardening opportunities

Expected Action:

Address when practical.

---

## Informational

Informational findings improve security posture but are not vulnerabilities.

Examples:

* Missing documentation
* Missing event emissions
* Best-practice recommendations

Expected Action:

Optional improvement.

---

# Risk Matrix

| Impact   | Likelihood | Severity |
| -------- | ---------- | -------- |
| Critical | High       | Critical |
| Critical | Medium     | Critical |
| High     | High       | High     |
| High     | Medium     | High     |
| Medium   | High       | Medium   |
| Medium   | Medium     | Medium   |
| Low      | High       | Low      |
| Low      | Medium     | Low      |

---

# Repository Structure

The repository is organized as a modular security review framework.

```text
solana-auditor-skill/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── examples/
│   ├── insecure-vault.md
│   ├── insecure-token.md
│   ├── secure-example.md
│   └── real-anchor-audit.md
│
└── solana-auditor-skill/
    ├── SKILL.md
    ├── usage.md
    ├── audit-checklist.md
    │
    ├── architecture-analysis.md
    ├── threat-modeling.md
    │
    ├── signer-validation.md
    ├── account-validation.md
    ├── pda-security.md
    ├── authority-management.md
    ├── token-security.md
    ├── cpi-security.md
    │
    ├── risk-scoring.md
    ├── attack-scenarios.md
    ├── remediation-guide.md
    └── audit-report-template.md
```

---

# File Reference Guide

This section explains the purpose of every file in the repository.

---

## README.md

Primary documentation.

Provides:

* Framework overview
* Methodology
* Module explanations
* Examples
* Usage guidance

---

## SKILL.md

Core skill definition.

Defines:

* Skill purpose
* Trigger conditions
* Review methodology
* Activation criteria

This file acts as the entry point for AI agents.

---

## usage.md

Usage instructions.

Provides:

* Example prompts
* Recommended workflows
* Expected outputs

---

## audit-checklist.md

Security review checklist.

Used to ensure review consistency.

Provides:

* Review coverage
* Validation checklist
* Final security decision framework

---

## architecture-analysis.md

Architecture review framework.

Focuses on:

* Protocol structure
* Asset flows
* Authority hierarchy
* Account inventory

---

## threat-modeling.md

Threat analysis framework.

Focuses on:

* Threat actors
* Protected assets
* Attack surfaces
* Abuse cases

---

## signer-validation.md

Authorization review framework.

Focuses on:

* Signer requirements
* Authorization controls
* Access control assumptions

---

## account-validation.md

Account review framework.

Focuses on:

* Ownership validation
* Account relationships
* Account injection risks

---

## pda-security.md

PDA review framework.

Focuses on:

* PDA derivation
* Bump validation
* Signer safety

---

## authority-management.md

Authority review framework.

Focuses on:

* Privileged roles
* Authority rotation
* Governance controls

---

## token-security.md

Token review framework.

Focuses on:

* SPL Tokens
* Token-2022
* Treasury security
* Reward systems

---

## cpi-security.md

Cross Program Invocation review framework.

Focuses on:

* Program validation
* Dependency assumptions
* External execution paths

---

## risk-scoring.md

Severity framework.

Provides:

* Risk classifications
* Severity guidelines
* Prioritization methodology

---

## attack-scenarios.md

Threat simulation framework.

Provides:

* Realistic attack paths
* Abuse case modeling
* Exploit feasibility analysis

---

## remediation-guide.md

Fix recommendation framework.

Provides:

* Root cause analysis
* Security recommendations
* Hardening guidance

---

## audit-report-template.md

Report generation framework.

Provides:

* Executive summary structure
* Finding templates
* Final report format

---

## examples/

Provides practical examples.

Includes:

* Vulnerable examples
* Secure examples
* Example audit reports

The examples demonstrate how the framework should be applied during real-world security reviews.

---

# Example Audit Workflow

The following example demonstrates how the skill should be applied during a real-world security review.

## Input

User Prompt:

```text
Audit this Solana Anchor program for security vulnerabilities.
```

---

## Phase 1

Protocol Understanding

Questions:

- What does the protocol do?
- What assets exist?
- Who controls those assets?
- What assumptions must remain true?

Output:

```text
Protocol Type:
Treasury Vault

Protected Assets:
Treasury Funds

Critical Assumption:
Only authorized administrators may withdraw funds.
```

---

## Phase 2

Architecture Analysis

Review:

- Instructions
- Accounts
- PDA relationships
- Authority hierarchy

Output:

```text
Instructions:
- initialize
- withdraw
- update_authority

Critical Accounts:
- Config PDA
- Treasury PDA

Authority:
Admin Authority
```

---

## Phase 3

Threat Modeling

Review:

- External users
- Administrators
- Compromised authorities

Output:

```text
Threat Actor:
External User

Goal:
Steal Treasury Funds

Attack Surface:
Withdraw Instruction
```

---

## Phase 4

Security Review

Review:

- Signer validation
- Account validation
- PDA security
- Authority management
- Token security
- CPI security

Output:

```text
Finding:
Missing Authority Validation

Severity:
Critical
```

---

## Phase 5

Risk Classification

Review:

- Impact
- Likelihood

Output:

```text
Impact:
Treasury Theft

Likelihood:
High

Severity:
Critical
```

---

## Phase 6

Remediation

Output:

```text
Validate authority ownership before executing treasury withdrawals.
```

---

## Phase 7

Audit Report

Output:

```text
1 Critical Finding
1 High Finding

Final Rating:
High Risk
```

---

# Example Findings

The following findings demonstrate the expected output quality.

---

## CRIT-01

### Title

Missing Authority Validation

### Severity

Critical

### Description

The protocol performs treasury withdrawals without validating authority ownership.

### Impact

Attackers may execute unauthorized withdrawals.

### Attack Scenario

1. Attacker calls withdraw().
2. Attacker supplies a destination account.
3. Treasury assets are transferred.
4. Assets leave protocol control.

### Recommendation

Validate authority ownership before executing privileged operations.

---

## HIGH-01

### Title

Unvalidated CPI Target

### Severity

High

### Description

The protocol executes CPIs without validating the target program ID.

### Impact

Attackers may redirect execution to malicious programs.

### Recommendation

Validate expected program IDs before every CPI call.

---

## MED-01

### Title

Weak Authority Separation

### Severity

Medium

### Description

Treasury authority and upgrade authority share the same administrative key.

### Impact

Compromise of a single key may affect multiple protocol functions.

### Recommendation

Separate authorities and introduce multisig protections.

---

# Example Audit Report

The following example demonstrates a simplified audit report.

---

## Executive Summary

Project:

Simple Treasury Vault

Audit Scope:

- Treasury Logic
- Authority Management
- PDA Validation

Findings:

| Severity | Count |
|-----------|-----------|
| Critical | 1 |
| High | 1 |
| Medium | 1 |
| Low | 0 |
| Informational | 0 |

---

## Findings

### CRIT-01

Missing Authority Validation

### HIGH-01

Unvalidated CPI Target

### MED-01

Weak Authority Separation

---

## Final Risk Rating

High Risk

---

## Conclusion

The protocol contains authorization weaknesses that may lead to treasury compromise.

Critical findings should be remediated before production deployment.

---

# Prompt Library

The following prompts can be used with this skill.

## General Audit

```text
Audit this Solana program.
```

```text
Review this Anchor smart contract for security issues.
```

```text
Generate a complete audit report.
```

---

## Architecture Analysis

```text
Analyze the architecture of this Solana protocol.
```

```text
Identify critical assets and trust assumptions.
```

---

## Threat Modeling

```text
Build a threat model for this protocol.
```

```text
Identify attack surfaces and threat actors.
```

---

## Signer Validation

```text
Review signer validation logic.
```

```text
Check for authorization vulnerabilities.
```

---

## Account Validation

```text
Review account ownership validation.
```

```text
Check for account substitution attacks.
```

---

## PDA Security

```text
Review PDA security assumptions.
```

```text
Check for PDA signer abuse.
```

---

## Token Security

```text
Review SPL Token security.
```

```text
Check for unauthorized minting risks.
```

---

## CPI Security

```text
Review all CPI calls for security risks.
```

```text
Identify unsafe invoke_signed usage.
```

---

## Governance Security

```text
Review governance permissions.
```

```text
Check for authority escalation risks.
```

---

## Full Security Review

```text
Perform a complete security review using all available modules.
```

```text
Generate architecture analysis, threat model, findings, severity ratings, remediation guidance, and final audit report.
```

---

# Limitations

While the framework provides structured security analysis, it has several limitations.

## Not a Replacement for Professional Audits

This framework is designed as a first-pass security review process.

Projects that manage real user funds should still undergo independent security audits before production deployment.

Recommended audit firms include:

- OtterSec
- Zellic
- Halborn
- Neodyme
- Sec3
- Trail of Bits

---

## Cannot Guarantee Vulnerability Absence

No security review framework can guarantee that a protocol is free from vulnerabilities.

Security is a continuous process.

Even after review:

- New attack techniques may emerge
- External dependencies may change
- Governance assumptions may fail
- Economic conditions may evolve

---

## Limited By Available Context

Audit quality depends on available information.

Incomplete documentation, missing source files, hidden dependencies, or incorrect assumptions may reduce review quality.

---

## Economic Analysis Constraints

Complex economic systems may require:

- Simulations
- Market testing
- Incentive modeling
- Specialized economic review

These areas may require additional analysis beyond source code review.

---

## Governance Risks

Governance systems often involve social and organizational risks that cannot be fully evaluated through source code alone.

Examples:

- Multisig participant risk
- Key management risk
- Governance capture
- Operational security failures

---

## Operational Security Risks

The framework focuses primarily on protocol security.

It does not fully assess:

- Infrastructure security
- Server security
- Key management procedures
- Internal team operational security

---

# Future Improvements

The framework is designed to evolve over time.

Future versions may include additional security modules and analysis capabilities.

---

## Planned Security Modules

Potential future additions:

- Oracle Security Review
- MEV Analysis
- Liquidation Security Review
- Staking Security Review
- DeFi Risk Review
- NFT Security Review
- Governance Security Deep Review

---

## Enhanced Economic Analysis

Future versions may provide:

- Incentive modeling
- Reward simulation
- Economic attack analysis
- Sybil resistance assessment

---

## Advanced Threat Modeling

Future versions may support:

- Multi-stage attack simulation
- Protocol dependency mapping
- Ecosystem-level threat analysis

---

## Automated Report Enhancements

Future versions may provide:

- Enhanced report generation
- Structured finding export
- Standardized reporting formats

---

# Who This Skill Is For

This framework is intended for:

### Solana Developers

Developers seeking early-stage security feedback before deployment.

### AI Coding Agents

Agents that require structured security review workflows.

### Protocol Teams

Teams preparing for security reviews and production launches.

### Grant Reviewers

Reviewers assessing protocol security posture.

### Security Researchers

Researchers seeking a repeatable review methodology.

### Auditors

Auditors looking for a structured review framework.

---

# Design Principles

The framework is built around the following principles.

## Security Before Features

User funds and protocol integrity take priority over feature delivery.

---

## Structured Thinking

Security reviews should follow repeatable processes rather than intuition alone.

---

## Transparency

Findings should be clearly explained and supported by evidence.

---

## Reproducibility

Different reviewers should reach similar conclusions when following the same methodology.

---

## Practical Recommendations

Every finding should include actionable remediation guidance.

---

# Contributing

Contributions are welcome.

Potential contribution areas include:

- Additional vulnerability classes
- New threat models
- New audit examples
- Improved report templates
- Additional review checklists
- Documentation improvements

---

# Acknowledgements

This framework was inspired by the methodologies and educational resources developed by the broader security community.

Special thanks to:

- Solana Security Community
- Anchor Framework Contributors
- Trail of Bits
- OtterSec
- Zellic
- Halborn
- Neodyme
- Sec3

for advancing blockchain security research and best practices.

---

# License

MIT License

Copyright (c) 2026 Pasha Muhammad

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.