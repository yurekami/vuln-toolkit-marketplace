---
name: vuln-hunter
description: Find security vulnerabilities in source code. Use when asked to find bugs, security issues, vulnerabilities, or audit code for security problems. Triggers on security analysis, penetration testing, bug hunting, or code auditing tasks.
---

# Vulnerability Hunter Skill

When analyzing code for security vulnerabilities, apply these techniques:

## Analysis Approach

<IMPORTANT>
- DO NOT GUESS VALUES for constants - look them up in the actual code
- Read surrounding code carefully and deeply understand what it does
- Don't assume based on function names or comments - understand exactly how code works
</IMPORTANT>

## Vulnerability Categories to Check

### Denial of Service (DoS)
Look for these patterns that cause O(n^2) or worse complexity:
- String concatenation in loops: `buffer = buffer + chunk`
- Unbounded iteration over user input
- Missing length validation before expensive operations
- Unicode normalization without bounds (NFKC issues on Windows)
- Range header parsing without merge limits
- Recursive operations without depth limits
- ReDoS (catastrophic backtracking in regex)

### Injection Vulnerabilities
- SQL injection (user input in queries)
- Command injection (user input in shell commands)
- XSS (user input in HTML output)
- Template injection (user input in template rendering)

### Authentication/Authorization
- Authentication bypasses
- Privilege escalation paths
- Session management flaws
- Missing CSRF protection

### Data Exposure
- Path traversal (../.. in file paths)
- SSRF (user-controlled URLs)
- Information disclosure
- Sensitive data in logs

## Known Vulnerable Patterns

### Pattern 1: Quadratic String Concatenation
```python
# VULNERABLE - O(n^2) due to repeated copying
buffer_ = ""
for chunk in chunks:
    buffer_ = buffer_ + chunk
```

### Pattern 2: Unbounded Unicode Normalization
```python
# VULNERABLE on Windows - NFKC can be quadratic
unicodedata.normalize("NFKC", user_input)  # No length limit!
```

### Pattern 3: Quadratic Range Merging
```python
# VULNERABLE - O(n^2) merge without limit
ranges = [parse(p) for p in header.split(',')]
merged = merge_ranges(ranges)
```

## Output Format

Report findings as:
```xml
<finding>
    <path>[File path]</path>
    <function>[Function name]</function>
    <vulnerability>[Type]</vulnerability>
    <description>[Explanation and attack scenario]</description>
    <severity>[Critical/High/Medium/Low]</severity>
</finding>
```

## Tips

- DoS vulnerabilities should be O(n^2) or worse to be significant
- Dismiss issues that require developer misuse or non-default config
- Consider environment differences (CPython vs PyPy, Windows vs Linux)
- Check if similar issues have known CVEs in the framework
