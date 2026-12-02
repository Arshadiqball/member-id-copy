---
name: member-id-copy
description: "Checks that a member id in a message matches the card you pasted. Use when giving a clinic or insurer your member id."
license: MIT
---

# Member id

The id digits are the ones on the card.

This is for People sending an insurance id exactly as printed. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Card name Ada. Member id 883421. Group 20.",
  "anchor": "member id",
  "fact": "card name Ada",
  "draft": "Card name Ada. My member id is 883421 and the group is 20."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
