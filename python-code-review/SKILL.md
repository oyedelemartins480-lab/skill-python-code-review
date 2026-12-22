---
name: python-code-review
description: Review Python for bugs and style. Use when asked to review or check Python code.
---

# python-code-review

## Steps

1. Look for bugs first: mutable default arguments, bare except, off-by-one errors, unclosed files.
2. Check input handling: SQL built from strings, shell=True, eval on user data.
3. Then style: unclear names, long functions, repeated code.
4. For each finding give the line, why it matters and a fix.
5. Say so plainly if you find nothing serious.

## Example

Input:

```text
def add(item, items=[]): items.append(item); return items
```

Output:

```text
Line 1: the default list is shared between calls. Use items=None.
```
