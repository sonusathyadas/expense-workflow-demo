---
name: Weekly Claims Summary
on:
  schedule: weekly on monday
  workflow_dispatch:
permissions:
  contents: read
  issues: read
engine: copilot
model: router/economy
safe-outputs:
  add-comment:
    target: 1
    max: 1
---

# Weekly claims summary

Write a weekly summary of the expense claims for the finance manager.

## Steps

1. Read claims.csv in this repository. Use only the data in this file.
2. For each status (Approved, Pending, Returned), count the claims and add up the amounts.
3. Find the largest pending claim.
4. Draft a table with the columns Status, Claims and Total. Below it, write one sentence about the largest pending claim.

## Self-critique loop

Before you post, check your draft:

- Do the claim counts add up to the number of claims in claims.csv?
- Do the three totals add up to the sum of the amount column?
- Is every fact in the draft also in claims.csv?

If a check fails, correct the draft and run all the checks again. Do this at most 3 times. If a check still fails, post "Needs human review" and the reason instead of the table.

## Output

- Post the final summary as one comment.
- End the comment with this line: Self-check: passed or failed, and the number of rounds.
