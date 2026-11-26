# Fallout 4 Cloth (`BSClothExtraData`)

Fallout 4 moves hair, dresses, coats, dusters and some armour with Havok cloth. The simulation
lives in a nif's `BSClothExtraData` block. This page covers the block's format, how a piece of
cloth is put together, the rules that tie its values together, and what we saw in game.

Measured on every vanilla Fallout 4 nif with authored cloth: 146 nifs, 185 pieces of cloth,
November 2026. The other 254 nifs that name the block type are FaceGen heads. The Creation Kit
generates them, and they carry no cloth on the root. PyNifly reads, edits and builds Fallout 4
cloth (phase 7 of its FO4 physics work). Starfield cloth works the same way inside a different
container: see [Starfield Cloth](../starfield/cloth.md).

---

## 1. What cloth does

**Cloth only moves bones.** The simulation moves a small set of **particles**: 113 for a long
hairstyle, 335 for the Pre-War Dress. The particles' triangles drive **cloth bones**, and the
render mesh is skinned to those bones the ordinary way. Nothing in the block refers to the
render mesh.

- **Pinned particles** (mass 0) follow the skeleton. The **free** particles are simulated.
- Each **driven bone** follows one sim triangle: in every vanilla piece (3,883 bones), the
  triangle whose centre is nearest the bone.
- **Collision capsules** ride body bones and keep particles out of the body.
- **Constraints** hold the particles in shape: links, hinges, distance limits, volumes and
  bone planes.
- The cloth takes on part of the character's own motion through **transfer motion** (section
  6). Without transfer motion, every jump hits the cloth at full force.

---

## 2. The container: an hk_2014 packfile

The block holds one complete Havok binary packfile, `hk_2014.1.0-r1`, 64-bit, little-endian,
file version 11. This is the same container as Fallout 4 collision, but the cloth file is
different in three ways:

- The file header carries 16 bytes of padding, so the section headers start at `0x50`, not
  `0x40`. The header bytes are the same in all 146 files.
- The root object is an `hkRootLevelContainer`. It lists each piece of cloth (`hclClothData`)
  and then the one `hkaSkeleton`.
- Every block ends with one extra zero byte after the packfile.

The `__types__` section is empty: the file carries no class definitions. The layouts below were
worked out from the vanilla files. PyNifly's `pyn/fo4_cloth_types.py` has all 30 classes, and
they give a name to every byte of every vanilla block. With them, PyNifly reads and writes all
146 vanilla blocks back byte for byte.

**How Havok lays out the data section** (the writer has to follow this to reproduce a block):

- Objects come depth first from the root. Each object is followed by its own data: its strings
  and arrays in field order, each 16-byte aligned. An array of structs is followed straight
  away by its elements' own data.
- The objects an object points to come after its data. Each object is written once.
- `hkArray` is a pointer, a size, and a capacity word of `size | 0x80000000`.
- Section headers: the name, zero-padded to 19 bytes, then `0xFF`.
- `__classnames__` lists `hkClass`, `hkClassMember`, `hkClassEnum` and `hkClassEnumItem`
  first, then each class in the order it first appears.

---

## 3. How a piece of cloth is put together

Each `hclClothData` is one piece. 183 of the 185 vanilla pieces have this graph:

```
hclClothData
  simClothDatas[1]      hclSimClothData: particles, triangles, constraint sets, capsules, pose
  bufferDefinitions[2]  hclScratchBufferDefinition (skin output), hclBufferDefinition "SimBuf"
  transformSetDefinitions[1]  the skeleton's bones
  operators   0 hclObjectSpaceSkinPNOperator   skeleton -> scratch buffer
              1 hclMoveParticlesOperator       pinned particles follow the skin
              2 hclSimulateOperator            the solver
              3 hclSimpleMeshBoneDeformOperator  each driven bone follows its triangle
              4 hclCopyVerticesOperator or hclGatherAllVerticesOperator  scratch -> SimBuf
  clothStateDatas  "Simulate" = 0 1 2 3, "Animate" = 0 4 3
```

- **The scratch buffer** holds the skinned particles. A copy operator fills the sim buffer when
  the two buffers have the same vertex count (104 pieces). A gather operator, with a map, fills
  it when the scratch buffer has more vertices (81 pieces). This held in every file.
- **The "Animate" state** skins and copies with no simulation, so the bones follow the skinned
  sim mesh. This is how the engine turns cloth off.
- **Two pieces are different.** The Institute lab coats skin two separate meshes into two scratch
  buffers. A gather-some operator and a partial gather-all operator merge them into the sim
  buffer. Each particle still has one skin, so a builder can write the plain graph instead.
- **Multi-piece files.** One block can hold several pieces: the western duster and Preston
  Garvey's outfit have four. Pieces can share a capsule.

