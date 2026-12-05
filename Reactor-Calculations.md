# Reactor Calculations

How the Dark Energy Reactor works out its power, spin, stability and failures, tick by tick. Every number is the default; the config key that changes it is in `code` (all in `masteris_bhe-server.toml`).

A few names used all through this page:

| Name | Meaning | Default |
|---|---|---|
| **M** | Total mass in the four stabilizers | |
| **M₀** | The ignition minimum: 4 × `minMassPerStabilizer` | 4 × 10,000 = **40,000** |
| **Mₛ** | The steady mass: M₀ × `steadyMass` | 40,000 × 2 = **80,000** |
| **rpm** | The accretion disc's spin (signed; negative spins backwards and behaves the same) | |
| **safe** | `safeRpm`, the spin above which the ring takes stress | **4,000** |
| **offset** | The stabilizers' angle, in degrees, ±`maxOffset` | ±**15** |

---

## Mass

### What things are worth

| Fed in (Mass Input Port, bomb, Horizon Ring) or swallowed | Mass each | Config |
|---|---|---|
| Any block | 1 | `blockMass` |
| Neutronium Ingot | 200 | `neutroniumMass` |
| Block of Neutronium | 9 × ingot = 1,800 | |
| Raw Neutronium | ½ × ingot = 100 | |
| Mass Shard | 16 | `massShardMass` |
| Singularity Heart | 10,000 | `singularityHeartMass` |
| An item that isn't a block (swallowed only; can't be fed in) | 1 | `swallowedItemMass` |
| A liquid source block the black hole drains (a bucketful) | 1 | `fluidMass` |
| A creature (swallowed) | ⌈max health ÷ 2 × 1⌉, so 1 per heart | `creatureMassPerHeart` |

A zombie (20 health, 10 hearts) is worth 10 mass.

Mass a running black hole swallows (items, mobs, blocks it tears loose, liquid it drains) is **split evenly across the four stabilizers**. Any remainder goes round-robin, so none is lost.

### Thresholds

| | Total mass | Config |
|---|---|---|
| Ignition needs, **in each stabilizer** | 10,000 | `minMassPerStabilizer` |
| Below this, stability is pushed down by 20 | 10,000 | `warningMass` |
| Below this, the reactor goes to pre-meltdown | 4,000 | `criticalMass` |
| A stabilizer at **0** while the disc spins faster than 1,000 rpm | stalls the disc | |

### Mass scale

Several things grow with the **square root** of the mass, scaled to the ignition minimum:

```
scale = √(M / M₀)          1 at 40,000 mass, 2 at 160,000, 3 at 360,000
```

### The black hole's size

```
radius = 1.5 × clamp(scale, 0.5, 3.33) blocks
```

So it's 3 blocks across at 40,000 mass, never smaller than 0.75 radius, and reaches its biggest (5 radius, 10 across) at about 444,000 mass. Anything that touches it is swallowed.

### Spin shake

Mass decides how steady the core is. It holds steady at the **steady mass**, twice the ignition minimum (80,000). "Shake" multiplies what the offset and overspin cost in stability, how fast ring stress builds, and how hard the disc wobbles:

```
shake = clamp((Mₛ / M) ^ 1.5, 0.1, 4)      (steadyMass, massSteadiness, minSpinShake, maxSpinShake)
```

| Mass | Shake |
|---|---|
| 31,700 or less | 4 (the cap) |
| 40,000 (ignition minimum) | 2.83 |
| 50,000 | 2.02 |
| 60,000 | 1.54 |
| 80,000 (steady mass) | 1 |
| 120,000 | 0.54 |
| 160,000 | 0.35 |
| 371,000 or more | 0.1 (the floor) |

With `massSteadiness` at 1, twice the mass halves the shake; at 0, mass doesn't matter. With `steadyMass` at 1 the ignition minimum is already steady (how the mod worked before).

### A light core

