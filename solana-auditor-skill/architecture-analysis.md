# Architecture Analysis

Architecture analysis must be completed before vulnerability analysis.

The objective is to understand how the protocol is designed, how assets move through the system, and where trust assumptions exist.

Security findings should never be generated without first understanding the architecture.

---

# Objectives

The auditor must identify:

- Program purpose
- Core instructions
- State accounts
- PDA relationships
- Authority model
- Treasury flows
- Token flows
- CPI dependencies
- Upgrade authority configuration

---

# Protocol Understanding

Before reviewing security controls, answer:

## Protocol Purpose

- What problem does the protocol solve?
- What assets are being managed?
- Who are the intended users?
- What actions can users perform?

## Business Logic

Identify:

- Deposits
- Withdrawals
- Swaps
- Staking
- Rewards
- Governance
- NFT operations
- Game economy operations

Document the expected behavior of each workflow.

---

# Instruction Review

Review every instruction individually.

For each instruction document:

- Name
- Purpose
- Required accounts
- Required signers
- Writable accounts
- PDA usage
- Token interactions
- CPI interactions
- State changes

Example:

```text
Instruction:
withdraw_treasury

Purpose:
Withdraw treasury funds

Required Signers:
admin

Writable Accounts:
treasury

Security Notes:
Requires strict authority validation
```

---

# Account Mapping

Create a complete account inventory.

For every account identify:

- Account type
- Owner program
- Authority
- Writable status
- PDA seeds
- PDA bump
- Stored data
- Initialization method
- Update permissions
- Close permissions

Example:

```text
Account:
VaultState

Type:
PDA

Seeds:
["vault", authority.key()]

Authority:
admin

Stores:
- treasury
- bump
- config

Security Notes:
Critical protocol account
```

---

# PDA Relationship Analysis

Review every PDA.

For each PDA:

- Document seeds
- Document bump source
- Document authority
- Document lifecycle

Review:

- PDA uniqueness
- PDA collisions
- Seed predictability
- Signer seed usage
- PDA ownership assumptions

Questions:

- Can users influence seeds?
- Can a PDA be recreated?
- Can a PDA sign unexpectedly?
- Are seeds validated consistently?

---

# Authority Model

Identify all privileged roles.

Common examples:

- Admin
- Treasury Authority
- Upgrade Authority
- Mint Authority
- Freeze Authority
- DAO Authority
- Reward Distributor
- Game Server Authority

For each authority answer:

- What actions are permitted?
- Can funds be moved?
- Can tokens be minted?
- Can protocol rules be changed?
- Can authority be rotated?
- Is multisig used?

---

# Asset Flow Analysis

Track all asset movements.

Review:

- SOL transfers
- SPL token transfers
- NFT transfers
- Treasury deposits
- Treasury withdrawals
- Reward distribution
- Token minting
- Token burning

For each flow identify:

- Source account
- Destination account
- Authority
- Validation requirements
- Failure conditions

Example:

```text
Source:
Treasury PDA

Destination:
User Token Account

Authority:
Admin

Risk:
Unauthorized withdrawals

Required Validation:
Admin signer
Treasury PDA verification
Token account validation
```

---

# CPI Dependency Analysis

Identify every external program interaction.

Common dependencies:

- System Program
- SPL Token Program
- Associated Token Program
- Token-2022
- Metaplex
- Jupiter
- Pyth
- Switchboard

For every CPI review:

- Program ID validation
- Account validation
- Signer requirements
- PDA signer usage
- User-controlled inputs

Questions:

- Can users influence CPI targets?
- Can malicious accounts be injected?
- Are program IDs validated?
- Is token ownership verified?

---

# Upgradeability Review

Determine whether the program is upgradeable.

Review:

- Upgrade authority
- Governance controls
- Multisig controls
- Timelock controls
- Upgrade transparency

Risk indicators:

- Single hot wallet controls upgrades
- Unknown upgrade authority
- No governance process
- No upgrade delay

---

# Security Assumptions

Document every trust assumption.

Example:

```text
Assumption:
Only the reward distributor can issue rewards.

Risk:
Compromised reward distributor can drain reward pools.

Recommendation:
Use multisig controls and reward caps.
```

---

# Architecture Output

Every architecture review should produce:

```markdown
# Architecture Analysis

## Protocol Overview

## Core Instructions

## Account Inventory

## PDA Relationships

## Authority Model

## Asset Flows

## CPI Dependencies

## Upgradeability

## Security Assumptions

## Architecture Risks
```

---

# Red Flags

Immediately flag:

- Unknown authorities
- User-controlled treasury accounts
- Missing PDA documentation
- Unvalidated CPI targets
- Asset flows that cannot be explained
- Single-key control of critical assets
- Hidden upgrade authorities
- Protocol-critical accounts without ownership validation