# Open Robot Skill Factory

**Official website:** [Open Robot Skill Factory](https://open-robot-skill-factory.pages.dev/) · **Companion website:** [Robot Demand Atlas](https://robot-demand-atlas.pages.dev/)

An evolving, evidence-linked occupational knowledge library for embodied AI, robotics research and AI agents.

Our goal is to make occupational knowledge discoverable, structured and continuously refreshed before general-purpose robots become common. This is a public **research library**, not a robot control framework, safety certification, or guarantee of real-world competence.

## Public library

| Specialty | Research notes | Status |
| --- | ---: | --- |
| [Cook / culinary knowledge](library/cook/SKILL.md) | 4 | Initial research pilot |
| [Gardener / garden research](library/gardener/SKILL.md) | 6 | Initial research pilot |
| [Document digitization / record preservation](library/document-digitization-clerk/SKILL.md) | 1 | Initial research pilot |
| [Librarian / collection preservation](library/librarian/SKILL.md) | 3 | Initial research pilot |
| [Recycling sorter / material research](library/recycling-sorter/SKILL.md) | 3 | Initial research pilot |
| [Warehouse worker / inventory research](library/warehouse-worker/SKILL.md) | 4 | Initial research pilot |
| [Strawberry harvesting / horticultural research](library/strawberry-harvesting-worker/SKILL.md) | 7 | Initial research pilot |
| [Floor-cleaning worker / routine care research](library/floor-cleaning-worker/SKILL.md) | 11 | Initial research pilot |
| [Livestock worker / cattle welfare observation](library/livestock-worker/SKILL.md) | 12 | Initial research pilot |

Each machine-readable registry ([Cook](library/cook/skills.json), [Gardener](library/gardener/skills.json)) contains concise research notes, source URLs, publisher identities, jurisdiction, evidence identifiers and source hashes. Each last-run report ([Cook](library/cook/last-run.json), [Gardener](library/gardener/last-run.json)) records the check timestamp, accepted and rejected candidates, and unavailable sources. See [metrics.json](metrics.json) for the current totals, and [dated snapshots](history/) and [schema](schema/skill-registry-v0.1.json) for the data structure.

## How to use this knowledge

- Discover a specialty and inspect its `skills.json` registry.
- Read each note together with its source evidence and limitations.
- Recheck the underlying source and its jurisdiction before relying on it.
- Treat all records as research references. Every record is marked non-executable. Physical robotic execution requires separate validation, appropriate equipment, supervision and an independent safety case.

Examples of research topics in the pilot include kitchen hygiene, cross-contamination, cooking verification, cold storage, receiving checks, inventory record reconciliation, strawberry maturity and quality observation, floor-surface care and occupational hazard recognition, cattle housing and non-clinical welfare observation. The library does not provide operational robot instructions.

## Growth and transparency

The first depth milestone is 1,000 distinct evidence-backed reference notes per specialty, progressing toward several thousand. This is a target, not a current claim. The project aims to expand across occupations and track meaningful growth: specialties with released content, distinct evidence-linked notes, independently labeled publishers, reviewed proposals, rejected proposals, freshness and successful updates. A queued occupation is not a completed skill. Candidate content is not verified physical performance. The private candidate occupation queue now includes 849 titles, of which 844 remain unpublished; these are not knowledge records or validated robot capabilities. This service uses the ESCO classification of the European Commission (adapted occupation selection; see [ESCO](https://esco.ec.europa.eu/)).

The initial benchmark (2027-01-01) ran in a separate research environment: 4 rule-corroborated notes, 4 source pages and 2 publishers; 3 AI proposals rejected, none accepted. Eight software tests passed. This is a pilot, not a fully autonomous professional skill factory yet. Automated publication is being established.

## Search and integration

For AI agents and developers, begin with [llms.txt](llms.txt), the data schema and the specialty registry. Use machine-readable paths rather than scraping rendered pages. This repository contains released research data and public documentation; the underlying collection, orchestration, review and publication engine is maintained separately.


## Contact and collaboration

Have a suggested occupation, reliable source, integration idea, correction, or research partnership? [Contact the project through GitHub Issues](https://github.com/neksigalas/open-robot-skill-factory/issues/new) or [browse existing discussions and requests](https://github.com/neksigalas/open-robot-skill-factory/issues). For a professional inquiry, open an issue titled **Collaboration inquiry** and describe your organization and the goal; do not post private contact details or confidential information publicly. Maintained by [neksigalas](https://github.com/neksigalas).

## Rights and limitations

Public visibility does not grant an unrestricted commercial license. Third-party sources retain their respective rights; use only as permitted. No robotics performance or food-safety certification is claimed. Consult the original authoritative sources, applicable rules and qualified professionals for actual physical tasks.

Related topics: robot skills library, occupational knowledge, embodied AI, AI agents, robotics research, evidence provenance, machine-readable skill registry, culinary knowledge.
