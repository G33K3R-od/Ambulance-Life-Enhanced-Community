# Roadmap

All tasks are provisional. Observed means player-reported, not independently reproduced. Proposed means not implemented. See PROJECT_STATE.md for current verified facts. Preserve IDs and update status in every relevant PR.

| ID | Status | Goal / acceptance criteria |
|---|---|---|
| ALE-001 | Observed | Hair detail disappears at ~5–10 m. Compare distances and actual Groom geometry/LOD; fix abrupt loss locally without global LOD forcing. |
| ALE-002 | Observed | Intermittent displayed FPS drop ~100 to ~30 near traffic with reported FG 4X. Capture event, compare FG off and vanilla, identify cause before changing physics or traffic. |
| ALE-003 | Observed | Menu scene disappears after settings; F2 restores it. Automatic lifecycle-safe binding; ten return cycles and career return without manual intervention. |
| ALE-004 | Proposed | Mouse wheel third-person camera zoom, particularly driving; bounded smooth distance, no control conflicts, restore original. |
| ALE-005 | Proposed | Meaningful contextual patient dialogue and anamnesis linked to evidence; avoid repetitive irrelevant answers. |
| ALE-006 | Proposed | Useful partner AI: assign assessment, monitoring, documentation and support tasks, with status and cancellation. |
| ALE-007 | Proposed | Automatically route to accepted call; preserve manual route selection, reroute and clear on completion. |
| ALE-008 | Proposed | Improve route rendering and multilevel-road guidance; retain existing 3D map. |
| ALE-009 | Proposed | Investigate response-time consequences; urgency-dependent patient simulation and optional difficulty, not arbitrary grind. |
| ALE-010 | Proposed | Context-sensitive yielding to sirens, including right-lane approach and intersections; avoid rigid lane scripts and global radius changes. |
| ALE-011 | Proposed | Meaningful on-scene assessment and accessible diagnostic tools; check existing interaction restrictions. |
| ALE-012 | Proposed | Meaningful triage, distinguish patients, investigate additional crews and parallel assessment. |
| ALE-013 | Proposed | Patient documentation that affects handover and reflects findings/actions; distinguish important omissions. |
| ALE-014 | Proposed | Improve or simplify repetitive treatment minigames; first verify existing disable setting. |
| ALE-015 | Observed | Blood-pressure cuff reportedly blocks wound care on same arm and cannot be removed; reproduce and enable removal/relocation without deadlock. |
| ALE-016 | Observed | Repeated intrusive objectives and prompts; contextual/minimal hints while preserving essential warnings. |
| ALE-017 | Observed | Coughing blood reportedly absent from patient chart; check evidence and localization, support meaningful recording. |
| ALE-018 | Observed | Miscellaneous visual bugs; collect specific reproducible cases before implementation. |
| ALE-019 | Observed | Image artifacts under concurrent app/game load; isolate FG, load and settings independently of ALE-002. |
| ALE-020 | Proposed | Community collaboration, rights review, public documentation and eventually authorized source/mod releases. |
| ALE-021 | Proposed | Optional driver, paramedic and universal roles; investigate AI driving, delegation, optional travel skip and mission state. |
| ALE-022 | Observed | Two lying patients with open eyes, one blinking, dialogue unavailable; clarify consciousness and interaction feedback, investigate pulse assessment and selection. |
| ALE-023 | Observed | Partner remains at vehicle door instead of assisting; investigate AI state and task assignment; linked to ALE-006. |

## Sequencing
1. Concrete visual and stability fixes: ALE-001–003.
2. Quick quality-of-life candidates: ALE-004, 007, 015, 016 (complexity not yet proven).
3. Driving, sirens and context-aware traffic; navigation and response timing.
4. Integrated patient assessment, dialogue, partner, triage, documentation and handover.
5. Optional shift roles, additional content and interface improvements subject to feasibility.

Deferred: wholesale character replacement, global graphics tuning, installer polish and public binaries. Keep existing profiling and research tools available. Each task needs a scoped test, rollback and evidence. Medical realism is a game-design objective requiring domain review.
