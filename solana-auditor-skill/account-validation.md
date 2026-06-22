# Account Validation

Account validation is a core security requirement in Solana programs.

Every account passed into an instruction must be verified before it is trusted.

Failure to validate accounts correctly can result in unauthorized state changes, fund theft, PDA spoofing, token manipulation, and privilege escalation.

---

# Objectives

The auditor must verify:

- Account ownership
- Account type correctness
- PDA authenticity
- Account relationships
- Expected authorities
- Writable permissions
- Initialization state

---

# Why Account Validation Matters

Solana allows users to provide accounts when calling instructions.

Programs must never assume accounts are valid.

Without validation:

- Users may substitute malicious accounts
- Treasury accounts may be replaced
- State accounts may be spoofed
- Token accounts may be redirected
- Rewards may be stolen

---

# Common Vulnerabilities

## Missing Ownership Validation

Example:

A state account is used without verifying ownership.

```rust
let config = &ctx.accounts.config;
```

Missing:

```rust
require!(
    config.owner == program_id,
    ErrorCode::InvalidOwner
);
```

Risk:

Attacker supplies arbitrary account data.

Severity:

Critical

---

## Missing PDA Validation

Example:

Program expects a PDA.

However:

- Seeds are not checked
- Bump is not checked

Risk:

PDA spoofing.

Severity:

Critical

---

## Missing Account Relationship Validation

Example:

```rust
vault.authority
```

exists but is never compared against:

```rust
authority.key()
```

Risk:

Unauthorized access.

Severity:

High

---

## Incorrect Writable Permissions

Example:

Sensitive account marked mutable unnecessarily.

Risk:

Unexpected state modification.

Severity:

Medium

---

## Unchecked Account Usage

Example:

```rust
pub treasury: UncheckedAccount<'info>
```

used directly.

Risk:

Attacker-controlled account injection.

Severity:

High

---

# Ownership Validation

For every account ask:

- Who owns this account?
- Which program created it?
- Can ownership be spoofed?
- Is ownership explicitly verified?

Review:

- State accounts
- Token accounts
- Treasury accounts
- PDA accounts

---

# Account Relationship Validation

Review relationships between accounts.

Example:

```text
Config
 └─ Authority

Vault
 └─ Authority

Treasury
 └─ Vault
```

Verify:

- Authority matches expected authority
- Treasury belongs to vault
- Vault belongs to protocol
- User account belongs to user

Never trust relationships implicitly.

---

# Initialization Validation

Verify:

- Account is initialized
- Account contains expected data
- Account version is supported
- Account state is valid

Questions:

- Can uninitialized accounts be used?
- Can stale accounts be reused?
- Can closed accounts be referenced?

---

# PDA Validation

For PDA accounts verify:

- Seeds
- Bump
- Ownership
- Authority

Questions:

- Is PDA recreated correctly?
- Are seeds deterministic?
- Can users influence seeds?
- Is bump verified?

---

# Token Account Validation

For token accounts verify:

- Token owner
- Mint
- Authority
- Program owner

Questions:

- Can attacker substitute token accounts?
- Is mint validated?
- Is ownership validated?

---

# Secure Patterns

## Validate Account Ownership

```rust
require!(
    account.owner == program_id,
    ErrorCode::InvalidOwner
);
```

---

## Validate Authority Relationship

```rust
require!(
    vault.authority == authority.key(),
    ErrorCode::Unauthorized
);
```

---

## Validate Expected Account

```rust
require_keys_eq!(
    treasury.key(),
    config.treasury,
    ErrorCode::InvalidTreasury
);
```

---

# Findings Template

## Finding

Title:
Missing Account Validation

Severity:
High

Description:
The instruction accepts user-provided accounts without verifying ownership or expected relationships.

Impact:
Attackers may substitute malicious accounts and manipulate protocol behavior.

Recommendation:
Validate ownership, account relationships, PDA derivation, and expected authorities.

---

# Audit Questions

Ask:

- Who owns this account?
- Who created this account?
- Is ownership verified?
- Is the account initialized?
- Is the account relationship verified?
- Can users substitute this account?
- Can attackers inject arbitrary accounts?

---

# Red Flags

Immediately flag:

- UncheckedAccount used in critical paths
- Missing ownership validation
- Missing PDA validation
- Missing authority relationships
- User-controlled treasury accounts
- Arbitrary token account substitution
- Uninitialized account usage
- Writable accounts without necessity