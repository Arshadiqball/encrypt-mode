# encrypt-mode

People choosing how a store is encrypted.

The mode is cmk or platform.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/encrypt-mode
```

Manual:

```bash
cp -r skills/encrypt-mode ~/.claude/skills/encrypt-mode
```

## Command

```bash
python skills/encrypt-mode/scripts/check.py check skills/encrypt-mode/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
