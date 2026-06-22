# Threat Modeling

Threat modeling identifies who can attack the protocol, what assets they may target, and which assumptions they can exploit.

This phase must be completed after architecture analysis and before vulnerability classification.

---

# Objectives

The auditor must identify:

- Protected assets
- Trust assumptions
- Threat actors
- Attack surfaces
- Abuse cases
- Economic attack vectors
- Privileged role risks
- Off-chain dependency risks

---

# Protected Assets

List every asset that requires protection.

Examples:

- User SOL
- User SPL tokens
- NFTs
- Treasury funds
- Mint authority
- Freeze authority
- Reward pools
- Staked assets
- Governance power
- Protocol configuration

For each asset, determine:

- Who owns it?
- Who controls it?
- Who can transfer it?
- Who can mint it?
- Who can freeze it?
- What happens if it is compromised?

---

# Threat Actors

## External User

A normal user attempting unauthorized actions.

Common attack goals:

- Unauthorized withdrawals
- Unauthorized minting
- State manipulation
- Reward exploitation
- PDA abuse

---

## Malicious Admin

A privileged actor abusing permissions.

Common attack goals:

- Draining treasury
- Changing protocol rules
- Manipulating rewards
- Minting excessive tokens

---

## Compromised Authority

A legitimate authority key that has been leaked or stolen.

Common attack goals:

- Treasury theft
- Unauthorized upgrades
- Mint abuse
- Governance manipulation

---

## Malicious External Program

A CPI target behaving unexpectedly.

Common attack goals:

- Returning malicious state
- Exploiting unchecked program IDs
- Causing unsafe assumptions

---

## Economic Attacker

A user exploiting incentive structures.

Common attack goals:

- Reward farming
- Sybil attacks
- Oracle manipulation
- Liquidity abuse
- Game economy exploits

---

# Attack Surface Review

Review all exposed surfaces:

- Public instructions
- Admin instructions
- Initialization flows
- Account closing flows
- Token transfers
- Token minting
- Treasury withdrawals
- Reward distribution
- CPI calls
- PDA signing
- Oracle integrations
- Upgrade authority

---

# Trust Assumptions

Document every trust assumption.

Example:

Assumption:
Only the treasury authority can withdraw funds.

Risk:
If treasury authority validation fails, attackers may drain protocol funds.

Recommendation:
Validate authority ownership, signer status, and PDA constraints.

---

# Abuse Case Template

## Abuse Case

Actor:
External User

Target:
Treasury Funds

Preconditions:
Missing authority validation

Attack Path:

1. Call withdrawal instruction
2. Pass attacker-controlled account
3. Receive treasury funds

Impact:
Direct loss of protocol funds

Severity:
Critical

Mitigation:
Require signer validation and treasury PDA verification

---

# Threat Modeling Output

Every threat model should contain:

- Protected Assets
- Threat Actors
- Attack Surfaces
- Trust Assumptions
- Abuse Cases
- Highest Risk Areas
- Recommended Mitigations

---

# Red Flags

Immediately flag:

- Single-key treasury control
- Unrestricted token minting
- Unvalidated CPI targets
- User-controlled authorities
- Missing withdrawal limits
- Unverified off-chain actions
- Upgrade authority without governance
- Economic incentives vulnerable to abuse