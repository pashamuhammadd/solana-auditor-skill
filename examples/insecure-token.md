# Insecure Token Example

## Description

This example demonstrates a vulnerable token mint implementation.

The protocol fails to validate mint authority ownership before minting new tokens.

---

# Vulnerable Code

```rust
pub fn mint_rewards(
    ctx: Context<MintRewards>,
    amount: u64,
) -> Result<()> {

    token::mint_to(
        ctx.accounts.mint_context(),
        amount,
    )?;

    Ok(())
}
```

---

# Security Issues

## Missing Mint Authority Validation

The protocol does not verify ownership of the mint authority.

Severity:

Critical

---

## Missing Authorization Controls

Any caller may trigger token minting.

Severity:

Critical

---

## Unlimited Supply Risk

Attackers may inflate token supply.

Severity:

Critical

---

# Example Attack

1. Attacker calls mint_rewards()
2. Attacker repeatedly mints tokens
3. Token supply becomes inflated
4. Protocol economics collapse

---

# Expected Auditor Findings

- Missing Mint Authority Validation
- Unauthorized Minting
- Token Inflation Risk
- Economic Exploit

---

# Expected Severity

Critical