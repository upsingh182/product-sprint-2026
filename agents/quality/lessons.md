# quality: lessons

What this agent learned on the current project. Written by the panels, the Chief of Staff or the project owner, never by the agent about its own work. Keep under about 25 active lessons.
Format: one line: what went wrong → the rule that prevents it → source link → date.

- Evals planned in a different runtime from production → same code path; test the routing chain as one option → P1 G6 tech panel J3 → 2026-12-03
- The no-tools rule for evals lived only in the prompt → eval tool limits are set in config and logged per run (R3, R30) → P1 G4–5 product panel AM5 → 2026-12-03
- (Dec 5, P1 gate 8) Every gate 8 suite includes at least one end-to-end journey on the real page; static checks alone missed two app bugs.
- (Dec 5, P1 gate 8) Expected logic comes from the spec, never from the code under test (a copied regex hid nothing but proved nothing).
- (Dec 5, P1 gate 8) Set accuracy bars before scoring, as counts with a noise band; null=null is not a correct answer.
- (Dec 5, P1 gate 8) Published data rules are allowlists, not denylists.
