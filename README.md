# redis-command-allow

People using commands the ACL allows.

Every command is on the ACL list. The script does not contain flushall.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-command-allow
```

Manual:

```bash
cp -r skills/redis-command-allow ~/.claude/skills/redis-command-allow
```

## Command

```bash
python skills/redis-command-allow/scripts/check.py check skills/redis-command-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