Below the steady mass the core also loses stability just for being light, and its stability flutters:

```
light loss = 15 × clamp((Mₛ − M) / (Mₛ − M₀), 0, 1)       (lightCoreInstability)
flutter    = random ±0.1 × (shake − 1) per tick           only while shake > 1
```

| Mass | Light loss |
|---|---|
| 40,000 or less | 15 |
| 50,000 | 11.25 |
| 60,000 | 7.5 |
| 70,000 | 3.75 |
| 80,000 or more | 0 |

At the ignition minimum the flutter is up to ±0.18 per tick, enough to keep stability wandering a few percent around its target. `lightCoreInstability` at 0 turns off both the loss and the flutter.

---

## Spin

Every tick the stabilizers push the disc:

```
rpm += offset × 0.5                    (spinAcceleration)
```

There's no top speed: at 1° the disc gains 10 rpm per second for as long as you leave it. A negative offset brakes a forward spin, then spins the disc backwards. The stabilizers turn toward the offset you set at **1° per second**.

While shutting down, the disc brakes by **40 rpm per tick** (`shutdownBrake`). Offline it slows by 50 rpm per tick.

---

## Power

There are two sources, and they add up.

### 1. Rotation (needs both axial stabilizers)

```
mass power      = (M / M₀) ^ 1                                    (massPowerExponent)
rotational RF/t = 0.0125 × rpm² × efficiency × mass power         (rfPerRpmSquared)
```

**Every RF of it is paid for with spin:**

```
rpm lost this tick = rotational RF / (2,000,000 × mass power)     (rfPerRpmSpent)
```

A heavier disc makes more power at the same spin **and** holds more energy per rpm, so the extra power costs no extra spin: the spin drains exactly as fast at any mass.

Spin is only spent on RF the core has room for, so with a full buffer the disc keeps its speed. Without **both** axial stabilizers, spin makes no power at all and isn't spent (so it just keeps climbing).

At the ignition minimum (40,000 mass, mass power 1):

| rpm | RF/t at 100% efficiency | Spin it costs |
|---|---|---|
| 1,000 | 12,500 | 0.006 rpm/t |
| 2,500 | 78,125 | 0.039 rpm/t (0.8 rpm/s) |
| 4,000 (safe) | 200,000 | 0.1 rpm/t (2 rpm/s) |
| 6,000 | 450,000 | 0.225 rpm/t |

With more mass, multiply the RF (not the spin cost):

| Total mass | Mass power | RF/t at 4,000 rpm, 100% efficiency |
|---|---|---|
| 40,000 | 1 | 200,000 |
| 80,000 | 2 | 400,000 |
| 160,000 | 4 | 800,000 |
| 400,000 | 10 | 2,000,000 |

With `massPowerExponent` at 0, mass makes no difference; at 2, four times the mass gives sixteen times the power.

**Worked example: why you can't just leave it at 1°.** At 1° the disc gains 0.5 rpm/t. At 100% efficiency the conversion only takes 0.5 rpm/t back at (at any mass)

```
0.5 = 0.0125 × rpm² / 2,000,000  →  rpm ≈ 8,944
```

That's more than twice the safe spin. So you **spin up with offset, then set it back to 0** and let conversion slowly drain the spin (at 2,500 rpm it loses under 1 rpm per second), topping up with short bursts of offset.

### Efficiency: resonance × wobble

```
efficiency = resonance efficiency × wobble efficiency       (0 without the axial stabilizers)
```

#### Resonance

Spin turns into power fully only inside a **resonance band** that moves.

```
center = max(600, min(2,500 × scale, 0.95 × safe) + drift)   (resonanceRpm)
band   = center ± 300                                       (resonanceWidth)
```

