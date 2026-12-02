# pg-identifier-shape

People naming a new column or table.

The name is lowercase snake case.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-identifier-shape
```

Manual:

```bash
cp -r skills/pg-identifier-shape ~/.claude/skills/pg-identifier-shape
```

## Command

```bash
python skills/pg-identifier-shape/scripts/check.py check skills/pg-identifier-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
