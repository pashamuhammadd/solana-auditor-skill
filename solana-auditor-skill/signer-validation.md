# Signer Validation

Signer validation is one of the most critical security controls in Solana programs.

Every privileged action must verify that the correct signer has authorized the operation.

Failure to validate signers correctly can result in unauthorized state modifications, treasury theft, token mint abuse, and complete protocol compromise.

---

# Objectives

The auditor must verify:

- Required signers are enforced
- Authorities are properly validated
- Signer assumptions are documented
- Privileged actions cannot be executed by unauthorized users
- Signer checks are consistent across instructions

---

# Why Signer Validation Matters

A signer proves ownership of a private key.

Without signer validation:

- Anyone may execute privileged actions
- Treasury funds may be stolen
- Protocol configuration may be modified
- Tokens may be minted illegally
- NFTs may be manipulated
- Rewards may be abused

---

# Common Vulnerabilities

## Missing Signer Check

Example:

```rust
pub authority: AccountInfo<'info>
```

No verification:

```rust
authority.is_signer
```

Risk:

An attacker may pass any account and execute privileged actions.

Severity:

High

---

## Wrong Signer Account

Example:

The program checks:

```rust
user.is_signer
```

but should validate:

```rust
admin.is_signer
```

Risk:

Authorization bypass.

Severity:

High

---

## Signer Not Linked To Authority

Example:

A signer exists but is never compared against the stored authority.

```rust
require!(authority.is_signer);
```

Missing:

```rust
require!(
    authority.key() == config.authority,
    CustomError::Unauthorized
);
```

Risk:

Any signer may gain privileged access.

Severity:

Critical

---

## Missing Ownership Validation

Example:

Signer is verified.

However:

```rust
authority.is_signer
```

exists without checking ownership of the target account.

Risk:

Unauthorized modification of state.

Severity:

High

---

# Review Checklist

For every instruction ask:

## Privileged Actions

- Does this instruction require a signer?
- Which signer is expected?
- Is the signer verified?
- Is the signer compared against stored authority?

---

## Treasury Operations

Review:

- Withdrawals
- Transfers
- Treasury updates

Questions:

- Who can move funds?
- Is treasury authority validated?
- Can a user substitute accounts?

---

## Administrative Operations

Review:

- Config updates
- Authority rotation
- Fee updates
- Reward updates

Questions:

- Can unauthorized users perform these actions?
- Is admin authority verified?

---

## Token Operations

Review:

- Minting
- Burning
- Transfers
- Freeze operations

Questions:

- Is mint authority validated?
- Is freeze authority validated?
- Can users mint unexpectedly?

---

# Secure Patterns

## Authority Validation

```rust
require!(
    authority.key() == config.authority,
    ErrorCode::Unauthorized
);
```

---

## Signer Validation

```rust
require!(
    authority.is_signer,
    ErrorCode::Unauthorized
);
```

---

## Combined Validation

```rust
require!(
    authority.is_signer,
    ErrorCode::Unauthorized
);

require!(
    authority.key() == config.authority,
    ErrorCode::Unauthorized
);
```

Recommended for privileged operations.

---

# Findings Template

## Finding

Title:
Missing Signer Validation

Severity:
High

Description:
The instruction performs privileged operations without validating that the required authority has signed the transaction.

Impact:
Unauthorized users may execute privileged actions.

Recommendation:
Require signer validation and authority verification before performing state changes.

---

# Audit Questions

Ask:

- Who is expected to sign?
- Is signer validation enforced?
- Is authority validation enforced?
- Can users substitute signer accounts?
- Can users bypass authorization checks?
- Can signers control accounts they should not control?

---

# Red Flags

Immediately flag:

- Privileged instruction without signer validation
- Signer validation without authority validation
- Treasury withdrawal without signer checks
- Mint authority not validated
- Freeze authority not validated
- User-controlled authority accounts
- Signer assumptions documented nowhere
- Administrative instructions accessible to normal users