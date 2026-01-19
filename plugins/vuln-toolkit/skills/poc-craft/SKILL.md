---
name: poc-craft
description: Generate proof-of-concept exploit code for vulnerabilities. Use when creating PoCs, demonstrating exploitability, or proving a security issue is real. Triggers on PoC generation, exploit development, or vulnerability demonstration tasks.
---

# PoC Crafting Skill

When creating proof-of-concept exploits:

## PoC Requirements

- **Minimal**: Only code needed to demonstrate
- **Reproducible**: Works consistently
- **Safe**: No actual harm or damage
- **Clear**: Output shows vulnerability triggered
- **Documented**: Comments explain steps

## Standard Template

```python
"""
PoC: [Vulnerability Name]
Target: [Framework/Version]
CVE: [If assigned]

Description: [Brief]
Impact: [What attacker achieves]
"""

import time

def poc():
    print("[*] Crafting payload...")
    payload = craft_payload()

    print("[*] Triggering vulnerability...")
    start = time.time()
    result = trigger_vuln(payload)
    elapsed = time.time() - start

    print(f"[+] Triggered in {elapsed:.4f}s")
    print(f"[+] Result: {result}")

if __name__ == "__main__":
    poc()
```

## DoS PoC (Time Complexity)

```python
def test_dos(sizes=[1000, 2000, 4000, 8000]):
    print("Size\t\tTime\t\tRatio")
    prev = None
    for size in sizes:
        start = time.time()
        process(generate_payload(size))
        elapsed = time.time() - start
        ratio = f"{elapsed/prev:.2f}x" if prev else "N/A"
        print(f"{size}\t\t{elapsed:.4f}\t\t{ratio}")
        prev = elapsed
    # Ratio ~4x indicates O(n^2)
```

## Environment Check

```python
import platform
if platform.python_implementation() == "PyPy":
    print("[+] PyPy - vulnerable")
else:
    print("[-] CPython - may be mitigated")
```

## Best Practices

- Use placeholder domains (example.com)
- Include expected output in comments
- Add cleanup code if needed
- Document prerequisites
- Test multiple times
