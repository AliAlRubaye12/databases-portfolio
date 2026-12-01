# Ali Al Rubaye — HSBI Databases Portfolio

My personal portfolio for the **Databases** class at HSBI (Hochschule Bielefeld).
Everything I do in this class — module tasks, measurements, queries, and reflections — is documented here,
with links to my pod mates' work where we split tasks.

Course workbook: [hsbi-databases-10d](https://github.com/iotempire/iotempire-teaching/tree/main/full-classes/hsbi-databases-10d) ·
[syllabus](https://github.com/iotempire/iotempire-teaching/blob/main/full-classes/hsbi-databases-10d/syllabus.md)

Author: Ali Al Rubaye ([@AliAlRubaye12](https://github.com/AliAlRubaye12))

My Task Pod:
- Sandali, [portfolio link](https://github.com/SANDYstm/databases-portfolio-1)
- Felix Kofie Tamakloe, [portfolio link](https://github.com/Kofitama05/databases-port1)

Our Project Team (two pods merged) for the final project:
- <name>, [portfolio link](https://github.com/USERNAME/databases-portfolio)
- <name>, [portfolio link](https://github.com/USERNAME/databases-portfolio)

Our team final project repository is _(to be created)_.

My personal profile and expectations are [here](Module01/README.md#task-personal-profile).

## Table of Contents

- [Module 1: Introduction and Local-First](Module01/README.md),
  [Reflection 1](Reflections/ref01.md)
- [Module 2: Data Contracts & Reading Legacy Schemas](Module02/README.md),
  [Reflection 2](Reflections/ref02.md)
- [Module 3: LLM-Assisted SQL & Query Profiling](Module03/README.md),
  [Reflection 3](Reflections/ref03.md)
- [Module 4: Data Integrity, Constraints & Edge Triggers](Module04/README.md),
  [Reflection 4](Reflections/ref04.md)
- [Module 5: Normalization vs. Denormalization](Module05/README.md),
  [Reflection 5](Reflections/ref05.md)
- [Module 6a: The Analytical Engine (DuckDB)](Module06a/README.md),
  [Reflection 6a](Reflections/ref06a.md)
- [Module 6b: Polyglot Persistence & the Decision](Module06b/README.md),
  [Reflection 6b](Reflections/ref06b.md)
- ...

## Running the code

The environment is reproducible with [uv](https://docs.astral.sh/uv/): Python is pinned in
[`.python-version`](.python-version) and every library is locked in [`uv.lock`](uv.lock).

```bash
uv sync
uv run uv-check.py
```