- At 40,000 mass the center is 2,500 rpm. It rises with the square root of the mass and stops at 3,800 (95% of safe), from about 92,000 mass.
- **Drift:** each tick the center wanders randomly by up to ±0.6 rpm (`resonanceDrift` 6 → about ±6 rpm per second). About once a minute (1 in 1,200 per tick) it **jumps** 300–600 rpm up or down. The drift never takes it more than 900 rpm (3 × width) from its base. A disc stall also knocks it 600 rpm one way or the other.

Outside the band, efficiency falls off smoothly to a floor:

```
off = |rpm − center| − 300
if off ≤ 0: resonance efficiency = 1
else:       resonance efficiency = 0.2 + 0.8 × e^(−(off / 450)²)     (resonanceMinEfficiency = 0.2)
```

| Distance from the center | Efficiency |
|---|---|
| up to 300 rpm | 100% |
| 450 | 91% |
| 600 | 71% |
| 900 | 34% |
| 1,200 or more | about 20% |

#### Wobble (precession)

With the axial stabilizers up, the spinning disc precesses and leans (−100…100, negative toward the north-west). The axial trim (−10…10) pushes back. Each tick:

```
uneven    = (heaviest stabilizer − lightest) / heaviest
precession wanders by ±0.01 per tick, kept within −1…1
drive     = rpm / safe × 0.5 × precession × (1 + 2 × uneven) × 1.0 × shake      (precessionStrength)
wobble    = (wobble + drive + trim × 0.1) × 0.99
```

So faster spin and **uneven mass** (up to 3× the push) make it lean harder, and more mass (a smaller shake) makes it lean less.

- Up to ±25 it's harmless.
- Past ±25 it costs efficiency: `wobble efficiency = 1 − (|wobble| − 25) / 75 × 0.5`, down to 50% at the edge.
- It also costs stability (see below).
- At **±100 the disc tips over and stalls.**

Without the axial stabilizers there's nothing to lean against, and any wobble dies away (×0.95 per tick).

### 2. Laser bending

The Bending Laser is part of the containment ring: it replaces the outermost middle block of the north-east beam port tunnel (12 east, 12 north of the core, at core height). Only a laser in that spot is used. It fires RF past the black hole; the beam swings round it and comes back stronger, burning mass as it does:

```
laser in   = 200,000 × power% / 100 RF/t                     (laserMaxRate)
gain       = 1.15 + (1.30 − 1.15) × power% / 100              (laserGainMin, laserGainMax)
laser out  = laser in × gain
mass burnt = laser in / 400,000 per tick                       (laserRfPerMass)
```

| Laser power | In (RF/t) | Out (RF/t) | Net gain (RF/t) | Mass burnt |
|---|---|---|---|---|
| 25% | 50,000 | 59,375 | 9,375 | 0.125/t (150/min) |
| 50% | 100,000 | 122,500 | 22,500 | 0.25/t (300/min) |
| 100% | 200,000 | 260,000 | 60,000 | 0.5/t (600/min) |

Mass is drained evenly from the four stabilizers.

### Stabilizer power

The stabilizers run on the reactor's own power. While it runs, **each stabilizer draws 2,000 RF/t** (`stabilizerPower`) from the core's buffer: the four around the ring, plus the two axial stabilizers once they're built.

| Built | Draw |
|---|---|
| Ring stabilizers only | 8,000 RF/t |
| With both axial stabilizers | 12,000 RF/t |

It's paid each tick out of that tick's output, before the Reactor Ports take anything. Whatever the buffer can't cover leaves stabilizers **unpowered**. Each costs its share of 100 stability (`unpoweredStabilityLoss`): one of six costs about 17, and with none powered the target is 0, so stability drains away into pre-meltdown.

For the first **30 seconds after ignition** (`stabilizerGraceSeconds`) the stabilizers run on the ignition charge and draw nothing, giving the disc time to spin up. After that the spin has to cover the draw (about 1,000 rpm at the ignition minimum of mass, in the resonance band), or the buffer has to: charge it beyond the ignition cost, feed it through a Reactor Port, or run the Bending Laser. Without the axial stabilizers, spin makes no power at all.

