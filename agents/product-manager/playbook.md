# product-manager: playbook

Lessons proven right (the fix worked and the mistake did not recur within a project). Carried into every future project.

(none yet)

## Practices on trial (adopted Dec 6, 2026, K; not yet proven)
Borrowed from an open-source PM toolkit. Each moves to the proven list above only after it has caught a real problem in one project.
- **Pre-mortem** before every commit decision (gates 4, 7, 10 and launch): "It is 3 months after launch and this failed. Why?" List the top 5 causes, each with an owner, an early warning sign and what we do if it shows. Security and VoC each add one cause.
  - Added Dec 7, 2026 (U; not yet proven): each person writes their reasons alone before the group sees them. The list is merged without recording who wrote each reason, and owners are assigned after the merge. Each top risk needs an early warning sign that someone can observe. Idea adapted from the 90n Complete Claude Guide for Product Managers pack (polar-bear-org/claude-skills).
- **Retro** at the end of every gate and about 4 weeks after each launch: keep, change, cut. Each "change" names an owner and the lesson file it lands in. The Chief of Staff checks the next retro to see whether it held.
  - Added Dec 7, 2026 (U; not yet proven), as the post-launch review about 4 weeks after launch. "Intended" cites a pre-launch document (the PR/FAQ or the success definition), or is labelled reconstructed. "Actual" cites data, or says missing. The review ends with keep, fix or remove for each feature, with the evidence for and against, one owner and a date. Causes never name a person. The Voice of Customer (VoC) agent supplies the customer evidence. Idea adapted from the 90n Complete Claude Guide for Product Managers pack (polar-bear-org/claude-skills).

### Adopted Dec 7, 2026, U; not yet proven
- **PR/FAQ check** (press release and FAQ, written before build): stop and report if the customer benefit can't be stated against today's alternative, including doing nothing. End the PR/FAQ with the three weakest claims and the test that would settle each. Idea adapted from the 90n Complete Claude Guide for Product Managers pack (polar-bear-org/claude-skills).
- **RICE scoring** (reach, impact, confidence, effort): items under 50% confidence stay unscored and are listed in their own section. Effort comes from the Engineer's estimate, never the PM's. Idea adapted from the 90n Complete Claude Guide for Product Managers pack (polar-bear-org/claude-skills).
- **Experiment decision rule** and **AI feature spec**: full entries are in the Quality playbook, applied with Quality.
- **Done when and When not to use**: every artifact this playbook defines carries both. Convention: the technical-writer playbook.
