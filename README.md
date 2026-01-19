# Vuln Toolkit Marketplace

A Claude Code plugin marketplace for security vulnerability discovery, inspired by Seokchan Yoon's article ["How I Found a $2,418 Vulnerabilities with a $5 Prompt"](https://ch4n3.kr).

## Installation

### From Local Directory

```bash
# Add the marketplace
/plugin marketplace add /path/to/vuln-toolkit-marketplace

# Install the plugin
/plugin install vuln-toolkit@vuln-toolkit-marketplace
```

### From GitHub (after publishing)

```bash
# Add the marketplace
/plugin marketplace add yurekami/vuln-toolkit-marketplace

# Install the plugin
/plugin install vuln-toolkit@vuln-toolkit-marketplace
```

## Available Plugins

### vuln-toolkit

LLM-based security vulnerability discovery toolkit with:

**Slash Commands:**
| Command | Description |
|---------|-------------|
| `/vuln-toolkit:hunt <target>` | Hunt for vulnerabilities in a codebase |
| `/vuln-toolkit:validate <finding>` | Validate if a finding is real |
| `/vuln-toolkit:bundle <directory>` | Bundle source code for analysis |
| `/vuln-toolkit:poc <vulnerability>` | Generate proof-of-concept code |

**Skills (Auto-triggered):**
| Skill | Triggers On |
|-------|-------------|
| `vuln-hunter` | Security audits, bug hunting, code review |
| `vuln-validate` | Vulnerability triage, false positive analysis |
| `source-bundle` | Preparing code for security analysis |
| `poc-craft` | Creating exploit demonstrations |

## Methodology

This toolkit implements proven techniques for finding real vulnerabilities:

### Vulnerability Categories
- **DoS**: O(n^2) complexity, quadratic string concat, ReDoS, Unicode normalization
- **Injection**: SQL, Command, XSS, Template injection
- **Auth/Authz**: Authentication bypass, privilege escalation, CSRF
- **Data Exposure**: Path traversal, SSRF, information disclosure

### Known CVEs Found with This Methodology
- CVE-2025-64458 & CVE-2025-64460 (Django)
- CVE-2025-62727 (FastAPI/Starlette)

## Publishing to GitHub

1. Create a new GitHub repository
2. Push this marketplace:
   ```bash
   cd vuln-toolkit-marketplace
   git init
   git add .
   git commit -m "Initial marketplace release"
   git remote add origin https://github.com/yurekami/vuln-toolkit-marketplace.git
   git push -u origin main
   ```
3. Share with others:
   ```
   /plugin marketplace add yurekami/vuln-toolkit-marketplace
   ```

## Directory Structure

```
vuln-toolkit-marketplace/
├── .claude-plugin/
│   └── marketplace.json      # Marketplace manifest
├── plugins/
│   └── vuln-toolkit/
│       ├── .claude-plugin/
│       │   └── plugin.json   # Plugin manifest
│       ├── commands/
│       │   ├── hunt.md
│       │   ├── validate.md
│       │   ├── bundle.md
│       │   └── poc.md
│       ├── skills/
│       │   ├── vuln-hunter/SKILL.md
│       │   ├── vuln-validate/SKILL.md
│       │   ├── source-bundle/SKILL.md
│       │   └── poc-craft/SKILL.md
│       └── README.md
└── README.md
```

## License

MIT