### The buffer

| | | Config |
|---|---|---|
| Core buffer | 1,000,000,000 RF | |
| Ignition costs | 50,000,000 RF | `ignitionEnergy` |
| Each Reactor Port pushes, per side | up to 2,000,000 RF/t | `portPushPerSide` |

Ports push while the disc spins: stable, warning, shutting down, pre-meltdown, and both meltdown phases.

---

## Ring stress

```
above safe spin:  stress += (|rpm| − safe) / 20,000 × shake    per tick
otherwise:        stress −= 0.05                                per tick (1% per second)
```

**Example:** at 5,000 rpm with 80,000 mass (shake 1), stress climbs 0.05 per tick, 1% per second, so 100% in under two minutes. At the 40,000 ignition minimum (shake 2.83) it climbs nearly three times as fast. At 100% the reactor goes to pre-meltdown.

---

## Stability

Stability (0–100%) moves toward a target by at most **0.2 per tick** (4% per second):

```
target = 100
       − |offset| × 2 × shake
       − laser power% × 0.2
       − stress × 0.3
       − (|rpm| − safe) / 100 × shake            only above safe spin
       − 20                                       only below warningMass (10,000)
       − (|wobble| − 25) × 0.3                    only past ±25 wobble
       − 100 × unpowered / all stabilizers        (see Stabilizer power)
       − light loss                               (see A light core)
       − 10 × failures running underneath          (stackedFailureStability; see Stacked failures)
```

Then the light-core flutter is added on top.

**Example:** 5° offset, laser at 50%, no stress, under safe spin, no wobble:

| Mass | Offset | Laser | Light | Target |
|---|---|---|---|---|
| 80,000 (shake 1) | 10 | 10 | 0 | **80** |
| 40,000 (shake 2.83) | 28.3 | 10 | 15 | **46.7** (Warning) |
| 160,000 (shake 0.35) | 3.5 | 10 | 0 | **86.5** |

At the bare minimum, 10° of offset on its own (56.6 + 15) is already enough to push it into pre-meltdown.

Offline, stability recovers 0.5 per tick. During a disc stall it drops 0.02 per tick.

### States

| State | When | Config |
|---|---|---|
| Stable | stability ≥ 50 | `warningStability` |
| Warning | stability < 50 | |
| Pre-meltdown | stability < 20, **or** stress ≥ 100, **or** mass < 4,000, **or** a breach of the ring | `preMeltdownStability`, `criticalMass` |
| Recovers from pre-meltdown | stability ≥ 35 **and** stress < 90 **and** mass ≥ 4,000 **and** the structure is whole | `recoverStability`, `recoverStress` |

Countdowns:

| | Seconds | Config |
|---|---|---|
| Disc stall (overcharge every breaker, then JUMP) | 60 | `discStallSeconds` |
| JUMP pressed too early costs | 5 | `jumpPenaltySeconds` |
| Fixing an ignition or shutdown fault | 120 | `faultSeconds` |
| Pre-meltdown | 90 at normal speed | `preMeltdownSeconds` |
| Meltdown phase 1 | 120 at normal speed | `meltdownPhase1Seconds` |
| Meltdown phase 2, then collapse | 60 at normal speed | `meltdownPhase2Seconds` |

### Countdown speed

The pre-meltdown and meltdown timers don't run at a fixed speed. Each tick they lose `rate` ticks (fractions carry over), so the timer simply drops faster or slower; the console just shows the time left:

```
overspin = min(1, (|rpm| − safe) / safe)                   0 at or under safe spin
rate = clamp(0.5
             + 0.9 × (1 − stability / 100)
             + 0.9 × stress / 100
             + 0.6 × overspin
             + 0.6                    if the ring was breached
             + 0.3                    if mass < warningMass
             + 0.3 × failures running underneath,
             0.8, 3)                                        (countdownMinRate, countdownMaxRate)
```