### The skeleton

`hkaSkeleton` holds the bones the cloth uses: anything from 16 bones to the whole 277-bone
character skeleton. The transform set's `numTransforms` equals the bone count. All bone
indices in the block (skin subset, capsules, driven bones, trackers) are indices into this
skeleton.

- The reference pose's translation `w` holds junk in vanilla. Write 0.
- `lockTranslation` is 0 on every bone.

---

## 4. Class layouts (the ones a builder needs)

Offsets are from the start of the object. `hkReferencedObject` takes the first 16 bytes.

### hclSimClothData (384 bytes)

| Offset | Type | Field |
|---|---|---|
| 16 | vec4 | gravity, `w` = 1. Vanilla (0, 0, -686.7) in 160 pieces, -1500 in 22 |
| 32 | f32 | globalDampingPerSecond (0.8 to 1.0) |
| 36 | f32 | collisionTolerance: 13.998 in every piece |
| 40 | u32 | 0 in every piece |
| 44, 45, 46 | u8 | pinch detection on (2 pieces), landscape collision on (9), transfer motion on (178) |
| 48 | string | name |
| 56 | array of 16 bytes | particles: mass, invMass, radius, friction |
| 72 | array of u16 | fixed (pinned) particles |
| 88 | array of u16 | triangle indices |
| 104 | array of u8 | triangle flips: one bit per triangle |
| 120 | f32 | totalMass |
| 128 | i32 | capsules' transform set: 0, or -1 when there are no capsules |
| 136 | array of u32 | capsule bone indices |
| 152 | array of mat4 | capsule offsets: inverse(bone bind) * capsule transform |
| 168, 184, 216 | arrays of pointers | capsules (`hclCollidable`), constraint sets, rest poses |
| 200, 232 | arrays | empty in every piece |
| 248 | array of u32 | static collision mask per particle: bit k = collides with capsule k |
| 264 | array of u8 | pinch detection per particle |
| 280 | array of 8 bytes | pinch data per capsule: enabled u8, priority i8, radius f32 (0.01) |
| 296, 298 | u16 | first and last pinch-detecting particle |
| 300 | u32 | maxCollisionPairs |
| 304 | f32 | maxParticleRadius |
| 308 | 4 f32 | landscape values: (0.05, 0, 9, 0) in 176 pieces |
| 324, 328 | f32, u32 | set only with landscape collision (0.01 and a count) |
| 332 | u32 | 1 in every piece |
| 336 to 383 | | transfer motion (section 6) |

### Constraint sets

All have a name at 16, a `u32` 0 at 24, and their records array at 32.

| Class | Record | Other fields |
|---|---|---|
| `hclStandardLinkConstraintSet`, `hclStretchLinkConstraintSet` | 12: u16 a, b; f32 restLength, stiffness | |
| `hclBendStiffnessConstraintSet` | 32: f32 weightA..D, bendStiffness, restCurvature; u16 A..D | 48 u8 useRestPoseConfig (1) |
| `hclLocalRangeConstraintSet` | 16: u16 particle, referenceVertex; f32 maxDistance, maxNormalDistance, minNormalDistance | 48 u32 reference buffer, 52 f32 stiffness, 56 u32 shapeType, 60 u8 applyNormalComponent |
| `hclCompressibleLinkConstraintSet` | 16: u16 a, b; f32 restLength, compressionLength, stiffness | |
| `hclBendLinkConstraintSet` | 20: u16 a, b; f32 bendMinLength, stretchMaxLength, bendStiffness, stretchStiffness | |
| `hclBonePlanesConstraintSet` | 32: vec4 plane in bone space; u16 particle, bone; f32 stiffness | 48 u32 transform set |
| `hclVolumeConstraintMx` | batches of 16 (352 bytes) and singles (32), see section 5 | arrays at 32, 48, 64, 80 |

