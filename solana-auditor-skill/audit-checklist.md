# Audit Checklist

This checklist provides a quick security review workflow for Solana smart contracts and Anchor programs.

The checklist should be completed before generating a final audit report.

---

# Protocol Understanding

- [ ] Protocol purpose identified
- [ ] Core instructions documented
- [ ] Protected assets identified
- [ ] Trust assumptions documented
- [ ] Threat actors identified

---

# Architecture Analysis

- [ ] Account inventory completed
- [ ] Authority model documented
- [ ] Asset flows documented
- [ ] Treasury flows documented
- [ ] Upgradeability reviewed
- [ ] External dependencies documented

---

# Signer Validation

- [ ] Required signers validated
- [ ] Privileged actions protected
- [ ] Authority signer verified
- [ ] Treasury signers verified
- [ ] Mint authority signers verified

Red Flags:

- [ ] Missing signer validation
- [ ] Signer not linked to authority
- [ ] Privileged actions accessible to users

---

# Account Validation

- [ ] Account ownership verified
- [ ] Account relationships verified
- [ ] Initialization state verified
- [ ] Writable permissions reviewed
- [ ] Critical accounts documented

Red Flags:

- [ ] UncheckedAccount used in critical path
- [ ] Missing ownership validation
- [ ] User-controlled critical accounts

---

# PDA Security

- [ ] PDA seeds validated
- [ ] PDA bump validated
- [ ] PDA ownership verified
- [ ] PDA authority verified
- [ ] PDA lifecycle reviewed

Red Flags:

- [ ] Missing PDA validation
- [ ] User-controlled seeds
- [ ] Reinitializable protocol PDA
- [ ] Unsafe PDA signer usage

---

# Authority Management

- [ ] Authority ownership verified
- [ ] Authority rotation reviewed
- [ ] Treasury authority reviewed
- [ ] Mint authority reviewed
- [ ] Upgrade authority reviewed
- [ ] Governance protections reviewed

Red Flags:

- [ ] Authority escalation
- [ ] Single-key treasury control
- [ ] Single-key upgrade control
- [ ] Hidden administrative powers

---

# Token Security

- [ ] Token accounts validated
- [ ] Token mint validated
- [ ] Mint authority reviewed
- [ ] Freeze authority reviewed
- [ ] Treasury token accounts reviewed
- [ ] Reward distribution reviewed

Red Flags:

- [ ] Missing mint validation
- [ ] Unauthorized minting
- [ ] Treasury token substitution
- [ ] Unlimited token supply

---

# CPI Security

- [ ] Program IDs validated
- [ ] CPI targets documented
- [ ] CPI accounts validated
- [ ] invoke_signed reviewed
- [ ] External dependencies reviewed

Red Flags:

- [ ] Arbitrary CPI target
- [ ] Unvalidated program ID
- [ ] User-controlled CPI input
- [ ] Unsafe invoke_signed usage

---

# Economic Security

- [ ] Reward systems reviewed
- [ ] Staking systems reviewed
- [ ] Farming systems reviewed
- [ ] Incentive design reviewed
- [ ] Oracle assumptions reviewed

Red Flags:

- [ ] Infinite reward loops
- [ ] Sybil farming
- [ ] Oracle manipulation
- [ ] Economic extraction attacks

---

# Findings Review

- [ ] Critical findings documented
- [ ] High findings documented
- [ ] Medium findings documented
- [ ] Low findings documented
- [ ] Informational findings documented

---

# Remediation Review

- [ ] Root causes identified
- [ ] Fixes provided
- [ ] Hardening recommendations included
- [ ] Risk reductions explained

---

# Audit Report Review

- [ ] Executive summary included
- [ ] Architecture analysis included
- [ ] Threat model included
- [ ] Findings included
- [ ] Recommendations included
- [ ] Final risk rating included

---

# Final Security Decision

Choose one:

- [ ] Production Ready
- [ ] Low Risk
- [ ] Moderate Risk
- [ ] High Risk
- [ ] Very High Risk

Protocol should not be marked Production Ready if:

- [ ] Critical findings remain unresolved
- [ ] Treasury compromise is possible
- [ ] Unauthorized minting is possible
- [ ] Governance takeover is possible
- [ ] PDA signer abuse remains unresolved