| Situation | Rate | 90 s pre-meltdown lasts |
|---|---|---|
| Held steady (stability 100, no stress) | 0.8 (the floor) | 112 s |
| Stability 50 | 0.95 | 95 s |
| Stability 15 (a typical pre-meltdown) | 1.27 | 71 s |
| Stability 0 | 1.4 | 64 s |
| Stability 0, stress 90 | 2.21 | 41 s |
| Stability 10, stress 100, overspin, breached | 3 (the cap) | 30 s |

Set both rates to 1 for fixed timers. Disc stalls and faults always run at normal speed.

### Controls in a meltdown

In both meltdown phases the disc keeps spinning and **the controls stay live**: offset, laser and trim work, and the reactor keeps computing stability, stress and power, so how you run it sets how fast the countdown goes. SCRAM cuts the offset and laser but doesn't end the meltdown (above 90% of the safe spin it still stalls the disc, costing 15 stability). Shutdown is refused. Only the emergency vent in phase 1 saves it.

### Stacked failures

When a new failure hits during another (a breach during a fault, a stall during pre-meltdown...), the old one waits underneath. It **doesn't pause**:

- its timer keeps counting down at normal speed,
- each one left running costs 10 stability (`stackedFailureStability`) and, under a pre-meltdown, speeds its countdown up by 0.3,
- a fault waiting underneath can be fixed while it waits (realign the emitter, recalibrate the lens); RESET it once it's back on top.

When one runs out underneath:

| What ran out | What happens |
|---|---|
| A disc stall or fault, while the reactor is in pre-meltdown | 20 seconds come off the pre-meltdown countdown (`unattendedFailurePenaltySeconds`) |
| A disc stall or fault, otherwise | A pre-meltdown already waiting underneath comes back to the top, countdown and all; if there's none, a new one starts |
| A pre-meltdown | Meltdown phase 1 starts |

A stall or fault that ran out stays underneath with max(15 s, half its full time) back. When the current failure is dealt with, the next one underneath comes back. A meltdown, a vent or going offline clears them all.
---

## Disc stalls

The disc stalls when:

- a stabilizer runs dry (0 mass) while the disc spins faster than 1,000 rpm, or
- the wobble reaches ±100, or
- you SCRAM above 90% of the safe spin (3,600 rpm; `scramStallSpin`).

When it stalls, the disc's trapped energy dumps into the buffer, and stability drops by 15:

```
RF dumped = 0.0125 × rpm² × 200
```

At 3,000 rpm that's 22,500,000 RF.

---

## Fault chances

Rolled when you ignite or start a shutdown. Both are capped at 90%.

**Ignition fault**

```
low, high = the emptiest and fullest stabilizer
imbalance = (high − low) / high
thin      = clamp(1 − (low / 10,000 − 1) / 0.5, 0, 1)       full at exactly the minimum, gone at 1.5× it
chance    = 0.05 + 0.5 × imbalance + 0.3 × thin + 0.3 × (1 − stability / 100)    (faultBaseChance = 0.05)
```

| Setup | Chance |
|---|---|
| All four at 15,000+, stability 100 | 5% |
| All four at exactly 10,000 | 35% |
| 20,000 / 20,000 / 20,000 / 10,000 | 5% + 25% + 30% = 60% |

**Shutdown fault**

```
chance = 0.05 + 0.5 × (1 − stability / 100) + 0.25 × stress / 100 + (0.15 if |rpm| > safe)
```

A clean shutdown (100% stability, no stress, under safe spin) is 5%. Shutting down from a shaky 60% stability with 40% stress at 4,500 rpm is 5 + 20 + 10 + 15 = 50%.

---

## Venting

| | Mass burnt | Config |
|---|---|---|
| Normal vent through the Venting Lance | 15% | `ventMassFraction` |
| Vent while the ring is breached | 75% | `breachVentMassFraction` |
| Emergency vent (meltdown phase 1) | all of it, and the lance | |

