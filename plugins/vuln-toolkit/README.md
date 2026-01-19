# Vuln Toolkit Plugin

LLM-based security vulnerability discovery toolkit for Claude Code, inspired by Seokchan Yoon's article ["How I Found a $2,418 Vulnerabilities with a $5 Prompt"](https://ch4n3.kr).

## Background

This plugin implements the methodology used to discover:
- **CVE-2025-64458** & **CVE-2025-64460**: Django vulnerabilities
- **CVE-2025-62727**: FastAPI/Starlette DoS vulnerability

The approach uses structured prompting, XML source bundling, and systematic analysis to find real security issues that security teams accept.

## Installation

### Local Development
```bash
claude --plugin-dir /path/to/vuln-toolkit-plugin
```

### From Marketplace (if published)
```
/plugin install vuln-toolkit
```

## Commands (User-Invoked)

These slash commands are available after installation:

| Command | Description |
|---------|-------------|
| `/vuln-toolkit:hunt <target>` | Hunt for vulnerabilities in a codebase |
| `/vuln-toolkit:validate <finding>` | Validate if a finding is a real vulnerability |
| `/vuln-toolkit:bundle <directory>` | Bundle source code into XML for analysis |
| `/vuln-toolkit:poc <vulnerability>` | Generate proof-of-concept exploit code |

### Examples

```
/vuln-toolkit:hunt ./django/http
/vuln-toolkit:validate "Potential DoS in File.__iter__() via quadratic concatenation"
/vuln-toolkit:bundle ./src/auth
/vuln-toolkit:poc "ReDoS in Range header parsing in Starlette FileResponse"
```

## Skills (Model-Invoked)

These skills are automatically triggered when relevant:

| Skill | Triggers On |
|-------|-------------|
| `vuln-hunter` | Security audits, bug hunting, code review for vulnerabilities |
| `vuln-validate` | Vulnerability triage, false positive analysis |
| `source-bundle` | Preparing code for security analysis |
| `poc-craft` | Creating exploit demonstrations |

## Methodology

### 1. Prompting Techniques
Based on Theori's RoboDuck and refined through practice:
- **Role Assignment**: Security researcher persona
- **IMPORTANT Tags**: Critical instructions that must be followed
- **Tips Tags**: Specific conditions and heuristics
- **CVE Examples**: Reference patterns from known vulnerabilities
- **Output Format**: Structured XML for consistent findings

### 2. Vulnerability Categories

**Denial of Service (DoS)**
- O(n^2) or worse time complexity
- Quadratic string concatenation
- Unbounded Unicode normalization (NFKC on Windows)
- ReDoS (catastrophic regex backtracking)
- Range header parsing without limits

**Injection**
- SQL, Command, XSS, Template injection

**Auth/Authz**
- Authentication bypass, privilege escalation, CSRF

**Data Exposure**
- Path traversal, SSRF, information disclosure

### 3. Validation Framework

Not all findings are valid vulnerabilities. The validation process checks:
- **Root Cause**: Exact code path to vulnerability
- **Environment**: CPython vs PyPy, Windows vs Linux
- **Exploitability**: Attack surface, complexity, privileges needed
- **Security Policy**: Would the project accept this?

### 4. PoC Generation

Proof-of-concept code that:
- Demonstrates exploitability without causing harm
- Shows time complexity growth for DoS issues
- Handles environment-specific conditions
- Includes verification steps

## Known Vulnerability Patterns

### Quadratic String Concatenation
```python
# VULNERABLE - O(n^2)
buffer_ = ""
for chunk in chunks:
    buffer_ = buffer_ + chunk
```

### Unbounded NFKC Normalization
```python
# VULNERABLE on Windows
unicodedata.normalize("NFKC", user_input)  # No length limit!
```

### Quadratic Range Merging
```python
# VULNERABLE - O(n^2) merge
ranges = [parse(p) for p in header.split(',')]
merged = merge_ranges(ranges)  # No limit on ranges
```

## Tips for Effective Use

1. **Start with reconnaissance**: Understand the codebase structure first
2. **Focus on entry points**: Views, routes, handlers, API endpoints
3. **Check known CVEs**: Look for similar patterns in the target
4. **Validate thoroughly**: Many findings are false positives
5. **Consider environments**: Some issues only trigger in PyPy or Windows
6. **Read security policies**: Know what the project accepts

## Credits

- **Methodology**: [Seokchan Yoon](https://ch4n3.kr) (ch4n3.yoon)
- **Inspiration**: Theori's RoboDuck from AIxCC
- **Research**: Team Atlanta's AIxCC work

## License

MIT
