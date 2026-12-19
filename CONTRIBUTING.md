# Contributing

Contributions should keep **Rust Porting Skills** small, direct, and usable without extra tooling.

## Layout

Each skill lives at `skills/<skill-name>/` and contains:

- `SKILL.md`: YAML frontmatter (`name`, `description`) and the operational workflow.
- `references/`: detailed checklists, tables, or worked examples.
- `evaluations/scenarios.md`: at least four concrete behavioral scenarios.

Do not add executable tools, servers, or unrelated templates without discussing it first.

## Naming and scope

- Use lowercase hyphenated names for skill directories and frontmatter `name` fields; the two must match.
- Use lowercase hyphenated filenames in `references/` and `evaluations/`.
- Keep `SKILL.md` short so agents do not load long reference material when they do not need it. Put detailed tables and worked examples in `references/`.

## Writing standards

- Base claims on concrete evidence. Separate observed facts from inferences and unknowns.
- Do not assert that a language, runtime, or FFI boundary is universally faster or safer.
- Skip filler, slogans, and marketing phrasing. Write direct instructions and describe real failure modes.

## Evaluation scenarios

Each `evaluations/scenarios.md` should include at least:

1. A normal successful case.
2. A missing-evidence case.
3. A misleading-success case.
4. An adversarial edge case.

Each scenario needs the user request, available evidence, expected behavior, expected output, and failure conditions.

## Numerical examples

Verify any hexadecimal float bits, rounding cases, or conversion bounds with actual IEEE-754 arithmetic (for example, a short Python script using binary32/binary64). Do not calculate them by hand in base 10.

## Links and material checks

- Use relative Markdown links so individual skill directories keep working when copied elsewhere.
- Check that all links resolve and no files are empty.
- Do not include proprietary code, third-party skill text, private project names, local absolute paths, private commit hashes, credentials, or personal data.
- Keep documentation self-contained with zero runtime or build dependencies.
