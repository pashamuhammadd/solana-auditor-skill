# Authority Management

Authority management is one of the highest-risk areas in Solana protocols.

Every privileged action must be protected by explicit authorization rules.

Failures in authority management can lead to treasury theft, unauthorized token minting, protocol takeover, governance abuse, and permanent loss of user funds.

---

# Objectives

The auditor must verify:

- Authority ownership
- Authority validation
- Authority rotation security
- Privilege separation
- Emergency controls
- Governance protections
- Upgrade authority safety

---

# Why Authority Management Matters

Authorities control protocol-critical actions.

Examples:

- Treasury withdrawals
- Protocol upgrades
- Token minting
- Reward distribution
- Configuration updates
- Emergency pause actions

If authority controls are weak, attackers may gain complete control over the protocol.

---

# Common Authority Types

Review all authority roles.

Examples:

- Admin Authority
- Treasury Authority
- Upgrade Authority
- Mint Authority
- Freeze Authority
- Reward Authority
- DAO Authority
- Emergency Authority

For each role identify:

- Permissions
- Assets controlled
- Critical operations
- Recovery mechanisms

---

# Common Vulnerabilities

## Missing Authority Validation

Example:

Program checks signer status but never verifies authority ownership.

```rust
require!(authority.is_signer);
```

Missing:

```rust
require!(
    authority.key() == config.authority,
    ErrorCode::Unauthorized
);
```

Risk:

Any signer can execute privileged actions.

Severity:

Critical

---

## Centralized Single-Key Authority

Example:

A single wallet controls:

- Treasury
- Upgrades
- Minting
- Governance

Risk:

Single point of failure.

Severity:

High

---

## Authority Escalation

Example:

Users can modify authority-related fields.

Risk:

Privilege escalation.

Severity:

Critical

---

## Unrestricted Authority Rotation

Example:

Authority can be changed without verification.

Risk:

Protocol takeover.

Severity:

Critical

---

## Hidden Administrative Backdoors

Example:

Special instructions bypass normal permission checks.

Risk:

Undocumented privileged access.

Severity:

Critical

---

# Authority Review Process

For every authority ask:

## Ownership

- Who owns this authority?
- Is ownership verified?
- Can ownership be changed?

## Permissions

- What actions can be performed?
- Can funds be moved?
- Can protocol rules be changed?
- Can tokens be minted?

## Scope

- Is authority limited?
- Does authority have excessive permissions?

---

# Treasury Authority Review

Review:

- Withdrawals
- Treasury transfers
- Treasury configuration

Questions:

- Who can move funds?
- Is authority verified?
- Can users substitute treasury accounts?
- Is multisig used?

---

# Mint Authority Review

Review:

- Token minting
- Supply changes
- Mint authority rotation

Questions:

- Who can mint?
- Is mint authority limited?
- Can supply inflate unexpectedly?

---

# Upgrade Authority Review

Review:

- Program upgrade authority
- Governance process
- Upgrade transparency

Questions:

- Who controls upgrades?
- Is multisig used?
- Is a timelock used?
- Can authority be revoked?

Risk Indicators:

- Hot wallet authority
- Unknown authority
- No governance controls

---

# Emergency Authority Review

Review:

- Pause functions
- Recovery mechanisms
- Emergency controls

Questions:

- Who can pause the protocol?
- Can emergency powers be abused?
- Are emergency actions transparent?

---

# Privilege Separation

Prefer:

```text
Treasury Authority
≠
Mint Authority
≠
Upgrade Authority
≠
Emergency Authority
```

Avoid concentrating all permissions in a single key.

---

# Governance Review

Review:

- DAO governance
- Multisig governance
- Timelock protections

Questions:

- Can governance be manipulated?
- Can proposals bypass review?
- Can emergency actions bypass governance?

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

## Authority Rotation Validation

Require:

- Existing authority approval
- New authority verification
- Event emission
- Audit trail

---

# Findings Template

## Finding

Title:
Missing Authority Validation

Severity:
Critical

Description:
The protocol performs privileged actions without validating ownership of the expected authority.

Impact:
Attackers may gain administrative control.

Recommendation:
Validate authority ownership before every privileged action.

---

# Audit Questions

Ask:

- Who controls this authority?
- Is authority verified?
- Can authority be changed?
- Can authority be abused?
- Is authority centralized?
- Is authority documented?
- Is authority protected by governance?

---

# Red Flags

Immediately flag:

- Missing authority validation
- Single-key treasury control
- Single-key upgrade control
- Authority escalation paths
- Undocumented admin powers
- Unrestricted authority rotation
- Hidden emergency controls
- Excessive authority concentration