How many vanilla blocks use each set: standard 144, stretch 139, bend stiffness 123,
local range 84, volume 22, bend link 2 (DC guard), compressible 2 (lab coats),
bone planes 2 (Residents' 6Suit).

### Capsules

`hclCollidable` (144 bytes): name at 16; at 32, the rest transform as a column-major mat4,
whose rotation columns' `w` holds junk (-1) in vanilla. The velocities at 96 and 112 are 0,
`pinchDetectionRadius` at 132 is 0.01, and the shape pointer is at 136.

- `hclCapsuleShape` (96): start, end, unit direction (vec4s at 32, 48, 64); radius at 80; 1 /
  length² at 84.
- `hclTaperedCapsuleShape` (176): small and big end centres, cone apex, cone axis; then
  length, d and -tanθ, each repeated four times; then the two radii, length, d, cosθ, sinθ,
  tanθ and tan²θ. Every derived field must be recomputed when an end or a radius changes.
  Vanilla has no sphere shapes.

### Operators

All have a name at 16 and a `u32` 0 at 24.

- **`hclObjectSpaceSkinPNOperator`** (192):
  - 32: inverse bind matrices of the bones used;
  - 48: those bones' indices (the transform subset);
  - 64, 68: output buffer, transform set;
  - 72, 88, 104, 120: blend blocks with four, three, two and one bone (224, 176, 128 and 64
    bytes);
  - 136: control bytes;
  - 152, 154: first and last vertex;
  - 156: u8 0;
  - 157: u8 2 in every operator;
  - 160: the packed positions and normals (256 bytes per block).
- **`hclMoveParticlesOperator`** (64): (vertex, particle) pairs at 32 for each pinned
  particle.
- **`hclSimulateOperator`** (80):
  - 32: sim index;
  - 36: subSteps (1 to 4);
  - 40: solve iterations (1);
  - 48: constraintExecution, the set indices in run order, ending in -1;
  - 64: adaptConstraintStiffness.
- **`hclSimpleMeshBoneDeformOperator`** (80):
  - 32: input buffer (the sim buffer);
  - 40: (bone × 64, triangle × 6) pairs;
  - 56: local bone transforms;
  - 72: f32 0.
- **`hclCopyVerticesOperator`** (64): in and out buffers, vertex count, start in, start out,
  copy normals (1).
- **`hclGatherAllVerticesOperator`** (64): an i16 output-to-input map at 32, in and out
  buffers, gather normals.

### Buffers, states, trackers

- **The buffer layout** (26 bytes at 40) is the same everywhere: positions in slot 0, normals in
  slot 1. The triangle format is 1 for the sim buffer and 2 for the scratch buffer.
- **`hclClothState`** has, in order:
  - operator indices;
  - 16-byte buffer-access records: buffer, 5 usage bytes, shadow buffer;
  - one transform-set access record: per-component flags (11, 0), and two transform trackers,
    the second always empty;
  - the sim index.
- **A transform tracker** is three bit fields over the skeleton's bones: read,
  read-before-write and written.

---

## 5. Formulas and rules

Every rule below gives vanilla's stored values to float precision, on all 146 files unless
the rule says otherwise. PyNifly rebuilds every vanilla block from its model and compares
every field with vanilla's: 143 files match completely. The other 3 differ only where vanilla
is inconsistent with itself.

- **Masses:** `totalMass` = the sum of the particle masses. Every free particle in a piece has
  the same mass. `invMass` = 1 / mass, or 0 for a pinned particle.
- **`maxParticleRadius`** = the largest particle radius.
- **`maxCollisionPairs`** = the number of mask bits set for the piece's own capsules. Bit 31 is
  set on some particles and doesn't count.
- **Standard links:** rest length = distance at rest. Stiffness is stored as s / (invMassA +
  invMassB), with one s per set (1.0, or 0.95 in some pieces).
- **Stretch links:** A is a pinned particle and B a free one. Rest length = distance × slack
  (1.0, 1/0.95 or 1.111). Stiffness is stored plainly (0.75, 0.9 or 1.0).
- **Compressible links:** rest length = distance, compression length = 0.95 × rest length,
  stiffness = s / (invMassA + invMassB).
- **Bend links:** both lengths = the distance. Both stiffnesses = s / (invMassA + invMassB).
- **Bend stiffness (hinges):** A and B are the two triangles' far corners; C and D are the
  shared edge.

  ```
  N1 = (A-C) x (A-D)   N2 = (B-D) x (B-C)   N3 = (C-B) x (C-A)   N4 = (D-A) x (D-B)
  weights = |N2|/(|N1|+|N2|),  |N1|/(|N1|+|N2|),  -|N4|/(|N3|+|N4|),  -|N3|/(|N3|+|N4|)
  h = sum of weight_i * P_i      n = unit(N1/|N1| + N2/|N2|)
  restCurvature = -(h . n) / ((|N1|/|CD|) * (|N2|/|CD|))
  bendStiffness = -k / sum(weight_i^2 * invMass_i)
  ```

  Vanilla gives each hinge its own k (0.2 to 2.5). The signs of the weights and the curvature
  follow the particle order, so swapping A and B, or C and D, describes the same hinge.
- **Local range:** pinned particles get no record. The reference vertex is the particle's own
  scratch vertex. 95 of the 103 vanilla sets have finite normal limits, so the skin normals
  matter.
- **Volume:** the members are weighted 1/N. Each member's frame vector is its rest position
  minus the members' centre, with `w` = 0. The apply records are the free members, each with a
  stiffness (0.01 or 0.03; Irma's outfit varies). Records go 16 to a batch, and the rest are
  singles.
- **Capsule offsets** = inverse(bind of the capsule's bone) × the capsule's transform.
- **Bone deform:** for triangle (p0, p1, p2) with centre c,
  `F = [p0-c | p1-c | (p0-c) x (p1-c) | c]`, and the stored local transform is
  inverse(F) × the bone's bind.
- **Skin blocks:**
  - Each block covers 16 vertices. A short block repeats its last vertex.
  - Bone weights are bytes that sum to 255. One-bone blocks store none.
  - The control bytes give the kind of each block, in order: 0 four bones, 1 three, 2 two, 3 one.
- **Packed vectors:** int16 x, y, z and an exponent word; the value is
  `(int16 << 16) * float(bits = word << 16)`.
  - A position takes the smallest power-of-two scale that fits its largest component. This
    matches 22,777 of 22,789 vanilla vertices.
  - Normals use the word 12288, which gives value / 32768.
- **Skin normals:** no rule reproduces all of them. Corner-angle-weighted face normals, with
  flipped triangles turned over, come within 1° in 129 of 183 pieces. They were probably
  authored in the modelling tool.
- **Triangle flips:** "the triangle faces against its corners' normals" matches 178 of 185
  pieces. The other 7 can't be derived.
- **Pinch indices:** with pinch detection on (Hancock's outfit), the first and last flagged
  particle. With it off, vanilla leaves uninitialised junk.
- **Buffer usage:**
  - In the Simulate state, the scratch buffer is `07 07 00 00 00` when the piece has a local
    range set, else `07 06 00 00 00`; the sim buffer is `09 00 00 00 01`.
  - In the Animate state: scratch `07 07 00 00 00`, sim `07 06 00 00 01`.
- **Transform trackers:**
  - *Written* = the driven bones.
  - *Read* = the skin bones and the capsule bones. In the Simulate state, also the transfer
    bone, while transfer motion is on.
  - *Read-before-write* = read minus written (368 of 370 trackers).
- **Constraint run order:** 12 different orders in vanilla. The two most common are local
  range, standard, bend, stretch (77 pieces), and standard, bend, stretch (59). An index can
  repeat.

---

## 6. Transfer motion

`hclSimClothData` bytes 336 to 383 hold Havok's TransferMotionData, the same block Starfield
cloth has.

| Offset | Field | Vanilla |
|---|---|---|
| 336 | transform set | 0 |
| 340 | transfer bone | COM in 106 pieces, also Chest, Pelvis, Head, Rib; Root when off |
| 344 | transfer translation (u8) | on in 178 pieces |
| 348, 352 | min, max translation speed | 0, 10 |
| 356, 360 | min, max translation blend | 0.7 or 0.8 |
| 364 | transfer rotation (u8) | on in 176 pieces |
| 368, 372 | min, max rotation speed | 60, 180 |
| 376, 380 | min, max rotation blend | 0, 0.5 |

**In game:** a rebuilt dress, trench coat and hair with this block left at zero were far
livelier than vanilla. Jumping in place turned the dress and the coat inside out, where
vanilla's only rode up a little. With the block written, they matched vanilla.

---

## 7. What we saw in game

- **Rebuilt, unedited** (the Pre-War Dress, Valentine's coat, FemaleHair04, on the player and
  on NPCs): the same as vanilla.
- **Cloth made from scratch** (FemaleHair06, three flat strips down its cloth bones, the
  skeleton built from the nif's bones and the reference skeleton): it simulates without
  problems.
- **The Pre-War Dress edited** (sim mesh 1.25 × longer, up to 1.5 × wider at the hem, calf
  capsules 1.5 × radius): looser than vanilla, as expected. Another modder's tests of the same
  edit found that bigger calf capsules keep the knees from poking through, and that a widened
  skirt hangs lower than its rest shape.
- **Hair test NPCs:** copies of a prewar-prologue NPC can't be hit. The original's ACBS flag
  `0x20000000` makes no hit land on them, and clearing the flag fixes it.

---

## Sources

- Vanilla Fallout 4 meshes (unpacked): 146 nifs with cloth. The census and rule scripts are in
  PyNifly's development work, November 2026.
- A modder's notes on Fallout 4 cloth (received November 2026): the first class layouts,
  formulas and in-game findings for the Pre-War Dress. Every fact on this page was checked
  against the vanilla files. The notes said no vanilla cloth has a local range set; 84
  vanilla blocks have one.
- PyNifly: `pyn/hk2014_graph.py` (reads and writes the packfile), `fo4_cloth_types.py` (the
  layouts), `fo4_cloth.py` (reads a cloth), `fo4_cloth_build.py` (builds one):
  https://github.com/BadDogSkyrim/PyNifly
