# 06 - Ballistics and Armor

> Initial research: FURRO404, armor and penetration reverse-engineering. https://github.com/FURRO404
> Contributors: wt_ballistics_calc by the Warthunder-Open-Source-Foundation, 2021-10-26 (drag cross-check); War-Thunder-Datamine by gszabi99.

This file documents War Thunder ground-vehicle ballistics, penetration, and
armor. It states the exact formulas, constants, variable names, and units. It
also states where each number comes from and how sure the number is.

## Scope and sources

These formulas were reverse-engineered from the game binary `linux64/aces` and
validated against live game data.

For the raw BLK fields per shell, see
[02-file-formats.md](02-file-formats.md). For shot and hit events in replays,
see [03-replays.md](03-replays.md). For armor geometry and the x-ray model, see
[08-vehicles-and-models.md](08-vehicles-and-models.md).

Confidence tags in this file:

- **Confirmed**: validated against the binary and against live in-game numbers.
- **Partial**: the BLK field is known, but the game mechanism is not fully
  solved.
- **Not reverse-engineered**: the game uses the field, but no formula was
  recovered.

Do not treat estimated or unsolved items as exact. This file marks each one.

## 1. Shell flight (external ballistics)

### Drag model

War Thunder decays the shell speed with an exponential drag law over range.
The stat-card range columns use the BLK fields directly.

```
V(d) = V0 * exp(-k * d)
k = rho_air * Cx * PI * ballisticCaliber_m^2 / (8 * mass_kg)
rho_air = 1.225
```

Variable definitions:

- `V(d)` is the impact speed in m/s at range `d`.
- `V0` is the BLK field `speed` in m/s (muzzle speed).
- `d` is the range in meters.
- `Cx` is the BLK field `Cx` (drag coefficient).
- `mass_kg` is the BLK field `mass` in kg.
- `ballisticCaliber_m` is the BLK field `ballisticCaliber` in meters. If that
  field is absent, use `caliber`. For APFSDS, this value is the long-rod
  diameter, not the gun caliber. Example: DM53 uses `0.023`, not `0.12`.
- `rho_air` is the air density in kg/m^3. It is a hardcoded constant.

### Constants

| Symbol | Value | Unit | Source |
|---|---|---|---|
| `rho_air` | 1.225 | kg/m^3 | Standard air density; used in the drag law |

### Worked example (BR-412D)

BR-412D uses `mass=15.88`, `caliber=0.1`, `Cx=0.395`, `V0=887`.

```
k = 1.225 * 0.395 * PI * 0.1^2 / (8 * 15.88)
  = 0.0001196582293

V(10)   = 885.94 m/s
V(100)  = 876.45 m/s
V(500)  = 835.49 m/s
V(1000) = 786.97 m/s
V(1500) = 741.26 m/s
V(2000) = 698.22 m/s
```

### Drop

The reverse-engineering notes do not give a separate projectile-drop formula.
The notes cover only the speed-versus-range curve and the penetration curve.
Treat trajectory drop as **not reverse-engineered** here.

### Confidence

The drag model is **Confirmed**. The project reproduced every tested stat-card
range value with no fitting. See the range tables in section 2.

An independent tool confirms the drag term.
[wt_ballistics_calc](https://github.com/Warthunder-Open-Source-Foundation/wt_ballistics_calc)
(Rust) is a missile flight simulator. It integrates
`drag_force = 0.5 * rho * v^2 * cxk * PI * caliber^2 / 4`, which is the same drag
term as our `k = rho * Cx * PI * caliber^2 / (8 * mass)` for a coasting body.
Two naming differences: it calls the drag field `cxk` (our `Cx`) and `caliber`
(our `ballisticCaliber`), and it varies `rho` with altitude, so `1.225` is the
sea-level value. This tool covers missile flight only. It has no penetration,
armor, De Marre, or Lanz-Odermatt code, so it does not source the rest of this
file.

For missiles, the game does not use `CxK` alone. It also applies a Mach curve
that roughly halves the drag. See section 6.3.

## 2. Penetration model

War Thunder uses two kinetic penetration paths. The shell BLK selects the path.

- **Lanz-Odermatt** path: long-rod penetrators (APFSDS). The shell BLK carries
  `lanzOdermattWorkingLength`.
- **De Marre** path: full-caliber AP, APC, and APCBC. The shell BLK carries
  `demarrePenetrationK`.

A third path exists for about 85 legacy rounds (some AP, APDS, and legacy
APFSDS such as `120mm_l23`). These rounds carry an empty `kineticDamageParams`
block and define penetration only as an explicit `armorpower` table.

### 2.1 Top-level shape

The runtime dispatches on a material byte at struct offset `[rdi+0x0]`:

- `0` = steel
- `1` = depletedUranium
- `2` = tungsten

The core kinetic formula is:

```
Penetration(V) = A * exp(B / (V/1000)^2)
```

Variable definitions:

- `V` is the impact speed in m/s.
- The game converts `V` to km/s by a multiply with `0.001` before the square.
- `A` and `B` are two floats stored per shell at struct offsets `+0x28` and
  `+0x2c`. The BLK dumps these floats as `lanzOdermattCachedMults`.
- `A` is the asymptotic penetration coefficient.
- `B` is a negative per-round material constant.

The constant `0.001` sits at `.rodata` VA `0x81fa430`.

### 2.2 Lanz-Odermatt: how the game builds A and B

The parser builds `A` and `B` once per shell. The parser passes
`damageCaliber * 1000.0` as the diameter, so `D` is in mm.

For tungsten (`lanzOdermattMaterial:t="tungsten"`, material byte `2`):

```
A = 0.994 * L * sqrt(rhoP / 7850) / tanh(0.0656 * (L/D) + 0.283)
B = -24965.201171875 / rhoP
```

Variable definitions:

- `L` is `lanzOdermattWorkingLength` in mm.
- `D` is `damageCaliber * 1000` in mm.
- `rhoP` is `lanzOdermattDensity` in kg/m^3 (penetrator density).
- `7850` is the target (RHA) density in kg/m^3. It is a hardcoded constant.

### 2.3 Lanz-Odermatt constants

The project read all these constants from `.rodata`.

| Symbol | Value | Unit | Role |
|---|---|---|---|
| L-multiplier, steel/default | 1.104 | - | branch material byte 0 |
| L-multiplier, DU (byte 1) | 0.825 | - | depletedUranium branch |
| L-multiplier, tungsten (byte 2) | 0.994 | - | tungsten branch |
| tanh L/D coefficient | 0.0656 | 1/mm-ratio | shape term |
| tanh offset | 0.283 | - | shape term |
| 1/7850 (target density) | 0.00012738852 | m^3/kg | reciprocal of 7850 |
| hardness pow exponent (steel) | -0.2342 | - | steel B path only |
| final mult (steel) | -73013.0625 | - | steel B path only |
| B-numerator, DU (byte 1) | -17660.76 | - | DU B path |
| B-numerator, tungsten (byte 2) | -24965.2 | - | tungsten B path |

For the steel/default path (material byte `0`), the game builds `B` with the
Brinell hardness:

```
A = 1.104 * L * sqrt(rhoP / 7850) / tanh(0.0656 * (L/D) + 0.283)
B = (hardness^-0.2342 * -73013.0625) / rhoP
```

`hardness` is `lanzOdermattBrinellHardnessNumber`. The viewer defaults it to
`470` when the field is absent.

### 2.4 Lanz-Odermatt validation

The project validated the tungsten path against `protectionMapTestParams`
(L=510, D=26, rhoP=17500):

```
B = -24965.201171875 / 17500 = -1.426583   (dump: -1.42658, exact)
A = 0.994 * 510 * sqrt(17500/7850) / tanh(0.0656*19.615 + 0.283)
  = 0.994 * 510 * 1.4931 / tanh(1.5701)
  ~= 825.6                                  (dump: 825.423, match)
```

The project validated the full curve against live screenshots:

- DM53: `L=685`, `D=23`, `rhoP=17500`, `V0=1750` give `A=1040.08796`,
  `B=-1.42658286`, and `Pen(V0)=652.78 mm`. The screenshot 10 m value is `653`.
- DM43: `L=585`, `D=22`, `rhoP=17500`, `V0=1750` give `A=898.85465`,
  `B=-1.42658286`, and `Pen(V0)=564.14 mm`. The screenshot 10 m value is `564`.

### 2.5 De Marre path

The parser reads four BLK fields:

```
demarrePenetrationK
demarreSpeedPow
demarreMassPow
demarreCaliberPow
```

The parser precomputes a coefficient `C`:

```
C = 100 * demarrePenetrationK
      * (damageMass_or_warheadMass ^ demarreMassPow)
      * ((damageCaliber_m * 1000 * 0.01) ^ -demarreCaliberPow)
```

`damageCaliber` defaults to `caliber` if absent. The parser passes
`damageCaliber * 1000` to the parser function, then multiplies that by `0.01`
before the power. The mass input is `damageMass`, or `warheadMass`, or `mass`.

The runtime evaluates:

```
Penetration(V) = C * (V / referenceSpeed) ^ demarreSpeedPow
referenceSpeed = armorResistance = 1900.0
```

`referenceSpeed` equals the global `armorResistance` from
`config/damagemodel.blk`. That file ships:

```
maxArmorEffectiveScale = 20.0
armorBreachK           = 7.0
armorResistance        = 1900.0
```

### 2.6 De Marre validation (BR-412D)

BR-412D BLK fields:

```
mass = 15.88
caliber = 0.1
damageCaliber absent -> defaults to caliber
speed = 887
demarrePenetrationK = 1.0
demarreSpeedPow = 1.43
demarreMassPow = 0.71
demarreCaliberPow = 1.07
slopeEffectPreset = "apc"
```

```
C = 100 * 1.0 * 15.88^0.71 * (0.1 * 1000 * 0.01)^-1.07
  = 712.20309

Pen(10 m) = 712.20309 * (885.94 / 1900.0)^1.43 = 239.21 mm
```

The screenshot 10 m value is `239`.

### 2.7 Legacy armorpower path

Legacy rounds carry no kinetic block. They define penetration as a range table.

```
ArmorPower<N>m = (penetration_mm, range_m)
```

Example (L23): `410 @ 0 m`, `405 @ 500 m`, `300 @ 4500 m`. The viewer
interpolates penetration by range from this table. The armorpower value is the
flat (0 degrees) penetration. The game applies the slope effect on top.

### 2.8 Angle of impact and slope effect

The angle penetration is not a `cos^m(theta)` power law. War Thunder applies a
preset table from `gamedata/damage_model/slope_effect.blk`.

The displayed stat-card angle `theta_display` is measured from the plate normal.
`0 degrees` is a flat/normal hit. `60 degrees` is a highly sloped hit. The table
lookup uses the complement:

```
slopeKey = 90 - theta_display
```

For a single-row preset (`apds_fs_long`, used by APFSDS such as DM53 and DM43):

```
Pen_at_angle = Pen_flat / interpolateSlopeEffect(slopeKey)
```

Example preset `apds_fs_long`, row `caliberToArmor:r=1.0`:

```
slopeEffect0deg  = (0.0,  20.0)
slopeEffect10deg = (10.0, 5.30000019)
slopeEffect20deg = (20.0, 2.40000010)
slopeEffect30deg = (30.0, 1.73000002)
slopeEffect40deg = (40.0, 1.54999995)
slopeEffect50deg = (50.0, 1.305)        # the key appears twice in the row
slopeEffect50deg = (80.0, 1.01499999)   # second copy: name says 50, x value is 80
slopeEffect60deg = (60.0, 1.18499994)
slopeEffect70deg = (70.0, 1.06400001)
slopeEffect90deg = (90.0, 1.0)
```

DM53 validation at muzzle (flat `Pen_flat = 652.78`):

- Displayed `30 degrees`: key `60`, divisor `1.18499994`, result `550.87`. The
  screenshot value is `551`.
- Displayed `60 degrees`: key `30`, divisor `1.73000002`, result `377.33`. The
  screenshot value is `377`.

For full-caliber APC and APCBC presets with several `caliberToArmor` rows, the
stat-card value needs an implicit solve. `caliberToArmor` is the ratio of the
shell caliber in mm to the armor it can defeat:

```
slopeKey = 90 - theta_display
Find P_angle such that:
  P_angle = P_flat / S(slopeKey, caliber_mm / P_angle)
```

`S(angle, caliberToArmor)` is a bilinear interpolation over the preset rows and
each row's `slopeEffect*deg` points. The viewer solves `P_angle` by bisection.

BR-412D validation (10 m flat `P_flat = 239.21`, `caliber_mm = 100`):

- Displayed `30 degrees`: solve `P = 239.21 / S(60, 100/P)`, result `181.6`. The
  screenshot value is `182`.
- Displayed `60 degrees`: solve `P = 239.21 / S(30, 100/P)`, result `82.0`. The
  screenshot value is `82`.

A parser that keeps only the last copy of a repeated key loses the `(50, 1.305)`
point. Keep both points.

Live check (October 2026 build, per-part hit records, 125 mm APFSDS with the
`apds_fs_long` preset on an 80 mm `RHA_tank` hull side): the charge divided by
`nominal × quality` was 1.00, 1.09, 1.25 and 1.65 at geometric incidence angles
of 2.4, 22.7, 36.2 and 55.7 degrees. These are the preset values.

The game builds each slope row at load time. For a key x, the node position is
`cos(90° − x)` and the node value is `1/S`. The parser rejects `S < 1` and drops
a node whose position does not rise above the previous node. A lookup is linear
in `cos θ` between nodes and clamps at the end nodes. S is the reciprocal of the
interpolated value. The `caliberToArmor` rows are blended linearly on `1/S`.
Each stored point is a 12-byte triple: position, the inverse of the width to the
next node, and the value. Across 19 live points, this rule fits within 0.075 %.
Linear interpolation of S over the angle overcharges by up to about 11 % near
72 degrees. The blending of several rows is confirmed in the code but not yet
checked live.

### 2.8b Projectile type defaults

Each bullet block names a `bulletType`, and
`gamedata/damage_model/projectile_types/<bulletType>.blk` holds that type's
keys. A bullet block does not always repeat them: in the 2.61.0.12 datamine,
38 of 4,380 ground-weapon bullet blocks lack the `slopeEffectPreset`, and 29
lack the `ricochetPreset` and `stabilityThreshold`, that their projectile type
file sets (SAM rounds and some autocannon HE, for example). Read the type
file as the defaults under the bullet's own keys; without it such a round has
no slope preset. [verified data, 2.61.0.12 datamine, 2026-11]

### 2.9 Normalization

The shared projectile-type BLK carries a `normalizationPreset` field (see
`gamedata/damage_model/projectile_types/*.blk`). The reverse-engineering notes
did not recover a separate numeric normalization term. The stat-card angle
behavior is fully explained by the `slope_effect.blk` preset table above. Treat
a distinct normalization angle as folded into the slope table. For APFSDS with
the `apds_fs_long` preset, the live per-part records show no separate
normalization term: the slope value at the geometric incidence angle explains
the charge to within 0.075 %. A static read of the October 2026 build found no
normalization term for any shell: the binary does not contain the strings
`normalizationPreset` or `normalizationAngleModifier`, and the slope lookup
takes the geometric cosine unchanged. Confidence: **Confirmed** for
`apds_fs_long` (live), **Static** for full-calibre presets.

### 2.10 Ricochet probability

The shell BLK names a ricochet preset (`ricochetPreset`) and a ground ricochet
preset (`groundRicochetPreset`). The presets resolve into tables in:

- `gamedata/damage_model/ricochet.blk`
- `gamedata/damage_model/ricochet_of_ground.blk`

The row shape matches `slope_effect.blk`. The point keys are:

```
ricochetProbability<N>deg = (angle, probability)
```

The viewer reads `ricochet.blk` and interpolates the probability by the slope
key. Example: an L23 shot at AoA `81.3 degrees` uses the `apds_fs_long` table.
The table gives probability near `1.0` at slope key below `9 degrees`. The
viewer classifies that shot as a ricochet.

The native crosshair result carries a `ricochetProb` float and a `ricochet`
enum. War Thunder computes ricochet in a code path separate from the
penetration formula. Confidence: **Confirmed** for the table source and shape.

The armor class can replace the table, but only on a part that has the flag
`simpleRicochet`. On such a part, if the class has `ricochetAngle > 0`, the
ricochet chance is:

```
p = 1 − (cos θ / cos ricochetAngle) ^ ricochetCosinePower   when cos θ < cos ricochetAngle
p = 0                                                       otherwise
```

On all other parts, the shell's `ricochetPreset` rows decide (static read of
the October 2026 build, checked live). In the tank models that were examined,
no part has `simpleRicochet`, so the preset rows decide for tanks:

