---
name: source-bundle
description: Bundle source code into XML format for security analysis. Use when preparing code for vulnerability scanning, organizing large codebases for review, or creating analysis-ready code bundles. Triggers on code bundling, preparation for security audit, or organizing source files.
---

# Source Bundling Skill

When bundling source code for security analysis:

## Bundle Format

```xml
<files>
    <bundle_info>
        <directory>[Path]</directory>
        <file_count>[Count]</file_count>
    </bundle_info>
    <file>
        <path>[Relative path]</path>
        <content><![CDATA[
[Contents]
        ]]></content>
    </file>
</files>
```

## Bundling Strategy

### Token Limits
- Keep bundles under 40K tokens (optimal for LLM analysis)
- ~4 tokens per line for Python/JS
- ~10,000 lines or 20-30 files per bundle

### Directory-Based Grouping
1. Group files from same directory together
2. If directory exceeds limit, split by subdirectory
3. Keep functionally related files together

### File Priority for Security Analysis
1. **Entry Points**: Views, routes, handlers, APIs
2. **Auth**: Login, session, permission code
3. **Input Processing**: Forms, validators, parsers
4. **Data Access**: Database queries, ORM models
5. **Utilities**: String/data manipulation
6. **Config**: Security-affecting settings

### Exclusions
Skip: tests, docs, build artifacts, static assets, lock files, git metadata

## Output

Provide:
1. Manifest listing bundles and focus areas
2. XML bundles with CDATA-wrapped content
3. Recommended analysis order
