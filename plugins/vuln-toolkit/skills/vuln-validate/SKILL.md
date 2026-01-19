---
name: vuln-validate
description: Validate and triage security vulnerability findings. Use when verifying if a potential vulnerability is real, determining exploitability, or assessing if a finding would be accepted by a security team. Triggers on vulnerability validation, triage, or false positive analysis.
---

# Vulnerability Validation Skill

When validating potential security findings, perform thorough analysis:

## Validation Steps

### 1. Root Cause Analysis
- What is the exact code path to the vulnerability?
- What preconditions are required?
- What user input triggers it?
- Are there existing mitigations?

### 2. Environment Analysis

<IMPORTANT>
Different environments affect exploitability:
- CPython vs PyPy: Different time complexity for some operations
- Windows vs Linux: NFKC normalization behaves differently
- Python/framework versions: May have built-in mitigations
</IMPORTANT>

### 3. Exploitability Assessment
- **Attack Surface**: Can unauthenticated users trigger it?
- **Complexity**: How hard to craft malicious input?
- **User Interaction**: Does it require user action?
- **Privileges**: What access level needed?

### 4. Security Policy Check
Issues often rejected if they:
- Require developer misuse (passing unsanitized input)
- Depend on non-default configuration
- Require already-compromised credentials
- Are explicitly out of scope

## Common False Positive Patterns

1. **Developer Misuse Required** - Only if dev passes unsanitized input
2. **Configuration-Dependent** - Requires non-default settings
3. **Already Mitigated** - Runtime has built-in protections
4. **Theoretical Only** - Requires impractical input sizes
5. **Out of Scope** - Project excludes this class of issues

## Verdict Format

```xml
<validation>
    <is_exploitable>[Yes/No/Conditional]</is_exploitable>
    <environment>[CPython/PyPy/Windows/Linux/All]</environment>
    <in_scope>[Yes/No]</in_scope>
    <verdict>[Valid/False Positive/Investigate Further]</verdict>
    <confidence>[High/Medium/Low]</confidence>
    <severity>[Critical/High/Medium/Low/Informational]</severity>
</validation>
```
