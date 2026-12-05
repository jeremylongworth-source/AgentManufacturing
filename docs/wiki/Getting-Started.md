# Getting Started

Start with an offline, low-risk task and synthetic inputs. AgentManufacturing
is a public development library; neither resolving a skill nor passing
repository tests establishes live operating readiness.

## Watch a worked example

[**Your Factory Is Running Slowly. But Where Is the Real Bottleneck?**](https://www.youtube.com/watch?v=5mUMkIy8JlM)
follows a fictional three-station line. Use it to compare machine capacity,
throughput, and waiting inventory, not to infer a real factory’s root cause.

Read the [bottleneck skill](https://github.com/jeremylongworth-source/AgentManufacturing/blob/main/skills/family-01-fundamentals/identify-manufacturing-bottleneck/SKILL.md).
On a synthetic case, ask for candidate constraints, evidence for and against
each, and missing data to collect. Keep any operating change outside the exercise.

## Resolve and review a workflow

With Git and Python available, clone the repository and run:

```bash
git clone https://github.com/jeremylongworth-source/AgentManufacturing.git
cd AgentManufacturing
python scripts/resolve-skillset.py production-planner horizon-plan
```

A `REFERENCES_RESOLVED` result lists canonical files to inspect. Read the
selected `SKILL.md` files and only the references needed for the job.
This is not an agent installer. Use [Using a Skill](Using-a-Skill) to decide
what evidence and human review the task needs.

## Run repository checks

```bash
python scripts/validate-all.py
python scripts/validate-public-readiness.py --require-ready
```

These are repository checks, not independent model trials or a production
approval. For failures, use [FAQ and Troubleshooting](FAQ-and-Troubleshooting);
for covered and planned sectors, see [Sector Specializations](Sector-Specializations).
