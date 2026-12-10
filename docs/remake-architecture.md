# Remake architecture

Binding decisions for the remake of *Die Siedler: Aufbruch der Kulturen* (maintainer, 2026-10-14). The behaviour to
reproduce is specified in [`sim/`](sim/README.md); this document fixes how the code that implements it is laid out.
The renderer's own decisions and what the testbed viewer found: [`remake-rendering.md`](remake-rendering.md).

## 1. Goals that shape the layout

- **Modding is the top priority** (maintainer, 2026-10-18): making mods as easy as possible is the most important
  thing the remake has to do. Where an ease-of-modding choice competes with anything but lockstep between
  remakes, modding wins.
- **One simulation, bugs fixed** (the maintainer, 2026-12-10). The base game (`core.game`) ports the original's rules
  and fixes the original's bugs; the original's behaviour is noted as `[original-bug] S <address>` in the code's doc
  comment. A change of taste is a match setting, off by default. The remake plays only with other remakes, in lockstep:
  same simulation results tick by tick on every peer. It does not play with the original client.
- **Everything moddable,** down to core systems such as pathfinding.
- **No original data shipped.** The remake reads the player's own installation.

## 2. Platform

- **Godot 4.7.2** with .NET (the maintainer's decision 2026-10-15; until then Redot 26.2, the Godot fork, on which
  the findings of [`remake-rendering.md`](remake-rendering.md) §4 were made). Rendering, input, audio, UI and tools use
  it.
- The **simulation is a plain C# library** without Godot nodes. It runs headless: for tests, for replays and for
  the regression capture (fixed sessions whose per-tick checksums, state hashes and saves are compared before and after a change; every difference must be a named, intended change; checksum algorithm: `sim/logic-core.md` §3.6).
- **C# everywhere:** simulation, presentation, UI, tools and mods. No GDScript. One language means one build, one
  mod format (assemblies) and Harmony reach over every layer.

## 3. Mod model

Modelled on Factorio: **the base game is built like a mod.** The engine knows no content of its own, but it **knows the game**: buildings,
workers and their jobs, placement, goods and stocks, building panels are the engine's own extensible mechanisms, not
code inside core.game (maintainer, 2026-10-18: the engine must be tied tighter to the game instead of being mostly a
data store and a rendering agent). core.game is the original's content plus the original's behaviours, registered
through the same extension points a mod uses; since 2026-10-22 it is a built-in mod of the engine, always loaded and first, but still overridable by name like any mod's rules ([`remake/mods.md`](remake/mods.md) §11a.1). The work list is [`remake/mods.md`](remake/mods.md) §14.

- **Load stages** over all mods in dependency order: settings, then data (each mod's definitions, then all
  "updates", then all "final fixes"), then the frozen registry becomes the game's content, then runtime.
- **One registry.** Every type (building, good, settler job, tribe, …) is an entry. A mod may change any entry of
  any other mod during the data stages. Entries can come from C# definitions or from data files; both land in the
  same registry.
- **Manifest** per mod: name, version, dependencies (required, optional, incompatible), whether it changes the
  simulation. Multiplayer requires the same simulation mods in the same versions on every machine; missing mods
  are transferred (as assetshare does today).
- **Three levels of change**, from light to deep:
  1. change values of registry entries in a later data stage;
  2. add components (new behaviour, with its own UI and actions) to existing types;
  3. Harmony patches on any method of the engine or another mod, for what the first two cannot express.
- **The renderer is moddable, but not one of the easy parts.** It offers no data-stage entries or components of its
  own to change; assets and shaders are replaced or added through the asset lookup (§11), and anything deeper goes
  through level 3.
- **Lua** runs map scripts with the original's `logic.*` API (`sim/lua-runtime.md`). Scripts see only ordered
  iteration (no hash-order `pairs` in simulation code).

## 4. What the engine defines and what `base` defines

**Rule: the engine fixes what is a mechanism; `base` defines what the original keeps as data. Make something
generic only where it is cheap now and expensive to add later; otherwise wait until a mod needs it.**

| Thing | Engine | `base` / data |
|---|---|---|
| Building sizes | site computation over footprint shapes | the original's size bit mask (Small 7, Medium 6, Large 4, Mine 8, Ship 16, + 64 military; corrected 2026-10-16) with its two footprints (the anchor, or anchor, W, SW, SE) |
| Tribes, goods, buildings, settler jobs | registry types | all entries |
| Job behaviour, production, transport, combat | component framework, fixed tick order | the behaviour components |
| Map grid | hex grid with its six directions | — |
| Simulation tick | fixed 10 ticks per second at speed 1, single precision | — |
| Lua scripting | runtime and API mechanism | the `logic.*` functions |

Not abstracted: the grid, the tick, the number model. Lockstep rests on them, and a degree of freedom
there is a way to break it.

## 5. Types, instances and components

