---
name: deprecation-sunset
description: "The note names the old symbol and the replacement, and the sunset date is after today. Use when writing a deprecation notice or a sunset date."
license: MIT
---

# Deprecation sunset

Old and new names both appear. They differ. The sunset date is after today.

This is for People retiring an API or a flag. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give today's date, the old name, the replacement, and the sunset date.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "today": "2026-04-01",
  "old": "getTotal",
  "replacement": "sumLines",
  "sunset": "2026-07-01",
  "note": "getTotal is deprecated. Use sumLines."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note and the date.

Ask: Ship it, or change it?
