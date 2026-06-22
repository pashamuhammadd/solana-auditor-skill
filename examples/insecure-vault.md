# Insecure Vault Example

## Description

This example demonstrates a vulnerable treasury withdrawal implementation.

The protocol allows withdrawals from a treasury vault but fails to validate authority ownership.

---

# Vulnerable Code

```rust
pub fn withdraw(
    ctx: Context<Withdraw>,
    amount: u64,
) -> Result<()> {

    let treasury = &ctx.accounts.treasury;
    let destination = &ctx.accounts.destination;

    token::transfer(
        ctx.accounts.transfer_context(),
        amount,
    )?;

    Ok(())
}
```

---

# Security Issues

## Missing Authority Validation

No verification that the caller is authorized.

Severity:

Critical

---

## Missing Signer Validation

No verification that the expected authority signed.

Severity:

Critical

---

## Treasury Account Trust Assumption

Treasury account is trusted without validation.

Severity:

High

---

# Example Attack

1. Attacker calls withdraw()
2. Attacker supplies destination wallet
3. Protocol transfers treasury assets
4. Treasury funds are stolen

---

# Expected Auditor Findings

- Missing Authority Validation
- Missing Signer Validation
- Treasury Theft Risk
- Unauthorized Withdrawal Risk

---

# Expected Severity

Critical