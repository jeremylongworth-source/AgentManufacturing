![AgentManufacturing by PMGate: reusable workflows for manufacturing teams](assets/agentmanufacturing-banner.jpg)

# AgentManufacturing

A faster machine does not always make a faster line. AgentManufacturing gives
AI agents structured methods to look at the whole operation, compare the
evidence, and prepare decisions for a qualified reviewer. It covers production
planning, quality, reliability, safety, documentation, and other manufacturing work.

[Get started](https://github.com/jeremylongworth-source/AgentManufacturing/wiki/Getting-Started)
· [Browse the skill catalogue](https://github.com/jeremylongworth-source/AgentManufacturing/wiki/Skill-Catalogue)
· [Sponsor AgentManufacturing](#sponsor-agentmanufacturing)

## Choose a starting point

| Job | Start here |
| --- | --- |
| Find where a line is losing throughput | [Identify a manufacturing bottleneck](skills/family-01-fundamentals/identify-manufacturing-bottleneck/SKILL.md) |
| Build a production-planning or quality workflow | [Professional skillsets](https://github.com/jeremylongworth-source/AgentManufacturing/wiki/Professional-Skillsets) and the [role index](skillsets/index.json) |
| Match methods to Canadian requirements | [Jurisdiction and safety](https://github.com/jeremylongworth-source/AgentManufacturing/wiki/Jurisdiction-and-Safety) |
| Understand what has been checked | [Validation and evaluation](https://github.com/jeremylongworth-source/AgentManufacturing/wiki/Validation-and-Evaluation) |

The library has **159 distinct skills in 20 families** and **18 professional
skillsets with 38 workflows**. Canadian jurisdiction overlays are separate
from generic methods. Sector specializations are planned; no sector
requirement packages are implemented.

## Try a worked example

[**Watch: Your Factory Is Running Slowly. But Where Is the Real Bottleneck?**](https://www.youtube.com/watch?v=5mUMkIy8JlM)

This PMGate example compares three simulations of a fictional production line.
Notice the difference between a machine’s nominal capacity and the line’s
output. The video illustrates a method; it does not establish a real plant’s
root cause or authorize an operating change.

## Get started

Clone the public development repository, then resolve a production-planning
workflow from the repository root:

```bash
git clone https://github.com/jeremylongworth-source/AgentManufacturing.git
cd AgentManufacturing
python scripts/resolve-skillset.py production-planner horizon-plan
```

Use the returned `REFERENCES_RESOLVED` paths to inspect the selected skill
files before applying the methods in your agent host. The resolver lists
references; it does not install or execute skills, verify host compatibility,
or assess your evidence. Follow [Using a Skill](https://github.com/jeremylongworth-source/AgentManufacturing/wiki/Using-a-Skill)
for a walkthrough.

## Release and validation

This is a **public development library**, not a stable v1 release. The
[release-candidate audit](docs/development/AM-33-release-candidate-audit.md)
records the remaining evidence and qualified-review gates.

Run `python scripts/validate-all.py` to check the repository. CI runs
validation with Python 3.14 on Linux and Windows. The 243 expected routing
cases and assisted, self-reviewed evaluations do not establish independent
model reliability. Baseline comparisons, repeated trials, and multi-turn
robustness testing remain separate.

## Scope and limitations

The skills support analysis and qualified handoffs. They do not authorize
machine operation, isolation, restart, safety-circuit changes, engineering
signoff, product release, or legal conclusions. Do not bypass safeguards or
fabricate records. Keep source date, jurisdiction, units, missing evidence, and
review authority visible. See the [safety boundary model](docs/architecture/safety-boundary-model.md)
and [source standard](docs/architecture/source-standards-standard.md).

## Repository guide

| Location | Purpose |
| --- | --- |
| [skills/](skills/) | Atomic skills and task-specific references |
| [skillsets/](skillsets/) | Role workflows and the [canonical composition contract](skillsets/composition-contract.json) |
| [specializations/registry.json](specializations/registry.json) | Planned sector coverage |
| [tests/](tests/) | Scenarios, synthetic fixtures, and evaluation evidence |
| [docs/wiki/](docs/wiki/) | Maintained Wiki source |
| [ROADMAP.md](ROADMAP.md) and [CHANGELOG.md](CHANGELOG.md) | Development status and changes |

There are 161 package directories for 159 distinct skills because two
historical duplicates remain traceable. Use canonical paths for new references.
Some YAML files use JSON syntax for dependency-free parsing.

## Contributing and reporting

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md).
Use [SECURITY.md](SECURITY.md) for sensitive vulnerabilities and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community concerns. Do not post
credentials or confidential plant records in public issues. AgentManufacturing
is [MIT licensed](LICENSE); third-party references retain their own rights.

## Sponsor AgentManufacturing

If your team uses AgentManufacturing to compare process evidence or prepare
better review handoffs, sponsorship helps maintain the work behind it:
checking sources, broadening calculation and routing fixtures, and creating
worked examples that make the methods easier to evaluate.

[**Sponsor AgentManufacturing on GitHub**](https://github.com/sponsors/jeremylongworth-source)
· [Explore the PMGate ecosystem](https://pmgate.ai/)
