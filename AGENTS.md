# AGENTS.md

Instructions for contributors and AI coding agents working on the Bedatty-Engineering organization profile repository.

## Purpose and scope

This special `.github` repository contains organization-wide community files and the public organization profile. Keep changes focused on contribution guidance, issue and pull request templates, governance, and related community material. Do not treat it as an application or as a catalog of all organization repositories.

## Working rules

- Read the relevant community policy before changing it; keep linked guidance consistent.
- Treat the license table as a heuristic for personal projects, not legal advice or an automatic license for repositories.
- Preserve accessibility, concise language, and links to canonical policies.
- Keep issue forms and pull request templates aligned with the contribution process.
- Check relative links and rendered Markdown after edits.
- Do not add organization secrets or expose private repository details in public files.

## README standard

Keep the root README short and specific to this repository. Explain the purpose, the community files it owns, and where maintainers can find the detailed policies. Use a small Mermaid diagram with emoji labels only when it clarifies how GitHub applies organization defaults. Do not add a catalog of organization repositories.

## Validation

- Check Markdown formatting and links changed by the PR.
- Confirm organization profile content is in `profile/README.md`.
- Confirm community and contribution references point to existing files.

## README footer

- End the repository README with the shared Bedatty Engineering footer from the organization README (this repository's `README.md`). Keep it identical across repositories.
- Do not add a separate `Credits` section just to repeat Bedatty Engineering ownership or maintainer attribution. Keep license and copyright notices in their own section.

## Workflow naming

- Put repository maintenance in `.github/workflows/routine.yml`, including labels, stale item handling, merged-branch cleanup, and manual backmerge when the repository uses backmerge lanes.
- Keep this file as a thin caller of `modules-hub` at the repository tier.
- Do not name consumer workflows `self-*`; that prefix is reserved for `modules-hub` internal entrypoints. Name other workflows after their purpose.
