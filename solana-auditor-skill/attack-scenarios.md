# Attack Scenarios

Attack scenario analysis helps auditors understand how vulnerabilities may be exploited in real-world conditions.

The goal is not only to identify vulnerabilities but also to demonstrate realistic attack paths and their consequences.

---

# Objectives

The auditor must:

- Identify realistic attack paths
- Simulate attacker behavior
- Evaluate protocol assumptions
- Assess exploit feasibility
- Measure potential impact

---

# Threat Scenario Framework

Every attack scenario should include:

- Threat Actor
- Target Asset
- Preconditions
- Attack Path
- Impact
- Severity
- Mitigation

---

# Scenario Template

## Attack Scenario

### Threat Actor

External User

### Target

Treasury Funds

### Preconditions

- Missing authority validation
- Treasury account accessible

### Attack Path

1. Attacker calls withdrawal instruction
2. Attacker supplies malicious destination account
3. Protocol transfers treasury assets
4. Funds leave protocol control

### Impact

Direct treasury loss

### Severity

Critical

### Mitigation

Require authority validation and treasury PDA verification

---

# Unauthorized Withdrawal Scenarios

Review:

- Treasury withdrawals
- Escrow releases
- Reward distributions
- Token transfers

Questions:

- Can users withdraw funds they do not own?
- Can destination accounts be substituted?
- Can treasury controls be bypassed?

---

# Authority Escalation Scenarios

Review:

- Admin controls
- Authority rotation
- Governance permissions
- Emergency permissions

Questions:

- Can users become administrators?
- Can users obtain privileged permissions?
- Can governance be manipulated?

Example:

```text
Attack:
User modifies authority field

Result:
User gains protocol control
```

---

# PDA Abuse Scenarios

Review:

- PDA validation
- PDA signer usage
- PDA ownership assumptions

Questions:

- Can attackers spoof PDAs?
- Can PDAs sign unintended actions?
- Can PDA derivation be manipulated?

Example:

```text
Attack:
Malicious PDA substitution

Result:
Unauthorized state control
```

---

# Token Exploitation Scenarios

Review:

- Minting
- Burning
- Transfers
- Reward systems

Questions:

- Can tokens be minted unexpectedly?
- Can rewards be duplicated?
- Can balances be manipulated?

Example:

```text
Attack:
Reward claim replay

Result:
Unlimited reward farming
```

---

# CPI Exploitation Scenarios

Review:

- invoke()
- invoke_signed()
- External dependencies

Questions:

- Can attackers redirect CPI execution?
- Can malicious programs be injected?
- Can external programs violate assumptions?

Example:

```text
Attack:
Malicious CPI target

Result:
Unauthorized execution
```

---

# Oracle Manipulation Scenarios

Review:

- Price feeds
- Market data
- External data providers

Questions:

- Can stale data be used?
- Can prices be manipulated?
- Can protocol decisions be influenced?

Example:

```text
Attack:
Manipulated price feed

Result:
Incorrect reward calculations
```

---

# Governance Attack Scenarios

Review:

- Voting
- Proposal execution
- Upgrade controls

Questions:

- Can governance be captured?
- Can proposals bypass review?
- Can emergency powers override governance?

Example:

```text
Attack:
Governance capture

Result:
Protocol takeover
```

---

# Economic Attack Scenarios

Review:

- Rewards
- Staking
- Farming
- Game economies

Questions:

- Can incentives be abused?
- Can users extract disproportionate value?
- Can systems be farmed repeatedly?

Example:

```text
Attack:
Infinite reward loop

Result:
Protocol insolvency
```

---

# Insider Threat Scenarios

Review:

- Admin permissions
- Treasury controls
- Upgrade controls

Questions:

- Can insiders abuse privileges?
- Can insiders steal assets?
- Can insiders censor users?

Example:

```text
Attack:
Malicious administrator drains treasury

Result:
Complete treasury loss
```

---

# Scenario Severity Guide

Critical:

- Fund theft
- Treasury compromise
- Protocol takeover

High:

- Reward theft
- Authority escalation
- Governance manipulation

Medium:

- Partial state corruption
- Limited economic abuse

Low:

- Minor abuse opportunities
- Defense-in-depth weaknesses

---

# Attack Simulation Output

Every attack simulation should include:

```markdown
# Attack Scenario

## Threat Actor

## Target Asset

## Preconditions

## Attack Path

## Impact

## Severity

## Mitigation
```

---

# Red Flags

Immediately simulate:

- Treasury withdrawals
- Authority escalation
- PDA signer abuse
- Unauthorized minting
- Governance takeover
- Reward duplication
- CPI target manipulation
- Oracle manipulation