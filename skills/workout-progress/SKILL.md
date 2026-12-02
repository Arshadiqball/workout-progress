---
name: workout-progress
description: "The same lift must add weight or reps unless you mark a deload. Use when logging a workout or a strength session."
license: MIT
---

# Workout progress

For each lift, the next set is heavier or has more reps. A deload must be marked true.

This is for People logging a lift. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Enter the sets in order.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "deload": false,
  "sets": [
    {
      "lift": "squat",
      "weight": 60,
      "reps": 5
    },
    {
      "lift": "squat",
      "weight": 60,
      "reps": 6
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the sets. If a set went backwards, mark a deload or fix the log.

Ask: Ship it, or change it?