- Each row is a curve with nodes at x = sin(key), where the key is the angle
  from the surface. The game reads the curve linearly in x at cos θ, and
  clamps it at the ends.
- The rows are blended linearly on the `caliberToArmor` value
  `1000 × caliber / (q × T)`.
- A shell with no preset never ricochets.
- The roll is made on every plate, not only on the first one. The game skips
  the roll only when the plate starts 1 cm or less after the end of the
  previous hit record, for modules, and when the chance is 0. It draws a
  random number only when the chance is above 0.
- The ricochet roll comes before the penetration test. A shell with more
  penetration than the charge can still ricochet. Live check: a 100 mm APBC
  shell with 239 mm of penetration against a 206 mm charge at 66° on a cast
  turret side ricocheted. The `apbc` rows give p ≈ 0.77 there. The class rule
  gives 0.
- Earlier live points agree with the rows: a 125 mm APFSDS on an 80 mm hull
  side ricocheted at 80.8° (p 0.90) and did not at 61° (p 0).
- The damage-model key `ricochetProbabilityModifier` is not read by the
  October 2026 build.

On a ricochet, the per-part record has state 5. The charge on that record is
`q × T / cos θ`, with no slope table. After the ricochet the shell keeps
`ricochetSpeedMul` (a damage-model global, 0.3) of its speed. The record showed
a speed fraction of 0.300. The shell flies on and can hit other parts.

The penetration that stays after a ricochet is the damage-model curve
`ricochetPenetrationModifier` at cos θ, read in the same way as the preset
rows. The curve is 1.0 at 0° from the surface, 0.8 at 20°, 0.35 at 30°,
0.15 at 40°, 0.05 at 60°, and 0 at 90°. Live check: 239.17 → 148.24 mm at
cos 0.4053 (factor 0.6198, equal to the curve). A grazing APFSDS case
(cos 0.161) gave 0.888 against the curve value 0.906. The 2 % difference is
not explained. For a shell with a `stability` block, the kept penetration is
also multiplied by the yaw factor, because a ricochet sets a yaw rate. The game
stores the reduced penetration as an offset on the penetration-by-distance
table: an inverse lookup gives the table distance of the kept penetration, and
later arrivals read the table from that point.

### 2.11 Overmatch rule

The game has no "3 × caliber" overmatch rule. A static read of the October
2026 build found these rules in the per-part charge code:

- **Row selection:** the `caliberToArmor` row ratio is
  `damageCaliber / B`, with `B = quality × T` (for mesh-charged parts,
  `quality × chord × cos θ`). The ratio is explicit. Only the stat card solves
  for the angle penetration implicitly.
- **Scale cap:** the slope value is capped at `maxArmorEffectiveScale` (20).
- **Breach:** if `armorBreachK × B ≤ damageCaliber` (`armorBreachK` = 7), the
  game skips the slope table and uses `min(1 / cos θ, maxArmorEffectiveScale)`.
- **Gate:** the slope table is used only if `damageCaliber` is larger than the
  part's `slopeMinCaliber`. The `default_v1` value is 29, but live charges show
  that darts with a `damageCaliber` of 28 mm and sabot petals of 25 mm still
  used the table. Thus the default for normal parts is below 25. Two steep
  petal hits used plain `1 / cos`, possibly on parts with their own higher
  value.

Confidence: **Static**. No live shot has checked these rules on a full-calibre
shell yet.

### 2.12 Penetration versus distance (validation tables)

The project reproduced these stat-card tables with no fitting. Distances are
in meters. Values are in mm at `0 degrees` (flat).

| Shell | 10 m | 100 m | 500 m | 1000 m | 1500 m | 2000 m |
|---|---:|---:|---:|---:|---:|---:|
| DM53 computed | 653 | 650 | 641 | 629 | 617 | 605 |
| DM53 screenshot | 653 | 650 | 641 | 629 | 617 | 605 |
| DM43 computed | 564 | 562 | 555 | 545 | 535 | 525 |
| DM43 screenshot | 564 | 562 | 555 | 545 | 535 | 525 |
| BR-412D computed | 239 | 236 | 220 | 202 | 185 | 170 |
| BR-412D screenshot | 239 | 236 | 220 | 202 | 185 | 170 |

Full-angle live reference tables (mm), read off the player client:

**DM53** (120 mm, muzzle 1750 m/s, caliber 120 mm, mass 5 kg):

| Angle | 10 m | 100 m | 500 m | 1000 m | 1500 m | 2000 m |
|---|---|---|---|---|---|---|
| 0 | 653 | 650 | 641 | 629 | 617 | 605 |
| 30 | 551 | 549 | 541 | 531 | 521 | 511 |
| 60 | 377 | 376 | 371 | 364 | 357 | 350 |

**DM43** (120 mm, muzzle 1750 m/s, caliber 120 mm, mass 4 kg):

| Angle | 10 m | 100 m | 500 m | 1000 m | 1500 m | 2000 m |
|---|---|---|---|---|---|---|
| 0 | 564 | 562 | 555 | 545 | 535 | 525 |
| 30 | 476 | 474 | 468 | 460 | 452 | 443 |
| 60 | 326 | 325 | 321 | 315 | 309 | 304 |

**BR-412D** (100 mm APCBC, muzzle 887 m/s, caliber 100 mm, mass 15.88 kg):

| Angle | 10 m | 100 m | 500 m | 1000 m | 1500 m | 2000 m |
|---|---|---|---|---|---|---|
| 0 | 239 | 236 | 220 | 202 | 185 | 170 |
| 30 | 182 | 179 | 168 | 155 | 143 | 132 |
| 60 | 82 | 81 | 76 | 71 | 66 | 62 |

## 3. Post-penetration

### 3.1 Fuse (fuze) delay and sensitivity

The shell BLK carries fuse fields. Example M61 APCBC (`75mm_m61`):

```
fuseDelayDist = 1.2
explodeTreshold = 14.0
checkIntegrityAfterExplosion = true
```

Variable definitions:

- `fuseDelayDist` is the fuse delay distance in meters after the shell passes
  the plate.
- `explodeTreshold` is the minimum armor in mm that arms the fuse. The BLK
  spells the key `explodeTreshold`.
- `checkIntegrityAfterExplosion` is a boolean flag.

A static read of the October 2026 build gives the arming and burst rules:

- Only a perforated part arms the fuse, and only if its charge (the effective
  thickness, not the nominal) is strictly above `explodeTreshold`. Module parts
  can also arm it.
- A shell that a part stops bursts at that part's face minus the explosive
  offset, armed or not, even if the delay has not ended.
- With a delay of 0, the burst is at the arming face minus the offset.
- If the delay ends inside or in front of a later part, the burst is at that
  part's face minus the offset. This point is a guess from the code.
- The burst is never closer than 0.01 m.

Confidence: **Static**, except for the fuse delay distance (1.2 m), which a
live capture confirmed. A shell with no explosive block probably uses the
damage-model `defaultExplosionOffset` (0.05 m). This is not confirmed.

Live check (October 2026 build, 100 mm APHE into a tank turret side): the
fuse armed at the side plate, and the burst came 1.2 m later, between two
crew parts. The burst is its own event and goes to the damage code through a
listener that is different from the shell-hit listener. With
`checkIntegrityAfterExplosion`, the shell flew on after the burst. Its
penetration at the next part was 0.61 of the value before the burst. Five more
live points (hull and turret sides, a turret neck) give 0.59 to 0.62. On the
De Marre curve this is a speed of about 0.70 of the speed before the burst. The
code that lowers the speed is not found: the burst event path does not write
the shell's speed state.

### 3.2 Spall cone

The shell BLK names a secondary shatter preset (`secondaryShattersPreset`). The
preset resolves into `gamedata/damage_model/secondary_shatter_presets.blk`. The
same presets are also in `config/damagemodel.blk` under `secondaryShatters`.
The BLK also carries a `stabilityThreshold` field.

The file holds 19 presets: `default`, `ap`, `ap_rocket`, `ap_large_caliber`,
`ap_small_arms`, `ap_solid_medium_caliber`, `apds_fs_long`, `apds_fs`,
`apds_fs_25_76mm`, `apds`, `atgm_ke`, `apcr`, `heat`, `heat_fs`, `atgm`,
`heavy_heat_warhead`, `170mm_heat_warhead`, `hesh`, `efp`.

Each preset is a set of cone sections plus scale curves. A section is:

```
sectionN {
  angles = [inner_deg, outer_deg]   # cone, or a ring when inner > 0
  shatter {
    distance = <m>
    count = <n>          # or countPortion = <fraction> in mass-based presets
    penetration = [a, b] # mm
    damage = [a, b]
    size, onHitChanceMult, onHitChanceMultFire, onHitChanceMultExplFuel,
    aggregateDamage, shellShatter
  }
}
```

Example, preset `ap`:

| Section | angles | distance | count | penetration | damage |
|---|---|---|---|---|---|
| 0 | [0, 10] | 5 | 8 | [11, 8] | [20, 15] |
| 1 | [0, 25] | 3 | 20 | [7, 5] | [15, 12] |
| 2 | [0, 40] | 1.5 | 40 | [4, 3] | [8, 6] |

Example, preset `apds_fs_long` (DM53): section 0 `[0,5]`, count 10, pen
`[17,10]`; section 1 `[7.5,14.5]` (a ring), count 45, pen `[10,8]`; section 2
`[5,50]`, count 50, pen `[4,3]`.

Scale curves in a preset:

- `residualArmorPenetrationToShatterCountMult`
- `residualArmorPenetrationToShatterPenetrationMult`
- `residualArmorPenetrationToShatterDamageMult`
- `caliberToArmorToShatterCountMult`
- mass-based presets (`ap_large_caliber`, `ap_solid_medium_caliber`, `apds`,
  `apds_fs_25_76mm`, `apcr`): `armorMassToShatterCount`,
  `shellMassToShatterCount`, `residualPenetrationTo{Armor,Shell}Shatter{Penetration,Damage}Mult`.
  These presets split the fragments into `section_shellShatters*` and
  `section_armorShatters*` by `countPortion`.

**Mass-based preset counts (live-verified, 17 cones, two shells):**

- Shell total = `shellMassToShatterCount`(shell mass in kg). The shell mass
  is the bullet's `damageMass` when it has one (an APDS core), else `mass`.
  Example: a 9.07 kg solid AP shot gives 28.6 → 3 / 9 / 17 fragments with
  portions 0.1 / 0.3 / 0.6; an APDS shot with `damageMass` 2.1 kg gives
  26 → 5 / 8 / 13 with portions 0.2 / 0.3 / 0.5. The shell total is the same
  on every cone of a shot.
- Armor total = `armorMassToShatterCount`(plate mass in kg), with plate
  mass = k × (damage caliber in m)² × (plate cost in mm). k is between 24.01
  and 24.21 (π × 7.7 = 24.19 fits). The caliber is `damageCaliber` when the
  bullet has one. The cost is the angled charge, not the nominal thickness: a
  40 mm plate at 58° reaches the curve cap, the same plate at 4° does not.
- Each section count = round-half-up(total × `countPortion`), with the
  section's `shellShatter` flag choosing the shell or the armor total.
- Penetration and damage of a section scale on the shell or the armor
  residual curves, with x = arrival penetration − plate cost (mm). Below the
  first x the scale is the curve minimum (for example 0.2 for pen and 0.1 for
  damage in `ap_large_caliber`).
- An APDS shot can also make a second cone with only the shell sections. That
  cone is the core breakup below.

**Core breakup (APDS, APCR).** Sub-caliber bullets can carry
`breakingCriticalSpeed`, `breakingArmorThickness = [min, max]`,
`breakingArmorThicknessEffective`, `breakingDistance` and, in their `damage`
block, the point tables `breakingScaleByArmor` and `breakingScaleByAir`.
Example (83 mm Shot Mk.3): 1000 m/s, [10, 300] mm, effective true, 0.05 m;
by armor 10 → 1.0, 20 → 0.8, 90 → 0.5; by air 0.1 → 1.0, 0.3 → 0.7, 1.0 → 0.5.
In the shell catalog these keys appear on APCR and APDS types only.

- Break test (code-read, record builder, build `edb870f1`, 0x619f680 to
  0x619f756; live-checked on two shots): the core breaks when min < thickness
  < max (both strict) and the flight speed is over `breakingCriticalSpeed`.
  With the effective flag set, the thickness is the line-of-sight one
  (nominal / cos θ: 80 mm at cos 0.5731 read 139.58, while the charge was
  231.5). The speed is the flight speed, which the break does not lower
  (1422.5 m/s at every plate of one shot). The test runs only for a main part
  whose part-flag bit 7 is clear. A 0.5 mm add-on plate did not break the
  core (below 10 mm); 80 mm and 30 mm plates did.
- Shell-only cone: every live break threw exactly one extra cone with only
  the `section_shellShatter*` sections (4 of 4). It is its own event: a
  listener branch (0x1858ccd) sends it to the same cone dispatcher (0x1858050)
  that sends the plate's normal cone (0x1858eb5). It has the full shell count
  (Shot Mk.3: 5 / 8 / 13) and its pen and damage scales sit at the curve
  minimum. It starts 0.06 m (0.059 to 0.061 on six breaks) plus the plate's
  line-of-sight thickness past the plate's own cone. A gun barrel broke the
  core (the pen dropped) but threw no shell-only cone.
- Pen effect (fitted to six live APDS shots, each step inside the ±2.5 %
  arrival spread): at the break the pen left is multiplied by
  `breakingScaleByArmor`(line-of-sight mm). After that, every air gap the
  broken core crosses multiplies its pen by `breakingScaleByAir`(gap in m,
  from the previous part's exit to the next part's entry). Examples: 142 mm
  left after a 139.6 mm line-of-sight plate, then a 1.0 m gap → 142 × 0.5 ×
  0.5 = 35.5 (live 35.6); the next 0.12 m gap → × 0.93 (live 0.930); a 3.6 m
  gap → × 0.5; a short gap after a gun-barrel break → × 1.0.

Example `ap`: count curve `[20, 100, 0.5, 1.0]`. The 4-value curves look like a
clamped linear map `[x0, x1, y0, y1]`, with residual penetration in mm as `x`.
This reading is an inference, not confirmed in the binary.

Global shatter values in `config/damagemodel.blk`:

```
minSecondaryShatterAngleFromArmor = 15.0
shattersMinSolidArmorThicknessMult = 0.5
shatterProbeDist = 0.1
maxShatterEffectiveMult = 3.0
armorFragmentsThicknessThreshold = 3.3
armorFragmentsPierceThreshold = 90.0
secondaryShatterWithoutPenetration = [20, 5, 0, 0]
```

`secondaryShattersWithoutPenetration` holds a separate small cone for a hit
that does not penetrate (presets `default`, `ap`, `apds`).

Armor classes control the spall per plate:

- `createSecondaryShatters = false` stops a plate from making a cone. Many
  composite and high-hardness plates set it.
- `secondaryShatterArmorQuality` and `secondaryShatterEffectiveThicknessMax`
  set how a part stops fragments. A spall liner (`armour_aramide_fabric`) has
  `secondaryShatterEffectiveThicknessMax = 6.0`.

The binary strings include the debug line
`secondary shatters from %s in angles %f|%f`, and the parser checks that
`angles should be in the range from 0 to 180`.

#### Runtime behavior (confirmed live)

These rules come from live debugger captures of 57 mm APCBC (preset `ap`)
hits on a T-55A side in a test drive, build 2.59.0.54. They cover about 10
penetrations and about 260 fragments.

- **One cone for each perforated plate.** A shell that passes two plates makes
  two cones, each from its own exit point. A hit that does not penetrate (a
  stop or a ricochet) makes no secondary shatter cone in this path.
- **No cone from a part with `createSecondaryShatters: false`.** The cone
  event builder exits early for such a part at any angle. Skirts, wheels and
  some outer plates carry this flag, so a shell that perforates them makes no
  spall behind them.
- **No 15° clamp on the cone axis.** The damage model value
  `minSecondaryShatterAngleFromArmor` (15°) is parsed, but no code in the
  penetration and cone path of the October 2026 build reads it. Live darts
  that perforated at 14.7° and 13.5° from the surface made cones on the shell
  line.
- **Cone axis = shell flight direction.** It is not the plate normal. On a side
  plate hit at 38 degrees off the normal, the axis was 38 degrees off the
  normal too. The axis stays the same on the second plate of the same shot.
  At 68.4 degrees off the normal (21.6 degrees from the surface) the axis was
  still the shell line to four digits, not the normal and not a blend.
- **Each section is a full cone from `angles[0]` to `angles[1]`.** The sections
  overlap; they are not rings unless `angles[0] > 0`. The parser stores
  `cos(angles[1])` and `cos(angles[0])`.
- **Directions are uniform in solid angle.** The value
  `u = (1 - cos(theta)) / (1 - cos(outer))` averages 0.49-0.50 over 134
  fragments (0.5 is uniform solid angle). The azimuth is uniform over 360
  degrees.
- **All fragments start at the hit point.** The origin offset is 0.
- **Fragment range = section `distance`**, exactly, with no random part.
- **Scale curves are clamped linear maps** `[x0, x1, y0, y1]`, with
  `x = residual penetration` in mm. Example `ap`: a residual of 53.5 mm gives a
  penetration multiplier of 0.7676 and a damage multiplier of 0.6514. Both values
  match the curves at the same `x`.
- **Fragment count** = `count * countMult(residual) * calMult(caliber/armor)`,
  then rounded (possibly at random). The default `caliberToArmorToShatterCountMult`
  is `[0.5, 1.0, 0.5, 1.0]`. At the clamps (residual <= 20 mm, ratio <= 0.5)
  the `ap` counts were exactly `8/20/40 * 0.25 = 2/5/10`.
- **Resolved section record (0x48 bytes):** `+0x04` count (int), `+0x08`
  cos(outer), `+0x0c` cos(inner), `+0x10` distance, `+0x14` penetration low,
  `+0x18` penetration high, `+0x1c` damage first, `+0x20` damage second,
  `+0x24` `onHitChanceMultFire`, `+0x28` `size`.
- **Fragment record (0x70 bytes):** `+0x04` world origin, `+0x10` world
  direction, `+0x1c` range, `+0x20` unit-local origin, `+0x2c` unit-local
  direction, `+0x38` range. The rest is zero before the trace stage. The
  fragment carries no own penetration or damage. Those come from the section.

More confirmed rules (125 mm APFSDS, HEAT-FS, and HE-FS on a Leopard 1 side):

- **The inner angle cuts a hole.** All 311 fragments of the `apds_fs_long`
  section `[7.5, 14.5]` fell between 7.5 and 14.5 degrees. Every cone type tested
  (`[0,5]`, `[0,10]`, `[0,25]`, `[0,40]`, `[5,50]`, `[7.5,14.5]`) is uniform in solid
  angle between its inner and outer angle.
- **Count rounding:** `round(count * countMult * calMult)` in float. Example
  `10 * 1.5 * 0.9` = 13.4999 gave 13; `45 * 1.5 * 0.9` = 60.75 gave 61.
- **Sabot petals make their own spall.** An APFSDS hit at short range on a thin
  side plate made three more cones from the `apfsds_sabot` bullet (preset `ap`,
  `segmentCount 3`) at the entry point.
- **A HEAT jet makes a spall cone at each plate it perforates** (preset `heat_fs`
  from `cumulativeSecondaryShattersPreset`). Section 0 has flag byte `0x00`
  (`shellShatter`, the jet itself) and section 1 has `0x01` (armor fragments).
  The values drop on later plates as the jet weakens.
- **Some fragments are removed after the draw.** A few cones held fewer
  fragments than their count (for example 54 of 90 on an internal plate). The
  rule is not known.
- **calMult input (October 2026 build, static read checked on 55 live cones):**
  the `calMult` curve is read at `damageCaliber (mm) / cost`. The cost is the
  part's cost from section 4.6: `max(charge, armorThrough)`, or the charge for
  mesh-charged parts. It is not the bore and not the nominal thickness. For a
  HEAT jet cone, all live cones fit `calMult = 1`, but the input is not known.
- **Cone gates:** no cone is made when the residual (`arrival − cost`) is 0 or
  less, when the cost is below `armorFragmentsThicknessThreshold` (3.3 mm), or
  when the arrival penetration is above `cost × armorFragmentsPierceThreshold`
  (90).
- **Modules make cones.** A perforated engine block or fuel tank makes a cone
  unless its part or class has `createSecondaryShatters = false`. Crew and ammo
  parts have it set to false. A live T-62 engine cone matched `arrival − charge`.
- **Hit records with about 50 mm of penetration** at the same distance as the
  shell's plates are not spall fragments. They are the sabot petals.
- **Sabot petals are bullets of their own.** The bullet loader reads
  `segmentCount` (default 1), `startSeparateDist`, `separateRelSpeed`,
  `separateTime`, `separateDeviation` and `tumblingSpeed` (default 0) from the
  `sabot` block. Hit records carry an `isSabot` flag. Live, a 125 mm APFSDS shot
  made `segmentCount` (4) petal records. The petals sat at exact 90° steps
  around the dart path, all with the same tilt from it, up to about
  `atan(separateRelSpeed)`. Their arrival penetration was about 51 mm, which is
  the De Marre value of the sabot block, and the damage factor of their records
  was 1e-4. Their per-part charge follows the same rules as other bullets. No
  petals reached a target at 446 m. How the petals spread with distance is not
  decoded.

#### Warhead body fragments ("real shatters")

A shell with `damage.shatter { useRealShatters = true ... segment[] }` (HE,
HEAT) makes body fragments when the warhead bursts. The code path is
`prepare_real_shatters`, and it uses the same fragment generator. The axis is
the shell direction, and the origin is the burst point. Confirmed rules:

1. `m = explosiveMass * brisanceEquivalent` (the TNT equivalent for fragments).
2. `fill = m / mass`. The class is the first entry in
   `explosiveTypeToShattersParams` whose `fillingRatio >= fill`. There is no
   blend between classes.
3. Base range `R = explosiveMassToRadius(m)`, base penetration
   `P = explosiveMassToPenetration(m)`, damage `D = explosiveMassToDamage(m)`
   (linear interpolation over the points).
4. `N = bodyMassToShattersCount(mass - m) * shatter.countPortion`.
5. Each segment gets `round(N * segment.countPortion)` fragments in its
   `angles` band, range `R * radiusScale`, penetration `P * penetrationScale`,
   and damage `D * damageScale`. Directions are uniform in solid angle.

Checks: 125 mm 3BK18M (19 kg, 1.754 kg `ocfol`, brisance 1.47) gives
`m = 2.578`, class `he_heat`, `N = 1200` (24/60/816/240/60), `R = 23.24`,
`P = 6.824`, `D = 12.035`. 125 mm 3OF26 (23 kg, 3.402 kg `a_ix_2`, brisance 1.4)
gives `m = 4.763`, class `bombs_he_sap`, `N = 2099`, `R = 33.81`, `P = 5.881`,
`D = 9.514`. All values match the live capture.

Live checks (build `edb870f1`, T-80U-E1 rounds): 125 mm 3BK18M gives
N = 1200 (24 / 60 / 816 / 240 / 60), 3OF26 gives N = 2099
(42 / 105 / 1427 / 420 / 105), and the 9M119M1 ATGM (17.2 kg, 3.6 kg `ocfol`,
fill 0.308 → class `bombs_he_frag`) gives N = 120, R = 36.46, P = 7.573,
D = 6.573. The count uses `mass`, not `massEnd` (107 would follow from
`massEnd`). Some ATGM warheads list 11 segments over 0° to 359°. The game
keeps all of them and takes the cosine of each angle, so a band past 180° acts
as an inverted copy of its mirror band (the side bands are thrown twice). The
warhead body fragments fly in every direction from the burst point, outside
the hull included; the set is built with the cone builder's armor-section flag
off.

#### APHE burst ("synthetic shatters")

Confirmed live with 75 mm PzGr 39/42 (6.8 kg, 0.017 kg `h10`, brisance 1.4)
into a KV-2 side:

- **The fuse delay starts at the first plate.** The burst was 1.210 m past the
  entry point (`fuseDelayDist = 1.2`).
- **The kinetic trace runs first.** In the same frame, the shell body went on
  past the burst point, perforated the far side 1.86 m from entry, and made a
  second spall cone. The burst came after both cones. This fits
  `checkIntegrityAfterExplosion = true`.
- **APHE uses synthetic (statistical) shatters, not fragment rays.** The shell
  has no `damage.shatter` block; the `testProperties` segments and their
  `countPortion` are not used. The game calls
  `damage_by_synthetic_shatters_processing` with a params struct:
  `+0x04` range R, `+0x08` count N, `+0x0c` penetration P, `+0x10` damage D,
  `+0x14` damage type. R squared is also stored next to R.
- The values come from the same rules as real shatters (steps 1-4 above,
  without `countPortion`). Prediction before the test: `m = 0.0238`, class
  `aphe_hc`, `R = 1.6816`, `N = 199.08`, `P = 3.69`, `D = 5.4358`. Live values:
  `1.68158, 199.076, 3.69, 5.43579`.

Still open: how the statistical model turns N, R, P, and D into hits on parts.

#### Fragment flight through parts (confirmed live)

After the draw, the game traces each fragment ray against the collision world.
Each trace hit is a 0x130-byte record, with the distance `t` at `+0x18` and a
hit type byte at `+0x28`. Type 2 is a hit on a vehicle DM part, and its handler
is `0x6164290`. Each fragment has a 0x50-byte state:

| Offset | Field |
|---|---|
| `+0x00` | fragment index |
| `+0x04` | range |
| `+0x08` | size |
| `+0x0c` | armor used so far, in mm |
| `+0x14` | stop point as a fraction of the range (`t / range`), -1 while flying |
| `+0x18`, `+0x24` | local and world direction |
| `+0x31` | stopped flag |
| `+0x48` | number of parts hit |

- Each part adds its thickness to the armor used. A module adds its
  `armorThrough` value. Example: a crew member (`steel_tankman`,
  `armorThrough 3.5`) adds 3.5 mm; a 75 mm hull side adds about 75 mm along the
  ray.
- **A fragment stops at the part where the armor used becomes greater than its
  penetration.** Live example (`ap` preset, 75 mm APHE in a KV-2): section 0
  fragments (penetration 11 to 8) went through two crew members (7 mm) and
  stopped in the far side armor. Section 1 fragments (penetration 7 to 5)
  stopped at the second crew member, at 7.0 mm.
- **Penetration along the ray (live, 146 part crossings of 4 cones, October
  2026 build):** the resolved section holds the range at `+0x10`, the
  penetration at the exit point at `+0x14` (the second number of the preset's
  `penetration`), the penetration at the range at `+0x18` (the first number),
  and the two damages at `+0x1c` and `+0x20`. The penetration is linear in the
  distance `t` from the exit point: `pen(t) = lerp(+0x14, +0x18, t / range)`,
  clamped outside. It rises along the ray. A part's entry distance gives
  `rem = pen(t) - used`.
- **Damage by what is left (live):** the damage of the hit is `+0x1c` when
  `rem` is at or below `+0x14`, `+0x20` when `rem` is at or above `+0x18`, and
  linear between. So less penetration left means more damage. The result is
  multiplied by the part's `<type>DamageMult` for the section's damage type
  (0.0001 on plates, 1 on modules in the live cases) and, when `rem` is below
  the part's charge, by the class `restrainDamage`. A part is charged
  `max(charge, armorThrough)` into `used`; the fragment stops when that cost is
  above `rem`. A part with no hp left is skipped without a charge.
- **Fragments near the plate surface are kept.** On a shot 51.5 degrees off
  the normal, fragments 6.4 and 7.8 degrees from the plate surface stayed.
  `minSecondaryShatterAngleFromArmor` (15) probably clamps the cone axis
  instead; the 68.4 degree test (21.6 degrees from the surface) did not reach
  the clamp, so it still needs a penetration at more than 75 degrees.

#### Trace pattern (`traceStrategy`)

The parsed table has one 0x20-byte row for each pattern: `minCaliber`,
`circleCount`, `pointCount`, a pointer to the points, and their count. The
points are stored as `(sin, cos)` pairs already scaled by ring: ring `i` of
`circleCount` has radius `i / circleCount` (for example 6 points at 0.5 and 12
points at 1.0 for `circleCount 2`). At each shot, `0x6192ac0` picks the row by
caliber, copies its points, and stores `1000 * caliber` (the caliber in mm) as
the scale. Not yet confirmed: whether the outer ring sits at the full caliber
or at half the caliber.

Still open: the random draw for counts, the 15-degree
`minSecondaryShatterAngleFromArmor` clamp (not yet seen at the angles tested),
and the RNG.

### 3.3 HE filler and TNT equivalent

The shell BLK carries the filler fields. Examples:

```
75mm_m61 APCBC:  explosiveType = exp_d,             explosiveMass = 0.065
75mm_m48 HE:     explosiveType = tnt,               explosiveMass = 0.666
75mm_m64 Smoke:  explosiveType = smoke_composition, explosiveMass = 0.05
```

Variable definitions:

- `explosiveType` names the filler material (for example `tnt`, `exp_d`,
  `smoke_composition`).
- `explosiveMass` is the filler mass in kg.

The filler factors are in `gamedata/damage_model/explosive.blk`, block
`explosiveTypes` (116 types). Each type has `strengthEquivalent` and
`brisanceEquivalent`. Examples: `tnt` 1.0/1.0, `a_ix_2` 1.54/1.4, `rdx`
1.6/1.4, `comp_b` 1.31/1.27, `hmx` 1.656/1.5.

The same file holds these curves:

- `explosiveTypeToSplashParams`: TNT-equivalent mass to inner radius, outer
  radius, penetration, and damage. Example: 0.1 kg gives inner 0.275 m, outer
  0.75 m, damage 110. The block has a fifth curve,
  `explosiveMassToExplosiveRadius` (0.1 kg gives 0.175 m, 6 kg gives 0.85 m).
  Its use is not known. The penetration curve has the mass as its only input,
  so the data gives no fall-off of the splash penetration with distance. The
  binary has the profile names `splash_damage_processing` and
  `splash_damage__simulate_wave` (2.61 build). How the game decides that armor
  shields a part from the splash is not decoded.
  [verified data, 2.61.0.12 datamine, 2026-11]
- `explosiveTypeToPressureParams`, `explosiveTypeToPressureOpenParams`: the
  overpressure curves.
- `explosiveTypeToShattersParams`: shell-body fragment classes `aphe_sc`,
  `aphe_hc`, `he_frag`, `he_heat`, `bombs_he_sap`, `bombs_he_frag`. Each class
  has a `fillingRatio` and the curves `explosiveMassToRadius`,
  `explosiveMassToPenetration`, `explosiveMassToDamage`, and
  `bodyMassToShattersCount`.

The binary checks the filler-to-mass ratio against the class maximum. Its error
text is `dm::shatter: fillingRatio %.3f >= max %.3f`. The debug line for an ammo
explosion prints `shellMass`, `strengthEquivalent`, `brisanceEquivalent`, the
splash radii, splash penetration and damage, and the shatter radius, count,
penetration, and damage.

`config/damagemodel.blk` also holds:

- `penetrationByExplosiveMassModifier`: filler ratio to a penetration
  multiplier, `[[0.0065,1.0],[0.016,0.93],[0.02,0.9],[0.03,0.85],[0.04,0.75]]`.
- `shellIntegrityAfterExplosionByExplosiveMass = [75, 400, 0.35, 0.85]`.

Confidence: **Confirmed** for the data. **Partial** for the runtime use. The
code that picks the fragment class and that converts the mass to TNT
equivalent is not traced.

### 3.3b Overpressure (live-checked)

Every round whose projectile type has a `pressureDamage` block (HE, HEAT and
ATGM types; damage type `pressure`) runs an overpressure stage after its
splash and body fragments (`pressure_damage_processing`, build `edb870f1`
0x18475f0). AP, APHE and sabot rounds have no such block.

- Curves: `explosiveTypeToPressureParams` (closed) and
  `explosiveTypeToPressureOpenParams` (open) give inner radius, outer radius,
  penetration and damage against TNT mass = explosive mass ×
  `strengthEquivalent`. Live: 125 mm 3OF26 closed 4.14 / 6.82 m, 5 mm, 40;
  open 3.76 / 7.53 m, 5 mm, 40. 9M119M1 closed 4.34 / 7.16 m.
- Compartments: one per `MetaParts` entry whose `effect` block sets
  `pressure: true` (closed) or `pressureOpen: true` (open), with the
  metapart's part list (on most tanks `closed_fightning_compartment`). The
  effect's conditions are not read.
- An open compartment always applies. A closed one applies only when the
  burst's splash or fragments damaged at least one of its parts (live: the
  burst's hit set held crew parts on every kill; bursts on skirts that hit no
  compartment part killed nobody).
- Each part of an applied compartment takes the full damage up to the inner
  radius, then linearly less to 0 at the outer radius. The damage is cut when
  the pressure penetration is low against the part's thickness × armor
  quality (below `splashPenetrationToArmorThreshold`, default 0.33), then
  scaled by the part's `pressureDamageMult`. A part without
  `pressureDamageMult` takes nothing (live: 36 of 40 and 73 of 77 compartment
  parts inside the inner radius took no message); the crew group sets 1.0.
- Crew parts have 40 hp and the damage curve floors at 40, so every crew
  member inside the inner radius dies at once. No crew-knockout call fires:
  it is plain hp loss, and the hit camera shows the crew dead before any
  penetration. Live: HE on an M60A1 RISE (P) cupola and on a Centurion Mk 10
  cupola, and a tandem ATGM inside an M60A1 turret, each killed all four crew
  at 0.41 to 1.78 m.
- The hp-write damage message holds the part index at +0xee, the damage type
  at +0xf0 and the damage in hp at +0xf4. A part's 16-bit hp state goes to 0
  when damage ≥ hp, else it drops by ceil(damage / hp × 65535).

### 3.4 HEAT standoff

The armor-class struct carries per-mechanism quality arrays. The mechanism keys
include `cumulative` (HEAT), `explosiveFormedProjectile` (EFP), and
`tandemPrecharge`. The native protection result reports these mechanisms in the
`penetratedArmor` sum.

The notes do not give a HEAT standoff-versus-penetration formula. Confidence:
**Not reverse-engineered**.

Live check (October 2026 build, 120 mm HEAT-FS `120mm_dm12`, `armorPower` 480 mm,
`cumulativeDamage.distance` 10 m, 6 shots on an IT-1):

- The shell bursts about 0.2 m before the plate on a direct hit.
- The jet loses about 88 to 91 mm of penetration per metre of travel. This is
  about twice `armorPower / distance` (48 mm per metre). Only three readable
  points support the value.
- At a plate, the jet is charged `nominal × quality / cos θ`. This shell has no
  slope preset.
- On a mesh-charged part (see section 4.6), the jet is charged
  `cumulative quality × chord`, with no cos and no slope. This rule is
  confirmed in the code. One live check on a cast T-62 turret wall (chord
  309 mm) implies about 279 mm of charge, against 290 mm from the rule. The 4 %
  gap can come from the assumed loss per metre before the wall.
- A second shell confirms the loss per metre. DTP-125 (`armorPower` 480 mm,
  `cumulativeDamage.distance` 4.5 m) straight into an 80 mm T-62 side needs
  about 87 to 96 mm per metre. Thus the loss does not scale with
  `armorPower / distance`. It is near a constant of 90 mm per metre for both
  shells.

A static read of the October 2026 build explains these numbers:

- The jet is traced only after a perforated or stopped fuse record. A
  ricochet fires no jet; the shell flies on.
- The start penetration is `armorPower × (1 + d × u)`, with u a normal draw
  (sigma 0.3, clipped to ±1). That d is `cumulativePierceDispersion` (0.05) is a
  guess.
- The jet is traced for `cumulativeDamage.distance` metres.
- In the air between crossed parts, the jet loses the shell's
  `airArmorEquivalent` per metre. The default is the damage-model global
  `cumulativeAirArmor`, 100 mm per metre.
- A part that is charged from its nominal thickness (plates, skirts, modules)
  is a one-point segment for the jet: its exit equals its entry. Thus the air
  loss runs from one such part's entry to the next part's entry, and the
  part's own chord also costs air. Live check: a four-part jet chain (6 mm
  skirt, 50.8 mm side, crew module, 50.8 mm far side) replays exactly with
  this rule. A mesh-charged part keeps its chord: the air gap after it starts
  at its exit. A live jet through an engine-compartment part confirms this
  (the drop after the part equals 100 mm per metre from its exit).
- Each crossed part, plates and modules, costs `max(charge, armorThrough)`.
- If the air loss is larger than what is left, the jet ends inside the gap.

The live fit of about 90 mm per metre came from paths that also crossed
plates. With the entry-to-entry air rule, one IT-1 point that was 94 mm high
is now 16 mm low. That difference is not explained.

In the live client, the jet is traced by a driver that walks one leg at a
time (gap stage, part record, part charge, trailing air). A separate walker
function holds the same rules but did not run in live HEAT shots. Jet hits
reach the damage code through their own listener, not through the shell-hit
listener.

### 3.4b Tandem ATGM precharge (live-checked)

A rocket keeps its kinetic damage in a top-level `kineticDamage` block, not in
`damage.kinetic`. A tandem warhead sets `kineticDamage.damageType =
tandemPrecharge` and gives the rocket body an `armorpower` of 50 mm (a single
charge has about 5 mm and no damage type). Example, 127 mm ZT3A2 against the
single-charge ZT3A1: kinetic 50 vs 5 mm, `fuseDelayDist` 0.4 vs 0.05 m,
`explodeTreshold` 0.01 vs 0.1, jet `armorPower` 1000 vs 650 mm.

- The rocket body flies first as an ordinary kinetic record. Live (9M119M1):
  every hit logged a first record with 49.86 to 50.40 mm of pen (50 mm with
  the arrival spread). Its charge is nominal × armor quality / cos with the
  tandem damage type (live 41.03, 34.02, 71.08 on CHA plates of quality 0.94;
  an ERA block of quality 1.1 at cos 0.15 charged 36.2).
- Armor classes carry `tandemPrechargeArmorQuality` (most explosive ERA 0.33,
  against 2.5 to 7.5 for `cumulativeArmorQuality`; `ERA_Duplet` 2.0). A class
  without the key charged the precharge with its plain armor quality.
- When the body pierces a plate, the warhead (jet and body fragments) bursts
  `fuseDelayDist` + 0.01 m past the end of that record: 0.4104 and 0.4096 m
  on two cupola shots at cos 0.80 and 0.97. A tandem missile that pierces a
  thin cupola therefore bursts 0.41 m inside the turret.
- When the body stops on a plate, the warhead bursts at the plate face minus
  the explosive offset (0.2 m), and the jet's first cone sits at that plate's
  entry, 0.2000 m behind the burst.

### 3.5 Module, crew, and ammo damage data

Each tank BLK (`gamedata/units/tankmodels/*.blk`) gives every DM part an `hp`,
an armor class, and damage multipliers. The values come mostly from shared
templates. Examples from a modern tank:

| Group | hp | Other fields |
|---|---|---|
| crew | 40 | `steel_tankman`, `genericDamageMult 3.0` |
| ammo | 300 | `armorThrough 10`, `genericDamageMult 2.0`, `fireProtectionHp 20` |
| fuel_tanks | 400 | `armorThrough 12`, `fireParamsPreset fuel_internal` |
| power_block | 100 | `armor_tank_engine`, thickness 150 |
| cannon_breech | 150 | thickness 150 |
| tracks | 300 | `genericDamageMult 1.8` |
| hull_spall_liner | 200 | `armour_aramide_fabric`, thickness 20 |

An `hp` below the root `hp` (10000) does not mark a module. A survey of the
`DamageParts` of 1256 tank units shows these points:

- Many protective parts set their own lower `hp`: screens (100 to 400), ERA
  blocks (250 to 350), spall liners (200), firewalls in `inner_armor` (150),
  tracks (250 to 300), road wheels (250 to 300), and stowage shields (1000).
- The module parts sit in a small fixed set of groups in every unit: `crew`,
  `ammo`, `fuel_tanks`, `fuel_tanks_exterior`, `power_block` (engine and
  transmission), `cannon_breech`, `gun`, `optics`,
  `commander_panoramic_sight`, and `equipment_body_turret` (turret drives,
  radio, fire control, electronics).
- A few units file the same kinds of part under rarer groups, such as
  `crew_turret`, `engine`, `machine_gun`, or optics under `mask`. Their armor
  class still marks them: `steel_tankman`, `armor_tank_engine`, `optics_tank`,
  and `tank_barrel` appear only on crew, engines, optics, and barrels.
- `armorThrough` alone does not separate modules from plates. Plates use the
  class default of 1, but some plates set a larger value (for example
  `armorThrough 100` on the IS-1 and IS-2 1943 mantlet and turret front).
  `cannon_breech` keeps the default of 1.
- The `tracks` group sets `allowRicochet: true` (its class `tank_traks` has
  `false`) and `armorEffectiveThicknessMax 20`. These are plate-model fields.
  The group value does not make a track ricochet. In a live Protection
  Analysis replay (build md5 `edb870f1`), an APFSDS dart met a track at
  87.6° (the preset rows give a chance near 1). The game built the track
  record, ran the normal pierce path, and did not bounce. So the class value
  `false` wins over the group value `true`. Confidence: **Confirmed** for one
  live shot. In the live DM part table of that unit, every armor plate had
  flag bit `0x2` set and the two track parts had flags `0x10` without it. That
  bit may be the resolved ricochet permission; this is an inference.
  **Battle data disagrees (2026-11, game 2.61).** In recorded ground battles,
  365 of 440 track hits at incidence 75° or more carry the
  ricochet result code in `UnitHitEffects`, and none below 45°. So in battle
  tracks and wheels do ricochet at grazing angles, and a model that lets the
  part `allowRicochet: true` win over the class value matches the recorded
  track ricochets far better (17 of 20 against 6 of 20). The single Protection
  Analysis shot above may be a special case of that mode. Confidence:
  **Verified in the data** (replay result codes); the cause of the difference
  is unknown.

Confidence: **Confirmed** for the data. How the game itself decides which
parts are charged `armorThrough` is **Not reverse-engineered**.

**Internal and exterior fuel tanks.** The data marks the two kinds in three
ways that agree on every part. A survey of all tank units of the 2.61.0.12
datamine found 21,094 `fuel_tank*` parts in group `fuel_tanks` with
`fireParamsPreset fuel_internal`, and 17,188 in group `fuel_tanks_exterior`
with `fuel_exterior`. All exterior parts have `exterior` in the name, and no
internal part has it. A few internal parts have no preset (66) or
`fuel_internal_car` (16). The two groups differ in hp (for example 400 and 250
on the M1A2) and in fire values. The fire preset `fuel_exterior`
(`config/fireparams.blk`) has a fixed damage of 1, penetration 3 and radius
scales 0.4 to 0.6; `fuel_internal` has damage 0.05 and burns for 20 to 30 s.

- In every unit with exterior tank rules (1,339 units), `DamageEffects` lists
  the exterior tanks in the same `part` block as the internal tanks, so both
  kinds have the same `expl` chances.
- `config/damagemodel.blk` has two splash tables by fuel mass:
  `fuelMassToSplashParams` (for example 100 → inner 1.0 m, outer 3.0 m,
  penetration 4, damage 25) and `externalFuelMassToSplashParams` (100 →
  4.0 m, 7.0 m, 6, 100). It also has `fuelExplosionRangeK = [0.15, 0.3]`,
  `fuelExplosionHitPowerK = 0.55`, `fuelExplosionArmorPowerK = 0.015` and
  `tankFuelSelfExtinguishChance = 0`.
