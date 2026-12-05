# Mod Interactions

| Mod | Needed? | Version | What it adds |
|---|---|---|---|
| [Patchouli](https://modrinth.com/mod/patchouli) | **Required** | 1.21.1-93+ | The in-game Reactor Manual |
| [CC: Tweaked](https://modrinth.com/mod/cc-tweaked) | Optional | 1.120+ | The `bhe_reactor` peripheral |
| Sable | Optional | 2.0.6+ | Black holes pull and tear apart moving block structures; zones give them low gravity |
| [JEI](https://modrinth.com/mod/jei) | Optional | 19.0+ | Info pages for things that aren't crafted; hides the debug tools |

The optional integrations load only when their mod is installed. Without them nothing breaks, and the features below are simply missing.

---

## Power: Forge Energy (RF)

The reactor works with any mod that uses NeoForge's energy capability (Forge Energy / RF): Mekanism, Thermal, Powah, Immersive Engineering, Create addons and others.

### Getting power out

**Reactor Ports** are the reactor's power connections. A Reactor Port can replace any Ring Frame block in the containment ring, as many as you like.

- While the disc spins (stable, warning, shutting down, pre-meltdown or meltdown), each port **pushes** up to **2,000,000 RF/t into each neighbouring machine or cable** (`portPushPerSide`), on all six sides.
- Ports also allow **pulling**: a cable or machine that extracts can take power from the core's buffer at any time.
- Ports don't push into other Reactor Ports.
- A port works once the reactor is formed. Ports link to their core every couple of seconds, so ones you add to a running reactor start working on their own.
- The stabilizers' own draw (2,000 RF/t each, see [Stabilizer power](Reactor-Calculations#stabilizer-power)) is taken before the ports get anything.

The core's buffer holds 1,000,000,000 RF.

### Putting power in

Ignition costs **50,000,000 RF** (`ignitionEnergy`). Feed it in through any Reactor Port: every port accepts power into the core's buffer.

The **Bending Laser** has its own power input. It sits in the ring's north-east beam port tunnel (12 east, 12 north of the core), so connect its cable from outside the ring, on its east or north face. At 100% it fires 200,000 RF/t into the black hole (see [Reactor Calculations: laser bending](Reactor-Calculations#2-laser-bending)).

**Hawking Cells**, from the Event Horizon, make 256 RF/t each (`hawkingCellRf`).

---

## Redstone

A **comparator** reading a Reactor Port gives the core's **stability** as a signal:

```
signal = round(stability / 100 × 15)
```

| Stability | Signal |
|---|---|
| 100% | 15 |
| 50% (warning starts below this) | 8 |
| 20% (pre-meltdown below this) | 3 |
| 0% | 0 |

An unformed or unlinked port gives 0. The signal updates once a second.

A simple alarm: comparator out of a port, into a redstone torch or a comparator in subtract mode set against a threshold, to light a lamp or ring a bell when stability falls under 50%.

### Reactor Redstone Port

For anything beyond stability, use a **Reactor Redstone Port** (crafted from a Reactor Port, 2 comparators, 2 quartz and 4 redstone). Place it anywhere within 32 blocks of the core (`consoleLinkRadius`), like a console. **Use it** to pick what it does; sneak-use goes back. It lights up while its signal is on, and it's also a [computer peripheral](ComputerCraft).

On a reading channel it puts its signal out of **every side** (for redstone dust, repeaters and comparators alike), updated 5 times a second:

| Channel | Signal |
|---|---|
| Stability | 0–100% as 0–15 (the same as a Reactor Port's comparator) |
| Ring stress | 0–100% as 0–15 |
| Spin | \|rpm\| / (2 × safe) × 15: the safe limit (4,000 rpm) is 7–8, 8,000 rpm is 15 |
| Resonance efficiency | 0–100% as 0–15 (0 without the axial stabilizers) |
| Wobble | \|wobble\| as 0–15 (15 at the tipping point) |
| Mass | M / (2 × M₀) × 15: 8 at the 40,000 ignition minimum, 15 at 80,000 |
| Stored charge | empty to full buffer as 0–15 |
| Countdown left | 15 when a countdown starts, down to 1 as it runs out; 0 when there isn't one |
| Reactor state | 0 offline, 1 stable, 2 shutting down, 4 warning, 6 disc stall, 7 fault, 10 pre-meltdown, 13 meltdown phase 1, 15 phase 2 |
| Alarm | 15 while anything sounds the alarm (stall, fault, pre-meltdown, meltdown), muted or not |
| Alarm sounding | as Alarm, but 0 while the console's alarm is muted |
| Failures going on | how many: the current one plus every one running underneath |
| Unpowered stabilizers | how many (0–6) |
| Overcharged breakers | how many (0–4) |

On a control channel it takes redstone **in**: each time a signal comes on, it presses a console button.

| Channel | Each pulse |
|---|---|
| VENT control | presses VENT: one pulse arms the Venting Lance, a second within 5 seconds fires it |
| SCRAM control | presses SCRAM |
| Alarm mute control | mutes the alarm, or turns it back on |

It's plain 0–15 redstone, so anything that carries redstone works with it: **Create's** Redstone Links carry the signal across your base, Nixie Tubes show the number, and an Analog Lever or Redstone Link can drive the control channels.

---

## CC: Tweaked

The reactor is a peripheral (`bhe_reactor`) on the Reactor Core, every Reactor Port, Reactor Redstone Ports and the Control Console. It can read everything the console shows and press every button.

Full method list and an example controller: **[ComputerCraft](ComputerCraft)**.

---

## Sable (and mods built on it, like Create: Aeronautics)

Sable simulates moving block structures ("sub-levels", such as ships). With it installed:

- **The black hole pulls them in.** A running reactor pulls any sub-level within its reach toward the core, as a physics force. It reels them in at **20 m/s at most** rather than flinging them. The reach is the same as for ordinary blocks, and it grows as the reactor fails (12.5 blocks while running, up to 48 in meltdown phase 2; see [Pull and tearing](Reactor-Calculations#pull-and-tearing)).
- **It tears them apart.** Blocks are torn off a sub-level one at a time, nearest first, by the same rules as the ground. They fly into the black hole and become mass. Beyond the ring this needs `destroyBlocks` on, just like the terrain. This needs `pullBlocks` on.
- **Dark energy zones give them low gravity.** Inside a zone, a sub-level gets the zone's gravity (40% by default, `gravityMultiplier`), the same as players and mobs.

You may see `Failed to apply tag physics properties. Unknown block: create:flywheel` in the log when Sable runs without Create. That message comes from Sable and is harmless.

---

## JEI

JEI already shows every crafting and smelting recipe. The mod adds **information pages** for everything you get some other way:

- the Reactor Core and how a reactor is built and run
- the Containment Box and catching a black hole
- Research Recordings
- dark energy zones and what comes out of them
- the mobs and their drops
- the Event Horizon, its materials and its ruins

It also **hides the creative-only debug tools** from the item list.

---

## Patchouli

The **Reactor Manual** is a Patchouli book, which is why Patchouli is required. It has the building guides, with multiblock previews you can project into the world, plus operation, safety and Event Horizon chapters.

On the formulas in this wiki, the manual only gives the rules of thumb. This wiki has the exact numbers.
