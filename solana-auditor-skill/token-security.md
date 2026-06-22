# Token Security

Token security is a critical component of every Solana protocol.

Most protocols interact with SPL Tokens, Token-2022 assets, NFTs, reward systems, treasuries, staking pools, or game economies.

Improper token validation can result in fund theft, unauthorized minting, reward exploitation, and protocol insolvency.

---

# Objectives

The auditor must verify:

- Token account ownership
- Token mint validation
- Mint authority security
- Freeze authority security
- Token transfer safety
- Token account relationships
- Treasury token security
- Reward distribution controls

---

# Why Token Security Matters

Tokens represent real value.

Compromised token controls may allow attackers to:

- Mint unlimited supply
- Drain treasuries
- Redirect rewards
- Freeze assets
- Manipulate staking systems
- Exploit game economies

---

# Common Vulnerabilities

## Missing Token Account Validation

Example:

The protocol accepts arbitrary token accounts.

Risk:

Users may redirect token transfers.

Severity:

Critical

---

## Missing Mint Validation

Example:

The protocol expects a specific token mint but never validates it.

Risk:

Attackers may provide malicious tokens.

Severity:

High

---

## Unauthorized Minting

Example:

Mint authority validation is missing.

Risk:

Unlimited token creation.

Severity:

Critical

---

## Unsafe Reward Distribution

Example:

Reward recipients are not validated.

Risk:

Reward theft.

Severity:

High

---

## Treasury Token Substitution

Example:

Treasury token account is user-controlled.

Risk:

Treasury drainage.

Severity:

Critical

---

# Token Account Validation

For every token account verify:

- Account owner
- Token mint
- Account authority
- Token program owner

Questions:

- Who controls this account?
- Does it belong to the expected user?
- Can attackers substitute it?
- Is ownership validated?

---

# Mint Validation Review

Review:

- Mint ownership
- Mint authority
- Supply controls
- Mint configuration

Questions:

- Is the mint expected?
- Can users inject another mint?
- Can mint authority be abused?
- Is supply capped?

---

# Mint Authority Review

Review:

- Current authority
- Rotation process
- Revocation process
- Governance protections

Questions:

- Who controls minting?
- Can mint authority be changed?
- Is mint authority documented?
- Can authority be compromised?

Risk Indicators:

- Unknown mint authority
- Single hot wallet authority
- Unlimited mint permissions

---

# Freeze Authority Review

Review:

- Freeze authority ownership
- Freeze authority scope
- Freeze authority governance

Questions:

- Who can freeze assets?
- Can freeze authority be abused?
- Can users be censored unexpectedly?

Risk Indicators:

- Undocumented freeze authority
- Centralized freeze control
- Emergency powers without governance

---

# Treasury Token Review

Review treasury token accounts.

Questions:

- Who owns treasury accounts?
- Are treasury accounts validated?
- Are treasury withdrawals protected?
- Can treasury accounts be substituted?

Required Validation:

- Mint validation
- Authority validation
- PDA validation
- Ownership validation

---

# Reward Distribution Review

Review:

- Reward calculations
- Reward eligibility
- Reward recipients
- Distribution authorities

Questions:

- Can rewards be farmed?
- Can rewards be duplicated?
- Can users receive unintended rewards?
- Can authorities manipulate rewards?

---

# Token Transfer Review

For every token transfer verify:

- Source account
- Destination account
- Authority
- Expected mint

Questions:

- Can destination accounts be substituted?
- Can unauthorized transfers occur?
- Is transfer authority validated?

---

# Token-2022 Review

When auditing Token-2022 assets review:

- Transfer hooks
- Metadata pointers
- Permanent delegates
- Transfer fees
- Confidential transfers

Questions:

- Are extensions understood?
- Can extensions introduce risk?
- Are delegated permissions documented?

---

# NFT Security Review

Review:

- Collection authority
- Metadata authority
- Mint authority
- Update authority

Questions:

- Who controls metadata?
- Can NFTs be modified unexpectedly?
- Can collection membership be manipulated?

---

# Secure Patterns

## Token Account Validation

Verify:

- Expected mint
- Expected owner
- Expected authority

before every transfer.

---

## Treasury Validation

Treasury accounts should:

- Be PDA-controlled
- Be ownership-validated
- Be mint-validated
- Require authorized signers

---

# Findings Template

## Finding

Title:
Missing Token Account Validation

Severity:
Critical

Description:
The protocol accepts token accounts without verifying ownership or expected mint relationships.

Impact:
Attackers may redirect funds or manipulate protocol behavior.

Recommendation:
Validate ownership, mint, authority, and expected account relationships before token operations.

---

# Audit Questions

Ask:

- Which mint is expected?
- Who owns this token account?
- Can users substitute token accounts?
- Can unauthorized minting occur?
- Is treasury security sufficient?
- Are rewards protected?
- Is transfer authority validated?

---

# Red Flags

Immediately flag:

- Missing mint validation
- Missing token account validation
- User-controlled treasury accounts
- Unauthorized mint authority
- Unlimited token supply
- Reward duplication risks
- NFT authority abuse
- Token-2022 extensions ignored