- The language files have the death reason `death/fuelTankExplosion` ("Fuel
  tanks exploded") and the hit camera result `hitcamera/result/fuel`.

The code that applies a fuel explosion is not decoded. That an internal tank
explosion ends the vehicle and an exterior one does not is an
**inference** from the separate tables and from game play.

`DamageEffects.part` holds the hit rules. Each rule has a damage type, a
damage threshold, and probabilities. Examples for ammo: `onHit {cumulative,
expl 0.4, fire 0.5, damage 75}` and `onKill {generic, expl 0.5, full_expl 0.1,
fire 0.4}`. A rule can also kill a linked part, for example a wheel kills the
track.

The `ammo` block sets the ammo explosion: `detonateProb`, `detonatePortion`,
`explodeHitPower`, `explodeArmorPower`, `explodeRadius`. `MetaParts` and
`compartments` spread pressure damage to the crew.

`config/damagemodel.blk` sets the global values `ammoExplosionProb`,
`ammoStowageDetonatePortion`, `fuelExplosionRangeK`, and the curve
`kineticEnergyToDamage` (32 points, from `[100, 2]` to `[5e8, 40000]`).

Confidence: **Confirmed** for the data. **Not reverse-engineered** for the
runtime use of the thresholds.

Runtime rules from a static read of the October 2026 build (the rule choice,
the spall messages, the order within a shot and the gate state are checked
live; the crew, hull and kill rules are not yet):

- **hp state:** a part's hp is a 16-bit state, 65535 at full. A hit lowers it
  by `ceil(damage / hp × 65535)`, and it stops at 0. A part with no hp takes no
  damage.
- **Spall messages:** the fragments of one section of a spall cone that hit one
  part add up into one damage message (live: 3 fragments of section 1 and 2 of
  section 2 on one part gave messages of 40.61 and 12.06, not 52.67). A section
  with `aggregateDamage false` (the `heat_fs` section 0, for example) gives one
  message per fragment. Absent, the key means true. The shell, the jet and each
  warhead fragment give one message each.
- **Order within a shot (live):** every fragment of every cone flies first; the
  damage messages of the shot (the shell's own, the spall, the warhead
  shatters) are applied after the last cone, so fragments meet the parts at
  the hp they had before the shot.
- **Rule choice:** the game sorts the rules of a part by damage value, highest
  first (stable), when the unit loads. The part's `DamageEffects` rule is the
  first rule in that order whose damage value is below the hit's damage and
  whose damage type matches, so in practice the highest damage value under the
  hit wins (live: hits of 53 to 94 took the 50 rule and hits of 28 to 46 the 20
  rule on a part with 20, 50, 200 and 400). A rule with no type is only the
  fallback. A hit of damage 0 matches nothing. A warhead fragment message
  (`shatter`) took the `explosion` rules of parts that have no `shatter`
  rule.
- **onHit:** each effect rolls on its own, at
  `p × clamp((1 − state / 65535) / partDamageEffectThreshold, 0, 1) × onHitChanceMult`.
  Fire also uses `onHitChanceMultFire` (shell, jet, spall section), and a fuel
  explosion uses `onHitChanceMultExplFuel`. The state in the gate is the state
  after this hit (the hp function passes its new state to the hit handler), so
  a first hit that takes 1 % of the hp or more rolls at the full chance. Each
  effect gets its own draw, and it triggers when the draw is below its chance.
- **onKill:** the outcomes are exclusive. Their weights are scaled to sum to 1,
  and one draw picks one outcome.
- **`fHitCritical`:** many rules set this flag. In the ammo script
  (`ammo_stowage_dm.das`), `dm_effect_on_part_hit` and `dm_effect_on_part_kill`
  give an `is_critical` output, and the script does not use it. The hit camera
  has the result `DM_HIT_RESULT_CRITICAL` ("Critical Hit"), and the HUD has the
  award `EXP_EVENT_CRITICAL_HIT`. The flag most likely sets these. It is not a
  damage effect. **Inference** for the link to the UI.
- **Crew:** a tank needs `tank_crew.minCrewMemberAliveCount` crew alive (default
  2). A member's `crew` value gives its crew count.
- **Hull:** a dead `body_dm` ends the vehicle.
- **restrainDamage:** a module's damage is multiplied by the class
  `restrainDamage` when the arrival penetration is below the part's charge.

#### Ammo stowage explosions (fatal and blowout)

Each `shells` block of a unit's `ammoStowages` carries its own `fatalFire`
and `fatalExplosion` flags (a turret bustle with blowout panels has
`fatalExplosion: false`). The stowage level holds no flags of its own on such
units, so a reader must take them from each `shells` block.

The ammo stowage damage logic is game script (daScript) in the game files, not
native code. A fatal explosion ends the vehicle. A non-fatal explosion sends a
delayed explosion-effects event with a strength from the explosive mass x the
ammo count x a random detonated portion (`ammoStowageDetonatePortion`, 0.1 to
0.3 in the damage model), and the ammo of that cluster is destroyed. The
damage model table `explosiveTypeToShattersParamsForAmmoStowage` sizes the
shatter burst of that event (penetration 7 to 50 mm). The handler of the event
is native code and is not decoded. The block's `fireParamsPreset`
(`config/fireparams.blk`) only drives the fire that follows.

What an `expl` or `full_expl` effect on an ammo part does (game script
`gamecommon/unit/ammo_stowage_dm.das`, handlers of `CmdApplyPartDamageEffect`
and `EventUnitDamage`):

1. An empty slot does nothing.
2. If the round in the slot has explosive mass, and the cluster is not a
   `charges` cluster, the round explodes. A cluster with `fatalExplosion` ends
   the vehicle. Otherwise the explosion is the delayed, vented one above.
3. If the round has no explosive but has powder, or the cluster is a `charges`
   cluster (two-piece ammo), the effect becomes an ammo fire. A cluster with
   `fatalFire` sends `EventAmmoStowageDoFatalFire`.

A `fire` effect on an ammo part takes the same fire path
(`ammo_stowage_do_fire`), in both handlers. Thus a fire roll on a slot of a
`fatalFire` cluster sends the fatal fire event too. The script tests the
slot first (`is_ammo_slot_affected_by_dm_effect`): an empty slot takes no
effect, `expl` needs a round with explosive mass in a cluster that is not
`charges`, and fire needs a round with `powderPortion > 0` and a mass above 0.
`EventAmmoStowageDoFatalFire` and `EventAmmoStowageDoFatalExplosion` are
`cpp_event`s: their handlers are native code and are not decoded. The script
runs the ammo burn and the cook-off roll only while the unit is not alive,
and the language files have the death reasons `death/ammoExplosion`
("Ammunition load exploded") and `death/ammoFire` ("Ammunition load burnt
down"). Thus both fatal events most likely end the vehicle, after a delay
that is not known. **Confirmed** from the script (2.61.0.12 datamine) for the
paths. **Inference** for the end of the vehicle.

The `ammo` block's `detonateProb` is not a roll on the hit. It is used in one
place only: while the ammo of a dead vehicle burns, each frame has a chance of
`detonateProb × dt` to turn the fire into an explosion (cook-off).
Confidence: **Confirmed** from the script.

The script sets each slot's capacity but not the round type. The type comes
from the loadout. With no saved loadout the slots most likely hold the gun's
top-level bullet (the stock round); this is an inference, not checked.

In the game, a blowout kills the vehicle when the part that separates the
ammo from the crew compartment is destroyed. No unit key names that part; the
burst must reach the crew through the geometry.

#### How a spawn fills the racks

Game script `gamecommon/unit/ammo_stowage_loading.das` and
`ammo_stowage_setup.das`. **Confirmed** (script read) unless marked.

1. Each `shells` or `charges` block of a stowage is a cluster. Each
   `ammo_*_dm` block in it is one slot with its own `count`.
2. The stage of a cluster: `ammoLoadedInGun`, then `firstStage` or
   `autoLoad` (first stage), then the other clusters (second stage), then
   `noReload`. A spawn fills only first stage and second stage.
3. The clusters are sorted by stage, then `firstStage` before `autoLoad`,
   then by `index` when every cluster has one. Else the cluster listed last
   in the stowage comes first.
4. `reverseFill` defaults to true. Then the slots of a cluster fill from the
   last listed slot. A stowage value is the default for its clusters.
5. With `removeLoadedAmmo`, one round goes in the breech and N - 1 go in the
   racks. The hangar does not do this, so the hangar x-ray shows all N.
6. Shells and charges fill independently, each with the same count: first
   stage first, then second stage, cluster by cluster, slot by slot.

The running client stores the slots in the reverse of the unit file's order,
so in its slot list this fill runs from the lowest index up. The client's rack
group and round-count components are in
[08 §3.7](08-vehicles-and-models.md#37-client-runtime-state-of-a-vehicle).
**Confirmed** (live client, T-80BVM, 2026-11).

Thus no limit such as "16 in the turret" is common to all tanks. Each unit
sets its own split. Examples: the Leopard 2A6 holds 1 in the breech plus 15
in the bustle (first stage) before the hull. The Challenger 2 holds 1 + 4
first-stage rounds, then 36 more in the turret, before shells go in the hull.
Its second-stage charges are all in the hull.

A battle hit file of a Challenger 2 with 20 rounds left in the racks
matched a fresh spawn fill of 21 rounds (1 in the breech) on all 100 slots.
Files from an M1A1 HC and a T-80U did not fully match a spawn fill. Firing,
the refill from second stage to first stage, and the carousel turn move the
rounds. The refill logic (`ammo_stowage.das`) also balances shell types, so
the layout in battle depends on the loadout and its history. **Inference.**

An empty slot turns its part off: `ammo_slot_set_dm_enabled` in
`gamecommon/unit/ammo_stowage_common.das` calls `dm_set_part_enabled` with
false. A shot does not meet a disabled part. **Confirmed** (script read).

### 3.6 Saved hit files (`ReplayHits`)

The client saves a hit as a text BLK in the `ReplayHits` folder of the game
directory. The hit camera and Protection Analysis both write this format. The
Protection Analysis UI loads a file again with `repeat_shot_from_file` (see
`scripts/dmviewer/protectionanalysis.nut`). The UI shows the save button only
with the `HitsAnalysis` feature on a PC.

Fields:

```
version:i, time:r, damageRole:t ("victim" or "offender")
offender:t, victim:t                 # player names
object:t                             # victim unit
offenderObject:t, spawnerObject:t
weapon:t                             # weapon BLK path
ammo:t, ammoType:t                   # shell name and projectile type
bulletSetNo:i, ammoNo:i, isBelt:b, supportGun:b
lPos:p3, lDir:p3                     # start point and direction, unit-local
pos:p3, dir:p3                       # world values
speed:r or startVel:p2               # impact speed, or muzzle speed and angle
startAltitude:r
travelDistance:r, distance:r, shotDistance:r
piercingShift:r, justExplosion:b, testProperties:b
seed:i                               # random seed for the hit
isSabot:b, isSecond:b
turretPos { pos:p2 ... }             # turret and gun angles
parts {
  size:i                             # part count of the victim
  part:ip3 = index, 65535, state     # parts that are not at full health
  disabled:i = index                 # parts that are dead or removed
}
```

A file from a battle hit has `version 8` and the `turretPos` and `parts`
blocks. A file saved in Protection Analysis has `version 0` and no part state.

The `state` value is a multiple of 4096 in the files seen (0 to 61440). It
looks like a part health value in 1/16 steps. This is an inference.

Battle files also come as `version 10`. Version 10 files can hold lines
where the 2nd and 3rd values are the same value and are not multiples of 4096
(for example `65534, 65534` or `63150, 63150`). These lines were seen only on
armor plates. Their meaning is not known. A possible reading is a finer
health value (63150 / 65535 = 0.964). This is an inference.

The part index is the local part id (see `03-replays.md`): the leaf blocks of
`DamageParts` in file order, kept only when the `<model>_dm_skeleton` has that
node. With this list, every `disabled` index in three version 10 files (a
Challenger 2, an M1A1 HC, and a T-80U) named an `ammo_*_dm` part, and the
damaged parts named plates, crew, tracks, and wheels. `size` was larger than
the list (269 against 254, 216 against 170, 332 against 309). No index at or
above the list length was seen.

`disabled` holds the ammo parts that are empty. Thus the file holds the
ammo state of the target: ammo parts in `ammoStowages` minus disabled ones.
On a two-piece gun, shell parts and charge parts are disabled in pairs.
The racks that are not `firstStage` empty first. In each rack, the parts
empty from the end of the rack's list. On a carousel (`autoLoad`), the first
slots in the list are empty. Confidence: **Confirmed** for disabled = ammo
parts in these three files; **Inference** for the emptying order.

The rules that fill the racks at spawn are in section 3.5, "How a spawn fills
the racks".

`turretPos` holds one `pos:p2 = yaw, pitch` line for each turret or gun
mount of the target, in degrees, with the main turret first. The yaw is
relative to the hull. A positive yaw turns the turret toward the native
-z side of the unit frame (the frame of `lPos`/`lDir`). In three battle
files, the target's turret faced the shooter. The turret yaw and the
bearing of the shot origin agreed to within 2.5 degrees, with the same
sign (61.5 against 61.8, 4.6 against 3.5, 18.3 against 16.0). The gun pitch
is positive up (inference: the values seen were small and negative, a gun
held level). Confidence: **Confirmed** for the yaw sign in these three files.

Protection Analysis loads a hit file with these rules
(`scripts/dmviewer/protectionanalysis.nut`, `protectionanalysisoptionshandler.nut`):

- The file is valid when it has `ammo` and `distance`, and both `object` and
  `offenderObject` name known units.
- `object` is the target. `offenderObject` is the shooter: the options panel
  builds its shell list from the shooter's own ammo and selects `ammo` in it.
  A file whose `offenderObject` does not carry `ammo` loads the target, but
  "Replay shot" does nothing. A file the game writes after a cross-vehicle shot
  names the shooter unit and the shooter's own gun BLK in `weapon`.
- `lPos` is not the hit point. It is a point on the shot line outside the
  target, before the first part (in the files seen it lies just outside the
  collision bounds; it is not exactly the bounding box plus a fixed margin).
- `lPos` / `lDir` are in the target's native frame. A model exported to OBJ
  through the DAE `getOBJ()` path has z negated relative to it. A start point
  anywhere on the line outside the target replays the same line.

Confidence: **Confirmed** (script read, and live replays of hand-made files).

The `seed` field means the post-penetration result is a seeded random draw.
A file is a test case: the same shot, seed, and part state must give the same
result in the game.

### 3.7 Binary anchors (build 2.59.0.54)

The binary is non-PIE at base `0x400000`, so code loads string addresses as
32-bit immediates. These code addresses load the shatter strings. They change
with each patch.

| String | Code reference |
|---|---|
| `secondary shatters: angles should be in the range from 0 to 180` | `0x61e0353` |
| `caliberToArmorToShatterCountMult` | `0x61e0863`, `0x61e08bf` |
| `residualArmorPenetrationToShatterCountMult` | `0x61e08cc`, `0x61e2731`, `0x61e2819` |
| `armorMassToShatterCount` | `0x61e0961` |
| `shellMassToShatterCount` | `0x61e099c` |
| `secondaryShattersPreset` | `0x61e0b92`, `0x61e0bdc` |
| `minSecondaryShatterAngleFromArmor` | `0x6169b71` |
| `createSecondaryShatters` | `0x18698f5`, `0x61a89ed`, `0x61a89fd` |
| `fuseDelayDist` | `0x224ca14`, `0x224ca2c`, `0x61f70c9` |
| `explodeTreshold` | `0x224ca76`, `0x224ca8e`, `0x61f70e0` |
| `------SHATTER HIT------` | `0x2a7cb9a` |

Runtime functions (same build):

| Address | Role |
|---|---|
| `0x61e02b0` | section parser (stores cos of the angles) |
| `0x61e0840` | preset curve parser (residual mode or mass mode) |
| `0x6169b60` | global shatter config parser (stores `1 - cos(minSecondaryShatterAngleFromArmor)`) |
| `0x6166360` | `shatter__prepare_shatters`: makes the fragment rays from the resolved sections; axis at `ctx+0x130`, sections at `ctx+0x158`, count at `ctx+0x168` |
| `0x18580f0` | caller of `0x6166360` |
| `0x6169450` | `shatter__spawn_processing` (not called for AP spall in a test drive) |
| `0x619aeb0` | `prepare_real_shatters` (warhead body fragments); calls `0x6166360` from `0x619b0ea` |
| `0x185d330` | `do_splash_and_synthetic_shatters_damage` (burst entry) |
| `0x61ace90` | `damage_by_synthetic_shatters_processing` (APHE statistical shatters) |
| `0x615aac0` | `traceStrategy` parser |
| `0x620e3e0` | trace ring builder: ring `i` of `circleCount` gets `pointCount * i` points at equal angles |
| `0x6192ac0` | per-shot trace shape: picks the pattern by caliber, copies its points |
| `0x00b498a0` | traces the fragment rays against the collision world |
| `0x184c600` | applies fragment hits by type (0 and 1: other, 2: DM part, 3: rendinst, 4 and 5: destructibles) |
| `0x6164290` | fragment vs vehicle DM part |

Kinetic record path (build md5 `7c36bf13`, 2026-10-12). Each address is an
instruction start, and the first two fired in a live shot:

| Address | Role |
|---|---|
| `0x619e310` | per-part hit record builder entry, `rdi` = target unit. It allocates a 0x220-byte record (vtable `0x9766248`). |
| `0x619f87b` | the game's own `pen - cost` (`subss xmm0, xmm1`): `xmm0` = penetration on arrival (record `+0x184`), `xmm1` = cost. It runs only for a pierced plate. |
| `0x1858d60` | hit listener (`rsi` = finished record), vtable slot `0x91f2db8` |
| `0x132f500` | das `get_part_name`: name id = i16 at `[[X+0x20] + idx*2]`, then a lookup in the global name pool at `[0xb036540]`. The DM object at `[unit+0x100]` works as `X` for a tank. |

Record fields used: armor struct at `+0x1c4` (flag; quality `+0x1c8`; nominal
`+0x1cc`; charge `+0x1d8`; armorThrough `+0x1dc`), cos of the angle at `+0x1a0`.
The cost is the charge when the flag is set, else max(charge, armorThrough).
DM object: hp array at `+0x30` (count `+0x38`), part records at `+0x48`
(stride 0x118, count `+0x50`), armor class pointer at part `+0x48`.

The penetration on arrival at a plate is not always the residual of the plate
before. In one live APFSDS shot through a five-layer hull front, the values
moved by -1.6 to +9.0 mm between plates.


## 4. Armor interaction

### 4.1 Line-of-sight thickness

The standard line-of-sight rule is:

```
LOS = plate / cos(angle)
```

Variable definitions:

- `plate` is the nominal plate thickness in mm.
- `angle` is the impact angle off the plate normal in degrees.
- `LOS` is the line-of-sight thickness in mm.

The project confirmed this rule against a live point:
`225 mm * secant(53.85 degrees) ~= 381 mm`. The obliquity genuinely lengthens
the path through a flat plate.

The viewer measures the real chord through the collision mesh instead of a
`plate / cos(angle)` scalar. War Thunder itself uses a native per-hit 3D
measurement, not a BLK scalar. See section 4.5 and
[08-vehicles-and-models.md](08-vehicles-and-models.md).

### 4.2 Effective thickness

Each DM part may declare `armorThickness` and `armorEffectiveThicknessMax`. The
`armorEffectiveThicknessMax` field is a real native cap, not a display hint. The
viewer clamps a measured LOS to this cap when the part declares one. Example:
`track_r_dm` declares `armorThickness=20` and `armorEffectiveThicknessMax=20`,
but its collision hitbox spans the whole track loop.

### 4.3 Armor class and material modifiers

The armor classes live in `gamedata/damage_model/armor_classes.blk` (347
classes). The armor-class struct fields are:

| Offset | Field | Meaning |
|---|---|---|
| +0x04 | armorThickness | base thickness |
| +0x0c | armorEffectiveThicknessMax | effective-thickness cap |
| +0x10 | armorThrough | through-armor knob |
| +0x14 | armorQuality | scalar quality |
| +0x18 | {mech}ArmorQuality[] | per-mechanism quality (generic, cumulative, EFP, tandem) |
| +0x38 | {mech}EffectiveThicknessMax[] | per-mechanism cap |
| +0x58 | {mech}ThicknessEquivalentMax[] | per-mechanism equivalent |

Every effectiveness field is a scalar. No field in the BLK is angle-dependent.
The game combines the scalar quality with the incidence angle at runtime.

The armor classes are simulation categories, not always plain metallurgy
labels. Examples: `RHA_tank` (rolled), `CHA_tank` (cast), `RHA_tank_modern`,
`RHAHH_tank` (high hardness), `tank_structural_steel`. The class exposes an
optional `physMaterial` string.

The `armorQuality` scalar is the cast-versus-rolled style modifier. The
reverse-engineering notes do not publish the exact per-class quality numbers in
this file. Read them from `armor_classes.blk`. Confidence: **Partial** for the
runtime combine, **Confirmed** for the struct layout.

The runtime quality is a product:

```
q = mechQuality * armorQuality
```

- `mechQuality` is the part's `{mech}ArmorQuality`, else the class's, else 1.
- `armorQuality` is the part's scalar, else the class's, else 1.
- A part key replaces the same class key. It does not replace the other factor.

Live check (build `7c36bf13`, 125 mm APFSDS into a T-80UE1, 29 parts): the
hull front steel layers set `genericArmorQuality = 1.2` on class
`RHAHH_tank_modern` (`armorQuality = 1.1`) and charged at q = 1.32. A rule that
takes the first key it finds gives 1.2 and is wrong. Confidence: **Confirmed**.

An APFSDS bullet with no `damageType` uses the `generic` qualities, not
`genericLongRod`. In the same check, `ERA_K_V` plates with
`genericArmorQuality = 1.7` and `genericLongRodArmorQuality = 0.5` charged at
q = 1.7. Confidence: **Confirmed** for this shell.

### 4.4 Composite and NERA directionality

Composite and NERA armor effectiveness is directional. The effectiveness is
low for a plunging or near-normal hit on the NERA sandwich. The effectiveness
is high for an oblique or frontal hit. A single scalar quality factor cannot
represent this behavior.

Composite and NERA parts are usually mesh-charged, but `armorThrough` is not
the test. The test is the `SOLID` flag of the collision node (section 4.6).
Many composite parts carry `armorThrough < 0.1`, and not only the class
`leopard_2a5_turret_nera`: the M1A1 HC lower
front composite (360 mm nominal, quality 0.377) and two Leopard 2A5 turret
composite blocks (440 mm at quality 0.75 and 520 mm at quality 0.55) also carry
`armorThrough = 0.01`. The per-part charge rule for these parts is in
section 4.6. Do not use a flat `sqrt(genericArmorQuality)` factor for composite
classes.

### 4.5 Structural and volumetric checks (native)

War Thunder does not decide penetration from a BLK scalar. The game runs a
native per-hit 3D measurement against the collision mesh. The crosshair result
is a native struct that War Thunder serializes to the UI each frame. The struct
fields include:

```
isHovered, ricochetProb, penetratedArmor, realPenetration,
armorHit, headingAngle, needAngle, sightX0/Y0/X1/Y1
```

The UI value "Equivalent protection against the specified ammo" is
`params[src][id].generic` plus the sibling mechanism sums. The Squirrel combiner
is:

```
penetratedArmor = max over src of (
    generic + genericLongRod + explosiveFormedProjectile + cumulative,
    explosion,
    shatter )
```

`src` is `["lower","upper"]` for a penetrating result, or `["max"]` for a
blocked result. For simple kinetic AP, APFSDS, and APCBC rounds, `generic`
dominates and the other mechanisms are `0`.

Live confirmations (read off the game client):

| Value | UI result | Confirmed native field |
|---|---|---|
| 381 mm | possible | r8+0x214, exact |
| 469 mm | possible | r8+0x214, exact |
| 174 mm | possible | r8+0x214, ~3.5% off (cursor jitter) |
| 738 mm | not possible | generic = 737.765320 |

The viewer computes its own from-scratch value (collision-mesh LOS plus the
Lanz-Odermatt and De Marre formulas plus the slope tables). The viewer targets
these native numbers as calibration points.

### 4.6 Per-part charge and penetration carry (confirmed live)

Source: per-part hit records read live from the October 2026 Linux client. The
records were cross-checked against the spall-cone residuals, which match
`penetration on arrival − charge` exactly. Shell: 125 mm APFSDS with the
`apds_fs_long` preset. Targets: T-62, M1A1 HC, Leopard 2A5.

Let `T` be the nominal `armorThickness`, `q` the armor quality, `θ` the
geometric incidence angle between the shell path and the entry face normal,
`S(θ)` the slope value of the shell's preset, and `chord` the path length
through the collision mesh.

- **Plain parts:** `charge = q × T × S(θ)`. The game does not use the mesh
  thickness for these parts. Add-on skirts and screens of class
  `hull_side_special_armor` follow this rule from their nominal value, even
  where the mesh is thinner than the nominal. Examples: an M1A1 HC heavy skirt
  (65 mm, q 0.4) took 35.3 mm, and a Leopard 2A5 turret screen (80 mm, q 0.9)
  took 86.3 mm.
- **Mesh-charged parts:** `charge = q × chord × cos θ × S(θ)`. The
  `chord × cos θ` term is the mesh thickness along the face normal. Errors were
  below 0.15 % on all composite records.
- **Which parts are mesh-charged:** a part is mesh-charged when its collision
  node has the `CollisionNode::SOLID` behaviour flag (0x4) and neither the part
  nor its armor class sets `ignoreSolidDimension`. The flag is set in the
  model's collision resource, so two parts with the same class and the same
  closed mesh can take different paths. Composites, `variableThickness` parts,
  engine parts and cast turret parts are usually SOLID nodes, but the class
  and these keys are not the test.
  - Code (build `7c36bf13`): the trace-to-hits function `0x61880f0` reads the
    node's flags (`[collres+0xb0] + node*8 + 6`, bit 0x4). For a SOLID node it
    looks for the exit face of the same node and stores the chord. If it finds
    no exit face, it drops the hit. The armor struct filler `0x620fca0` takes
    the chord when that entry flag is set and class byte `+1`
    (`ignoreSolidDimension`) is 0. The class loader also reads
    `minSolidArmorThickness` into class `+8`, which is a floor in the chord
    evaluator.
  - In the collision resource file (`0xACE50003` format), the flags are the u16
    at `+6` of each 8-byte node meta entry. The same value is at `+8` of the
    48-byte node record.
  - Live check, T-80UE1 with a 125 mm APFSDS: 20 of 20 parts follow the flag.
    The hull front layers (flags 0x7) took the chord. `body_back_dm` and
    `superstructure_back_dm` (same class, flags 0x3) took the nominal path.
  - Confidence: **Confirmed**.
- **Parts with no armor:** a part whose base charge is 0 for the carrier (for
  example `genericArmorQuality = 0` on an x-ray cover part) made no hit record
  live, so it costs nothing. It does not cost its `armorThrough`. Confidence:
  **Partial** (one live part).
- **Thin crew, equipment and ammo parts:** `charge = q × T`, with no slope.
- **Caps:** the per-mechanism `{mech}EffectiveThicknessMax` of the class applies
  after the slope (for example 15 mm for wheels, 20 mm for tracks, 1.1 mm for
  crew), together with the part's `armorEffectiveThicknessMax`.
- **Cost:** the shell's penetration drops by the charge on mesh-charged parts,
  and by `max(charge, armorThrough)` on all other parts. Thus thin modules with
  `armorThrough = 10` cost 10 mm each, although their charge is below 1 mm.
- **Carry:** the game does not pass the residual on unchanged. It converts the
  residual to a speed state and computes the penetration again at the next
  part, with a random factor. The measured spread of
  `arrival / previous residual − 1` was −3.9 % to +2.3 % (mean −0.6 %, standard
  deviation 1.4 %, 32 pairs). This fits a uniform spread of about ±2.5 %, for
  example from a `pierceDispersion` of 0.05. The first penetration value also
  gets this spread. In the code, the speed curve carries the penetration as a
  speed: after a pierce the residual is turned into a speed with the inverse
  curve, and the next part reads the curve forward again. Thus the carry equals
  the residual, apart from the stability factor and the spread.
- **Stability (yaw):** shells with a `stability.penetrationReduction` table
  multiply each arrival penetration by the table value at their yaw. The
  example table is 0° → 1, 2° → 0.95, 10° → 0.5, 21° → 0.3. The yaw is zero
  until the first pierce. A pierce sets a yaw rate from
  `|acos(B / C) − θ|`, where B is the base and C the charge (B/C clamped to
  ±1). The rate maps 1° to 10° onto 0 to 1° per metre. The yaw then grows with
  the path length since that part. A ricochet sets the rate to
  0.25 × the incidence angle (in radians per metre). The fractions compound,
  because each residual already holds the earlier ones. A decode of the code
  replays all 59 logged values exactly. In one live case, the factor fell by
  about 1.2 % per metre after a 61° pierce, and it was 0.30 at the part after
  a ricochet.

**Hit records come from a ray pattern, not from one ray** (static read of the
October 2026 build, checked on live records):

- A kinetic shell traces a centre ray plus rings whose radius scales with the
  calibre (`0.0005 × calibre in mm` metres; 19 rays at 85 mm and more). That
  the scale is the calibre in mm is a guess.
- The crossings are sorted by entry distance. Crossings chain into one group
  while each step is at most `0.0006 × calibre × clamp(tan θ, 0.1, 10)`.
- Crossings of the same part merge into one entry. Its weight is the share of
  the rays that hit that part, capped at 1. Live weights of 4/19 and 1/5 match
  this rule.
- A cluster that owns all of the rays, or none of them, leaves the group. Thus
  a fender over the whole shot gives a record of its own.
- An entry counts only if its weight is at least `usedArmorOverlap` (0.1) and
  its charge is above 0. If the strongest entry weighs more than
  `maxArmorOverlap` (0.8), the record copies it. Otherwise, if an entry weighs
  at least `minArmorOverlap` (0.3), the record takes the weighted mean (the
  maximum for `armorThrough` and the caps). Otherwise it copies the heaviest
  entry.
- The record's incidence cosine is the largest `|cos θ|` over its rays. On a
  thin wedge-shaped screen, one ray of the pattern can strike the narrow rim
  face, so the record takes the rim's lower angle. This explained a Leopard 2A5
  screen record exactly (86.3 mm).
- The HEAT jet makes one record per crossed segment, with no grouping.

The static read of this build found the armor class fields at `+0x04`
(`armorThickness`), `+0x18` (`armorThrough`) and `+0x1c` (`armorQuality`). These
offsets differ from the table in section 4.3, which comes from an older build.
Confidence: **Static** for these offsets.

**Disabled parts are not armor-tested** (October 2026 build, checked live).
Each vehicle instance has a list of disabled damage parts, which the game
sends as part of its state (`parts` entries of `part` and `disabled`). The
shell's armor test skips a disabled part: it makes no record and no charge.
This is runtime state, not static unit data. On one test-drive tank, four
30 mm outer parts in front of the lower front plate and one ammo rack were
disabled. On another tank only one ammo rack was disabled.

The four tank parts are the parts of an unfitted dozer blade. The unit file
lists them under the modification: `modifications.<mod>.disableModEffects.
hideNodes` names the nodes that are hidden while the modification is not
fitted, and `modifications.<mod>.effects.hideNodes` names the nodes that are
hidden while it is fitted. A hidden node's `<node>_dm` part is not
armor-tested. Many modifications use these keys, for example dozer blades,
camouflage nets, track extensions and add-on armor kits. That the disabled
ammo rack was an empty rack is a guess.

## 5. Source and confidence summary

| Item | Source | Confidence |
|---|---|---|
| Drag law `V(d)=V0*exp(-k*d)` | binary + stat-card reproduction | Confirmed |
| `rho_air = 1.225` | drag law | Confirmed |
| Core kinetic `A*exp(B/(V/1000)^2)` | binary trace `0x5926378` | Confirmed |
| `0.001` km/s constant | .rodata `0x81fa430` | Confirmed |
| Lanz-Odermatt A, B (tungsten/DU) | binary + `protectionMapTestParams` | Confirmed |
| Lanz-Odermatt steel B path | binary decompile | Confirmed |
| `7850` target density | .rodata `0x888cf9c` (1/7850) | Confirmed |
| De Marre C and runtime | binary + BR-412D reproduction | Confirmed |
| `armorResistance = 1900.0` | `config/damagemodel.blk` | Confirmed |
| `maxArmorEffectiveScale = 20.0`, `armorBreachK = 7.0` | `config/damagemodel.blk` | Confirmed |
| Slope-effect tables | `slope_effect.blk` + reproduction | Confirmed |
| armorpower legacy tables | shell BLK `armorpower` | Confirmed |
| Ricochet tables/shape | `ricochet.blk` + live classify | Confirmed |
| Normalization term | `projectile_types/*.blk` field | Partial |
| Overmatch standalone rule | not found | Not reverse-engineered |
| Fuse `fuseDelayDist`, `explodeTreshold` | shell BLK | Partial |
| Spall cone data layout | `secondary_shatter_presets.blk` | Confirmed |
| Spall cone runtime (axis, random draw) | not traced | Not reverse-engineered |
| HE filler `explosiveMass`, `explosiveType` | shell BLK | Partial |
| Filler strength and brisance factors | `explosive.blk` `explosiveTypes` | Confirmed (data) |
| Module hp and hit rules | tank BLK `DamageParts`, `DamageEffects` | Confirmed (data) |
| Saved hit file format | `ReplayHits/*.blk` | Confirmed |
| HEAT standoff formula | not found | Not reverse-engineered |
| LOS `plate/cos(angle)` | live point + physics | Confirmed |
| `armorEffectiveThicknessMax` cap | binary parser `0x59748d0` | Confirmed |
| Armor-class struct layout | binary parser `FUN_059748d0` | Confirmed |
| Per-class quality numbers | `armor_classes.blk` | Partial |
| Composite/NERA directionality | live meow10/13/14 data | Not reverse-engineered |
| Native equivalent-protection value | live gdb capture | Confirmed |
| Missile launch-zone table layout | missile BLK + fit | Confirmed |
| Missile drag `CxK * f(M)` | fit to launch-zone tables | Partial |
| Missile end-of-flight rule | not found | Not reverse-engineered |

Notes on estimated values:

- The Brinell hardness default `470` is a viewer fallback when the shell BLK
  omits `lanzOdermattBrinellHardnessNumber`. Mark it estimated for such shells.
- The `slopeEffect50deg` key stores an x value of `80.0`, not `50.0`. This is a
  game-data quirk, not a transcription error.
- The binary virtual addresses go stale on each weekly game patch. Verify the
  `aces` MD5 before any binary or debugger work.

## 6. Air-to-air missile flight

This section covers how the game flies an air-to-air missile. It gives the
data location, the launch-zone tables that the game ships, and a drag law that
reproduces those tables. Datamine 2.58.0.24.

### 6.1 Where the data is

Each missile is `gamedata/weapons/rocketguns/<missile>.blk`. The flight data
is in the `rocket` block. Variants that end in `_default` repeat a missile.

- Launcher variants (for example `us_aim7m_sparrow_f_14`, `_f_15`, `_f_16`,
  `_fa_18`, `fr_matra_super_530f_mirage_2000`) change only the radar seeker's
  `receiver.range`, `receiver.rangeMax` and `transmitter` keys. The flight
  keys are the same. `_bol_pod`, `_group`, `_cwp` and `_switzerland` variants
  are full copies. Some helicopter Stinger and Mistral variants change only
  `opticalSeeker/arretAngles`. [read, 2.58.0.24]
- Two anti-radiation missiles (HARMs), which home on ground radar emitters,
  have `bulletType` `aam`: LD-10 (`cn_ld10`) and AGM-122 Sidearm
  (`us_agm_122`). Their `radarSeeker` has `aircraftAsTarget: false`
  and `targetSignatureType: radarIntercept`. A filter for air-to-air missiles
  must test `aircraftAsTarget`, not only `bulletType`. [read, 2.58.0.24]
- Fireflash (`uk_fireflash`) has no seeker block. Its guidance is a
  `lineOfSightAutopilot` (beam riding). [read]

| Key | Unit | Meaning |
|---|---|---|
| `mass`, `massEnd`, `massEnd1` | kg | launch mass, mass after stage 0, mass after stage 1 |
| `force`, `timeFire` | N, s | stage 0 thrust and burn time |
| `force1`, `timeFire1` | N, s | stage 1 (sustainer) thrust and burn time |
| `caliber` | m | body diameter, used for the drag area |
| `CxK` | factor | drag factor (see 6.3) |
| `loadFactorMax` | g | turn limit |
| `timeLife` | s | flight time limit |
| `guidance/guidanceAutopilot/propNavMult` | factor | proportional navigation gain |
| `guidance/guidanceAutopilot/loftElevation` | deg | loft climb angle (radar missiles) |
| `proximityFuse/radius` | m | proximity fuse radius |
| `proximityFuse/timeOut` | s | arm time after launch |
| `proximityFuse/detectShells`, `shellCaliberRange` | bool, m | the fuse can also fire on a shell in that caliber range; every guided air-to-air missile has `true`, [0.08, 0.2] [guess] |

Thrust is in newtons, not kgf. An Isp check on the AIM-9L gives 213 s in N
and 2089 s in kgf, so N is the only possible unit. Mass falls linearly
during each burn. [verified]

Keys with no known use: `dragCx` (0.015 to 0.018), `WdK` (3 values of 0.1),
`machMax` (2.5 short range, 4.0 long range), `endSpeed`, `maxSpeed`,
`wingAreaMult`, `CyK`, `CyMachMult`, `CxAoA` (about 20 files). The 1-D fit in
6.3 does not need a `machMax` cap.

### 6.2 Launch-zone tables (game ground truth)

`rocket/guidance` holds `table0` to `table3`. The game computes them with its
own missile model, so they are ground truth for a simulator.

- Keys: `altitude`, `fighterMach` [2], `targetMach` [2], `rangeMin` [4],
  `rangeMax` [4], `rangeMinDogfight` [4], `rangeMaxDogfight` [4], `timeMax`
  [4], `rangeMaxAltDiff`, `rangeMaxDogfightAltDiff`, `timeMaxAltDiff`,
  `targetMach2Mult`.
- Usual set: `fighterMach` [0.9, 1.2], `targetMach` [0.9, 0.9]. Ground and
  helicopter missiles use other sets, for example [0.05, 0.2] or [0.4, 0.8].
- Not all air-to-air missiles use the usual set. Older air-to-air missiles use
  `fighterMach` [1.2, 0.8] (all AIM-9 from B to P-4 except L/M, R-3S/R, PL-2/5,
  Shafrir, Firestreak, R.530). The R-23 uses [0.88, 1.11] and the R-24 uses
  [0.79, 1.12]. Some air-to-air missiles have no tables (AIM-4, AIM-7C, R-13M,
  R.511, Rb 27, Mistral, Stinger, Igla, Verba). So a missile filter must not
  need the usual set or a table. [read]
- Tables that have no `timeMax` are of two kinds. [measured, 2.58.0.24,
  with the 6.3 drag law and a tail-chase end at about 100 m/s closing speed]
  - **Newer keys, no `timeMax`** (`rangeMaxAltDiff`, `targetMach2Mult`; for
    example Python 3/4, PL-8, PL-9, R.550 Magic, Red Top): these are kinematic
    tables like the others. 176 cases fit with a tail-chase mean of +0.1 % and
    a head-on median of -0.7 %.
  - **`altDiff` key** (all AIM-9 from B to P-4 except L/M, R-3S/R, PL-2/5,
    Shafrir 1/2, Firestreak, Rb 24, R-23, R-24, A-91, Fl Lwf 63): the values
    are round numbers. The tail-chase values fit (190 cases, median +1.6 %).
    The values in the head-on slots fit no straight-flying target: they are
    only 1.1 to 1.5 times the tail-chase values, where a kinematic head-on
    range is 3 to 5 times. Head-on, beam (median +16 %, quartiles -30 % and
    +43 %) and 135 degrees fit no better. So do not use the head-on slots of
    these tables as ground truth. Their source is not known.
- `targetMach[i]` goes with `fighterMach[i]`.
- Order of the 4 values: [fighter M0.9 tail chase, M0.9 head-on, M1.2 tail
  chase, M1.2 head-on].
- Launch speed = `fighterMach` x local speed of sound. Launcher and target are
  at the same `altitude`, and the target flies straight and level.
- `rangeMax` is the distance at launch. `timeMax` is the flight time at that
  range.
- The tables are kinematic. They ignore the seeker lock range. Example: the
  AIM-9M head-on `rangeMax` is 18.8 to 52 km, but `rangeBand1` is 3 km.
- Many tables stop at the life timer. In 382 tables (318 files, with the
  `_default` variants) at least one `timeMax` equals `timeLife`. The R-73 has `timeMax` 20.0 s at 10 and 15 km, hot and cold.

The order and the speeds are verified by the fit in 6.3. A wrong order or a
wrong speed does not fit to 1 %. [verified, fit]

Straight-line check: at time `timeMax` the missile must cover
`rangeMax - targetSpeed * timeMax` (head-on) or
`rangeMax + targetSpeed * timeMax` (tail chase). This check tests the drag
and thrust without the unknown end-of-flight rule.

### 6.3 Drag law

`config/gameparams.blk` has:

```
shellBallisticsParams { useCxiMach:b=yes; applyWingAreaMultToCxAoA:b=no;
  maxAcceleration:r=6000; props { CxAoA:r=9 } }
```

So projectile drag uses a built-in Cx-against-Mach curve. The curve is not in
the datamine, not in the public Dagor source, and its key names are not plain
strings in the binary.

A plain `F = 0.5 * rho * v^2 * CxK * PI * caliber^2 / 4` (the formula in
`wt_ballistics_calc`) gives about twice the game drag. Missiles fall 24 to
34 % short in the straight-line check.

This law reproduces the tables:

```
F_drag = 0.5 * rho(h) * v^2 * CxK * f(M) * PI * caliber^2 / 4
```

`f(M)` was fitted on 388 table cases of 25 IR missiles that do not loft
(fighter Mach 0.85 to 1.3, altitude 500 m and up). Linear between points,
flat outside:

| Mach | 0.8 | 1.2 | 1.8 | 2.5 | 3.5 |
|---|---|---|---|---|---|
| f(M) | 0.322 | 0.602 | 0.478 | 0.412 | 0.326 |

- Range error with `f(M)`: 1.0 % RMS, 3.4 % maximum. A flat factor gives
  2.9 % RMS at best (0.432).
- No hot/cold split (0.95 % and 1.02 %).
- A thrust change with altitude fits as -2.6 % per 10 km, so it is negligible.
- Same curve, missiles outside the fit: AIM-9M and R-73 within 0.2 %. Radar
  missiles that do not loft are 6 to 8 % short. AIM-120A/B 12.5 % short,
  R-77 9 %, AIM-7M 9 %, MICA-EM 10 %, AIM-54A 62 %. The radar shortfall is
  larger head-on, which points to the loft climb or a different curve.
- Below M0.8 the fit has no data. Use the game curve below.

**Game curve.** The client holds a closed formula for `f(M)`:

```
M < 0.61       f = 0.308
0.61 .. 1      f = 0.505 * (M - 0.61)^2.31 + 0.308
1 .. 1.4       f = 0.4485 * (M - 1)^0.505 * exp(-5.68 * (M - 1)) + 0.551
1.4 .. 4       f = M / ((0.356 * M + 2.237) * M - 1.4)
M >= 4         f = 0.302   (this cap is not checked)
```

The constants (except the cap) sit next to each other in the Linux client, and
the formula agrees with the fit above to about 5 % at worst (M2.5: 0.390
against 0.412). [verified, 2026-12] The launch tables were not run again with
this formula.

Status: **Partial**. The zero-lift curve is known; the drag from angle of
attack is not verified.

### 6.4 End of flight (open)

The rule that sets `rangeMax` is not known. With the 6.3 law, the end state
at `timeMax` is:

- Tail chase: the missile is about 100 m/s faster than the target (AIM-9L,
  AIM-9M, Magic 2, R-60M; 89 to 102 m/s at 1 to 10 km). The R-73 shows about
  145 m/s.
- Head-on: no fixed speed, Mach, IAS, or g-available limit fits. AIM-9M end
  speed is 204, 221, 267, 350 m/s at 1, 5, 10, 15 km.

### 6.4a Ground-launched SACLOS missiles (data location)

A ground vehicle's command-guided missile is not in `weapons/rocketguns`. It
is in `gamedata/weapons/groundmodels_weapons/<launcher>.blk`, in the `rocket`
block. The vehicle file names the launcher by a `gameData/Weapons/groundModels_weapons/...`
path. [read]

- `guidanceType` is `saclos`. `loadFactorMax` is present (12 to 50 g across
  the ground SAMs). Examples: VT1 (`163mm_vt_1_launcher_user_cannon`) 50 g,
  57E6 (`170mm_57e6_rocket_launcher`) 32 g, 57E6M 50 g, 9M311 32 g.
- Some missiles give the motor as `force`/`timeFire`/`massEnd`. Others give it
  in a `propulsion0` block with `impulse0`/`impulse1` stages
  (`time`, `force`, `massEnd`). The 57E6 uses `propulsion0`.
- `guidance/lineOfSightAutopilot` holds the command loop:
  `crossDistToReqCrossVelMult` (VT1 and 9M311 9.0, 57E6 3.85),
  `reqCrossVelRationMax` (0.65), `velDiffToReqAccelMult` (5.5 to 6.0),
  gain ramps `timeToGain0..3` as [time s, gain], and
  `accelControl/reqAccelMax` (g; equal to `loadFactorMax` on the files read)
  with `baseIndSpeed` 1800. The exact control law is not reverse-engineered.
- The 57E6 guidance also has `leading: true`, `leadMult` 0.5,
  `distToTargetToLoftElevation` [8000, 4.5, 2000, 0.0] and
  `targetElevationToLoftElevationMult`. So it leads the target and lofts at
  long range. The VT1 and 9M311 files have no such keys.

Live measure (one vehicle, VT1, about 975 m/s after burnout): after the
operator moved the sight down from above the target, the flight path turned
at about 15 deg/s, which is about 26 g, not the 50 g limit. The path stopped
at 16 to 18 deg below level. The speed fell by about 110 m/s each second. The
6.3 drag law with `f(M)` at Mach 2.9 gives about 120 m/s^2 for this missile,
so the law fits a ground SACLOS missile too. [measured, one missile]

### 6.5 Seekers and countermeasure data

- IR seeker: `rocket/guidance/opticalSeeker`. `rangeBand0` (rear-aspect lock
  range), `rangeBand1` (head-on lock range), `fov`, `angleMax` (gimbal),
  `rateMax` (deg/s), `minAngleToSun`, `prolongationTimeMax`.
- IRCCM keys: `bandMaskToReject`, `rejectionReactionTime`,
  `signalRelRejectedTreshold`, a longer `prolongationTimeMax`. AIM-9M: 4,
  0.02 s, 0.1, 3.0 s. Gate seekers (R-73, Magic 2) have `gateWidth` 0.75.
- Radar seeker: `rocket/guidance/radarSeeker`. Notch keys are mostly in the
  aircraft radar files `gamedata/sensors/<radar>.blk` (96 files): `mainBeamNotchWidth`, `zeroDopplerNotchWidth`, `mainBeamNotchMaxElevation`.
- Flares and chaff: `gamedata/weapons/rocketguns/countermeasure_*.blk`.
- Target IR: `config/gameplay.blk` `fmConstants` and `sensorsConstants`.
  IR per kgf of thrust is 1.0 dry and 4.5 afterburner. The aspect factors
  are front 0.0006, side 0.06, rear 1.0 dry, and front 0.05, side 0.12,
  rear 1.0 with afterburner. Airframe IR factor 200.
- Target RCS aspect factors: front 1.0, side 1.2, rear 1.0.
- Chaff cloud (`config/gameparams.blk`): `chaffCloudMaxRadius` 80 m,
  `chaffCloudRcsMaxRadius` 35 m, `chaffDispersionFromSpeed` 0.05,
  `chaffDopplerSpeedWidthMult` 0.1.
- Atmosphere: the Dagor polynomial in
  `prog/gameLibs/gamePhys/props/atmosphere.cpp` (public source). Density is
  clamped at 18300 m and falls as 1/h above it.

The chaff and radar seeker rules are below. The flare rule is not known.

**Radar seeker loading.** [verified, Linux client of 2.58.0.24, static
read of the `radarSeeker` loader]

- The missile seeker reads `groundClutter` with a default of `true`, then
  reads its signal with the same loader as aircraft radar signals. So the
  notch keys apply to missile seekers too.
- Signal loader defaults: `mainBeamNotchWidth` and `zeroDopplerNotchWidth`
  default to -2. The loader stores half of each (-1); a negative half-width
  turns the filter off. `mainBeamNotchMaxElevation` defaults to 90 deg and
  is stored as its sine. `absDopplerSpeed` and `mainBeamDopplerSpeed`
  default to false. `dopplerSpeedToDistMult` and `distToDopplerSpeedMult`
  default to 0.
- No air-to-air missile sets a notch key. Only six SAM seekers do (I-Hawk,
  Buk, Patriot, S-300PS, two naval). Those set `groundClutter: false` and a
  `mainBeamNotchWidth` (60) with `mainBeamNotchMaxElevation` (3.3). So an
  air-to-air seeker has no notch filter and simulates the ground return.
- Reacquire windows: `distGateSearchRange` defaults to 1000 m and
  `dopplerSpeedGateSearchRange` to 50 m/s; the loader stores half of each.
  Active seekers in 2.58 set 5000 m and 300 m/s. Semi-active seekers set
  50 to 150 m/s and have no range gate. `prolongationTimeMax` defaults to 1 s.
- `config/difficulty_settings/seeker/*/seekerGroundClutter` and
  `seekerMultipathEffect` are true on every difficulty.
- `multipathEffect [0, 1, 60, 0]` on every seeker reads as an effect of 1
  at 0 m that falls to 0 at 60 m: a target that hugs the ground. [guess]
- Ground return strength (`sensorsConstants/radarFrequencyBandCrossSection1`,
  bands 7 to 9) by grazing angle: -27 dB at 3 deg, -15 at 10, -14 at 20, -12
  at 50, -7 at 70, -2 at 90.
- `radarCommon`: `chaffAttenuationPower` 0.35, `chaffLineOfSight` false,
  `mainLobeMultipath*` 0, `useRefWidthForTargets` false.

**Radar seeker detection and ground clutter.** [read from code, Linux client
of 2.58.0.24, static read; parts marked partly read]

- Lock test: the seeker holds a target while `0.5 * S / (C + I + N) > 1`.
  The 0.5 is a literal. S is the sum of all returns inside the range and
  Doppler gates (aircraft and chaff alike). C is the ground return in the
  same gates. I holds returns outside the gates and a second clutter term
  [partly read]. N is the receiver floor. If the test fails, the seeker has
  no target. After `prolongationTimeMax` with no target, it drops the track.
- Return of a target: its RCS (with the aspect factors) times the antenna
  gain on transmit and receive, over range^4.
- Aircraft airframe RCS (signature function, radar case):
  `aircraftRadarCrossSectionParams0 * (Length + Span) ^
  aircraftRadarCrossSectionParams1`, times the aspect factor. The two params
  are in no data file. Their code defaults are 0.01407 and 1.9 (vehicles:
  6.034 and 0.6). `Length` is the flight model's top-level `Length` (default
  10 m). `Span` is `Aerodynamics/WingPlane/Span`, on a swing wing
  `WingPlaneSweep0/Span`, and in old-format flight models the top-level
  `Wingspan`. Examples: F-16A 6.2 m^2, MiG-29 7.1, F-15E 10.5, Su-27 13.2.
  The game does not use the 3D model for this.
- Each propeller adds `0.01407 * propellerRadarCrossSectionMult *
  ((1 + a) * b) ^ 1.9`, from two propeller fields that were not identified.
- A unit file can set its own `radarCrossSectionAspectMultFront/Side/Rear`.
  The F-117 sets 0.0024, 0.0028 and 0.028; drones set 1e-9.
- **Correction, 2026-10-20:** the sorted return list supplies the reported
  object ID. Steering direction, range and Doppler come from signal-weighted
  aggregate measurements. Selecting the first object's position and velocity
  throws away those measurements. The direction is a weighted line of sight,
  separate from weighted range; it is not a Cartesian position average.
- Receiver floor, active seeker: `txPower * txGain * G * 0.5625 *
  receiver.rcs * bandMult / receiver.range^4`. So a target of
  `receiver.rcs` is at the floor at `receiver.range`. A semi-active floor is
  `0.75 * G * receiver.rcs * bandMult / receiver.range^2`.
- Antenna: half angle `angleHalfSens / 2`, gain `exp(-k sin^2(off))` with
  `k = ln 2 / sin^2(half angle)`, never below
  `10^(sideLobesSensitivity / 10)`.
- Ground clutter is on when the seeker's `groundClutter` (default true), the
  difficulty flag `seekerGroundClutter` and the transmitter are all on. The
  ground is a flat plane at the terrain height under the radar. There is no
  terrain ray trace in this sum.
- The clutter sum runs over ground cells. Each cell counts with
  back-scatter(grazing angle) x antenna gain x cell area / R^4 (a 1/R^3
  range integral) x the overlap of the cell's Doppler and range with the
  gates. A cell's Doppler is the radar's own speed toward the cell, so the
  ground spans `[-|v|, +|v|]`. When the Doppler gate is outside that span,
  the sum stops at once. The back-scatter table is linear in power against
  `sin(grazing angle)`, with the end values held outside the table.
  `monostaticRadarBackScatteringMult` and `bistaticRadarBackScatteringMult`
  are 1. An attenuation term inside the cell sum was not recovered.
- **Gate correction, 2026-10-20:** `refWidth` is not a full-strength target
  gate. In the non-ambiguous, zero-leakage case the main gain is the overlap
  with the return's signal interval, divided by signal width. The gate width
  is `max(width, min(signalWidth, refWidth))`. For an AIM-120A narrow return
  (`signalWidthMin` 5 m/s), the gate is 20 m/s, not 80: offsets 0, 5, 10 and
  15 m/s give main gains 1, 1, 0.5 and 0. The range gate is 300 m with minimum
  signal width 300 m, not a 1200 m full-strength window. Broad ground cells
  can widen their gates toward the reference widths (80 m/s, 1200 m).
  Semi-active seekers have no range gate, so ground at every range counts.
  `useRefWidthForTargets=false` disables the target's secondary reference
  channel; the reference-channel term must not be added unconditionally.
- The "notch" follows from this rule. A target that flies across the line of
  sight has the Doppler of the ground near it. The ground in the gates then
  returns 10^3 to 10^6 times more than a fighter. With a range gate, the only
  ground in the gate is at the target's range. So the notch works only when
  that ground is near the beam: a low target, or a long range at a shallow
  look-down angle.
- `targetSizeToBeamWidthMax` (default 1000) limits the angle spread of the
  returns in the gate to `2 * main-lobe half angle * value`. At the default
  the check never acts.
- Scalar gate filters [read and native-tested, 2026-10-20]: each gate keeps
  a value and rate. For an observation after `T=dt+timeWithoutObservation`,
  `q=min(10,48*T)`, `a=1-(1-filterAlpha)^q` and
  `b=1-(1-filterBetta)^(q*q)`. Predict the gate with its rate, then correct
  the value by `a*residual` and the rate by `b*residual/T`. The squared
  exponent on beta is intentional. Measurements and resulting gate centres
  are clamped to the signal's min/max (centres leave half a gate at each edge).
- `distGate.accelLimit` and `dopplerSpeedGate.rateLimit` are pairs,
  interpolated over the first second without observations, and apply after
  `limitTimeOut`. The range check rejects when the magnitude of its rate
  correction is at least `limit*T`; the Doppler check rejects when the new
  rate magnitude is at least `limit`. A failure rejects the observation;
  it does not clip a rate and accept the new target. Defaults from the loader
  are alpha/beta 1, limits and timeout 2147440000. AIM-120A sets 0.8/0.05;
  AIM-7M sets Doppler 0.25/0.03, limits [100,250], timeout 1 s.
- Ground clutter cells [read, 2026-10-20]: the clutter sum for a seeker with
  Doppler and range gates (`0x5f28a70`) multiplies each cell by the gate
  overlap (`0x5f28350` -> `0x5f27850`). So the effective clutter window is
  the target gate (for example 20 m/s by 300 m), not a full-strength
  `refWidth` window (80 m/s by 1200 m). The cell weight also has an
  `expf(-...)` factor (`0x5f2ad20..0x5f2ad5e`) that has the shape of the
  Gaussian main-lobe gain [partly read]. The loop stops once the sum reaches
  `0.5*S`, so it only decides the lock test. A seeker without a Doppler gate
  uses `0x5f2bbc0` and `0x5f2bee0`.
- Angular tracker [read, 2026-10-20, helper `0x5f22b20`, loader `0x5f20440`]:
  the seeker keeps a unit direction `d` and an angular rate `w` (each
  component clamped to +-10 rad/s). Each frame: `d' = normalize(d +
  (w x d)*dt)`, residual `r = v - d'` with `v` the measured direction, and
  `c` the cross product of `r` and `d'`. The observation is rejected if any
  component of `c` exceeds `angleGateRate*dt`. Otherwise `d` moves toward `v`
  by `filterAlpha` times the perpendicular part of `r`, and `w` changes by
  `c*filterBetta/dt`. Alpha and beta are not scaled by the time without
  observations. Code defaults: `filterAlpha` 0.85, `filterBetta` 0.2,
  `lockAngleMax` 5 deg, `angleGateRate` off. AIM-120A and AIM-7M set
  `angleGateRate` 30 (deg/s), so a direction jump of more than about 0.6 deg
  in a 0.02 s frame is rejected. The antenna az/el also follows `v`, limited
  to `rateMax` and to `angleMax` (`lockAngleMax` when locked).
- Guidance reads the tracked direction `d` and the tracker's `w`, not the raw
  aggregate direction (seeker output `0x5f7b648..0x5f7b6a0`). The aggregate
  direction is only an input to the angular tracker.
- Track mode never widens the gates [read, tracker `0x5f55860`, mode 8]. Each
  frame the range and Doppler centres move with the missile's own motion
  (`range -= dpos.d`, `Doppler += dvel.d`), then the angle update and the
  lock test run. On a failed test or a filter reject, the gates coast
  (`0x5f54820`: centre += rate*dt, clamped inside min/max) and the time
  without observations grows. The track counts as held while that time is
  under `prolongationTimeMax`. Gate width stays the configured `width`. The
  gate argument at `+0x2c` is `leakMult` (default 0), not a search width.
- Scan and reacquire [read]: `distGateSearchRange` and
  `dopplerSpeedGateSearchRange` are used only in scan mode (mode 7). Scan
  takes candidates in the antenna cone within half of each search range of
  the old gate centres, sorts them by normalised squared offset and puts a
  normal-width gate on each in turn; the first that passes the lock test
  wins. With `guidance.reacquireTarget` false (code default, and the
  AIM-120A), a lost track does not go to scan: the seeker keeps testing its
  coasting gates each frame. `useTargetId` (default false) restricts
  detection to one stored object ID; air-to-air missiles checked do not set
  it.
- Consequence for chaff [read rules, run in a model]: a cloud can only take a
  track through the gates and the angle gate. A cloud released away from the
  zero-radial-speed moment is outside the 20 m/s Doppler gate when the
  target notches, or too far off in angle. A cloud released within about
  1.5 s of that moment shares the target's angle, range and ground Doppler,
  and its 245 m^2 passes the lock test while clutter buries the target, so
  it takes the track. How the game reacquires after a loss (replays: 9 of 12
  in 0.6 to 6 s) is not explained by these rules yet.
- Not recovered completely: the consumers of `directionWithinMainLobe` (true)
  and `angleFinderZoneToMainBeamWidth` (2.0) in `radarCommon`, the flag at
  `0xafa28cd` that selects the antenna rate limit, `multipathEffect`, and the
  IR seeker.

**Chaff cloud.** [static read, with gate-function execution on 2026-10-20]

- Cloud radius: `chaffCloudMaxRadius * (1 - e^(-chaffDispersionFromSpeed *
  v)) * (1 - e^(-chaffDispersionFromAirViscosity / rho))`. v is the cloud's
  current speed and rho the air density. `cloudRadiusMult` also scales the
  goal (default 1). The radius only grows, toward this value,
  with a time constant of `chaffDispersionSpeedFromAirViscosity * rho`
  seconds (about 0.02 s). With 80, 0.05 and 1: a release at 250 m/s gives
  about 45 m at sea level and about 73 m at 10 km. This is a goal radius,
  not the radius assigned at release. Update with
  `R += (max(R, goal) - R) * (1 - exp(-dt / (0.02 * rho)))`.
- Cloud RCS: `max(base, min(radius, chaffCloudRcsMaxRadius)^2)` times the
  charge's multipliers (`multiplier0`, `profile`). The square itself is
  confirmed: there is no division by the cap radius in this path. With 35 m,
  that is up to 1225 m^2 before the multipliers, or 245 m^2 with multiplier
  0.2 at full profile. Reducing this scale to fit notching is not justified.
- The cloud is one more return in the seeker's list, with its own range and
  Doppler. The cloud slows fast, so its Doppler leaves a hot target's gate.
  Chaff alone does little against a target that flies at the missile; in a
  exact notch the target and a stopped cloud can share the ground's Doppler.
  Near a notch they need not fit the same narrow target gate. Whether the
  cloud changes guidance depends on gate overlap, aggregate measurements,
  clutter and tracking; a single cloud is not guaranteed to take the seeker.
- Cloud Doppler signal width is `speed * chaffDopplerSpeedWidthMult` (0.1),
  subject to the seeker's `signalWidthMin`. The profile evaluator is a
  piecewise linear rise/hold/fall over its four input breakpoints. The rocket
  signature caller passes current time minus release time in seconds
  (`0x201465d..0x20146a5`), with no lifetime division. Native profile outputs
  for [0.05,0.1,12,15] include 0 at 0.05 s, 0.5 at 0.075 s, 1 at 1 s,
  0.5 at 13.5 s and 0 at 15 s.
- Chaff slowdown [non-rotating shell path, read and native-tested]: the
  standard charge has mass 0.01 kg, caliber 0.026 m and CxK 100. With
  `k=0.5*rho*CxK*(pi*caliber^2/4)/mass` and horizontal speed `vh`, drag
  acceleration is `[-k*vh*vx, -k*abs(vy)*vy, -k*vh*vz]` (y is vertical).
  Add gravity, then limit total acceleration to
  `shellBallisticsParams.maxAcceleration=6000 m/s^2`. Position uses midpoint
  velocity. This path does not use the Mach curve of the rotating-body path.
  `speedViscosity` is not read in the traced rocket loader/update; its sole
  literal string reference in this client is in unrelated movement settings.
  It does not justify a 3/s exponential decay.
- `chaffAttenuationPower` [read, 2026-10-20]: the `radarCommon` loader
  (`0x5f24380..0x5f244cf`) stores it at `0xafa2a20` and `chaffLineOfSight` at
  `0xafa2a1d`. The aggregator multiplies a return by
  `transmission^chaffAttenuationPower` (`0x5f3089b`, `0x5f30950`) only when
  `chaffLineOfSight` is true. The game sets it false, so the term is off.
- Chaff release [read]: the chaff is a `rocket` with `startSpeed` 70 and
  `useStartSpeed` true. The launch function (`0x20529b0`) adds 70 m/s along
  the object's forward axis to the inherited velocity [inheritance and axis:
  partly read]. One shot is one object and one cloud. `config/gameparams`
  sets `countermeasuresSeries` 5, `countermeasuresPeriods` 0.1 and
  `countermeasuresSeriesPeriods` 0.1 as defaults for the player options
  (`flaresSeries` and the periods), so one press is 5 charges 0.1 s apart.
  The radius formula uses the cloud's own speed.
- Radius in practice [native-tested drag]: with the 6000 m/s^2 cap, a charge
  released at 250 m/s is at about 13 m/s after 0.05 s at 1 km (27 m/s at
  10 km). The radius stops near 33 m at sea level, 37 m at 1 km and 70 m at
  10 km, because the speed falls before the radius reaches its goal. The RCS
  cap of 35 m therefore applies above about 1 km.
- Radar signature bands [read and native-tested]: the signature has ten
  radar slots, and `multiplier%d`, `emission%d`, `addend%d` and
  `emissionProfile%d` name the slot. The seeker builds its mask as the
  airframe source bit (`airframeRadarCrossSectionSourcesMask` 32768) ORed
  with its band-class index from `radarFrequencyBandCrossSection0..4` (class 1
  is bands 7 to 9). A band-8 seeker passes 0x8001, so the chaff's
  `multiplier0` 0.2 and its profile apply: 245 m^2 at R >= 35 m. A seeker of
  class 0, 2 or 4 passes 0x8000/0x8002/0x8004 and sees the full 1225 m^2 with
  no fade. The result is
  `max(maxEmission, product(multipliers) * max(base, min(R,35)^2)) * profile +
  maxAddend`, where `base` for a charge is about 7e-5 m^2.

Audit addresses for the captured client (SHA256
`e9138baaf46bbd865382d26d941c3339a6ba1ee65a1233790f95be99c705ba4f`):
RCS square `0x5ff087d..0x5ff0894`; growth `0x2033cf0..0x2033e66`;
gate overlap `0x5f27850`; gate wrapper `0x5f28350`;
`useRefWidthForTargets` loader `0x5f24434..0x5f24465`;
aggregate `0x5f309b0` and seeker output `0x5f5287a..0x5f529f1`.
The earlier 2.58.0.24 addresses differ. Reproduce the gate measurements with
[`data/chaff_gate_probe.py`](https://github.com/FURRO404/WT_KNOWLEDGE_DOCS/blob/master/data/chaff_gate_probe.py). Scalar tracking is
at `0x5f53f90`, coasting at `0x5f54820`, filter loader at
`0x5f50a19..0x5f50ba6`, shell area/CxK loader at `0x85dcd7d..0x85dce27`,
and shell integration at `0x85de310`. Reproduce the isolated filter, drag
and profile calls with [`data/chaff_tracking_probe.py`](https://github.com/FURRO404/WT_KNOWLEDGE_DOCS/blob/master/data/chaff_tracking_probe.py).
The drag probe sets the atmosphere and the 6000 m/s^2 cap explicitly from
the data and uses zero external force to isolate drag. These results rule out
an immediate switch to the strongest return; they do not establish full
agreement with observed game notch timing.

**Notch and reacquire in server replays.** [fitted, 5 jet battles, 2026-10]
Active radar missiles, seeker track state from the replay seeker block,
target matched by the seeker line of sight:

- Share of 0.5 s windows that end in a lost lock, by the target's own speed
  along the line of sight: below 40 m/s looking down 15 to 35%, 40 m/s and
  above about 2%. Looking up, near 0 at every speed. 40 m/s is twice
  `dopplerSpeed.width` (20 on every active seeker).
- In that band, the loss rises with range (9% at 1.5 to 4 km, 81% at 8 to
  15 km) and was 0 at 0 to 4 deg look-down. When the ground at the target's
  slant range is inside the seeker beam (`angleHalfSens`), the rate is 50%;
  when it is outside, 9%. A target closer than the missile's own height has
  no ground in the range gate.
- After a mid-flight loss, 9 of 12 missiles took the lock back, 8 of them
  in 0.6 to 6 s, most often when the line-of-sight speed rose above 50 m/s.
  One took 14 s. So the seeker searches; it does not give up.
- Only 14 mid-flight losses were found. 6 of them were at high line-of-sight
  speed and have another cause.
- Notch spells (track kept while the speed is under 40 m/s, looking down,
  ground near the beam, range above 1.5 km): 21 spells, 7 ended in a lost
  lock and 14 kept it. So the notch geometry alone often fails. Every loss
  looked down (more than 5 deg); 5 of 7 were past 5.6 km with the ground
  inside 1.3 beam half-angles; no loss came in under 0.4 s. All 6 spells
  that looked up kept the lock. Most kept spells were under 7 km. This fits
  a ground return in the range cell that grows with range while the target
  return does not.
- Chaff: the replays hold each chaff charge (life 15 or 20 s) with its owner
  aircraft. The target released chaff in 16 of the 21 spells, in lost and in
  kept spells alike, so this data cannot show how much chaff adds.

## Aircraft note

Aircraft armor uses a different data model: the `DamageParts` group name is
the armor class. See [08-vehicles-and-models.md](08-vehicles-and-models.md)
section 3.2.

## Repository status

The formula constants in this file match the confirmed reverse-engineering
notes above. The composite and NERA directional case stays inaccurate, as
section 4.4 states.
