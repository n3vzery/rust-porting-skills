# Contributing

Thank you for helping keep **Rust Porting Skills** focused, accurate, and portable.

## Skill structure

Every skill lives at `skills/<skill-name>/` and contains:

- `SKILL.md` — concise YAML frontmatter (`name`, `description`) and operational workflow.
- `references/` — deeper checklists, tables, or pitfalls loaded on demand.
- `evaluations/scenarios.md` — at least four concrete behavioral scenarios.

Do not add executable tools, runtime servers, or unrelated templates without explicit agreement.

## Naming conventions

- Use lowercase hyphenated names for skill directories and frontmatter `name` fields.
- Frontmatter `name` must exactly match its directory name.
- Use clear, lowercase hyphenated filenames inside `references/` and `evaluations/`.

## Progressive disclosure

Keep `SKILL.md` concise and actionable so agents can apply the workflow without reading large reference walls every turn. Place detailed tables, checklists, and worked examples inside `references/`.

## Evidence-based recommendations

- Separate observed facts from inferences, assumptions, and unknowns.
- Never claim compatibility, safety, or performance improvements without reproducible evidence.
- Avoid absolute statements about which language, runtime, or FFI boundary is universally faster or safer.

## Evaluation scenario requirements

Each skill's `evaluations/scenarios.md` should cover at least:

1. One normal successful case.
2. One missing-evidence case.
3. One misleading-success case.
4. One adversarial engineering edge case.

Each scenario must specify the user request, available evidence, expected behavior, expected output, and failure conditions.

## Numerical example verification

Any hexadecimal floating-point bit pattern, rounding example, or conversion boundary added to a skill must be independently verified using IEEE-754 arithmetic (for example, a small script using exact binary32/binary64 operations). Do not rely on mental base-10 arithmetic.

## Relative link validation

Use relative Markdown links inside the repository so skills remain portable when copied individually. Before submitting a change, verify every link resolves to an existing file and no empty files exist.

## Material and dependency restrictions

- Do **not** include proprietary code, copyrighted third-party skill text, private project names, absolute local machine paths, commit hashes from private repos, credentials, or sensitive data.
- Keep documentation self-contained with zero external runtime or build dependencies.
