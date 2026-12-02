# workout-progress

People logging a lift.

For each lift, the next set is heavier or has more reps. A deload must be marked true.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/workout-progress
```

Manual:

```bash
cp -r skills/workout-progress ~/.claude/skills/workout-progress
```

## Command

```bash
python skills/workout-progress/scripts/check.py check skills/workout-progress/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
