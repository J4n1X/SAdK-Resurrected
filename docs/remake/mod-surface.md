# Widening the mod surface [planned 2026-12-07, decided 2026-12-08]

The plan to open the choices that still sit inside ported code, so that a mod which needs Harmony today can be written on
marked, stable surfaces. It continues [mods.md](mods.md) §14 (whose items through §14.4 are built) and follows its rules:
modding wins over everything but lockstep between remakes; core.game uses only what any mod can use; a mod can **define**
a thing, **react** to it and **act** on it. The state described is sadk-remake master 5dd7098 (2026-12-07), surveyed by
area; paths are in sadk-remake, addresses `S <address>` in `/sadk_noav.exe`.

Contents: §1 why, §2 which surface for which choice, §3 the engine's mechanisms, §4 the areas (military, navy with
navalcombatfix, economy, AI and match), §5 the mod ideas that need Harmony today, §6 the order of work, §7 the decisions.

## 1. Why

**The promotion case.** A community modder wanted barracks promotions to raise the highest soldier first instead of the
lowest. The original's path is `VillageSoldierUpgrade_Finish` S 00569970, ported as `SoldierUpgrade.Finish`
(`src/Sadk.Simulation/Military/Barracks/SoldierUpgrade.cs:90`). The game rule `military.soldierUpgrade` answers only the
level the search starts at, so the search **order** is closed: the mod replaced the whole internal method with a Harmony
prefix and set the `internal set` properties `Active` and `SoldierType` through `AccessTools`. Everything it touches is
unmarked and may change in any version.

The pattern is general: **a choice inside a ported function** (an order, a pick among candidates, a threshold, a filter,
an exe constant) that a mod wants to change while the code path around it stays the original's. The accessibility audit
(`Sadk.Headless audit`) finds decisions by method name only (`src/Sadk.Audit/Audit.Declarations.cs:17`), so it did not list
`SoldierUpgrade.Finish`, and it reads state only on ten entity root types, so it did not list `Active` either.

**navalcombatfix.** The maintainer's mod for the original game (`mods/navalcombatfix/` in this repository; the game facts
and the mod's rules in [../navy-and-military.md](../navy-and-military.md) §2–§7) is the second test case. Every original
function it hooks is ported in the remake with its address, completely as far as read (§4.2). What blocks it is closed sea
decisions and one mechanism gap: named pieces and systems accept only startup settings, while all twelve of its settings
change the simulation and must be match settings.

**Harmony stays the escape hatch.** Every type is public and a mod may patch what it must (mods.md §7). This plan makes
that rare, and makes it visible where it still happens (§3.2).

## 2. Which surface for which choice

A choice is opened at the **smallest unit that holds the decision**: a rule before a piece, a piece before opened state.

