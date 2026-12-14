# Contributing to open-lists

This file applies to every repository of the organization that has no `CONTRIBUTING.md` of its own.

## Lists (`awesome-*`)

Each list keeps one JSON file per project in `entries/` and, optionally, a long description in
`descriptions/`, the project's official icon in `icons/` and images in `images/`. To add or correct a project, open a pull request that
changes those files. The list's `AGENTS.md` holds the file format, the rules the check enforces and
the command that runs the check on your machine.

- A pull request from outside the organization holds at most 3 entries and changes only files in
  `entries/`, `descriptions/`, `icons/` and `images/`.
- `README.md`, `catalog.lock.json` and `stats.json` are written by a bot. Do not edit them.
- If the project is yours, say so in the pull request.
- Pull requests generated in bulk are closed without review.

To report a dead address or a wrong description without sending the fix, open an issue in the
list. To propose a new section or a new list, open an issue as well; `list.json` is changed by the
maintainers.

## Tools (`list-kit`)

[list-kit](https://github.com/open-lists/list-kit) holds the checks, the publishing scripts and
the shared workflows. It needs Node.js 22 and has no dependencies.

- Run `node --test` before you open a pull request; add a test for every change in behaviour.
- A new tag is one line in `data/tags.json`: `"code": "English name"`, in alphabetical order.
- Commit messages follow Conventional Commits, for example `fix: accept SPDX ids with a plus sign`.

## Conduct and licences

The [code of conduct](CODE_OF_CONDUCT.md) applies in all repositories. List data is released under
CC0 1.0 and the code of list-kit under the MIT License; by contributing you agree to the licence of
the repository you contribute to. Icons and images belong to their projects
and CC0 does not apply to them.
