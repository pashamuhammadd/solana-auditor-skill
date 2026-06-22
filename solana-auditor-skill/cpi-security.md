# CPI Security

Cross Program Invocation (CPI) is one of the most powerful features in Solana.

It allows programs to interact with external programs such as SPL Token, Token-2022, Metaplex, Jupiter, Pyth, and other custom protocols.

Improper CPI validation can lead to fund theft, privilege escalation, signer abuse, malicious account injection, and protocol compromise.

---

# Objectives

The auditor must verify:

- Program ID validation
- CPI target validation
- Account validation
- Signer safety
- PDA signer usage
- External dependency trust assumptions
- User-controlled CPI inputs

---

# Why CPI Security Matters

CPIs allow a program to execute actions on behalf of users and PDAs.

If CPI interactions are not validated correctly:

- Assets may be stolen
- Treasuries may be drained
- Unauthorized transfers may occur
- Malicious programs may be called
- Protocol assumptions may be violated

---

# Common Vulnerabilities

## Unvalidated Program ID

Example:

Program accepts arbitrary program accounts.

Risk:

Users may redirect CPI calls to malicious programs.

Severity:

Critical

---

## Malicious CPI Target

Example:

Protocol assumes a trusted program but never validates its address.

Risk:

Unexpected execution behavior.

Severity:

Critical

---

## User-Controlled CPI Inputs

Example:

Users control accounts passed into CPI calls.

Risk:

Malicious account injection.

Severity:

High

---

## PDA Signer Abuse

Example:

invoke_signed() is executed with unsafe signer seeds.

Risk:

Unauthorized privileged actions.

Severity:

Critical

---

## Unsafe Token Program Assumptions

Example:

Protocol assumes SPL Token Program but never validates the program account.

Risk:

Unexpected token behavior.

Severity:

High

---

# CPI Review Process

For every CPI identify:

- Target program
- Purpose
- Accounts passed
- Signers used
- PDA signers used
- Assets affected

Questions:

- Why is this CPI necessary?
- Is the target trusted?
- Are accounts validated?
- Can users influence inputs?

---

# Program ID Validation

Review every CPI target.

Examples:

- SPL Token Program
- Associated Token Program
- Metaplex
- Jupiter
- Pyth
- Switchboard

Questions:

- Is the expected program ID enforced?
- Can users substitute another program?
- Is ownership validated?

Risk Indicators:

- Arbitrary program IDs
- User-controlled program IDs
- Missing program checks

---

# Account Injection Review

Review accounts passed into CPIs.

Questions:

- Can attackers inject arbitrary accounts?
- Are token accounts validated?
- Are treasury accounts validated?
- Are PDA relationships validated?

Risk Indicators:

- UncheckedAccount used directly
- Missing ownership validation
- Missing PDA validation

---

# PDA Signer Review

Review every:

```rust
invoke_signed(...)
```

call.

Verify:

- Signer seeds
- PDA ownership
- Authority assumptions
- Target program safety

Questions:

- Can users influence signer seeds?
- Can signers be abused?
- Can privileged actions be triggered unexpectedly?

Risk Indicators:

- User-controlled signer seeds
- Unexpected signer authority
- Privileged CPI execution

---

# Token CPI Review

Review:

- Mint operations
- Burn operations
- Transfers
- Freeze operations

Questions:

- Is mint authority validated?
- Is token ownership validated?
- Is transfer authority validated?

---

# Oracle CPI Review

Review:

- Pyth
- Switchboard
- Other oracle providers

Questions:

- Is oracle source validated?
- Can stale prices be used?
- Can manipulated data be accepted?

Risk Indicators:

- Missing freshness checks
- Untrusted oracle sources
- Single oracle dependency

---

# External Dependency Review

Document every external dependency.

Example:

```text
Dependency:
SPL Token Program

Purpose:
Token transfers

Trust Assumption:
Program behaves according to SPL Token specification

Risk:
Unexpected behavior if incorrect program is used
```

---

# Secure Patterns

## Program Validation

Always validate expected program IDs before CPI execution.

---

## Account Validation

Validate:

- Ownership
- Authority
- PDA relationships
- Token mint

before passing accounts into CPI calls.

---

## Signer Validation

Verify signer authority before invoke_signed() execution.

---

# Findings Template

## Finding

Title:
Unvalidated CPI Program ID

Severity:
Critical

Description:
The protocol performs a CPI without validating the expected target program.

Impact:
Attackers may redirect execution to malicious programs.

Recommendation:
Validate the program ID before executing the CPI.

---

# Audit Questions

Ask:

- Which program is being called?
- Is the program trusted?
- Is the program ID validated?
- Can users influence CPI inputs?
- Can PDA signers be abused?
- Are accounts validated before CPI execution?
- Can external dependencies fail safely?

---

# Red Flags

Immediately flag:

- Unvalidated program IDs
- Arbitrary CPI targets
- User-controlled CPI programs
- Unsafe invoke_signed() usage
- Account injection risks
- Missing oracle validation
- Missing dependency documentation
- Untrusted external execution paths