| choice inside a ported function | surface | stacking |
|---|---|---|
| a pick among candidates that a read-only predicate selects | **pick rule**: the query carries the candidates in the original's order, the rule returns one; the base is the original's first match | `below.Pick(q)`, or below with a filtered list |
| a search order over a fixed space (levels, slots, kinds) | pick rule over the ordered space, or a piece step returning the order | as above |
| a pick whose predicate reads the map, draws random numbers or has side effects | **piece steps** with a context (`Candidates`, `Accepts`, `Better`), as `ReturnDepotChooser.Accepts` (`src/Sadk.Simulation/Transport/ReturnDepotChooser.cs:50`) | `Accepts`: AND with base; `Better`: base on ties |
| a filter (who may, which cell) | rule `Allows(q)` when the query suffices, else piece step `Accepts` | AND with below |
| a threshold that depends on who or what | rule returning the number | below first, then adjust |
| an exe constant that is a property of content | **data**: a definition field with the exe default and its address (`[OmitWhenEmpty]`) | data stages in load order |
| an exe constant that is a per-match policy | a parameter of the base rule (`[MatchSetting]`/`[StartupSetting]`) | recorded with the layer |
| an exe constant that is a format, protocol or identity | `const` with `[decision: closed — format]` | — |
| a multi-step behaviour with state | **named piece** with virtual steps; its state on the entity (opened operations) or in a mod's `[Saved]` component | `base.Step` |
| a moment | **event**, emitted whether anyone listens or not | — |
| a veto before a moment | a rule (`Allows`) or a piece step, never an event | — |
| a state change (begin, end, schedule, switch) | **operation**: `[ModApi]`, the original's transition with its address, emitting its event; core.game calls it too | — |
| free state (the original's own command writes it with no further effect) | `[ModApi]` setter, or the command body as an operation | — |

Criteria:
- **Rule over piece** when the input can be computed before the choice without side effects, and when the presentation
  may want the same answer (a panel showing "next promotion: level 3").
- **Piece over rule** when the choice needs the world, has several steps, or keeps the behaviour's order of effects.
- **Data over rule** when the value belongs to one definition and does not vary at run time.
- **A pick rule is valid only when listing every candidate first changes no result**: the predicate reads state the loop
  does not change before its pick. The doc comment cites the predicate's address and says so; the regression capture proves it. Example: the promotion's `SettlerSpawn::CanAffordGoodCost` S 00564320 only forwards to the stock read S 00539b90
  [known], and nothing in the loop changes the output stock before the pick.
- **A rule's query may name entities and carry read-only views of them** (decision 2, §7): `BuilderFinishedQuery`
  (`src/Sadk.Simulation/Settlers/BuilderFinishedRule.cs:18`) and `GroupSuperiorityQuery` (with `ISacrificesView`) already
  do. What a view exposes is saved and checksummed, so the answer stays deterministic. A rule still keeps no state and draws
  no number.

## 3. The engine's mechanisms

Ids `P1`… are referred to from §4 and §6.

### 3.1 Keeping the marked surface stable

What exists [known]: `[ModApi]` marks, with `Since`; `ModApiSurfaceTests` keeps the SDK guide's list equal to the marks
**by name** (`tests/Sadk.Tests/Repository/ModApiSurfaceTests.cs`); `<Requires id="core.game" version="^0.2"/>` is checked
(`src/Sadk.Engine/Mods/LoadOrder.cs`, caret semantics in `SemVer.cs`) against one version, `<SadkVersion>` in
`Directory.Build.props`, shared by the engine and the built-in mods (P5). The gaps: signatures are never compared (P4); a mod
built against a changed member fails with `MissingMethodException` when the JIT reaches it, possibly mid-match on the
simulation thread (P6).

| id | mechanism | size |
|---|---|---|
| P1 | **Pick rule pattern** (§2) in the SDK guide, written with the first pick rule a mod needs (the promotion's order is an order rule, decision 1) | S |
| P2 | **Rule layer classes** [implemented, sadk-remake 38cbe6e: `StackedRule<TRule>`, one `…Layer` per rule]. A layer that implements a rule interface directly never forwards a member added later with a default body (DIM): the DIM runs on that layer and silences a mod below that implements the new member, with no diagnostic. Every `[GameRule]` contract gets an abstract `…Layer` class (`[ModApi]`) whose virtual members forward to `Below`; the guide teaches `sealed class X(IRule below) : RuleLayer(below)`. A new member is added to the interface (a DIM over the old members, for replacing layers), to the layer class (forwarding) and to `Original…` (explicit). `RuleSet.Resolve` (`src/Sadk.Engine/Simulation/Rules/GameRules.cs:295`) warns when a wrapping layer leaves a member to the DIM while a layer below implements it. About 20 rules exist | M |
| P3 | **Record evolution policy** [implemented, 38cbe6e: the SDK guide and `ModApiAttribute`]. A marked query's, event's or context's positional parameters are frozen; new fields are `{ get; init; }` properties whose default means "as the original". Enum values are append-only | S |
| P4 | **API baseline.** `Sadk.Headless api --write` writes `src/Sdk/api/modapi.txt` (one line per marked signature: modifiers, ref-kinds, nullability, DIM flag, enum numbers, const values, rule and contract names); `ModApiBaselineTests` diffs it. A removed or changed line fails unless `src/Sdk/api/breaking.md` lists it with its replacement and release note; an added line fails until written, so additions are reviewed. Automatic breaks: an interface member without a DIM, `sealed` added, a virtual made non-virtual, an abstract member on a marked base class, a positional parameter. `tools/export-game.sh` ships both files in `sdk/`. Lands before 1.0 (§6) | M |
| P5 | **One version source** [implemented, 38cbe6e: 0.2.0] (`<SadkVersion>` in `Directory.Build.props`, stamped into `EngineInfo` and the built-in manifests) with a bump rule tied to P4: a listed break bumps the minor while in 0.x, additions the patch. `[ModApi(Since = "0.2")]`. Deprecation: `[Obsolete(DiagnosticId = "SADK…")]` for one released version before a member goes into `breaking.md`. `validate-mods` warns when a mod uses core.game without a `Requires` range | S |
| P6 | **Reference check at load.** Mono.Cecil (shipped with HarmonyX) reads each mod assembly's member references into the engine, core.game and its required mods, before entry points run: an unresolved one is a load error naming the member and the version that removed it; a resolved unmarked one is an info line that feeds P11 | M |

### 3.2 Harmony made visible, and lockstep

What exists [known]: one `Harmony` instance per mod id (`src/Sadk.Engine/Mods/ModSet.cs:250`); after the entry points a
report lists the patched methods by method (`:263-264`, `:664-680`), shown in the log and on the mods screen after Apply;
unload calls `UnpatchSelf` (`:718`). **Two peers whose mods patch different simulation code are refused** [implemented,
sadk-remake 3a3d690, P8]: the join hash (`NetSession.ContentHash`) hashes the match identity, which holds the registry
checksum, the match set, systems, rules, settings and named implementations, and, when there are any, the patches on
simulation code and the content hashes of the mods that are not built in; a client-only mod that patches simulation code
is in the match set (decision 6). The remake plays only with other remakes; the join hash also folds in the lockstep build
id (`LockstepBuild.Id`, mods.md §9.1).

| id | mechanism | size |
|---|---|---|
| P7 | **Patch targets per mod**, each classified as marked / unmarked / non-public (one engine helper `ModApiSurface.IsMarked`, shared with P4 and P6) and as simulation / presentation; taken again when a match's world is made, so later patches are caught. Shown in `validate-mods` (`harmony <mod>: prefix Core.Game.….Finish [internal, simulation]`), on the mods screen (a badge and the list per mod) and in the log [implemented, sadk-remake 3a3d690: `ModApiSurface`, `ModPatches.Survey` (owner = the mod whose code or load context holds the patch method), `ModPatchReport`, the mods screen's badge and list, `validate-mods` and the log; a simulation patch made after the load is logged with a warning] | S |
| P8 | **Patches in the match identity.** A `Patches` part (target, owner, kind) for patches on simulation code, written only when present, so a set without patches writes today's bytes; it enters the join hash, the save and log compare and the world checksum. A mod with such a patch counts as a simulation mod even without a simulation assembly. The match set gains each mod's content hash [implemented, 3a3d690: form 4 of the identity, written only with `Patches` or `ContentHashes`, so the base game alone writes form 3; the content hashes are their own part (id, hash) for the match set's mods that are not built in, a mod that patches simulation code hashed with its client code; the world takes the patches when it is made, their fingerprint enters the checksum only when there are any; a client-only mod with a simulation patch is in the match set and `ExtendedBy`] | M |
| P9 | **Crossplay gate.** `MatchIdentity.IsBaseGame` (no simulation mod but core.game, no rule layer, no named implementation, no patch, the base registry checksum); crossplay and the original's build checksum are offered only when it holds [dropped 2026-12-10: the remake does not play with the original client] | S |
| P10 | **A simulation failure names its patchers**: the mods whose patched methods are on the exception's stack, and every simulation patch of the set, in the log and the match's error screen [implemented, 3a3d690: `PatchBlame` over HarmonyX's stack frames, in the log, the match's report box and the headless runner; `ModContext.PatchersOf`] | S |
| P11 | **`audit --mods=<folder>`** over third-party mods (Roslyn for source mods, Cecil for built ones): rules `harmony-target` (the target of a `[HarmonyPatch]` or `Harmony.Patch` over `AccessTools`) and `reflection-access` (`AccessTools`/`Traverse`/`GetProperty` without a patch, such as the promotion mod's setters), grouped by target and ranked by how many mods use it, each with the surface kind §2 suggests. This is the demand list for the next surfaces, read from folders the maintainer collects. It waits until there are more community mods than the maintainer reads by hand; until then P7's report names every target of the mods loaded | M |

### 3.3 Settings and slots

| id | mechanism | size |
|---|---|---|
| P17 | **Match-scope pieces and systems** [implemented, sadk-remake 223d594]. Pieces and systems are resolved per match as rules are: `Setting =` names a startup or a match bool, a piece's `[MatchSetting]` properties are set per match (`NamedImplementations.ForMatch` builds the stacks that hold such a piece anew for each world; `World.Named` is the match's set), a system switched off is not made; the identity records the stacks bottom first as `owner:class[label=value,…]` and the systems made. A match without such a mod resolves the same stacks and writes the same bytes as before. navalcombatfix needs it for every key, and core.game's piece-based fixes use it [implemented, sadk-remake 1ff850e] | M |
| P18 | **Per-slot match values.** `MatchSlot.Values` (a remake addition, written only when non-empty, so an original set-up keeps its bytes; a format version bump reads both), declared by a mod with `SettingScope.Slot`, shown as a column in the free-game rows and the lobby room, carried host to joiners like match settings; a rule parameter `[SlotSetting("name")] int[]` gets one value per slot. Feeds the AI profile per slot, start rules and handicaps (§4.4). Remake peers only (decision 11) | M |

### 3.4 The port-time obligation

| id | mechanism | size |
|---|---|---|
| P12 | **Decision points.** The completeness table of every port (sadk-remake `docs/design-principles.md` §2.3, `docs/development.md` "Code") gains a column "decision points": each choice in the function as `rule <name>`, `piece <name.step>`, `data <Def.Field>` or `closed — <reason>`. The same as a greppable note in the doc comment, `[decision: rule military.soldierUpgrade] first affordable level from FirstLevel`, checked by `StatusTagTests` (a named rule must exist). The audit finds choices structurally in cited methods: `first-match` (a loop that returns or breaks on a test), `best-of` (a best-so-far local), `linq-pick` (`First`, `MinBy`, …), `threshold` (a comparison with a cited literal), `draw` (`SimRandom` with `%`); a finding is closed when the loop reaches a rule or piece member or a `[decision]` note names it | M |
| P13 | **Every exe default has a disposition.** Each cited literal (audit category 5, `value-cited`/`limit-cited`) carries `[decision: data …]`, `[decision: rule …]` or `[decision: closed — …]`; category 5 lists only those without one | S |
| P14 | **State a mod cannot set, by role.** identity: readable, a factory for another value; link: operations that set both sides (the original's attach/detach); transition: operations that are the original's transitions, each with its event; counter or timer: a rule for its duration; cursor (a hidden order such as `SoldierUpgrade.SoldierType`): readable, the order opened as a rule or step; free state: a `[ModApi]` setter or the command's operation; cache: `[Derived]`; load scratch: `[LoadOnly]`. A raw setter only for free state (decision 7). The audit follows an entity's get-only properties into its part types (`SoldierTraining`, `SoldierUpgrade`, `ConstructionSite`, …) and drops what the role marks name. About 200 findings in the simulation today | M |
| P15 | **Pieces hold no match state** (policy): state stays on the entity, behind operations, or in a mod's `[Saved]` component | — |
| P16 | **Every opened operation emits the event of its state change** (policy; the areas name the events) | S |

### 3.5 Regression capture and lockstep per kind

| kind | base | proof | identity and lockstep |
|---|---|---|---|
| pick rule, new rule member | the original's first match / an explicit member | regression capture identical | a layer makes the rule set layered: fingerprint in the checksum and identity |
| piece steps | the original's code split into steps, called on the top of the stack | capture; splits are the riskiest move (order of side effects) | the `Named` part only when a mod registers |
| operation | the original's transition, also called by core.game | capture, a test per operation | calling it needs a simulation assembly, so the mod is in the match set |
| event | emitted unconditionally | a world without handlers ticks byte-identically | none |
| data field with an exe default | the exe value | registry checksum unchanged while empty | registry checksum when a mod sets it |
| mod state (`[Saved]`) | none | `[Saved]` reflection | checksummed after the original's records |
| per-slot value, slot setting | empty | setup bytes unchanged while empty | host to joiners |
| Harmony patch | — | — | the identity's `Patches` part (form 4) and the patches' fingerprint in the checksum (P8) |

Building a candidate list or a query field must draw no number and take no id (the world's thread and random fences).

## 4. The areas

Each surface names its base (the original's code path) and the mod or idea that needs it (ideas by number, §5). An
"obvious next" surface has no named mod yet and waits for one.

### 4.1 Military

**Open today** [known]: the garrison as a stacked piece (`garrison.original`, `src/Sadk.Simulation/Military/GarrisonPolicy.cs:167`:
capacity, wanted size, orders, surplus, misfits, its own promotion S 00560250, entering, the conquest's kind); the rules
`military.strike` and `military.groupSuperiority`; fight, strike, life and garrison events; `ShootAt`, `TakeDamage`.
**Closed:** every choice of the barracks (`SoldierUpgrade.cs:46-121`, `SoldierTraining.cs:97-127`); which soldiers an attack
sends and whether a building sends at all (`AttackDispatch.cs:401`, `:175`); what a conquest does (`FightController.cs:595`);
per-soldier retreat and healing; target scoring and kind (`FightAssigner.cs:25-35`, `:73`); the catapult's pick and impact
(`Catapults.cs:43-87`, `:231`); about 15 exe constants as C# `const`.

**The promotion, worked through.** The original (read in Ghidra 2026-12-07, the port matches): `StartNext` S 00566920 sets
the promotion due when `CanStart` S 00569b60 holds (switched on, a coin in the input stock, `HasUpgradableSoldier`
S 00569940 over `FindUpgradableSoldier` S 005698a0: a source level `0 .. max−1`, not locked, in the output stock).
`Finish` S 00569970 moves the coin to the output stock, makes up to two tries flipping the kind, scans the target levels
`0 .. max` for the first whose cost the output stock can pay, makes it, requests the coin again, and refunds the coin when
both tries fail. `CanStart` and `Finish` already disagree in the original in three ways, and the original's code shows them:
`Finish` may make a level-0 soldier from a weapon and a drink ([original-bug]; core.game's `CoreGameSoldierUpgrade` promotes only soldiers), it reads
no job lock, and it reads the data costs where `CanStart` assumes "the level below". A disagreement costs a refunded coin
and a worker cycle (333 + 55 ticks) for nothing. An order-only change cannot add one; a filter applied only in `Finish`
would make the barracks cycle forever, so a filter, when a mod needs one, is a rule that `CanStart` and `Finish` both ask.

**M1 `military.promotionOrder`** [implemented, sadk-remake 90ee462] (rule `IPromotionOrderRule`, beside `military.soldierUpgrade` in
`src/Sadk.Simulation/Military/Barracks/`): the target levels in the order `Finish` tries them for one kind. Query
`PromotionOrderQuery(Player, Kind, FirstLevel, TopLevel)`, where `FirstLevel` is `military.soldierUpgrade`'s answer, so core.game's `CoreGameSoldierUpgrade` keeps working unchanged; the base answers `FirstLevel .. TopLevel` ascending, the original's scan. `Finish`
tries the answer's levels inside `FirstLevel .. TopLevel` in its order, then every level of that range the answer left out,
ascending: the rule changes only the order, so `CanStart` and `Finish` cannot disagree. `SoldierType` and `Active` stay
the instance's state, with no setter (P14: a cursor and a transition). The community mod becomes:

```csharp
[Rule(Setting = "highestFirst")]
public sealed class HighestFirst(IPromotionOrderRule below) : PromotionOrderLayer(below)
{
    public override IReadOnlyList<int> Levels(in PromotionOrderQuery query)
    {
        var levels = base.Levels(query).ToArray();   // the order of the rules below
        Array.Reverse(levels);
        return levels;
    }
}
```

A rule and not a piece: its input is read only (nothing in the loop changes the output stock before the pick:
`SettlerSpawn::CanAffordGoodCost` S 00564320 only forwards to the stock read S 00539b90 [known]), and rules take match
settings today, so a match chooses "highest first" in the lobby as it chooses core.game's match settings; pieces take them only with
P17. With only core.game the base answers the original's order and a match records no layer. Proof: a regression capture of a barracks-heavy run and a test mod `HighestFirstMod`. Not opened until a mod asks: a filter both tests ask (idea 7, R1),
the kind order of `Finish`'s two tries (S 00569970, +0x08), the slot order (S 00566920), the promotion's cost (S 00569ba0)
and the make cost (`gp_addCost`, S 00564320, S 00564340); a piece `training.original` (a policy per building type) comes
when a mod needs the world or the order of effects.

The other military surfaces:

| id | surface | base | unlocks | size |
|---|---|---|---|---|
| M2 | [implemented, 90ee462] ops `SoldierTraining.SetSlotGood(slot, good)` (S 00569c70 then `UpdateInputRequests` S 00566ba0) and the training switches `[ModApi]` (`VillageSystem.SetTrainingSlot`/`SetTrainingUpgrade`, S 00566db0, S 00566dd0) | the original's | idea 7 | S |
| M3 | [implemented, 90ee462] events `SoldierTrained(Building, Owner, Good)` (S 00569d10), `SoldierPromoted(Building, Owner, From?, To)` (S 00569970) | emit-only | ideas 1, 7 | S |
| M4 | `GarrisonPolicy` steps `PromotesHere(g)` (zone A ≠ 0, S 005609b0), `PickAttacker(g, fight, chosen)` (S 005751e0: highest level, most life points first; called in a loop it must reproduce the nested loop's picks, [inferred], a test proves it), `ProvidesAttackers(g)` (S 0055fc60), `Conquer(g, capturer)` (S 00571af0: a headquarters razed, else transferred) | the moved code | ideas 1, 2, 3 | S–M |
| M5 | op `MilitarySystem.Promote(soldier, good)` [remake addition]: the good changes in place, id, home, fight, group and ship links kept, life points by ratio; emits `SettlerProfessionChanged`, `SoldierLifeChanged`. Today `Settler.Profession` is get-only and `ChangeProfession` drops every link (`src/Sadk.Simulation/Settlers/SettlerSystem.cs:154-160`) | never called by core.game | idea 1 | M |
| M6 | event `SoldierKilled(Victim, VictimPlayer, VictimGood, Killer, KillerPlayer, Overkill)` at the credit in `TakeDamage` (S 00659260), which gains an optional killer id | emit-only | idea 1, statistics mods | S |
| M7 | rule `military.regeneration` (`RegenerationQuery(Player, Home, Present, LifePoints, Health, Rate)` → `(Period, Points)`) | `(Rate, Present ? 1 : 0)`, S 0065dbc0 | idea 2 | S |
| M8 | ops `FightController.Retreat(soldier)` (the per-soldier body of S 005714a0) and `Join(fight, soldier)` (S 0053cfb0) | never called by core.game | ideas 2, 8 | S |
| M9 | events `AttackStarted(Fight, Target, Attacker, Defender)` (S 00576500), `BuildingConquered(Old, New, OldOwner, NewOwner, Capturer)` (S 00571af0); `StartAttack` and its command marked | emit-only | ideas 3, 8, 15 | S |
| M10 | rule `military.fightTarget`: `Score(q)` (S 00577340, S 00577420: `life·100/health + 50·(distance + inBuilding·100)`) and `TargetKind(q)` per side and own kind (S 00577ec0); `Fight.targetKind` becomes per (side, kind), unsaved | the same integers | idea 6 | M |
| M11 | init-only views `Striker`, `Victim` (`ISoldierView`) and `Military` (a read view: territory owner of a cell, own headquarters) on the strike queries (`src/Sadk.Simulation/Military/MilitaryRules.cs:57,67,75`) | the base reads none | idea 4 | S |
| M12 | piece `catapult.original` (`ICatapultPolicy`: `IsValidTarget` S 0055fff0, `Candidates` S 00567be0, `Select` S 00567d20, `OnHit` S 0055e080) + event `BuildingHit` | the moved functions | idea 5 | M |
| M13 | rules `military.attackReach` [implemented, sadk-remake 3d6a419: `IAttackReachRule`, `AttackReachQuery` with `BySea`, `HomeHarbour`, `LandingHarbour`, `AttackReachLayer`] (`Falloff`, S 00574fe0/S 00575320; the sea fields from N1), `military.attackTarget` (S 0055fd90, obvious next), `military.proximityZone` (19 / 24, S 0055fbb0, obvious next) | the compares and the f32 division | idea 5, navalcombatfix | S each |
| M14 | data: the exe's military constants as nullable overrides in one section per config def (`ReleaseCooldown` 10, `UpkeepPeriod` 20, `FlagSoldierCap` 10, `SwordCap` 6, falloff 12/24/36, `MovingPenalty` 50, …), null = the exe's value at its address | empty in the base data | ideas 2, 5, 6 | M |
| M15 | data: the level count per soldier kind from `Levels.Count` (today the const 5, `SoldierTable.cs:26`) | 5 in the base data | idea 1 (optional sixth level) | M |
| M16 | marks: `MilitaryComponent.Garrison`, `StrikeRules`, `IMilitarySettingsView`, `SoldierFightState`'s reads | — | the shipped test mods | S |

### 4.2 Navy and navalcombatfix

**The ports are there.** Every function navalcombatfix hooks has a port citing its address that covers its branches as far
as read [known from the ports' doc comments; not run]: the reach, reachability and landing tests
(`src/Sadk.Simulation/Military/AttackDispatch.cs:91-164`), both dispatchers, the sea dispatch's ship choice
(`src/Sadk.Simulation/Navy/NavySystem.Military.cs:180`, S 00575510), the mission (S 005ba250), the ship update
(`navy.ferry`), the expedition with colony founding (S 005b8ac0), the soldiers' sea states, `LeaveMap`/`MoveToHome` with the
strays, the enemy distance's harbour term. The crashes the mod works around are `[deviation: crash]` guards, and the
sunk-ship selection crash is fixed outright in the client. Nothing has to be ported before the mod.

**Open today:** `navy.ferry` with its `Update` (a mod can already send a stranded ship home: override `OnSearchShipRoute`,
call `ship.ReturnToOwnHarbour()`), `navy.routeCapacity`, sinking, the dispatch operations, territory writes (`MapSystem`),
`RemoveBuilding`, `RemoveFlag`, mod commands, `SelectionActions.Add` with its own picture (the fourth buoy button), mod text
tables, `MessagePosted`, `World.View`, `[Saved]`. **Closed:** every sea decision in `AttackDispatch` (private), the ship
choice and the mission's route ends, states and links (`NavySystem.Military.cs`, internal), the expedition's state machine,
`FindBuildingPosition` and `FoundColony`, the no-home branch of the sealed `LeaveMap`/`MoveToHome`
(`src/Sadk.Simulation/Settlers/HomeMovies.cs:83`), the enemy distance's sea term, `Ship`'s mission and expedition state
setters, the cargo operations a ferry override needs; no `FightEnded` event; and P17.

| id | surface | base | unlocks | size |
|---|---|---|---|---|
| N1 | [implemented, sadk-remake 3d6a419] piece `military.seaLink` (`SeaLink : StackedPiece`; contract and name in `Core.Game.Military`, base class in `Core.Game.Navy`), context `SeaLinkContext(Military, Navy, Dispatching, Persistent, MissionShipsReady)` replacing the module flag `g_bSeaAttackDispatch` S 0088a4cc; steps `FindLanding` (S 00574f70, S 005b6090), `IsInReach` (S 00575850), `FindSeaLink` (S 00575320's sea branch, S 005b65d0), `Reach`, `IsReachableBySea` (S 00575cb0), `GoesBySea` (S 00576250), `DefendsBySea` (S 00576400: false), `ShipFor`, `PrepareShip` (S 00575510), `SeaDistanceToEnemy` (S 005b5e00), and `CountsAsReady`, `NearestLanding`, `LandingFailure` (decision 15); the unsealed pair `SeaLinkPair(Home, Landing, Exit, Route, Distance)` carries a mod's choice from `FindSeaLink` to `PrepareShip`; `DispatchDefenders` gains a by-sea slot; a defence by sea also needs a layer over N2's `LoadingEnd`/`LandingEnd` (both ends are the defender's own) | `AttackDispatch`'s private functions and the query half of the `IMilitaryNavy` seam, moved | all combat and proximity keys, idea 35 | M |
| N2 | [implemented, sadk-remake 99c5439] piece `navy.militaryMission`: one handler per state of S 005ba250, `LoadingEnd`/`LandingEnd` (S 005b6970), `FirstModState = 0x100`, `MissionContext.Enter(state)`, `MissionStates`; the ferry's `OnMilitaryMission` calls it; a mod state is the Int32 every ship record already writes, so it saves with no format change | today's `UpdateMilitary` | DBS, SLD, retreat pickups, the invasion | M |
| N3 | [implemented, sadk-remake 99c5439] piece `navy.expedition`: one handler per state of S 005b8ac0, `ArrivalAt`, `FindBuildingPosition` (S 005b7e50), `FoundColony`, `BuildingType` (S 00555510), mod states from `FirstModState`, and the finer steps `ReturnsOnOwnRoute` and `PlaceColonyBuilding` (the invasion, the takeover); a `[ModApi]` `FindBuildingPosition(harbour, type, player)` without a ship | today's `Expeditions` | NL, HMG, the invasion, idea 33 | M |
| N4 | [implemented, sadk-remake a9cdf40] piece `settlers.noHome` (`HomelessSettler`): `OnNoHome(c) → handled` where `LeaveMap` finds no home (S 00776bd0, S 007776f0), `AfterStray(c)` | false: the stray, as today | VRH (navalcombatfix's retreat, decision 13) | S–M |
| N5 | [implemented, sadk-remake a9cdf40] event `FightEnded(Fight, Attacker, Defender, Target, TargetCell, Outcome)` (won, lost, cancelled, no target; from `GetPhase` S 005708a0 and `Ending`, at the fight's deletion; `FightController.OutcomeOf`); `Fight`'s read surface marked | emit-only | SLD, the invasion, messages | S |
| N6 | [implemented, sadk-remake a9cdf40, 99c5439] operations marked (ported already): mission start, finish, board, all-left, `soldier.BoardMission(ship)` (S 0053c070 + state 0x21); `LeaveService`, the cargo operations (`ShipCargo.cs`), `LinkMovementRoute`/`UnlinkMovementRoute`/`UpdateSeaStreet` (S 0053c3d0, S 0053c3f0, S 005b71d0); the expedition's loading steps and route commands; `NotifyLostTerritory` (S 006797f0), `PlaceFlagAndRevealExitsForCellOwner` (S 005b5670) | the original's | BSS, VRH, HMG, the invasion | S |
| N7 | ferry step `UpdateCondition` (S 005bdc30, inline today at `src/Sadk.Simulation/Navy/ShipFerry.cs:146`) and ops `ship.Damage(n, source)`, `ship.Repair(n)` with `ShipConditionChanged` | unchanged | ideas 27, 28 | S |
| N8 | piece `navy.seaStreet`: `IsValidFor(route, player)` (S 005b6d80), `CanServe(route, player)` (S 005b6d30's "owns an end") | unchanged | ideas 29, 30 | M |
| N9 | rule `navy.shipCapacity` (owner, tribe, `StockLimit`, goods or soldiers) | `StockLimit`; soldiers unlimited (S 005bcc30, S 005b9f30) | idea 31 | S |
| N10 | ferry step `ReleaseAboard(c, settler)` | removed with the hull, S 005bd0f0 | idea 32 | S |
| N11 | rule `navy.exploreRadius` (owner, tribe, arrival) | 3 under way (S 005bb500), 10 on arrival (S 005b8ac0) | idea 34 | S |

**navalcombatfix as a remake mod** [implemented, sadk-remake 0bbebb9: `src/Mods/NavalCombatFix`, shipped with the game, off by
default; the plan below as built, with the differences in the next paragraph]. Simulation assembly `NavalCombatFix`, client assembly `NavalCombatFix.Client`,
`<Requires id="core.game"/>`. Its twelve keys become **match settings** (P17) on the `game` tab; a key switched off runs
core.game's code, as the ini does:

| setting | type | default | read by |
|---|---|---|---|
| `attackersBySea` | bool | true | `OwnHarbourSeaLink` (N1) |
| `defendersBySea` | bool | true | `OwnHarbourSeaLink.DefendsBySea`, `.PrepareShip` |
| `attackFromOwnLanding` | bool | true | `.IsInReach` |
| `landingReach` | int 0..24 | 9 | `.FindLanding`, `.IsInReach` |
| `validRetreatHarbors` | Own, Neutral, Friendly, All | Neutral | `RetreatByShip` (N4) |
| `proximityOverOwnRoutes` | bool | true | `.SeaDistanceToEnemy` |
| `neutralLandings` | bool | true | `.FindLanding`, `ScoutingExpedition` (N3) |
| `crossingDistance` | int 0..24 | 0 | `.FindSeaLink`, `.SeaDistanceToEnemy` |
| `pickupTimeout` | int 100..6000 ticks | 1200 | `NavalMission` (N2) |
| `shipLostOnDefeat` | bool | false | `NavalMission`, `NavalFerry` |
| `harborMustHaveGarrison` | bool | true | `ScoutingExpedition`, `HarbourTakeover` |
| `borrowStreetShips` | bool | true | `.PrepareShip` |

Pieces: `OwnHarbourSeaLink` (N1), `NavalMission` (N2: own-route ends, pickup waits, sinking a lost attack's ship, the
defenders' hold), `NavalFerry` (`navy.ferry`: a lent ship returns to its street; a defenders' ship sinks with its fallen
harbour), `ScoutingExpedition` (N3: "no valid position" at a full neutral harbour, waiting at an unguarded enemy harbour, the
invasion's states from `FirstModState`, the takeover before `FoundColony`, the second position pass), `RetreatByShip` (N4).
`HarbourTakeover` is a plain class: the guarded-harbour test (a land street from the harbour flag to a finished own military
building whose range reaches it; no surface needed), the land claim through `MapSystem`, `RemoveFlag`,
`RemoveBuilding(spill: true)`, `NotifyLostTerritory`. A system `NavalBook` keeps lent ships, defence holds, wait timers and
scouted harbours as `[Saved]` state: the original mod kept them in memory, unsaved. It reacts to `EntityRemoved` and
`FightEnded`. A command `navalcombatfix.prepareinvasion` starts the invasion; the client adds the fourth buoy button through
`SelectionActions.Add` with its own icon, and the event-log messages and failure texts come from the mod's text tables.
The translated texts are built (English and German); the button still borrows the attack's icon [TODO: an own icon]. Not
carried over: the original mod's save repairs and crash guards (the remake's id references and guards make them moot).

As built (0bbebb9): the state is in two systems, one per half (`CombatBook` `navalcombatfix.combat`, `InvasionSystem`
`navalcombatfix.invasion`), not one `NavalBook`; the expedition layer is `InvasionExpedition`; `OwnHarbourSeaLink` uses the game's link and falls back to the mod's own link when the game's link has no ship, so core.game's `Reach`/`IsReachableBySea` follow and no `military.attackReach` layer is needed; the sea-attack fix (count a ship only if it can carry the fight) is the `SeaLink` base in core.game, below the mod [implemented, sadk-remake 1ff850e]. Deviations from the C++, marked in the code: the
send uses the widened landing the count used (the original repeats the narrow range test inline in S 00575510, so soldiers
it counted were never sent); the attack button sees the widened landing (S 00575850 stays narrow inline in the original;
the mod's README states the wider rule); pickups board in a state of their own (the game's state 2 ends at once for a
soldier still marked from an earlier fight); the invasion links its route again after "nobody came", a loss or a cancel,
since `Military::Finish` S 005ba190 unlinks it [deviation: mod bug]. A community tester's cases (a defended harbour with two
sea connections; defenders on the same continent walking while those across the water sail) are scenario tests.
[TODO: a play-test in the game; the computer players made no attack in a 40,000-tick match on MP_6P_ship_ahoi, so the
mod's effect on them is unseen.]

Base-game fix or mod feature (most of the mod is deliberate design, [../navy-and-military.md](../navy-and-military.md) §7):
the retreat by ship stays the mod's with all four values of `validRetreatHarbors`, and core.game leaves soldiers stranded by
a lost harbour to stray as the original does (decision 13); "count a ship only if it can carry this fight" is a fix in
core.game's base (decision 14) [implemented, sadk-remake 3d6a419 as a match setting, 1ff850e as the `SeaLink` base, always on]; the sea reason code (the last
harbour evaluated, S 005b6090) only picks the attack button's failure text and is fixed outright (decision 15)
[implemented, 3d6a419; known: every simulation reader, the computer player `AiMilitarySystem.cs:591/606`,
`Military_IsAttackAvailable` S 00575b50 and the counts' availability test, asks only whether the availability is 0, and no
reason maps to 0; the base game now gives, over the harbours in reach, a busy ship first, then no ship, then no landing].
Not checked: whether a strike after `Military::Finish` reaches `StrikeValue` with its fight gone (crash S 005721b1 in the
original) [TODO].

### 4.3 Economy

**Open today** [known]: the production cycle (`village.production`, `src/Sadk.Simulation/Village/ProductionCycle.cs:35`) and
the settler orders (`village.orders`) as stacked pieces; the carriers' decisions (`transport.nextHop`,
`transport.flagAdmission`, `transport.choosePackage`, `carrier.street`, `transport.returnDepot`); the rules
`production.productAmount`, `transport.groupMembership`, `transport.flagOverflow`, `village.placeBuilding`,
`construction.builderFinished`, `movement.stepSpeed`, `map.patternFlush`; `[PlacementRule]`, `[WorkBehaviour]`,
`[JobStepKind]`; the stock, hit-point, construction, order, territory, deposit and ground-resource operations. Already
possible without new surface: good priorities per carrier (`transport.choosePackage`), trade between allies (the stock
operations), moving a building (`RemoveBuilding(spill: false)` and `CollectGoods`; a fair refund wants E5 and E11).
**Closed:** the goods dispatcher (`NeedSystem::Update` S 00652170: which need, which depot, which free package, how many
carriers a depot sends), the work-area searches, the sealed base work behaviours, fixed arithmetic (deposit growth,
ground-resource consumption, regeneration, rest time, construction time, refund, stock keeping), territory ownership and
range, and four missing events.

| id | surface | base | unlocks | size |
|---|---|---|---|---|
| E1 | piece `transport.goodsOrders` (`IGoodsOrders`, mirroring `village.orders`): `SelectNeed` (S 00652e00, S 00651330, S 00652b70, S 005c30c0), `FindSupplier` (S 00557da0, mods.md §14.4's open supplier search), `FindFreePackage` (S 006502d0, S 006501d0), `PreferPackage` (S 00652170's cost comparison); the stamp write and the group's marking stay in the caller; `NeedGood`/`NeedBucket` marked as views | the four selectors and the scans as ported (`src/Sadk.Simulation/Transport/TransportSystem.Needs.cs`) | ideas 19, 20, 21 | M |
| E2 | rule `transport.depotDispatch` (`Type, Player, CarriersOut` → `MaxOut, Cooldown`) | `(2, 10)`, S 00564580 (`< 2`, read 2026-12-07), S 00564360 | ideas 20, 22 | S |
| E3 | piece `village.storage`, step `KeepWare(c, good, enabled)` | S 00563cc0's ware branch; the 30-tick gate S 00563f40 stays | ideas 20, 21 | S |
| E4 | rules `village.removalRefund` (with the removal's cause), `village.hitpointRegen`, `production.mustEat`, `construction.constructTime` | S 005594e0 `Halve`; `(rate, 1)` S 0055b910; `MineRules.MustEat` S 005be330; the global `ConstructTime` S 0077fe70 | ideas 17, 18, 24 | S each |
| E5 | stackable work behaviours: `WorkBehaviour : StackedPiece`, the core behaviours unsealed (`src/Sadk.Simulation/Work/GatheringWork.cs:105-310`, `ProductionWork.cs`, `BuildingWork.cs`), their template steps protected; touches the catapult behaviour (M12) | no code moves | ideas 18, 24 | M |
| E6 | rules `work.area` (`Building, Kind, Center, Radius` → `Center, Radius`; kinds deposit, prey, mine cell, plant place, fishing spot, step list) and `work.restTime` | the query's own values (S 0055bfb0, S 0055c050, S 0055ded0, S 00779330, S 0077f670); `trunc(restTime × factor)` f32, S 0077b6d0 | ideas 18, 23, 24 | M, S |
| E7 | rules `resources.depositGrowth` (S 005431a0), `map.resourceConsume` (S 00674650: the cap 7 and the marker 1000), `resources.animalLimit` (19 / 4) or the limits as data (decision 3) | as ported | ideas 24, 25 | S each |
| E8 | rules `map.cellOwner` (S 00679510, resolved once per recompute, not per cell) and `village.territoryRange` (S 0055fca0); op `VillageSystem.RefreshTerritory(b)` (remove the source with the old range, add it with the new, S 00673b20, S 00673af0); a source kind the base ignores | as ported | idea 26 | M |
| E9 | events `GoodDelivered` (S 0064cc60), `NeedServed`, `DepositHarvested` (S 00540c40), `DepositSown` (S 0077ebf0) | emit-only | ideas 19, 24, 25 | S |
| E10 | registry `work.targetQuery` (`[TargetQuery("name")]`) for the step list's `<Find/>` (today a private array with `shore`, `src/Sadk.Simulation/Work/StepListWork.cs:89`) | `shore` | ideas 23, 25 | S |
| E11 | marks: `Stock`'s read members, `GoodLists`, `GoodOrder`, `FlagStacks.IsFullForGood` (the shipped `BuilderProfession` mod uses them unmarked), `RemovalSpill.CollectReturnedGoods`, `PickRandomDepositTypeForCell` | — | many | S |
| E12 | rule `map.siteTest`: the original's site sub-tests (footprint, slope `step < 17`, shore, distance to territory buildings) as answers a mod may widen; a `[PlacementRule]` can only forbid more today (`src/Sadk.Simulation/Map/GameQuery.cs:228`, `:303`) | the original's verdict | obvious next | M |

### 4.4 AI and match

**Open today** [known]: victory conditions by name with the lobby entry; sacrifice effects by name; `IChestOpenedRule`;
statistics categories in the simulation; map-script functions (`ExtendLuaTable`); `ChangeTeam`, `Rename`; the AI rules
`ai.goodPriority`, `ai.producer`, `ai.attack`, `ai.strength`, profile `AiTask`s, `Want`, `TryUpgrade`, `Deactivate`; game
commands replaceable by id (`[CommandHandler]`), so trade between allies and owner checks need nothing new. A computer
player already builds a mod's producer of a good. **Closed:** diplomacy is one formula, `Player.IsEnemyOf` =
`Index != other.Index && (Team != other.Team || Team == −1)` (`src/Sadk.Simulation/Player.cs:129`, S 005be280, 18 callers),
copied twice in the client (`src/Sadk.Client/Panels/SettingsModel.cs:189`, `src/Sadk.Client/Hud/SacrificeTargetPanel.cs:83`),
with no event and no pairwise state; the AI's inner choices (attack area and candidate order, build-order stages,
construction score, building roles, military ranking, site rank with `const` limits, sword or bow, the sacrifice policy),
so changing one means replacing a whole base task such as `ai.military`; the set-up per slot (profile = level + 1, one
start-resource level per match, the start building and goods fixed before any mod sees them); the player locks (unmarked,
no event, unsaved), the asset transfer (inline in the `pl_changePlayer` binding), the lobby's "more than one side" gate, the
statistics graph's eight fixed series. The AI's two soldier kinds stay (the decision "two soldier kinds").

| id | surface | base | unlocks | size |
|---|---|---|---|---|
| A1 | **relations**: a symmetric pairwise table in `PlayerTable` (`RelationOf`, `SetRelation`: `ByTeam`, `Hostile`, `Allied`, `Truce`), rule `players.hostility` (`IsEnemy`, `SharesSight`), events `PlayerRelationChanged` and `PlayerTeamChanged` (from `ChangeTeam`, S 00527b30), the client's `IPlayersView.IsEnemy(a, b)` read by both client copies; `IsEnemyOf` keeps its signature and asks the rule. The table is a remake save section written only when non-empty | the original's formula, S 005be280, S 005bdf70 | ideas 9, 12, 15, 29 | M |
| A2 | operations marked or moved: `PlayerTable.TransferAssets(from, to)` (S 00529040, out of the binding, with `PlayerAssetsTransferred`), `AiPlayer.ExcludeEnemy`/`IncludeEnemy` (S 00584840, S 00583650), `ComputerPlayerSystem.Activate(player, start, AiProfileDef)` (S 00581c40), the AI switches as properties, `AiPlayer.Slot`/`World`/`Village`, the session surface SadkMcp uses | the original's | ideas 12, 13, 15 | S |
| A3 | rule `ai.profile` (`Slot, Level, Chosen, Tribe, MapType` → a profile key) with `AiProfileDef.Title`/`Offered`; the lobby lists offered profiles after the three levels and writes `Values["ai.profile"]` (P18) | `Chosen`, else level 1→"2", 2→"3", else "1", S 005abb60 | idea 10 | S + M (lobby) |
| A4 | **AI pieces named by the profile**: `AiProfileDef.Uses` names, per AI slot, the stack that decides it; context `AiPieceContext(AiPlayer, World)` (pieces may read the world, draws stay in the base code); the original's profiles name nothing | the moved code | idea 10 | M |
| A5 | piece `ai.buildOrder` (`Advances`, `StageNeeds`, `GrowthQuota`, `GrowthPeriod`) | S 0058d370: stages at 0/300/800/1200 s, growth every 600·2ⁿ s, quotas territory/32 and /16 | ideas 10, 18 | M |
| A6 | piece `ai.attackTargeting` (`IsTargetPlayer`, `AreaValue`, `Radius`, `CandidateKey`); the grid walk, the −100 start and "strictly greater" stay in the base loop; `ai.attack` stays a rule | S 005a8750, S 005a0dd0 | ideas 9, 10, 15 | M |
| A7 | piece `ai.sacrificePolicy` (`CanUse`, `ConditionMet`, `TargetCandidates`; the draw stays) and `ISacrificeEffect.GivenGood(use)` replacing a string compare (`AiSacrificeState.cs:182`) | S 0059ce50, S 0059cb10, S 0059d120 | ideas 9, 10 | M |
| A8 | pure rules `ai.constructionScore` (S 00593190, f32), `ai.buildingRole` (the finders of `AiGoodRoles.cs`, roles `hunter`, `planter`, `gatherer`, `mine`, `plainDepot`, `shipyard`, `sacrifice`), `ai.militaryRanking` (S 005a8310), `ai.siteRank` (S 005a8040, its limits as properties), `ai.soldierKind` (S 0059f370, the draw passed in) | the moved code | ideas 10, 18 | S each |
| A9 | rules `match.playerStart` (start building, initial goods, bonus; S 005abb60 step 7, S 0055b020) and `players.startLevel` (start bonus, "mines need food"; S 005be350, S 005be330), event `PlayerStarted` | the query's own values | ideas 11, 14 | S |
| A10 | player locks: `Lock`/`Unlock`/`IsLocked` marked, `PlayerLockChanged`, a mod's locks saved in a remake section (map-script locks stay unsaved, as the original's) | S 005be970 | idea 14 | S–M |
| A11 | `VictoryConditionAttribute.MinimumSides` (default 2, `victory.endless` 0) read by the lobby's gate (`src/Sadk.Client/FreeGame/FreeGameSetup.cs:239`, S 005e77c0) | the original's gate | idea 15 | S |
| A12 | statistics graph: `StatisticCategory.Title`, `IStatisticsView.Categories`, the filter lists a mod's categories after the eight (today `Series = 8`, `src/Sadk.Client/Hud/StatisticsPanel.cs:19`) | the eight first | idea 16 | S–M |
| A13 | `MapScriptSystem.Call(name, args)` marked; the UI-callback names as an open set | — | ideas 9, 14 | S |
| A14 | rule `sacrifice.targets` (`Def, Owner, Candidate, IsEnemy` → may target) and `SacrificeDef.TargetGroup` (`[OmitWhenEmpty]`); the client's target panel asks the same rule's view | the five enum branches of `SacrificeSystem.Building.cs` | idea 9 | M |
| A15 | data: a chest's content kind as a name with a component; kinds other than 0/1 saved in a remake section (today saved as kind 0, `src/Sadk.Simulation/Chests/Chest.cs:37`) | kinds 0/1 unchanged | obvious next | S |

## 5. Mod ideas that need Harmony today

New ideas, none among those of 2026-10-28 or the §14.4 list; each was checked against what is possible today. "Kind" is a
mod feature unless marked base fix (a fix of the original's bug in core.game).

| # | area | idea | what the player gets | surfaces | size |
|---|---|---|---|---|---|
| 1 | military | **Veterans** | a soldier with N kills rises a level on the spot without a coin; veterans are sent first; optionally a sixth level | M6, M5, M4, M3, M15 | M |
| 2 | military | **Field hospital** | wounded soldiers leave the fight below a share of their life; a hospital building heals faster and never sends its patients | M7, M8, M4, M14 | M |
| 3 | military | **Raze or capture** | the attacker chooses whether a conquered building changes hands or burns | M4 (`Conquer`), M9, a mod command | S–M |
| 4 | military | **Home-ground morale** | soldiers fight harder in their own castle's territory, invaders weaker far from home | M11 | S |
| 5 | military | **Siege doctrine** | catapults aim at what their side attacks, then the nearest; a hit wounds a soldier inside; siege engines extend the reach | M12, M13, M14 | M |
| 6 | military | **Target preferences** | archers shoot archers first; a data "pikeman" prefers swords; sword groups beyond six | M10, M14 | M |
| 7 | military | **Elite academy** | a building that only promotes bows up to level 3 for a coin and a book; a variant trains level-1 recruits | M1's filter rule and cost, M2 | M |
| 8 | military | **Militia levy** | idle carriers near an attacked building take up arms as level-0 swords and return to work after | M9, M8 | M |
| 9 | AI/match | **Alliances and ceasefires** | propose a treaty in the player rows; computers answer by personality and may break it; allies share sight and win together | A1, A2, A6, A7, A13, A14 | M |
| 10 | AI/match | **AI personalities in the lobby** | "Raider", "Builder", "Turtle" (or a mod's) beside Weak/Normal/Strong, each a profile in XML naming its pieces | A3, A4, A5, A6, A7, A8, P18 | L |
| 11 | AI/match | **Handicaps per slot** | own start resources, a production factor and "mines need food" per slot | P18, A9 | M |
| 12 | AI/match | **Surrender and vassals** | a losing player hands its realm over or becomes a tribute-paying vassal that may not attack | A2, A1 | M |
| 13 | AI/match | **Computer takes over a leaver** | a computer with a chosen profile takes a slot whose player left | A2 | S |
| 14 | AI/match | **Tech tree** | buildings and jobs start locked and are unlocked by research | A10, A9, A13 | S–M |
| 15 | AI/match | **Co-op against a horde** | humans on one team survive raiders that spawn and always target them | A11, A6, A2, M9 | M |
| 16 | AI/match | **A mod's statistics page** | "goods traded", "soldiers lost" … in the graph's combo | A12 | S–M |
| 17 | economy | **Building wear** | buildings wear, repair from a maintenance good in stock, slow down, collapse without refund | E4, E11 | M |
| 18 | economy | **Worker meals and fatigue** | every worker eats every N cycles; hungry workers rest longer; computers may be exempt | E5, E6, E4, E9 | M |
| 19 | economy | **Rush delivery** | "deliver here first" on a building or site, at most K per player | E1, E9, a command and a component | M |
| 20 | economy | **Supply districts** | each warehouse serves and receives for its own district | E1, E2, E3 | L |
| 21 | economy | **Stock targets** | a target count per ware in the warehouse; pulled below it, surplus released above it | E3, E1 | M |
| 22 | economy | **Warehouse gates** | an upgraded storehouse sends up to four carriers with a shorter cooldown | E2 | S |
| 23 | economy | **Work areas** | woodcutters, foresters, farmers, hunters, fishers and mines work around a chosen cell | E6, E10 | M |
| 24 | economy | **Seasons** | growth in spring and summer, sowing and reaping by season, frozen shores, slow winter building and walking | E7, E5, E4, E6, E9 | L |
| 25 | economy | **Living resources** | forests seed themselves, stumps regrow, veins keep more than 7 and refill, wildlife follows hunting pressure | E7, E9, E10, E11 | M |
| 26 | economy | **Cultural territory** | temples and residences claim a weak, growing territory that never beats a military claim | E8 | M |
| 27 | navy | **Coastal batteries** | coastal towers shoot at enemy ships until they sink | N7, a projectile target "ship" (military) | M |
| 28 | navy | **Ship wear and repair** | ships wear with distance and are repaired at a dry dock for wood | N7 | S–M |
| 29 | navy | **Allied sea lanes** | team mates' harbours carry each other's settlers and goods | N8, A1 | M |
| 30 | navy | **Blockade** | an enemy warship at a harbour exit closes the sea street until driven off | N8, N7, a dock query | L |
| 31 | navy | **Larger ships** | hold and soldiers per voyage by tribe or sacrifice; a cap on soldiers per mission | N9 | S |
| 32 | navy | **Survivors swim ashore** | settlers aboard a sinking ship near a coast reach land wounded (also a base-game fix candidate beside `shipLostOnDefeat`) | N10, N6 | S |
| 33 | navy | **Colonial outposts** | an expedition founds a chosen building (a fishing hut, a lookout) with its own cargo | N3 | M |
| 34 | navy | **Lookout ships** | ships and expeditions see farther by research or tribe | N11 | S |
| 35 | navy | **Pirates** | a neutral raider fleet lands raiders at unguarded harbours; needs a fight factory and a non-player ship owner | N2, N1, a fight factory (military) | L |
| 36 | navy | **navalcombatfix** | §4.2 | P17, N1–N6 | L |

## 6. Order of work

Each step lands as one squashed commit with its surfaces marked, the SDK guide's sections, a test mod that builds
**without Harmony**, and the regression capture identical. Each round gets its own costed plan. A surface whose only users are
idea mods lands with one of them, built as its test mod, or waits.

| round | content | size |
|---|---|---|
| 1. The promotion and the rule foundation | M1 (`military.promotionOrder`), M2, M3 with `HighestFirstMod`, so the community mod drops Harmony; P2 (layer classes), P5 + P3 (versions, record policy) | about 3 days |
| 1, beside it | P17 (match-scope pieces and systems), the mechanism navalcombatfix and the piece-based fixes need | about 2 days |
| 2. navalcombatfix | N1–N6 and M13's `military.attackReach`, the "ready" fix (decision 14) [implemented, sadk-remake a9cdf40, 99c5439, 3d6a419; in core.game's base, always on, 1ff850e]; then navalcombatfix itself (`src/Mods/NavalCombatFix`) [implemented, 0bbebb9] | about 2 weeks |
| 3. Lockstep with mods | P7, P8, P10 (patch report, patches and content hashes in the identity, failure text) [implemented, sadk-remake 3a3d690]; P9 dropped with crossplay (2026-12-10) | about 4 days |
| 4. Port-time obligation | P12, P13, P14, P6, so a choice found later opens in days | about 4 days |
| before 1.0 | P4 (API baseline) | about 2 days |
| when a mod asks | the events and marks M6, M9, M16, E9, E11, A2; the economy (E1–E12); the AI and match (A1–A15 with P18); M4, M5, M7, M8, M10–M12, M13's other two rules, M14, M15; N7–N11; P1, P11. Each lands with the mod that asks, or an idea mod built as its test mod | — |

Dependencies: P2 before any rule gains a member; P17 before navalcombatfix and before any base fix built on a piece;
P9 needs P7's list of simulation patches, not P8; N1 shares `AttackDispatch` with M13; E5 unseals the catapult's behaviour
(M12); idea 15 needs M9; idea 29 needs A1.

## 7. Decisions (2026-12-08)

1. **The barracks promotion's order is a rule**, `military.promotionOrder` (M1): its input is read only, and a rule takes
   match settings today, which a piece does only with P17. `Finish` takes the answer as an order of the range
   `FirstLevel .. TopLevel`, so `CanStart` and `Finish` cannot disagree. A filter both tests ask, the costs and the kind
   and slot orders wait for a mod; a piece `training.original` comes when a mod needs the world or the order of effects.
2. **A rule's query may name entities and carry read-only views of them**: view interfaces only, only what the query
   names, and the rule calls no operation (§2).
3. **Exe constants**: data fields with the exe default where the value belongs to a definition and does not vary at run
   time (animal limits, the military constants in one section per config def, grouped like the spec's chapters); a rule
   where a mod needs a run-time value (the depot dispatch under an upgrade or a district).
4. **The version line**: 0.x, with one version for the engine and the built-in mods. 1.0 comes when milestone 4 is done
   and lockstep with mods (P8) is proven between two remakes.
5. **A shipped rule grows** by a new member only when it answers the same question more fully (a `Pick` beside
   `FirstLevel`); otherwise a new rule.
6. **A client-only mod that patches simulation code** counts as a simulation mod and is marked on the mods screen; it is
   not refused.
7. **Raw `[ModApi]` setters** only for free state (P14); every other finding is answered by an operation, a mark or
   "readable only".
8. **The deprecation window** is one released version.
9. **Relations** are a pairwise table (A1), symmetric, with a truce that is neither enemy nor shared sight; `IsEnemyOf`
   stays the one predicate, and an empty table writes nothing.
10. **AI choices that need the world**: pure numeric decisions as rules (A8); decisions that look at the match as
    profile-selected pieces (A4–A7). The profile chooses the stack by name; global wrappers wrap the base name only. A need
    across every profile goes through the global rules (A8) and the relations (A1).
11. **Per-slot values** are written only when set, so a set-up without them keeps today's bytes.
12. **Spectators** come with milestone 4 (a slot kind and a presentation without a local player).
13. **The retreat by ship from neutral harbours is navalcombatfix's**, with all four values of `validRetreatHarbors`: its
    pickups need missions without a fight and pickup timeouts (N2), which a copy in core.game would duplicate. core.game changes nothing here: soldiers stranded by a lost harbour stray as in the original (`MoveToHome` S 0052eba0 sends them home
    across sea streets; the street goes when the harbour turns neutral, S 005b5370).
14. **The attack button "ready" while the route's ship is busy with another fight** (S 00575510, S 0088a4cc: the count
    shown and the soldiers sent differ) is a base-game fix (core.game's `SeaLink` base) that counts only a ship that can carry this fight. It changes who
    fights, so it is simulation, not a UI fix.
15. **The sea failure reason code** (the last harbour evaluated, S 005b6090) is fixed outright as a UI-only bug once the
    code confirms that no simulation reader looks past `== 0`.
16. **The promotion lock** (R1: the original tests the source soldier's job lock, so a script that locks level-3
    swords still lets level 2 rise to 3): the shipped map scripts' `lockJob` calls are listed first. If none locks a
    soldier level, R1 is dropped and the original's reading stands; otherwise M1's filter rule, asked by both tests, gets a core.game layer that tests the target level.
17. **In-place promotion (M5)** keeps the life ratio, computed in integers; M5 itself stays "later".
18. **The ground-resource cap of 7** is a design limit (`AddResourceAt` and the consumption both enforce it); a mod lifts
    it through `map.resourceConsume`.
19. **Mod states of ships** start at `FirstModState` (0x100) and are saved by core.game.