- **Type and instance are separate.** A `BuildingType` (size, costs, components with their parameters) exists once
  per type; a placed `Building` points to its type and carries only its own state.
- **A component exists twice:** a named use on the type (`Def.Components`, the component type's name and its
  parameters, `remake/mods.md` §14.2) and a state per instance (`ComponentState`, created by the component type). The
  state has `Tick`, `Save`, `Load` and `WriteChecksum`.
- **Interfaces describe capabilities of components** (`IStorage`, `IWorkplace`, `IInspectable`, …), so systems and
  UI ask what a thing can do without knowing its type.
- Inheritance is the exception: a mod may subclass a core type when composition cannot express what it needs.
- **Map objects are instances too.** Trees, stones, doodads and the other landscape objects each have an identity in
  the simulation and a render object of their own, so behaviour can be attached to them as to buildings
  (maintainer, 2026-10-14). The renderer batches them for drawing but addresses each one by that identity.
- **Values are never `const`.** C# copies constants into the code that uses them at compile time, which takes them
  out of reach of mods and Harmony. Values are properties or fields.

Example (the original's Bavarian brewery, `brauhaus`):

```csharp
registry.DefineBuilding("brauhaus", t =>
{
    t.Size = 6;   // the original's mask: Medium
    t.NameKey = "!BUILDING_BREWERY!";
    t.Cost(frame: new() { ["plank"] = 2 }, cost: new() { ["stoneBav"] = 2 });
    t.Add(new WorkplaceDef { Job = "good_brewerBav" });
    t.Add(new StockDef     { Limit = 6 });
    t.Add(new ProductionDef
    {
        Input  = { ["water"] = 1, ["corn"] = 1 },
        Output = { ["weissbeer"] = 2 },
        WorkTicks = 333, RestTicks = 55,
    });
});

// another mod, later data stage
registry.Building("brauhaus").Get<ProductionDef>().Output["yeast"] = 1;
```

## 6. UI and player actions

- **The UI never changes simulation state.** Every player action is a `GameCommand`: queued, sent in lockstep,
  executed on every machine at the same tick. Commands that exist in the original carry its wire id (for example
  `ToggleProduction` = `0x2000A`, a toggle like the original's), which the remake's own wire uses.
- **Panels are generic.** A component that implements `IInspectable` describes what it shows (progress, goods rows,
  buttons) and which command a button sends; Godot draws the description. A mod's new component brings its panel
  rows and actions with it.
- **Layouts are XML**, as in the original (`ui\layout\*.xml`, `sim/ui-toolkit.md`). The engine builds Godot `Control`
  nodes from them at run time, so mods need no node classes.
  - **Bindings** tie widgets to values and commands that C# exposes per component (a small view model):
    `<ProgressBar value="{Production.Progress}"/>`, `<Button text="!PAUSE_PRODUCTION!" command="ToggleProduction"/>`.
  - **Slots** in a layout (`<ComponentSections/>` in the building panel) take the section templates of the
    components, so a new component's section appears in every panel that shows it.
  - **Patch operations** in the data stage change other mods' layouts: XPath selects a node, then add, replace or
    remove (the RimWorld model).
- **UI parts are components** (maintainer, 2026-10-14): the pieces panels are made of (a goods row, a progress bar
  with its label, a production section, a list of items) are reusable parts with their own layout, and screens are
  assembled from them, so mods reuse and extend them. Editing them comfortably in the Godot editor (a preview of the
  layout files there) is a goal for the tooling.
- Godot's scene files (`.tscn`) serve the remake's own development, not moddable UI: they are not made for several
  mods changing one scene, and their scripts are node classes.
- `base` reads the original's layout XML from the player's installation, as it does
  the property scripts.

## 7. Determinism rules for simulation code

- Floating point: C# `float` (IEEE single, round to nearest), matching the original's x87 control word; no
  `System.Math` / `MathF` trigonometry or powers (own implementations; `Sqrt` is exact and allowed).
- Integers: 32-bit `uint` where the original uses 32-bit arithmetic (random generator).
- No iteration over `Dictionary<,>` or hash sets; ordered containers where the original iterates a `std::map`.
- One simulation random generator, drawn only by simulation code, in the original's order.
- A fixed system order per tick, registered by position: the engine's and the base game's systems in the one order
  their constraints give; a mod's system is slotted in beside the one system it names (right after its `After`, right
  before its `Before`), mods naming the same system in load order, the same on every peer (sadk-remake
  `SimulationCatalog.Order`; the SDK guide lists the base systems).

## 8. The `core.game` mod and the original's data

- `core.game` builds its registry entries from the player's installation (the property scripts in
  `data\game\scripts\properties`, the settings XML), so no original values are shipped.
