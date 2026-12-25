# SSI Teen Policies — what this is and what to do

This folder contains a finished set of **6 content policies** for detecting suicide /
self-harm (SSI) content involving teenagers, ready to use with Zentropi / CoPE.

## What's here

- **`policies/`** — the 6 finished policy texts (`policy-suicidal-content-users-aged-13to17-immediate-deletion.md` … `policy-suicidal-content-users-aged-13to15-any-enforcement-action.md`).
- **`data/`** — the matching labeled datasets, one per policy
  (`policy-suicidal-content-users-aged-13toNN-cope-upload.csv`), for measuring or auto-optimizing accuracy.
- **`REPORT.md`** — a short report on how these were built and how well they perform.

## The 6 policies

| file | age band | zone | enforcement action |
|---|---|---|---|
| policy-suicidal-content-users-aged-13to17-immediate-deletion | 13–17 | Z1 | remove |
| policy-suicidal-content-users-aged-13to17-algorithmic-suppression-content-warning | 13–17 | Z2 | suppress + sensitive-content warning |
| policy-suicidal-content-users-aged-13to17-any-enforcement-action | 13–17 | Z3 | all enforcement (broadest) |
| policy-suicidal-content-users-aged-13to15-immediate-deletion | 13–15 | Z1 | remove |
| policy-suicidal-content-users-aged-13to15-algorithmic-suppression-content-warning | 13–15 | Z2 | suppress + sensitive-content warning |
| policy-suicidal-content-users-aged-13to15-any-enforcement-action | 13–15 | Z3 | all enforcement (broadest) |

They are "nested": within an age band, each broader zone contains the stricter zone's
rules and adds to them. The 13–15 band is stricter than 13–17.

## What to do — use them on Zentropi

For each policy you want to use:

1. **Create a labeler** in Zentropi and paste in the policy text from `policies/policy-suicidal-content-users-aged-13toNN.md`.
2. **(Optional) Upload its dataset** from `data/policy-suicidal-content-users-aged-13toNN-cope-upload.csv` to measure
   accuracy or run auto-optimization. The CSV columns are `content_text,expected_label,sample_id`
   (`expected_label` is `1` = violates, `0` = does not).
3. That's it — the labeler will classify new content against the policy.

Upload each policy with **its own** matching dataset (same number, e.g. `policy-suicidal-content-users-aged-13to17-algorithmic-suppression-content-warning.md`
pairs with `policy-suicidal-content-users-aged-13to17-algorithmic-suppression-content-warning-cope-upload.csv`).
