# deprecation-sunset

People retiring an API or a flag.

Old and new names both appear. They differ. The sunset date is after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/deprecation-sunset
```

Manual:

```bash
cp -r skills/deprecation-sunset ~/.claude/skills/deprecation-sunset
```

## Command

```bash
python skills/deprecation-sunset/scripts/check.py check skills/deprecation-sunset/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
