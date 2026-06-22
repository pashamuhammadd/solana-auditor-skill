# Remediation Guide

A security finding is only valuable if it can be fixed.

The purpose of remediation is to provide clear, actionable guidance that reduces risk and improves protocol security.

Auditors should explain not only what is wrong, but also how to fix it safely.

---

# Objectives

The auditor must:

- Explain root causes
- Explain security impact
- Recommend practical fixes
- Minimize implementation ambiguity
- Preserve protocol functionality
- Encourage secure design patterns

---

# Remediation Principles

Good remediation should be:

- Clear
- Specific
- Actionable
- Testable
- Maintainable

Avoid vague recommendations such as:

```text
Improve security validation.
```

Instead provide:

```text
Validate authority ownership before executing treasury withdrawals.
```

---

# Remediation Workflow

For every finding:

1. Explain the issue
2. Explain why it is dangerous
3. Explain the root cause
4. Recommend a fix
5. Explain expected outcome

---

# Root Cause Analysis

Every finding should identify:

- Missing validation
- Incorrect assumptions
- Insecure design
- Logic flaws
- Access control weaknesses
- Dependency risks

Example:

```text
Root Cause:
Treasury withdrawals rely on signer validation but fail to verify authority ownership.
```

---

# Authority Validation Fixes

Common issue:

```text
Missing authority validation
```

Remediation:

- Verify signer status
- Verify authority ownership
- Restrict privileged actions

Example:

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

---

# PDA Security Fixes

Common issue:

```text
Missing PDA validation
```

Remediation:

- Validate PDA seeds
- Validate bumps
- Verify ownership
- Verify authority relationships

Example:

```rust
#[account(
    seeds = [b"vault", authority.key().as_ref()],
    bump
)]
pub vault: Account<'info, VaultState>;
```

---

# Account Validation Fixes

Common issue:

```text
Unchecked account usage
```

Remediation:

- Verify ownership
- Verify account type
- Verify relationships
- Avoid trusting user-supplied accounts

Questions:

- Who owns this account?
- Who created it?
- Is ownership enforced?

---

# Token Security Fixes

Common issue:

```text
Missing mint validation
```

Remediation:

- Verify expected mint
- Verify token ownership
- Verify transfer authority

Questions:

- Is the mint trusted?
- Can users substitute token accounts?
- Is authority validated?

---

# CPI Security Fixes

Common issue:

```text
Unvalidated CPI target
```

Remediation:

- Validate program IDs
- Validate CPI accounts
- Validate signer assumptions

Questions:

- Is the target trusted?
- Can users influence execution?
- Are dependencies documented?

---

# Authority Management Fixes

Common issue:

```text
Centralized authority control
```

Remediation:

- Introduce multisig
- Introduce governance
- Introduce timelocks
- Separate critical authorities

Recommended:

```text
Treasury Authority
≠
Mint Authority
≠
Upgrade Authority
```

---

# Treasury Security Fixes

Common issue:

```text
Treasury account substitution
```

Remediation:

- Validate treasury PDA
- Validate ownership
- Restrict withdrawal permissions
- Emit audit events

Questions:

- Can users redirect funds?
- Is treasury ownership verified?

---

# Governance Fixes

Common issue:

```text
Governance capture risk
```

Remediation:

- Add proposal review periods
- Add timelocks
- Add multisig approval
- Restrict emergency powers

---

# Defense-in-Depth Recommendations

Even if a finding is fixed, consider adding:

- Event emissions
- Monitoring
- Rate limiting
- Circuit breakers
- Emergency pause mechanisms
- Additional validation layers

---

# Remediation Output Format

Every recommendation should include:

```markdown
## Recommendation

### Root Cause

### Impact

### Required Fix

### Optional Hardening

### Expected Security Improvement
```

---

# Example Finding

## Recommendation

### Root Cause

Missing authority validation.

### Impact

Unauthorized users may execute privileged actions.

### Required Fix

Validate authority ownership and signer status before executing privileged operations.

### Optional Hardening

Add multisig controls and event logging.

### Expected Security Improvement

Prevents unauthorized administrative access.

---

# Red Flags

Immediately recommend remediation for:

- Treasury compromise
- Unauthorized minting
- PDA signer abuse
- Governance takeover
- Authority escalation
- CPI target manipulation
- Reward duplication
- Missing ownership validation