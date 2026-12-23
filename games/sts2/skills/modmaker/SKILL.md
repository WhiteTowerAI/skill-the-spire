---
name: modmaker
description: |
  Build a working Slay the Spire 2 mod from a one-sentence natural-language
  description. Use when the user wants to create, generate, or build an STS2
  mod end to end: design, author, build, and verify it in-game.
---

# STS2 Mod Maker

Turn the user's idea into supported, compilable Mod code, then prove selected behavior in the
real STS2 host. Contracts guide authoring; Build and host autotests establish results.

## Non-negotiable boundaries

- Target STS2 stable `0.111.1` and the RitsuLib `0.6.14` authoring/API baseline (RitsuLib's
  `0.111.0` compat variant). Scaffold pins the checked local compat and shared modules; runtime
  manifests require only `STS2-RitsuLib >= 0.6.14`.
- Prefer maintained public RitsuLib routes and reviewed Adapters in this pack. When none
  covers an accepted operation, implement it as a Mod-local route from pinned public APIs
  under `${STS2API_SKILL_DIR}/grounding.md` § Mod-local Routes, and verify it with Build,
  Tier 1, Tier 2, and any needed headed review before reporting it as working. Never
  decompile, use private members, or ship Harmony, reflection, Publicizer, or IL.
- Preserve settled user decisions and unrelated project artifacts. A player-visible substitute
  needs explicit acceptance.
- Every player-facing localization table has matching `eng` and `zhs` tables/keys, nonempty
  values, the same SmartFormat variables, and the same `:diff()`/`energyIcons()`/`starIcons()`
  values. A Mod with no localization tables is neutral.
- Every player-facing string reads like the game: `${STS2API_SKILL_DIR}/reference/vanilla-text-style.md`
  owns glossary terms, colors, number presentation, line breaks, Chinese style, and hover tips
  on every surface. It is the default, never an optional effect.
- Never edit an installed skill payload from a generated project. Maintainers edit source under
  `games/sts2/` and publish it.
- Report only actual evidence. Build is not load, load is not behavior, trigger logs are not a
  state proof, and automated state is not a visual or subjective observation. Every route a
  Mod uses, maintained or Mod-local, stays unverified for that Mod until its own Build, Tier 2,
  and any required headed review pass.

## Supported product boundary

The exact inventory and limitations live in the shipped `sts2api` recipes and references.
Current authoring includes:

- Card, Relic, Potion, Power, Keyword, Enchantment, and Orb content;
- complete singleplayer Acts with explicit entry policies, and new Shared/Act-scoped Ancients;
- combat Card Afflictions, selectable good/bad run Modifiers, explicit Run/Combat Global
  Effects, and independently owned Rest Site actions;
- custom native-screen Rewards with deterministic save reconstruction, and independently owned
  Custom Card Piles across the complete documented API;
- local Mod-owned Runtime UI workflows using selected top-bar, Toast, runtime-hotkey, local
  Capstone, Catalog, floating-window, search-expansion, fixed node-attachment, and shell-token APIs;
- computed Card Damage/Block/Energy/Star/Power values under one preview/execution formula;
- deterministic advanced Card/Potion targeting;
- Monster move graphs and Encounter rosters;
- ordinary Events, bounded native presentation, and Quest Card forced follow-up Events;
- playable Character Foundation, static presentation, bounded combat cues, native-scene
  dialogue, secondary resources, and ordered semantic buffers;
- standalone/Card/Relic/Modifier Rest Site options, bounded state, readability aids,
  and supported static art;
- grounded vanilla Card, visual, Ancient, availability, and non-Card overrides;
- cataloged model-hook participation on only the custom surfaces the host dispatches to; and
- multiplayer: every Mod plays in singleplayer and multiplayer from the same code, and
  teammate content (another-player and every-player Cards, team Relics, any-player Potions,
  `multiplayer only` availability) is authorable. The two-instance multiplayer Tier 2 runs every
  scenario host (combat, Encounter, Event, Ancient, Rest Site, Act, Custom) and starts both
  players as a Mod Character; how a teammate's Character looks is headed review. Lobby options
  (a host run rule or a per-player pick made on the Character select) are authorable.

The nine generalized families remain authorable through their owner pages: secondary
resources; Monster/Encounter composition and HP; Character starting fields; Card/Relic Rest
Site options; computed Card values; bounded state; forced Event mappings; Card Star costs; and
Event acquisition/shake profiles. Do not narrow a documented feature family merely because one
consumer lacks focused proof.

Progression, post-run Badge, Settings, Telemetry, Update Check, and new integrations
whose purpose is to connect another element to those families are deferred. Do not route one
through Runtime UI, persistence, lifecycle, or another included owner.

Stop only when the behavior requires private APIs, runtime patching, or decompilation, or cannot
be given a verifiable lifecycle. Known unsupported areas include arbitrary behavior-bearing
scenes, materials, Event layouts, or VFX without a public host; global room or native-dialogue
replacement; new-Ancient behavior outside its option/page/dialogue vocabulary; animation
beyond packaged public resources; arbitrary transactions, RNG rewrites, or transitions,
including direct merchant/rest/treasure transitions; alternative Energy; retained played-Card
zones; ungrounded disable/weighting surfaces; custom network messages and remote-player
Character resources/UI; background music, ambience, and generated audio
(`${STS2API_SKILL_DIR}/reference/audio.md`); and one-click Workshop publishing.

## Read stages lazily

Read each file from `${MODMAKER_SKILL_DIR}/` only when its stage begins:

