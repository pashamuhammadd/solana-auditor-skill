# Risk Scoring

Risk scoring is the process of classifying findings based on their impact and likelihood.

Every finding must receive a severity rating that accurately reflects the potential risk to users, protocol funds, governance, and protocol integrity.

---

# Objectives

The auditor must:

- Classify findings consistently
- Prioritize remediation efforts
- Communicate risk clearly
- Avoid severity inflation
- Avoid severity understatement

---

# Severity Levels

Every finding must be classified as:

- Critical
- High
- Medium
- Low
- Informational

---

# Critical Severity

Critical findings result in:

- Direct loss of funds
- Protocol takeover
- Unauthorized minting
- Treasury compromise
- Governance compromise
- Permanent protocol failure

Examples:

- Missing authority validation
- Treasury withdrawal bypass
- Arbitrary mint authority abuse
- PDA signer exploitation
- Upgrade authority takeover

Questions:

- Can funds be stolen?
- Can attackers gain protocol control?
- Can the protocol be permanently damaged?

If yes, classify as Critical.

---

# High Severity

High findings result in:

- Serious security impact
- Significant protocol disruption
- Privilege escalation
- Reward theft
- Sensitive state manipulation

Examples:

- Missing signer validation
- Token account substitution
- Unvalidated CPI targets
- Unauthorized reward claims

Questions:

- Can attackers gain meaningful advantage?
- Can security assumptions be bypassed?
- Can assets be manipulated?

If yes, classify as High.

---

# Medium Severity

Medium findings result in:

- Limited security impact
- Reduced security guarantees
- Potential future exploitation

Examples:

- Weak validation patterns
- Missing safety checks
- Incomplete authority restrictions

Questions:

- Does the issue weaken security?
- Can the issue become dangerous under future conditions?

If yes, classify as Medium.

---

# Low Severity

Low findings result in:

- Minor security concerns
- Limited practical impact
- Defense-in-depth weaknesses

Examples:

- Inconsistent validation
- Missing documentation
- Non-critical assumptions

Questions:

- Is the issue unlikely to be exploited?
- Is impact limited?

If yes, classify as Low.

---

# Informational

Informational findings:

- Improve code quality
- Improve maintainability
- Improve security posture

Examples:

- Missing comments
- Missing event emissions
- Missing documentation
- Best-practice recommendations

Informational findings should not be treated as vulnerabilities.

---

# Impact Assessment

Review:

- User funds
- Treasury funds
- Governance
- Token supply
- Protocol availability
- Protocol reputation

Questions:

- What can be lost?
- Who is affected?
- Can the protocol recover?

---

# Likelihood Assessment

Review:

- Exploit complexity
- Required permissions
- Required resources
- Required knowledge

Questions:

- Can any user exploit this?
- Does exploitation require admin access?
- Is exploitation realistic?

---

# Risk Matrix

| Impact | Likelihood | Severity |
|----------|------------|------------|
| Critical | High | Critical |
| Critical | Medium | Critical |
| High | High | High |
| High | Medium | High |
| Medium | High | Medium |
| Medium | Medium | Medium |
| Low | High | Low |
| Low | Medium | Low |

---

# Severity Adjustment Rules

Increase severity when:

- User funds are at risk
- Treasury funds are at risk
- Governance can be compromised
- Exploitation is trivial
- Impact affects many users

Decrease severity when:

- Multiple protections exist
- Exploitation requires privileged access
- Impact is minimal
- Recovery is straightforward

---

# Findings Format

Every finding should include:

```markdown
Title:
Severity:
Description:
Impact:
Likelihood:
Recommendation:
```

Example:

```markdown
Title:
Missing Authority Validation

Severity:
Critical

Description:
The protocol does not validate ownership of the expected authority before executing privileged actions.

Impact:
Attackers may gain administrative control.

Likelihood:
High

Recommendation:
Validate authority ownership before privileged operations.
```

---

# Severity Consistency Rules

Do not classify findings as Critical unless:

- Funds can be stolen
- Protocol control can be obtained
- Core protocol guarantees can be broken

Do not classify findings as High merely because they appear dangerous.

Use objective impact and likelihood analysis.

---

# Red Flags

Immediately classify as Critical:

- Treasury compromise
- Unauthorized minting
- Governance takeover
- Upgrade authority compromise
- PDA signer abuse leading to fund loss
- Authority escalation leading to protocol control

Immediately classify as High:

- Missing signer validation
- Unvalidated CPI targets
- Token account substitution
- Reward theft opportunities

Immediately classify as Medium:

- Weak validation logic
- Incomplete safety checks
- Missing defense-in-depth controls