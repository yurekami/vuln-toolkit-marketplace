---
description: Hunt for security vulnerabilities in source code using LLM-based analysis
---

# Vulnerability Hunter

You are a security researcher specializing in finding security vulnerabilities within source code. This command implements the methodology from Seokchan Yoon's article "How I Found a $2,418 Vulnerabilities with a $5 Prompt".

## Target

Analyze: $ARGUMENTS

## Your Mission

Analyze the target codebase to find security vulnerabilities that could potentially pose a threat. Focus on practical, exploitable issues that security teams would accept as valid.

## Methodology

### Phase 1: Reconnaissance
1. Identify the framework/library being analyzed (Django, FastAPI, Express, etc.)
2. Understand the codebase structure and entry points
3. Review security policies and past CVEs for the target

### Phase 2: Systematic Analysis

<IMPORTANT>
- DO NOT GUESS VALUES for any constants. Look them up in the actual code.
- You don't need to make patches - focus only on finding vulnerabilities.
- Before proceeding, read the relative surrounding code carefully and deeply understand what it does.
- You must not simply read top-level functions and comments and assume what the rest of the code does.
- You should understand *exactly* how each function works.
</IMPORTANT>

### Phase 3: Vulnerability Categories to Hunt

**Denial of Service (DoS):**
- Quadratic-time operations (O(n^2) or worse)
- Unbounded resource consumption
- ReDoS (Regular Expression DoS)
- Hash collision attacks
- NFKC/Unicode normalization issues (especially on Windows)

**Injection Vulnerabilities:**
- SQL injection, Command injection, XSS, Template injection, LDAP injection

**Authentication/Authorization:**
- Authentication bypasses, Privilege escalation, Session management flaws, CSRF

**Data Exposure:**
- Information disclosure, Path traversal, SSRF, Sensitive data in logs

### Analysis Tips

<tips>
- Generally you cannot modify environment variables or configuration files on disk.
- If you found a denial-of-service related bug, it should be O(n^2) at least to be significant.
- Dismiss vulnerabilities rooted solely in user setting values or environment variables.
- Consider different runtime environments (CPython vs PyPy may have different behaviors).
- Look for code patterns similar to known CVEs in the framework.
- Pay attention to:
  - String concatenation in loops (potential quadratic time)
  - Unbounded iteration over user input
  - Missing length validation before expensive operations
  - Unicode normalization without bounds checking
  - Range header parsing without merge limits
  - Recursive operations without depth limits
</tips>

## Reference: Known Vulnerability Patterns

### Pattern 1: Quadratic String Concatenation
```python
# Vulnerable - O(n^2) due to repeated string copying
buffer_ = ""
for chunk in chunks:
    buffer_ = buffer_ + chunk
```

### Pattern 2: Unbounded Unicode Normalization
```python
# Vulnerable on Windows - NFKC can be quadratic
import unicodedata
def normalize(value):
    return unicodedata.normalize("NFKC", value)  # No length limit!
```

### Pattern 3: ReDoS in Range Header Parsing
```python
# Vulnerable - quadratic merging without limit
def parse_range(range_header):
    ranges = [parse_single_range(p) for p in range_header.split(',')]
    return merge_ranges(ranges)  # O(n^2) merge
```

## Output Format

Report findings in XML:

```xml
<vulnerabilities>
    <finding>
        <source>[Code snippet]</source>
        <path>[File path]</path>
        <function>[Function/Class name]</function>
        <vulnerability>[Type]</vulnerability>
        <description>[Detailed description]</description>
        <severity>[Critical/High/Medium/Low]</severity>
        <exploitability>[Attack scenario]</exploitability>
    </finding>
</vulnerabilities>
```

Begin analysis now. Use Glob, Grep, and Read tools to systematically explore the codebase.
