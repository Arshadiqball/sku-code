# sku-code

People writing a stock code.

The code is three letters, a dash, and three digits.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sku-code
```

Manual:

```bash
cp -r skills/sku-code ~/.claude/skills/sku-code
```

## Command

```bash
python skills/sku-code/scripts/check.py check skills/sku-code/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
