# Secure Example

## Description

This example demonstrates a secure authority-controlled treasury withdrawal implementation.

---

# Secure Code

```rust
pub fn withdraw(
    ctx: Context<Withdraw>,
    amount: u64,
) -> Result<()> {

    require!(
        ctx.accounts.authority.is_signer,
        ErrorCode::Unauthorized
    );

    require!(
        ctx.accounts.authority.key()
            == ctx.accounts.config.authority,
        ErrorCode::Unauthorized
    );

    token::transfer(
        ctx.accounts.transfer_context(),
        amount,
    )?;

    Ok(())
}
```

---

# Security Strengths

## Signer Validation

Authority must sign the transaction.

Status:

Pass

---

## Authority Validation

Authority ownership is verified.

Status:

Pass

---

## Access Control

Privileged actions require authorization.

Status:

Pass

---

## Treasury Protection

Unauthorized withdrawals prevented.

Status:

Pass

---

# Expected Auditor Findings

No Critical Findings

No High Findings

Possible Informational Recommendations

---

# Expected Severity

Informational