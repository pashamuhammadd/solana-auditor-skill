# PDA Security

Program Derived Addresses (PDAs) are one of the most important security primitives in Solana.

Incorrect PDA validation can lead to account spoofing, unauthorized state modifications, treasury compromise, signer abuse, and protocol takeover.

Every PDA must be validated explicitly.

---

# Objectives

The auditor must verify:

- PDA derivation correctness
- Seed validation
- Bump validation
- PDA ownership
- PDA authority assumptions
- PDA signer safety
- PDA lifecycle security

---

# Why PDA Security Matters

PDAs are commonly used for:

- State accounts
- Treasury accounts
- Vaults
- Escrow systems
- Reward pools
- NFT collections
- Staking systems
- Governance systems

If a PDA is incorrectly validated, attackers may:

- Replace protocol accounts
- Redirect funds
- Escalate privileges
- Bypass authorization
- Forge protocol state

---

# Common Vulnerabilities

## Missing PDA Validation

Example:

Program expects a PDA but never verifies seeds.

Risk:

Attacker may provide a malicious account.

Severity:

Critical

---

## Missing Bump Validation

Example:

Program assumes the bump is correct.

Risk:

Unexpected PDA derivation behavior.

Severity:

Medium

---

## User-Controlled PDA Seeds

Example:

Users influence critical PDA seeds.

Risk:

Unexpected account creation and authority issues.

Severity:

High

---

## PDA Authority Confusion

Example:

Protocol assumes a PDA controls an asset.

Ownership is never verified.

Risk:

Unauthorized asset control.

Severity:

Critical

---

## PDA Signer Abuse

Example:

Program signs CPI requests using unexpected seeds.

Risk:

Unauthorized external actions.

Severity:

Critical

---

# PDA Derivation Review

For every PDA identify:

- PDA name
- Purpose
- Seeds
- Bump
- Authority
- Owner
- Lifecycle

Example:

```text
PDA:
VaultState

Purpose:
Protocol treasury state

Seeds:
["vault", authority.key()]

Bump:
vault.bump

Authority:
Admin

Owner:
Program
```

---

# Seed Validation Review

For every PDA ask:

- Are seeds deterministic?
- Are seeds documented?
- Are seeds validated?
- Can users influence seeds?
- Can seeds collide?
- Can seeds be reused unexpectedly?

Review:

- Static seeds
- Dynamic seeds
- User-derived seeds
- Treasury-derived seeds

---

# Bump Validation Review

Verify:

- Bump exists
- Bump is stored correctly
- Bump is validated consistently
- Bump cannot be manipulated

Questions:

- Is the stored bump trusted?
- Is the bump recomputed?
- Can users provide arbitrary bumps?

---

# PDA Ownership Review

Verify:

- PDA owner
- Program ownership
- Expected authority

Questions:

- Who controls this PDA?
- Who can modify it?
- Who can close it?
- Can ownership be spoofed?

---

# PDA Lifecycle Review

Review:

- Initialization
- Updates
- Closures
- Re-initialization

Questions:

- Can PDA be recreated?
- Can PDA be reinitialized?
- Can PDA data persist unexpectedly?
- Can users close protocol PDAs?

---

# PDA Signer Review

Review all:

```rust
invoke_signed(...)
```

calls.

Verify:

- Signer seeds are correct
- Signer seeds are validated
- Signer authority is expected
- CPI targets are trusted

Questions:

- Can users influence signer seeds?
- Can attackers trigger privileged CPI actions?
- Can PDAs sign unexpectedly?

---

# Secure Patterns

## PDA Verification

```rust
#[account(
    seeds = [b"vault", authority.key().as_ref()],
    bump
)]
pub vault: Account<'info, VaultState>;
```

---

## PDA Authority Validation

Verify PDA authority relationships explicitly.

```rust
require!(
    vault.authority == authority.key(),
    ErrorCode::Unauthorized
);
```

---

# Findings Template

## Finding

Title:
Missing PDA Validation

Severity:
Critical

Description:
The instruction accepts an account expected to be a PDA but does not validate its derivation.

Impact:
Attackers may substitute arbitrary accounts and manipulate protocol behavior.

Recommendation:
Validate PDA seeds and bump before trusting account data.

---

# Audit Questions

Ask:

- Is this account a PDA?
- Are seeds validated?
- Is bump validated?
- Is ownership verified?
- Is authority verified?
- Can users influence derivation?
- Can PDA signer privileges be abused?

---

# Red Flags

Immediately flag:

- Missing PDA validation
- Missing bump validation
- User-controlled critical seeds
- PDA signer abuse
- PDA ownership not verified
- Treasury PDA not validated
- Reinitializable protocol PDAs
- Closable protocol-critical PDAs