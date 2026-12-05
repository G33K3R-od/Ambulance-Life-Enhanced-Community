# Project state — living handoff

Last reviewed: 2026-12-05. Source: local audit reports and player observations; no independent execution of the game in this documentation session. The exact current installed mod set must be checked locally.

| Area | State | Evidence / next action |
|---|---|---|
| Runtime mods | VERIFIED in local reports | UE4SS 4.0.0, Lua probe, reflected objects; verify installed revision |
| Asset pipeline | VERIFIED for Texture2D | Additional IoStore package loaded and replaced menu logo; removal restored original |
| UI material | VERIFIED for menu | Custom composite loaded; player observed sharper scene |
| Menu stability | OBSERVED defect | Scene disappears after returning from settings; F2 restores it; investigate lifecycle |
| Hair | OBSERVED defect | Nearby hair looks good, abrupt loss at ~5–10 m; Groom LOD is a hypothesis |
| Skin experiment | EXPERIMENTAL | Normal map and roughness changed; player-visible benefit not established; do not enable by default |
| Performance | OBSERVED intermittent issue | ~100 to ~30 displayed FPS in some traffic interactions with reported FG 4X; cause unknown |
| Camera | EXPERIMENTAL | SpringArm length read and test module written; wheel zoom not implemented/verified |
| Other gameplay | PROPOSED | See roadmap; feasibility must be established per subsystem |
| Publication | RESTRICTED SCOPE | Documentation only; rights review outstanding; no public mod release |

## Current priorities
ALE-001 hair, ALE-002 traffic-related stutters, ALE-003 menu lifecycle, ALE-004 camera zoom, ALE-007 automatic route, ALE-015 equipment conflict. Priorities are provisional pending reproducibility. Larger gameplay changes follow concrete fixes. General character overhaul and blanket FPS tuning are deferred.

## Handoff log
- 2026-12-05 — documentation bootstrap. Summarized local phases 0–4; no code or game installation changed here. Local source reports are not part of this public package. No new tests executed. Next: verify current local branch and installed state; pick a scoped issue.

## Update template (append per session and revise table)
- Date / contributor / task ID:
- Game build / tools / branch / commit:
- Changes and installation state:
- Evidence and reproducible test results:
- Failed experiments / uncertainty:
- Rollback:
- Remaining work / next action:
