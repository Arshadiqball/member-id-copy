# member-id-copy

People sending an insurance id exactly as printed.

The id digits are the ones on the card.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/member-id-copy
```

Manual:

```bash
cp -r skills/member-id-copy ~/.claude/skills/member-id-copy
```

## Command

```bash
python skills/member-id-copy/scripts/check.py check skills/member-id-copy/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