A singularity rebound (a shutdown fault) closes once you drain the core's charge below 5,000,000 RF (`reboundDrainRf`).

---

## Pull and tearing

The running black hole pulls in items and mobs, tears loose blocks (when `pullBlocks` is on) and drains liquids (when `pullFluids` is on) within a sphere, turning them into mass. The sphere grows as things go wrong:

| State | Reach (blocks from the core) |
|---|---|
| Running normally | 12.5 (just inside the ring) |
| Disc stall, fault | 21.5 (just past the ring) |
| Pre-meltdown | 21.5 → 31.5 over the countdown, +6 if breached |
| Meltdown phase 1 | 40 |
| Meltdown phase 2 | 48 |

Past the ring, blocks and liquids are only taken with `destroyBlocks` on. At most 300 torn blocks fly in at once (`maxBlocksInFlight`). In a meltdown, mobs, players and items are dragged in from 20 blocks (phase 1, `meltdownPhase1Pull`) and 32 blocks (phase 2, `meltdownPhase2Pull`).

### Liquids

Liquid source blocks are drained rather than torn loose: water, lava, modded fluids (anything a bucket can pick up), and the water out of waterlogged blocks (the block stays, and can be torn loose once dry). Flowing liquid isn't drained; it dries up once its source is gone.

- A source is drained only if it touches air or liquid that's already flowing away, so a lake empties **from the surface down**. What's under the water is only torn loose once it's uncovered.
- Per tick, at most `max(1, round(4 × clamp(√(M / M₀), 0.5, 3)))` sources are drained, twice that once the reach is past the ring: 4 a tick (80 a second) at 40,000 mass. They don't count toward `maxBlocksInFlight`.
- Each source is worth `fluidMass` (1), **the first time** that spot is drained.
- Liquid in the way doesn't shield the blocks behind it.

### Refills

The black hole remembers every spot it drained for 5 minutes (`fluidRefillMemorySeconds`). Liquid that flows back into one of those spots, like the sea refilling the hole it's draining, is still drained but is worth `refillFluidMass` (0) and boils off as steam (a white stream and a hiss instead of the blue one and a bucket sound). The memory is saved with the core and keeps at most 16,384 spots (the oldest go first).

So a lake pays out once, a bucket poured in pays out (it lands on new spots), and the sea pays out its first layer, then pours in forever for nothing. A spot that refills more than 5 minutes after it was last drained counts again.

`fluidMassPerMinute` (0, off) caps how much mass liquids can give in a minute; the black hole keeps draining past it, for no mass.

---

## Collapse

When meltdown phase 2 runs out, the core collapses.

```
crater radius = min(80, 50 + M / 10,000)          (baseExplosionRadius, massPerRadius, maxExplosionRadius)
zone radius   = clamp(500 × scale, 150, 2,000)    (zoneRadius, zoneMinRadius, zoneMaxRadius)
fallout       = min(zone radius, 500)             (falloutRadius)
```

| Mass at collapse | Crater | Zone | Fallout |
|---|---|---|---|
| 10,000 | 51 | 250 | 250 |
| 40,000 | 54 | 500 | 500 |
| 160,000 | 66 | 1,000 | 500 |
| 300,000 | 80 (cap) | 1,369 | 500 |
| 640,000+ | 80 | 2,000 (cap) | 500 |

The zone is a sphere centered on the crater floor. Inside it, gravity is 40% (`gravityMultiplier`). It takes 8 stabilized ore nodes to close (`stabilizationNodes`); each one shrinks the radius by an equal share of what's left.

### Black Hole Bomb

```
blast radius = min(150, 60 + M / 25)              (bomb.baseRadius, bomb.massPerRadius, bomb.maxRadius)
zone radius  = as above, but for twice the bomb's mass
```

1,000 mass gives a 100-block blast. 2,250 or more hits the 150 cap.
