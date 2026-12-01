# The novel's three suns: what the physics says

Liu Cixin's *The Three-Body Problem* (2008; English translation by Ken Liu, 2014) sets its alien civilization on a planet with three suns. This note asks two things. Does the book give enough to work out what the orbits looked like? And does what it describes hold up physically?

**Short answer:** the book doesn't give enough to reconstruct the orbits. It does give enough to test them. The pattern of eras it describes is real physics. How long that pattern goes on is not. And the real star system it names behaves completely differently.

Both setups discussed here are in the simulator: **Three suns, one planet** and **Real α Centauri**. The statistics come from `tools/novel-survey.js`, which anyone can rerun (see [Method](#method)).

*Spoilers:* only the premise and setting of the first book.

---

## What the book describes

The book describes the planet almost entirely from its inhabitants' point of view, mostly through an in-story virtual-reality game:

- **Stable eras.** The planet circles one sun in a steady orbit. Days and seasons are regular, and civilization can grow.
- **Chaotic eras.** One or both of the other suns comes close and disrupts the orbit. Sunrises are erratic, with scorching heat or deep cold. The inhabitants survive by "dehydrating" until conditions improve.
- **Flying stars.** Suns so far away they look like stars. Two flying stars mean a stable era is coming. Three mean extreme cold, because all three suns are far away.
- **Cycles.** Civilization after civilization rises in a stable era and is wiped out in a chaotic one. Nobody can predict when an era will end, which is the "three-body problem" of the title.
- **Location.** The system is α Centauri, the nearest star system to the Sun and a real triple.

## What can't be recovered

The book gives no masses, distances, periods or era lengths. A qualitative description like this fits infinitely many orbital configurations, so **the actual orbits can't be reconstructed**. What we can do is ask which kinds of system would produce what the book describes, and whether such a system could last.

## Finding 1: the eras are real physics

The book's stable era, orbiting one sun with two flying stars in the sky, is a precise physical condition. It's the planet being gravitationally bound to one sun while the other two are far enough away that their tidal pull is small. The simulator uses exactly that to decide when an era is stable (see [Method](#method)). "Three flying stars" is the planet on a wide swing away from all three suns, with sunlight collapsing.

Run the simulator's *Three suns, one planet* and that's what happens:

![Three suns, one planet at t ≈ 58 years: the era band shows the first three stable eras around Sun 1 (amber), separated by hatched chaotic eras; sunlight swings yearly in the third](three-suns.png)

| Years | What happens | Sunlight (× Earth's) |
|---|---|---|
| 0–8 | Stable era around Sun 1, nearly circular orbit | 1.0–1.1 |
| 8–12 | Chaotic era | |
| 12–19 | Stable era around Sun 1 | 0.8–1.4 |
| 19–39 | Chaotic era, 20 years long | |
| 39–50 | Stable era around Sun 1, but the orbit is now stretched (eccentricity 0.8) | 0.3–20 every year |
| 50–60 | Chaotic era | |
| 60–66 | Stable era around Sun 1, orbit still stretched (eccentricity 0.7) | 0.3–14 every year |
| 66–94 | Chaotic era, then the planet is **thrown out of the system** | |

During the chaotic eras, sunlight ranges from **0.004 to 75 times what Earth gets**: deep freeze to sterilizing heat. So the book's pattern is what a planet among three comparable suns does: stable eras of about a decade, broken by chaotic eras of several years to a few decades, with temperature extremes.

The run adds something the novel glosses over: **stable doesn't mean habitable.** The first two stable eras are Earth-like. After the 20-year chaotic era, though, the planet is back in a regular, predictable orbit that is very elongated. Every year it swings from a third of Earth's sunlight to twenty times it.

Nothing in this run collides, so it plays out the same with or without the collision model (see the caveat below).

The details are as unpredictable as the novel says. Start the same system with Sun 1 moved slightly:

| Sun 1 moved by | What happens to the planet |
|---|---|
| 150 km | Same story: thrown out at 93.9 years instead of 94.1 |
| 15,000 km | Still there after 150 years |
| 150,000 km | Falls into a sun at 75 years |
| 1.5 million km | Thrown out at 30 years |

All four share the first two stable eras, about 18 years, before they diverge. In the simulator, set the shadow offset to 10⁻⁶, 10⁻⁴, 10⁻³ or 10⁻² and press S to follow the shadow.

## Finding 2: it doesn't last

That run was picked as **one of the best of 400**. The typical case is much shorter.

**The experiment:**
- 400 random systems of three suns (1.0, 0.9 and 0.8 solar masses), spread over 6–16 AU, gravitationally bound.
- An Earth-mass planet starts on a circular orbit 1 AU from one of the suns.
- Each run goes up to 150 years.

**A caveat that matters: the model is flat.** In a plane, bodies can't pass above or below each other, so close encounters, and therefore collisions, are far more common than in real 3D space. In the default survey, two suns collided and merged in 107 of the 400 systems (median 4 years in), and 90 planets fell into a sun. Both numbers are inflated.

So I ran the survey twice: once with collisions, and once with point masses that can never collide, where planets can only be lost by ejection. A real three-dimensional system would land between the two.

| | With collisions | Point masses |
|---|---|---|
| Planet thrown out | 223 | 310 |
| Planet fell into a sun | 90 | — |
| Planet still there after 150 years | 86 | 84 |
| Not finished (step budget) | 1 | 6 |
| **Median planet lifetime** | **13.5 years** | **19.8 years** |
| Lost within 10 years | 42% | 36% |
| Lost within 25 years | 61% | 56% |
| Lost within 50 years | 72% | 68% |
| Lost within 100 years | 77% | 75% |
| Lost within 150 years | 78% | 78% |

**How many stable eras did lost planets get?** Counting eras longer than 1.5 years:

| Stable eras before loss | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 8 |
|---|---|---|---|---|---|---|---|---|
| With collisions (313 lost) | 156 | 105 | 39 | 7 | 4 | 1 | 1 | 0 |
| Point masses (310 lost) | 165 | 94 | 33 | 7 | 8 | 2 | 0 | 1 |

In both versions, about half never had a stable era longer than 1.5 years, and only about 1 in 20 had three or more. The book needs dozens of cycles at least.

**Why it ends so fast.** Each close pass by a second sun is a gamble: the planet might stay with its sun, switch to the other one, be flung out, or (with collisions) fall in. The planet only gets a few of those gambles before one goes against it. Usually **the planet was gone while all three suns were still together**: 248 of 313 lost planets with collisions, and 297 of 310 with point masses.

**The planets that survived** mostly did so because the chaos stopped or hadn't finished yet. Three-body systems of stars break up on their own: one star is flung out, or (with collisions) two merge, leaving a pair. With collisions, 68 of the 86 survivors were in systems that had already broken up like that. Their final eras:

| Survivors' final era | With collisions | Point masses |
|---|---|---|
| Stable, around one sun | 51 | 32 |
| Stable, around a pair of suns | 10 | 7 |
| Still chaotic when the 150 years ran out | 25 | 45 |

A planet that survives the breakup ends up in **one stable era forever**, which is the opposite of the novel's cycles. The ones still chaotic at 150 years face the same odds as before.

**On timescale:** Newtonian gravity has no built-in scale. Spread everything 10 times wider and every time goes up about 30-fold (10^1.5), so "13 to 20 years" depends on the 6–16 AU spacing I chose. What doesn't change with scale is **how many** stable eras a planet gets. I didn't test the separate question of whether a much wider system with the planet still at 1 AU could do better. I'd expect the gamble at each close pass to stay much the same.

## Finding 3: α Centauri is the wrong kind of triple

The real α Centauri is a **hierarchical** triple, a close pair plus a distant third star. That's the stable kind.

| | Value | Source |
|---|---|---|
| α Cen A | 1.133 M☉, 1.52 L☉ | mass: Pourbaix & Boffin 2016; luminosity: Kervella et al. 2017 (interferometry) |
| α Cen B | 0.972 M☉, 0.50 L☉ | same |
| A–B orbit | period 79.91 yr, eccentricity 0.524, 11–36 AU apart | Pourbaix & Boffin 2016 (semi-major axis 23.8 AU from Kepler's third law) |
| Proxima | 0.12 M☉, about 13,000 AU away (near the far end of its orbit), period ≈ 550,000 yr | Kervella, Thévenin & Lovis 2017 |

Put an Earth-like planet 1.23 AU from A, where it gets the same sunlight as Earth, and run it in the simulator's *Real α Centauri*:

![Real α Centauri at t ≈ 62 years: one unbroken stable era around A, sunlight steady at 1.00](alpha-centauri.png)

- **One stable era, for the whole run.** The simulator's tests check 200 years. Published long-term studies find planets around A stable out to roughly 2 AU (Quarles & Lissauer 2016).
- **Sunlight changes by about 1%**, from 0.99 to 1.02 times Earth's, including B's contribution.
- **B's pull on the planet is at most 0.2% of A's,** when B is closest. Proxima's is about 10⁻¹³ of A's: nothing.
- **The sky:** one sun (A). Plus B, a brilliant point roughly 150 to 1,500 times brighter than our full Moon depending on where it is in its 80-year orbit. And Proxima, a faint star of about magnitude 4.5 that you'd need a dark sky to see. (My calculations: B from its total light output at 11–36 AU; Proxima from its brightness seen from Earth, magnitude 11.1 at 1.30 parsecs, moved to 13,000 AU.)

In the novel's terms, that's a permanent stable era with **one flying star that never leaves**.

## My read

Liu got the qualitative physics of a chaotic triple right. A planet among three comparable suns really would alternate between calm eras and violent ones, with extremes of heat and cold and no way to predict the next transition. That's a better use of real dynamics than most science fiction manages.

Two things don't hold up:

1. **Duration.** The alternation can't repeat often enough for one civilization after another. A few cycles is the realistic maximum, and the usual outcome is fewer. Even within a good run, later stable eras can come with brutal yearly seasons.
2. **The star system.** α Centauri is a textbook example of the stable, hierarchical kind of triple. A planet there would be one of the calmest places in the neighbourhood.

Read charitably, the in-book game is a compressed, dramatized simulation, and the three-body problem is a metaphor for the aliens' unpredictable existence. As astrophysics, the setting would need a different, non-hierarchical triple, and even then it would only work briefly.

## Method

**Physics.**
- Newtonian point masses in a plane.
- Adaptive Dormand–Prince 5(4) integrator, relative tolerance 10⁻¹¹, no softening.
- Units: AU, solar masses, G = 1, so 2π time units is one year.
- Bodies merge, conserving mass and momentum, when they come within their combined radii. Star radius is taken as 0.00465 AU × M^0.8 (a rough main-sequence relation); the planet's radius is Earth's. Because the model is planar, this overstates collisions (see Finding 2); `--point-masses` turns them off.
- Sunlight is ΣLᵢ/rᵢ², in units of Earth's sunlight. Luminosity is M⁴ (rough main-sequence relation) of each sun's current mass for the invented suns, so a merged sun is brighter. Published values are used for α Centauri.

**Eras.** The planet's status is sampled every 0.25 time units (about 14.5 days):
- **Stable:** bound to one sun, with the other suns' tidal acceleration (2Gm·r/d³ each) totalling less than 1% of that sun's pull.
- **Stable around a pair (circumbinary):** bound to a pair of suns from more than 2.5 times their separation, with the third sun's tidal pull under 1%.
- **Chaotic:** anything else while still in the system.
- **Ejected:** unbound from the suns as a group, more than 3 times farther from their centre than the farthest sun, and moving away.
- **Fell into a sun:** merged.

A new status only becomes a new era once it has lasted 3 time units (about half a year), so brief flickers don't count. The thresholds are judgement calls. Changing them moves era boundaries, but not the main results: how short lifetimes are, and how few eras planets get.

**Random systems.**
- Suns placed uniformly in a disk 6–16 AU across.
- Velocities random, then scaled so kinetic energy is 0.3 times the potential energy's size (bound).
- Moved into the centre-of-mass frame.
- Planet on a circular orbit at 1 AU around a randomly chosen sun, at a random phase.
- Random numbers from a fixed-seed generator (Park–Miller), so the runs are reproducible.

**Reproducibility.**
- The integrator's step sequence doesn't depend on how often its state is read. The page and the survey script therefore compute identical trajectories, and the page gives the same run at any speed setting.
- Different JavaScript engines may round some math functions differently in the last digit. In a chaotic run, that can change the details after a few decades, just as the shadow copy shows.

```bash
node tools/novel-survey.js
```

```bash
node tools/novel-survey.js 400 7 150 --point-masses
```

```bash
node tools/novel-survey.js 1000 42
```

The first two reproduce the two columns above; each takes a few minutes. The third runs 1,000 systems with a different seed. Add `--json` to save every run's starting state, era list and any collisions. The *Three suns, one planet* setup is run 58165338 (its starting seed) from the default survey.

**Not modelled:**
- Three dimensions. Real orbits are tilted relative to each other. That makes collisions much rarer than in this flat model, which is why the survey is run both with and without them, but it doesn't remove the instability.
- Tides, stellar evolution, the planet's spin and climate.
- Any intervention by the inhabitants.

## Sources

The novel, the α Centauri measurements and the stability studies are listed with full citations under "The novel and α Centauri" in [REFERENCES.md](../REFERENCES.md).
