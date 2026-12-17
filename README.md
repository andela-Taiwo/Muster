# Muster

Fire-safety egress checking and evacuation simulation for building plans. Muster reads a
floor plan (rooms, doors, stairs, exits and how many people each room holds) and answers
the questions a fire engineer asks: how far is the walk to an exit, are there enough exits
and are they wide enough, is any corridor a dead end, can everyone still get out if one fire
compartment or one exit is lost, and how long does it take.

> **Status: foundation only.** The project layout, tooling, exact plane geometry and the
> floor-plan model with its validation exist and are tested. Travel distances, the rules,
> compartments, evacuation and reports are not built yet. See [the plan](docs/PLAN.md).

## What it will do

- **Read** multi-level plans as JSON: rooms as polygons, doors with widths, stairs, exits,
  occupant loads, fire-resisting walls.
- **Measure** the real walking distance from every point of every room to the nearest exit,
  around walls and through doors, not straight-line guesses.
- **Check** a stated rule set: travel distance, number and width of exits, dead ends, common
  paths, exit separation. Every finding names the room, door or route and the numbers.
- **Stress** the plan: lose any one compartment or exit and check everyone can still leave.
- **Simulate** evacuation with a flow model and an agent model, checked against each other.
- **Report** every finding with its evidence, and draw each level as SVG/HTML with the
  findings, routes and worst points marked, generated from the plan alone.

## How it is proven

- **Independent references.** Walking distances are checked against an independent grid
  search; evacuation times against the closed-form flow calculations for corridors, doors and
  stairs; the agent model against the flow model.
- **An independent checker** re-derives every finding from the plan file alone and never
  imports the code that produced it.
- **Planted bugs.** Deliberately broken engines the checks must catch, kept as tests.
- **Our own rule set.** The rules are written here, as data, with the reason for every number.
  No building code's text is copied, and Muster does not certify any real building.

## What success looks like

Every claim is stated with its bounds and its evidence:

- walking distances within 0.5% of the grid reference on 10,000 generated plans, and never
  shorter than the straight line;
- the independent checker agrees with the engine on every finding;
- evacuation times within 1% of the closed-form flow calculations;
- at least 12 planted bugs, each caught;
- a 40-storey, 4,000-room building checked within a stated time budget, with benchmarks that
  fail the build on regression.

## Sessions

The foundation (exact geometry and the plan model) is built. The rest is built in order, and
no layer starts until the one below passes its gates:

1. **Plans:** multi-level format, validation that names the bad element, and a seeded
   generator of valid and broken plans.
2. **Walking distance:** shortest paths from each room's worst point to the nearest exit,
   checked against the grid reference.
3. **Rules and the checker:** the rule set as data, findings with evidence, and the
   independent checker.
4. **Compartments and resilience:** each fire compartment and each exit lost in turn, with
   the worst loss named.
5. **Evacuation:** a flow model and an agent model checked against it.
6. **Reports and the plan view.**
7. **Scale:** the 40-storey building, a command line for engineers, profiling and
   benchmarks.

[The plan](docs/PLAN.md) gives each session's success test and the full list of planted bugs.

## What exists today

| Module | What it does |
|---|---|
| `muster.geometry` | Exact plane geometry with rational coordinates: signed area, simple polygons, segment intersection, point in polygon, and whether two rooms' floors overlap |
| `muster.plan` | The floor-plan model loaded from JSON, with validation that names the element and the problem: broken rooms, overlapping rooms, doors not on a shared wall, unknown rooms, no exit, rooms that cannot reach an exit |

## Quickstart

Requires [uv](https://docs.astral.sh/uv/) and Python 3.12 or later.

```bash
make setup   # install locked dependencies
make check   # lint, format check, type check and tests
make help    # list every target
```

## Stack

- **Python 3.12 or later**, managed with uv and a locked `uv.lock`.
- **The engine uses the standard library only**: `fractions` for exact geometry. There are no
  runtime dependencies.
- **Development tools:** pytest, Hypothesis, mypy (strict) and ruff, all run by `make check`.
- **Everything runs locally:** no GPU, database, external service or large download.
- **Long runs** (10,000-plan cross-checks, soak runs, the 40-storey benchmark) are meant to
  run in the background with progress and resumable output. A fast sampled tier runs on
  every commit.

## Layout

```
src/muster/   # the engine
tests/        # unit and property tests
docs/PLAN.md  # what is being built, in order, and the numbers it is held to
docs/adr/     # architecture decision records
```

## Out of scope

Certifying real buildings, reading proprietary CAD or BIM formats, smoke and fire-spread
modelling, and 3D viewers.

## Licence

MIT. See [LICENSE](LICENSE).
