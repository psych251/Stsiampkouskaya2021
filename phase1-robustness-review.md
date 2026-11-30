# Phase 1 robustness check (adversarial protocol review)

Run on 2026-11-15 using the `adversarial-protocol-review` skill
(https://github.com/mcfrank/claude-skills/blob/main/adversarial-protocol-review/SKILL.md).
The review was done by a fresh agent that had not built the analysis, given only the report and
its code (`writeup/replication-report.qmd`), the original paper and supplement, the Phase 1
Qualtrics export, and the list of readouts. The original authors' Mplus code is not public, so
fidelity was checked against the paper's text and Appendix B tables.

Tags: (a) code bug, (b) undeclared deviation from the original, (c) declared or preregistered
difference.

## Verdict before fixes: NOT READY

The code mostly does what the paper and the preregistration describe, and the key effect
re-derives from the raw data (paired t, more − expected high-arousal positive = 15.44
[12.24, 18.63] slider points, against the model's b = 15.4). The comparison with the original was
not on the original's scales.

## Findings and dispositions

| ID | Finding | Tag | Disposition | Verified |
|---|---|---|---|---|
| B1 | The key β was standardised by the within-person SD of high-arousal positive (~20), but the original's numbers imply the total SD (~32: 17.521 × 0.471 / 0.257 = 32.1, and 32.2 from the less condition). This made the key effect look "stronger than the original" (0.37 vs 0.26). | (b) | Fixed. `fig4_paths(scale = "original")` divides the a paths by the total SD of the emotion (within + between); direct paths keep the within-person SD of the outcome, which already matched the original (content change 1.07 vs 1.069). The preregistered within-SD β is still reported alongside (`scale = "within"`). | Executed: key β = 0.24 [0.18, 0.30]; the CrI now includes the original 0.26 ("yes"). Within-SD β = 0.37 [0.28, 0.45] shown in the last column. |
| M1 | The original's Table 6 indirect effects are unstandardised a × b (17.521 × 0.008 = 0.140; 8 of 8 rows reproduce), but the replication divided a × b by the outcome SD. | (b) | Fixed. Indirect paths are raw a × b on the original's scale. | Executed: more → HAP → posting frequency = 0.23 [0.07, 0.42] (was 0.20 [0.06, 0.36]); no star changes. |
| M2 | Embedded fields `more_likes`, `more_comments`, `less_likes`, `less_comments` are empty in every row of all three exports. | materials | The student confirmed the numbers were computed and shown by JavaScript on the page, so participants saw them; they were never saved. No change to Phase 1. The Phase 2 Qualtrics instructions were corrected (they had piped these empty fields) and now save the shown numbers. | Read-only for Phase 1 (survey not inspected). |
| M3 | All 90 female-branch final photo choices (`photo_choice4_w`) carry male-photo labels (`m_*_4`); choices 1-3 are `w_*`. | materials | The student confirmed the female images were shown and only the choice labels were copied. Content type is still coded correctly (0 unmatched labels). No change. | Executed: label counts. |
| m1 | The gender exclusion (n = 1 non-binary) is in the code (as in the original) but not in the preregistered exclusion list. | deviation from prereg | Student to list under "Deviations from the preregistered plan". | Executed: funnel. |
| m2 | Funnel 168 → 167 → 158 → 141 → 141 → 141 → 140 analysed, against the text "collected data from 142 people" and the target of 142. | prose | Student to check the sample text against the funnel table. | Executed. |
| m3 | No one chose "once in a few days" for usual posting frequency, so the covariate has a gap in its coding. | covariates only | Noted. | Executed. |
| m4 | 5 of 140 report 0 usual likes and comments (all three conditions identical for them); 31 report ≤ 1 comment (0 comments in the less condition). | possible false null, small | Noted; a sensitivity analysis without them is possible (exploratory). | Executed. |
| m5 | Large covariate outliers (`usual_likes` max 7211, median 25). | between-level covariates only | Noted. | Executed. |
| m6 | Replication stars use two-sided 95%/99% CrIs; the original starred one-tailed p = .048 and .035. | (c) | Already declared in Replication assessment. | Read-only. |
| m7 | The prior on the between-person outcome SDs (normal(0, 1)) pulls against the posterior (tau[5] = 2.22). | prior sensitivity | Noted; within-person paths unlikely to move. Not rerun. | Not checked. |
| m8 | `original_dz` (power analysis) and the original's approximate key-effect interval assume 32.1 was a within-person SD. If it was the total SD (B1), the original's d_z is underestimated and its interval too wide. | follows from B1 | Kept as derived (the power analysis is preregistered); caveat added as a code comment. | Read-only. |
| m9 | The date filter is date-only; all analysed responses started after the prereg was frozen. | (c) | No change. | Executed. |

## Confirmed correct (by execution unless noted)

Emotion composites map to the right PANAS items; posting frequency has 7 levels in the right
direction with all labels matched; content change is coded against the previous choice; expected
engagement is the reference level; probit links for both outcomes; covariates at the between
level; one-tailed posterior p equals Mplus's; Stan parameter names map correctly (read-only); 0
divergences, max Rhat 1.003; the model code is unchanged since the preregistration.

## Not a certificate

No Mplus input is available, so B1 and M1 are inferences from the published arithmetic (B1 could
in principle reflect a real difference in within-person variability). The Qualtrics survey itself
was not inspected. Prior sensitivity and the OSF timestamp were not checked.

## Still for the student (report text)

- The Discussion says the key effect was "stronger than the original"; on the original's scale it
  is 0.24 [0.18, 0.30] against 0.26, and in slider points 15.4 against 17.5.
- Numbers quoted in the Discussion and Exploratory analyses (β values and intervals) changed with
  B1 and M1; less → low-arousal negative is now 0.15 [0.07, 0.23].
- List the standardisation change (B1, M1) and the gender exclusion (m1) under "Deviations from
  the preregistered plan".
- Check the sample size text (m2).



## Debbie's notes
During this robustness check, the evaluation found that two of my comparisons with the original study were not on the original scales. For all 8 engagement -> emotion paths and specifically my key effect, β was divided by the within-person SD of the emotion (about 20) whereas it looks like the original was divided by the total SD (about 32). For the indirect paths in the model, Table 6 in the original paper says it is standardised, but Table 6 values are equal to Table 3's a x Table 5's unstandardised b value (and I standardised it previously). The code has now been corrected and the tables, Figure 4, Figure 2 and all captions now say which scale they use. All modified values have been corrected throughout the report. Preregistered values are still present in the report (e.g my key effect 0.37 [0.28, 0.45] is in the last column of both tables). 