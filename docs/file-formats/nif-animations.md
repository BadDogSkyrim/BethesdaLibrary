# NIF Animations

NIF files can contain self-contained animations that run on the scene-graph nodes within a single mesh — distinct from the HKX skeleton/animation system used for characters and creatures. NIF animations cover doors swinging, banners flapping, mill wheels turning, weapon enchantment glow, particle effects, and similar object-level motion.

For character and creature skeleton animation, see [HKX Animations](animations.md). The two systems share almost no implementation; don't confuse them.

## Controller System Overview

NIF animations are driven by a chain of blocks rooted at a `NiControllerManager`:

```
NiControllerManager  (top-level orchestrator)
  └── NiControllerSequence  (one named animation, e.g. "Open")
        └── ControlledBlock array
              ├── Target node name
              ├── Controller class (NiTransformController, etc.)
              └── NiTransformInterpolator
                    └── NiTransformData (keyframe data)
```

A NIF can contain multiple sequences (e.g. a door has "Open" and "Close" sequences). The Creation Kit and Papyrus reference sequences by name.

## Block Types

### NiControllerManager

Top-level animation coordinator. Required when a NIF needs more than one named sequence.

**Key fields:**
- **Cumulative** (bool) — whether sequences accumulate effects (rarely used; usually false)
- **Controller Sequences** (array) — references to child `NiControllerSequence` blocks
- **Object Palette** — symbol table mapping node-name strings to block references; lets sequences address targets by name without holding hard references

### NiControllerSequence

A single named animation.

**Key fields:**
- **Name** (string) — unique identifier the engine looks up (e.g. "Open", "Close", "Forward")
- **Cycle Type:**
  - `CYCLE_LOOP` — repeats indefinitely
  - `CYCLE_REVERSE` — ping-pong (forward, then back)
  - `CYCLE_CLAMP` — plays once, holds last frame
- **Frequency** — playback speed multiplier (1.0 = normal)
- **Start Time / Stop Time** — sequence duration boundaries in seconds
- **Text Keys** — embedded events (see below)
- **Controlled Blocks** (array) — what this sequence animates

### ControlledBlock

Each entry binds an interpolator to a target.

