# security-privacy: lessons

What this agent learned on the current project. Written by the panels, the Chief of Staff or the project owner, never by the agent about its own work. Keep under about 25 active lessons.
Format: one line: what went wrong → the rule that prevents it → source link → date.

- S2 required `referrerPolicy: "no-referrer"` and A5 required an exact `Origin`. On the real platform, the Fetch standard sends `Origin: null` for a non-cors POST under no-referrer, so the two requirements together refused every browser request, and the build review missed it → check that the security requirements fit together on the real platform (browser standard and host behaviour), and require one real-browser test per server check, because fake requests set headers by hand → Tech panel, `drafts/p1/gate11/11-tech-panel-review-r1.md` finding 1 (recorded at the coordinator's request) → 2026-12-06
