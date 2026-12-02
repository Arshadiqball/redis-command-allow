---
name: redis-command-allow
description: "Checks that every command is on the ACL list and the script does not call FLUSHALL. Use when writing a Redis script."
license: MIT
---

# Redis commands

Every command is on the ACL list. The script does not contain flushall.

This is for People using commands the ACL allows. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "get",
    "set",
    "expire",
    "xadd"
  ],
  "used": [
    "get",
    "set"
  ],
  "query": "get the invoice key then set the lock"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