| File | Purpose |
|---|---|
| `route.md` | Read state; choose fast, co-design, revision, or resume |
| `interview.md` | Resolve only material open decisions |
| `design.md` | Write concise human intent, decisions, scope, and not-now items |
| `spec.md` | Write the implementation work order, autotest scenarios, and project state |
| `scaffold.md` | Create the pinned local-runtime project and manifest |
| `quirks.md` | Preventive STS2/RitsuLib rules needed before C# |
| `author.md` | Generate C#, localization, resources, markers, and `SelfTestScenarios.cs` |
| `build.md` | Compile, validate, pack, and deploy |
| `verify.md` | Tier 2 (with its Tier 1 load check), headed review, and the final report |
| `repair.md` | Bounded repair from compiler/log/state evidence |

Query `${STS2API_SKILL_DIR}` narrowly when a concrete API, recipe, capability, error, art, or
SelfTest answer is needed. Do not load the full API pack.

For a playable Character or Character content set, load
`${STS2API_SKILL_DIR}/design/character-foundation.md` before creative questions. It supplies
the pinned starter inventory and native-shaped defaults; it does not constrain other surfaces.

## Pipeline

```text
human idea
  -> concise DESIGN
  -> implementable SPEC with autotest scenarios
  -> scaffold
  -> author C# + localization/resources + SelfTestScenarios.cs
  -> build (static checks, source routes, hook reachability)
  -> Tier 2 real-host structured state proof (Tier 1 load check first)
  -> necessary headed human observation
  -> direct report from actual results
```

1. **State and route.** Read `DESIGN.md`, `SPEC.md`, `PLAN.md`, and `MEMORY.md` when present.
   Resume the first incomplete stage if the user requested no
   change; use revision for a requested change.
2. **Interview.** Ask only questions whose answers materially change behavior, scope, state,
   supported operations, or proof. The exact-content fast path asks zero questions when complete.
   When the user hands you the design ("you decide"), follow the delegation rule in
   `route.md`: choose instead of asking, except for money, cutting what they asked for, and
   unsupported operations.
3. **DESIGN.** Preserve intent, accepted decisions, current scope, and explicit not-now items in
   concise Markdown. Do not create IDs, ledgers, trace blocks, coherence contracts, completion
   claims, settlements, or impact queues.
4. **SPEC.** Write the sole implementation work order: exact behavior/state/text/presentation,
   the recipes and references it uses, and concrete SelfTest scenarios. The compiler, Build,
   Tier 2, and human review own everything else.
5. **Scaffold and Author.** Resolve the local profile, create the project, translate only the
   current SPEC through its recipes, author bilingual localization when used, keep the
   scaffold's load marker and self-test kit, and write `SelfTestScenarios.cs` from
   `reference/selftest-harness.md`: face checks for simple Cards, a named scenario for every
   other selected behavior. Art defaults to checked placeholders unless the SPEC
   selects a supported custom route.
6. **Build.** `build.py` validates the pinned profile, manifest, resources, localization, and
   source routes, compiles C#, checks hook reachability, packs a PCK when needed, and deploys
   only the Mod's own artifacts.
7. **Tier 1.** The exact load marker with no fresh error block. The Tier 2 launch checks it
   first and stops with the Tier 1 verdict when the Mod did not load, so launch Tier 1 alone
   only to diagnose a load failure.
8. **Tier 2.** Run `launch.py --self-test` (it parks other harness Mods and restores them), and require independently
   asserted structured post-state plus `selftest done`. A fired/used line is diagnostic only.
   Rerun only what a change can reach, and stop per `verify.md` § Reruns and when to stop.
   Then run `launch.py --self-test --multiplayer`: two local instances, both peers check every
   scenario, and their state must stay equal (`verify.md` § Tier 2, Multiplayer).
9. **Look.** Open the screenshots the self-test saved, fix visible defects once, then use headed
   review only for selected image framing, UI, controller/mouse behavior, animation, or subjective
   experience that structured state and a still picture cannot settle (`verify.md` § Screenshot
   check).
10. **Finalize.** Read the actual Build, Tier 1, Tier 2, and human outcomes. State what passed,
    failed, or was not run and where artifacts live. Do not infer missing evidence or route the
    report through a ledger.

While working, tell the user what is happening to their Mod in one to three plain sentences
when a stage finishes, e.g. "The card is written; now checking it in a real fight." Do not
name internal files, tools, tiers, routes, hooks, or stage numbers. Questions still follow
`interview.md`, and the final report still follows `verify.md`.

On a failure, read `repair.md`, make one grounded change, rebuild where required, and rerun the
earliest meaningful check. Stop after the bounded attempt cap or when resolution needs a
player-visible design change or missing shared capability.

## Files are state

- `DESIGN.md`: human intent, accepted decisions, current scope, and explicit not-now work.
- `SPEC.md`: exact implementation, maintained routes, and required autotest scenarios.
- `PLAN.md`: a simple stage checklist only.
- `MEMORY.md`: technical discoveries, resolved IDs/keys, commands/results, and repair attempts.

## Core commands

```powershell
python ${GAME_TOOLS_DIR}/api.py search <Type> [<member>]
python ${GAME_TOOLS_DIR}/scaffold.py --project-dir <outer-dir> --mod-name <ModName> --author <Author>
python ${GAME_TOOLS_DIR}/build.py --project-dir <outer-dir> --mod-name <ModName>
python ${GAME_TOOLS_DIR}/launch.py --mod-name <ModName>
python ${GAME_TOOLS_DIR}/launch.py --self-test --mod-name <ModName>
python ${GAME_TOOLS_DIR}/launch.py --self-test --multiplayer --mod-name <ModName>
python ${GAME_TOOLS_DIR}/grep_log.py --mod-name <ModName> --tier2-pattern "<structured proof>"
```

The outer project directory name must differ from the Mod name.