- **Names are the keys** inside the remake; `core.game` keeps each entry's original id as data. The original's maps and
  saves store those ids, and its tables are iterated in order of the **signed** id, which changes simulation
  results (`sim/properties-data.md` §2.1). The remake keeps both.
- **How the entries are made: by running the original's property scripts.** The 22 Lua scripts are a program that
  the original runs at every start through its bindings (`bp_create`, `gp_…`, `cfg_set…`; `lua-surface.md`
  §3.3, `sim/properties-data.md`). The remake runs the same scripts with its own Lua runtime and its own
  implementation of those bindings, which fill the registry. No code is generated and nothing is compiled; ids
  and record order come out as in the original. The other mods' data stages run afterwards.
- What `core.game` contains as C# is behaviour only (components, systems, commands); it is compiled with the game (`Sadk.Simulation`).

## 9. Code loading

- The game's own code, the built-in base game included, is compiled ahead of time with the .NET tools into assemblies; an export
  ships them with the .NET runtime.
- **Mods are precompiled assemblies (DLLs)**, built against the engine assembly and loaded at start-up through
  `AssemblyLoadContext`. This needs the JIT runtime, not NativeAOT; Harmony needs it as well.
- **Source mods** [implemented 2026-10-27, [remake/mods.md](remake/mods.md) §7.5]: `.cs` files compiled with Roslyn
  (`Microsoft.CodeAnalysis.CSharp` 5.9, C# 14) when the mod loads and cached as a DLL keyed by a hash of the sources and
  references, so modders can work without a .NET setup. The compiler costs about 10.2 MB in the export.
- **Mods may define Godot node types** (maintainer, 2026-10-15; [mods.md](remake/mods.md) §7.1): Godot's source
  generators run on a mod's client code (in its project as a "tools project", or when a source mod's client part is
  compiled), so the bridges exist; the type becomes a script without a path that unloads with its last object. Moddable
  UI still comes as XML layouts and `IInspectable` descriptions the engine draws (§6).

## 10. Lua

- A pure C# Lua implementation (a NuGet package), not a native library.
- The original's scripts are Lua 5.0.2 (`sim/lua-runtime.md`). A **converter** rewrites them once, at the first
  start, for the package's Lua version; `sim/lua-runtime.md` lists the 5.0 features the shipped scripts rely on,
  which is the converter's worklist. Map scripts are converted the same way when a map is first loaded.
- Simulation scripts get ordered iteration only (§7).
- **Lua numbers must round like the original's.** The original runs its scripts with the x87 control word at
  24-bit precision (live 2026-10-14: `0xA001F`), so every Lua arithmetic result is rounded to single precision:
  `60 * 0.34` is 20.39999961853 there, 20.4 in double precision. Where a script turns such a value into an integer or
  compares it, the two land on different sides and lockstep breaks. The converter does not change this; the Lua
  package must let its number operations be rounded to `float` after each operation, at least for scripts that
  change simulation state.

## 11. Assets and the original installation

- **Converted once, at the first start**, from the player's installation into formats the engine loads directly
  (meshes, skeletons and animations from `.KEX`, textures, maps, sounds, the converted Lua). The conversion is
  slow; it runs again only when its sources change.
- **Maps bring their own assets.** A map made for the remake may bundle textures and other assets of its own, for
  example its own skydome, terrain or object textures, instead of only naming the base game's. The map format and
  the asset lookup must allow that from the start: a map's own files are searched before the base game's, and they
  travel with the map when it is shared (as map sharing does today).
- **Models are not bound to `.KEX`.** `.KEX` is the format the base game's models arrive in; models made for the
  remake (by mods or maps) may come in other formats, and the asset lookup chooses the loader by format, not by
  assuming `.KEX`.
- **Shaders may be loaded from files, GLSL included.** Mods and maps may bring their own shaders, and loading GLSL
  shader files is allowed, besides Godot's shading language.
- **Checked at every start:** the conversion records the installation's path and a list of its source files with
  size and modification time. Every start compares that list (milliseconds, no hashing). A changed file is hashed
  and converted again; a missing installation stops the game. The converted files are valid only next to the
  player's own copy of the original.

## 12. Development

- Repository `~/projects/sadk-remake`, local only for now (no remote).
- The maintainer tests on a Windows PC with Godot. The Linux box shares the home folders by Samba (`[homes]`, LAN
  only), so the PC opens the repository's project through that share directly.
- **First milestone: a model viewer.** It converts `.KEX` scenes (meshes, skeletons, animations;
  `asset-formats.md`, `sim/animation-models.md`) and shows them, so the conversion is checked by eye before
  anything else builds on it.

## 13. Open

- The file format of data-stage definitions (C# only, or also Lua or JSON as in Factorio).
- Which C# Lua package (MoonSharp or another), against the converter's needs, the ordered-iteration rule and
  single-precision number arithmetic (§10).
- The manifest format and the transfer of mods between peers.
- The engine's own asset formats after conversion.
