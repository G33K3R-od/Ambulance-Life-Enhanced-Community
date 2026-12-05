# Technical baseline (sanitized)

Reported local evidence as of 2026-12-05. This is not a dump, SDK or distribution of game content. Exact local reports remain with maintainers.

## Environment
Steam AppID 1926520; BuildID 17849280; reported internal version 1.4.0-week3+rel.503-339618; UE 5.3.1 Shipping Win64, DX12; internal project name Sanka. Local tools: UE4SS 4.0.0, UE Editor 5.3.2, Retoc 0.1.5, repak 0.2.3, PresentMon 2.6.1. Pin versions and reverify after updates.

## Verified in local experiments
- UE4SS started and executed a custom Lua probe. The report lists 865 observed game classes across 297,906 iterated objects. A matching PDB with private symbols was reported; neither symbols nor generated SDK are distributed.
- IoStore index was readable without a key. The report lists 73,703 packages and 230 GameFeature plugins, plus extensive data assets/tables. These counts do not prove modifiability or new feature registration.
- A procedurally generated 64×64 Texture2D was cooked with UE 5.3.2 and packaged into an additional IoStore container. Explicit runtime loading succeeded, removal and restart returned a miss. A separate package override changed the menu logo from reported 2024×256 to 64×64 and removal restored it. Original packages remained intact; save hashes matched. Automatic Asset Registry discovery, arbitrary class replacement and new GameFeatures remain unverified.
- A custom UI material using captured RGB and inverted alpha loaded with cooked shader maps. The player observed sharper menu output. The original capture is reportedly 4096×4096; disabling only the original blur radius did not visibly help. Exact contribution of the original compositing stages is not isolated. Menu transition bug remains open.
- A local facial micro-normal and roughness experiment changed values and capture output, but player-visible benefit was not established. Groom components were observed; actual hair render LOD and reason for abrupt hair loss remain unknown.
- Runtime reads confirmed five Clarity configuration values applied. This does not prove a visual or FPS benefit. A preliminary capture yielded 74.9 Present FPS and 74.8 displayed FPS; not a controlled benchmark and not a baseline-render FPS measurement with FG enabled.

## Reproduction principles
Use an owned copy, matching build, isolated test output and backup. Confirm local rights before using game-derived research. For runtime experiments, identify the active owned object, read baseline, change one parameter, read back, observe effect, restore and verify. For resource experiments use original, independently created test content; check cook target, dependencies, package identity, conflicts and actual runtime load; remove and verify original behavior. Keep raw commands and logs local until publication scope is cleared.

## Known limitations
No evidence yet for arbitrary meshes, gameplay data, sounds, custom GameFeatures, full AI control, or complete medical overhaul. No controlled performance root cause established. No independent reproduction in this documentation session. The local reports PHASE_3_COMPLETE.md and PHASE_4_REPORT.md and REVIEW_PACKAGE.md through REVIEW_PACKAGE_3.md are evidence references, not bundled public artifacts.
