# quality: playbook

Lessons proven right (the fix worked and the mistake did not recur within a project). Carried into every future project.

(none yet)

## Practices on trial (adopted Dec 6, 2026, K; not yet proven)
Borrowed from an open-source PM toolkit. Moves to the proven list above only after it has changed what got fixed first in one project.
- **Error-analysis coding** before any fix: read every logged failure (U's reads, eval runs, usability notes), give each one a short open code, then group the codes into categories. Tally by category and by severity (wrong, missing, confusing) and fix the biggest wrong-fact category first. Record the codebook with the tally so the next round uses the same codes.

### Adopted Dec 7, 2026, U; not yet proven
- **Experiment decision rule** (with the PM): before launch, write one primary metric, the guardrail metrics and the decision rule that uses them. Check sample size first: n is about 16 × variance ÷ (minimum detectable change)², per group, for 95% confidence and 80% power. If traffic can't reach n, say so and pick another method. A short result is "inconclusive", never "a trend". Idea adapted from the 90n Complete Claude Guide for Product Managers pack (polar-bear-org/claude-skills).
- **AI feature spec** (with the PM): each dimension (fidelity, consistency, privacy, latency, cost) gets a success criterion, a grading method and an acceptable error rate. U signs each error rate; agents never propose one. The full eval set re-runs on every prompt or model change before release. Idea adapted from the 90n Complete Claude Guide for Product Managers pack (polar-bear-org/claude-skills).
- **Done when**: Quality reviews each artifact against its Done when list. Convention: the technical-writer playbook.
