# Changelog

## 0.5.9 — 2026-12-14

- Ship the standard Apache-2.0 license text so GitHub detects it.
- Refresh grip to v0.4.4 and the termcolor stack to its license-fix releases.

## 0.5.8 — 2026-11-20

- Support Lean v4.36.0.

## 0.5.7 — 2026-11-20

- Adopt Lean v4.36.0 and refresh Grip to v0.4.3.
- Breaking: `given` is a keyword in Lean 4.36, so the `Err` constructor fields named `given`
  are now `input`.

## 0.5.6 — 2026-10-24

- Refresh Grip to v0.4.1.
- Lay out declarations one binder group per line.

## 0.5.5 — 2026-09-09

- Refresh the terminal stack and document the contribution policy and package problem.

## 0.5.4 — 2026-09-08

- Support Lean v4.33.1 and refresh first-party dependencies.
- Clarify AI-assisted development.

## 0.5.3 — 2026-08-13

- Add the standard review guidance to the README.
- Pin every first-party dependency to its newest released tag.

## 0.5.2 — 2026-08-13

- Publish the dependency-graph README cleanup.

## 0.5.1 — 2026-08-12

- Adopt Lean v4.33.0 and precommit-lean v0.1.6.

## 0.5.0 — 2026-08-11

- Preserve optional and variadic positional arguments in generated usage.
- Expose structural path-completion metadata instead of relying on display names.
- Add command examples to generated help.
- Expose Argus command cursor context for interactive completion adapters.
- Make the readme test executable safe when invoked without sample arguments.