**Key fields:**
- **Interpolator** — usually `NiTransformInterpolator`, but can be alpha/float/color etc.
- **Controller Type** — class-name string (`"NiTransformController"`, `"NiAlphaController"`, …)
- **Target Node Name** — which node receives the animation (resolved via the manager's Object Palette)
- **Property Type** — string used by material/shader controllers to identify which property to drive

### NiTransformController

Animates the transform (translate / rotate / scale) of a target node. The most common controller type for object animation.

### NiTransformInterpolator

Produces interpolated transform values over time, sampling from a `NiTransformData`. Holds the default pose for the target plus a reference to the keyframe data.

### NiTransformData

The actual keyframe data: arrays of position keys, rotation keys, and scale keys, each with their own interpolation modes (linear, quadratic, TBC). Same internal structure as the older `NiKeyframeData`.

**Rotation is stored one of two ways**, selected by the `rotationType` field:

- **Quaternion keys** (`LINEAR_KEY` / `QUADRATIC_KEY`) — a single array of quaternion
  rotations. The common case.
- **`XYZ_ROTATION_KEY`** — the quaternion array is empty and rotation is instead **three
  independent Euler channels** (X, Y, Z), each its own array of scalar keys with its own
  interpolation type. In NifSkope this is `Rotations` → `XYZ Rotations` → `[0]/[1]/[2]`,
  each with its own `Interpolation`.

!!! note "XYZ channels can have different key times"
    The three Euler channels of an `XYZ_ROTATION_KEY` are genuinely independent — they
    can have *different key counts and different time signatures*. A tool must sample
    each channel on its own timeline (or resample all three onto a common one before
    combining them into a quaternion); zipping the channels by index and assuming they
    align produces wrong rotations. Vanilla files also occasionally ship **garbage times
    on a lone constant key** (e.g. a single value-0 key stamped at time ≈ `-447392`),
    which is harmless in game — a single key is a constant regardless of its time — but
    plants keyframes far outside the animation range if imported literally.

## Common Controller Types

| Block | Animates | Typical use |
|-------|----------|-------------|
| `NiTransformController` | Node transform | Doors, levers, gears, banners |
| `NiVisController` | Node visibility | Hiding/showing parts |
| `NiAlphaController` | Alpha property | Fading in/out |
| `NiFloatController` (base) | Single float | Generic animated value |
| `BSLightingShaderPropertyFloatController` | Shader float | Glow strength, refraction strength, env-map scale |
| `BSLightingShaderPropertyColorController` | Shader color | Emissive tint, glow color |
| `BSEffectShaderPropertyFloatController` | Effect-shader float | Magic effect intensity |
| `NiPSysEmitterCtlr` | Particle emitter | Particle birth rate, lifetime |
| `NiPSysModifierActiveCtlr` | Particle modifier | Toggle modifier on/off over time |

### Visibility keys (`NiBoolData`)

A `NiVisController` reads a `NiBoolInterpolator`. The interpolator holds a fixed value, or points at a `NiBoolData` of keys: a key count, a key type, then a time (float) and a value (byte) for each key.

**The key type must be constant (5, `CONST_KEY`).** Every `NiBoolData` in vanilla Fallout 4 uses it: 5,241 blocks in 812 NIFs. The engine has no reader for linear bool keys (type 1), although their bytes are laid out the same. A NIF with one crashes the game while the engine loads it (an access violation calling a null pointer, from `NiBoolInterpolator::LoadBinary`).

## Text Keys (Events)

Sequences can embed named events that fire at specific times. Useful for triggering sounds, scripts, or game logic in sync with the animation.

**Structure:**
- **Time** (float, seconds)
- **Value** (string) — event name

**Common conventions:**
- `"start"` — fires at sequence beginning
- `"end"` — fires at sequence end
- Custom strings — game-specific events (e.g., `"sound_creak"` for a door)

Papyrus and the behavior graph can hook these for synchronizing audio and scripted actions.

## Multi-Sequence NIFs (Doors, Activators)

A typical Skyrim door NIF contains:
- One `NiControllerManager` at the root
- Two or more `NiControllerSequence` blocks (`"Open"`, `"Close"`)
- Each sequence references the same target nodes (the door's pivot) but with different keyframe data

The Papyrus `Activate()` call (or behavior graph) selects a sequence by name and plays it. The engine handles transitioning between sequences — usually by halting the current one and starting the new.

Activators (ACTI), furniture (FURN), and movable statics (MSTT) can all use the same pattern.

### Fallout 4: sequences played by a behavior graph

In Fallout 4 an animated object's sequences are played by a Havok behavior graph. The NIF's `BSBehaviorGraphExtraData` names the project file (the vault gear door: `Interiors\Vault\Doors\VltGearDoor\VltGearDoor01.hkx`, in `Fallout4 - Animations.ba2`). The behavior (`Behaviors\Behavior.hkx` beside it) maps **events** to sequences, and the events are not always the sequence names: the gear door's sequences are `Stage0`–`Stage3`, and its events are `stage1`–`stage4` and `reset`.

To play one from the console:

1. Select the object: click it, or `prid <reference ID>`.
2. Send the event: `sae <event>` (SendAnimEvent), for example `sae stage2` to open the gear door.

The console prints "The event was not processed by the graph" when the graph's current state has no transition for that event. The Fallout 4 console has no `playgamebryoanimation` command (Skyrim's).

## Older Controller Flow (Pre-Manager)

Legacy NIFs use `NiKeyframeController` / `NiKeyframeData` attached directly to nodes, with no `NiControllerManager`. Found in:

- Older Skyrim assets ported from Oblivion
- Single-animation NIFs (e.g., a banner that just flaps continuously with one cycle)

NifSkope can convert legacy flow → manager flow if multiple sequences become necessary.

## Particle System Controllers

NIFs with particle effects use:

- `NiParticleSystem` — the emitter geometry / particle data
- `NiPSysEmitterCtlr` — controls emit rate over time
- `NiPSysModifier*` — modifiers (gravity, drag, color over life, size over life, etc.)
- Each modifier may have its own controller for time-varying parameters

Common in: weapon enchantment effects, magical impacts, environmental effects (smoke, sparks, embers).

## Editing in NifSkope

NifSkope is the primary tool:

- Right-click `NiControllerManager` → ControllerManager → Add Sequence
- Edit keyframes by expanding `NiTransformData` → Translations / Rotations / Scales
- Cycle through sequences with the playback controls at the bottom
- For complex edits, export to XML (Save As → XML), edit, re-import

## Common Issues

### Animation not playing
- Sequence name doesn't match what the engine expects (case-sensitive — `"Open"` ≠ `"open"`)
- ControlledBlock target node name doesn't match an actual `NiNode` in the NIF
- `NiControllerManager` not at the root, or missing entirely

### Game crashes loading a NIF with visibility animation (Fallout 4)
- A `NiBoolData` has linear keys (type 1). Write constant keys (type 5): see [Visibility keys](#visibility-keys-nibooldata).

### Animation plays once then freezes
- Cycle type is `CYCLE_CLAMP` — change to `CYCLE_LOOP` for continuous motion

### Keyframes drift past the end
- Stop Time not set correctly — keyframes beyond Stop Time are clipped silently

### Multiple sequences interfere with each other
- `Cumulative` flag enabled when sequences should be exclusive — disable it
- Sequences targeting overlapping nodes — partition the controlled blocks per sequence

## See Also

- [NIF Files](nif-files.md) — block hierarchy and scene structure
- [HKX Animations](animations.md) — character/creature skeleton animation (different system)
- [Plugin Files](plugins.md) — ACTI, FURN, MSTT records that reference animated NIFs
