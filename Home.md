# Masteri's Black Hole Energy

A NeoForge 1.21.1 mod about running a reactor built around a captive black hole: spin its accretion disc for power, keep it stable, and deal with the dark energy zone if it collapses.

The in-game **Reactor Manual** (Patchouli) covers how to build and play. This wiki goes further: the exact maths behind the reactor and how the mod talks to other mods.

## Pages

- **[Reactor Structure](Reactor-Structure)**: where every block goes (ring, stabilizers, axial stabilizers, Venting Lance, Bending Laser), block counts, and how finished pieces assemble into 3D machines.
- **[Reactor Calculations](Reactor-Calculations)**: power output, spin, resonance, wobble, stability, ring stress, mass, liquids, faults, stacked failures, countdown speed, collapse and zone sizes, all with the config keys that change them.
- **[ComputerCraft](ComputerCraft)**: the `bhe_reactor` peripheral for CC: Tweaked, every method, and an example auto-controller.
- **[Mod Interactions](Mod-Interactions)**: Forge Energy (RF), redstone (comparators and the Reactor Redstone Port, Create's Redstone Links), CC: Tweaked, Sable, JEI and Patchouli.
- **[Configuration](Configuration)**: every server config option, with its default and range.

## Numbers on these pages

Every number assumes the **default server config** (`config/masteris_bhe-server.toml`, or a world's own copy in `<world>/serverconfig/`). Where a number comes from the config, the key is given in `code`, so you can work out what changes on your server.

Times are in game ticks (20 per second) unless they say otherwise. Power is in RF (Forge Energy), and "RF/t" is RF per tick.
