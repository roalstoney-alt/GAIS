# Contributing

GAIS uses an RFC + Sprint workflow.

## RFC Track

RFCs decide changes to the standard. Use `Templates/rfc-template.md` and store accepted proposals in `RFC/`.

## Sprint Track

Sprints implement the accepted standard. Each sprint MUST update:

- Relevant standard documents
- Project DNA
- Knowledge Asset Register
- Changelog

## Codex Execution Principles

Every Pull Request MUST pass the following checks:

| Check | Required |
| --- | --- |
| Solves a real user problem | Yes |
| Preserves future extension points | Yes |
| Avoids irreversible architecture | Yes |
| Reuses existing capability | Yes |
| Preserves decision history | Yes |
| Follows open standard principles | Yes |
| Supports global deployment | Yes |
| Preserves evidence chain | Yes |
| Is investment ready | Yes |
| Updates Project DNA | Yes |
| Updates Knowledge Asset Register | Yes |

## Documentation Rules

- Prefer Markdown source documents for reviewability.
- Keep diagrams in `.drawio` format.
- Keep spreadsheet sources in `.csv` or `.xlsx` depending on required formulas.
- Every template MUST include assumptions, evidence, owner, version, and update history.

## Naming Convention

- Use lowercase kebab-case for source files.
- Use uppercase for canonical root documents.
- Use `GAIS-{capacity}` for reference models, for example `GAIS-5`.
- Use ISO dates in records: `YYYY-MM-DD`.

## Versioning

GAIS uses semantic standard versioning:

- Major: incompatible standard change.
- Minor: backward-compatible standard extension.
- Patch: clarification, template correction, or non-breaking improvement.
