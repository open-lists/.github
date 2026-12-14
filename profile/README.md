<p align="center">
  <img src="https://raw.githubusercontent.com/open-lists/.github/main/profile/logo.svg" width="96" height="96" alt="open-lists logo">
</p>

<h1 align="center">open-lists</h1>

<p align="center">
  Curated lists of software, websites and services, kept as one JSON file per project.<br>
  A pull request adds a project. After a maintainer merges it, the project gets a page in the
  <a href="https://katalog.nks-hub.cz/en/">NKS Hub catalog</a>.
</p>

<p align="center">
  <a href="https://github.com/open-lists/list-kit/actions/workflows/test.yml"><img src="https://github.com/open-lists/list-kit/actions/workflows/test.yml/badge.svg" alt="list-kit tests"></a>
  <a href="https://creativecommons.org/publicdomain/zero/1.0/"><img src="https://img.shields.io/badge/list%20data-CC0--1.0-lightgrey" alt="List data: CC0-1.0"></a>
  <a href="https://github.com/open-lists/list-kit/blob/main/LICENSE"><img src="https://img.shields.io/badge/tools-MIT-blue" alt="Tools: MIT"></a>
  <a href="https://katalog.nks-hub.cz/en/"><img src="https://img.shields.io/badge/catalog-katalog.nks--hub.cz-101828" alt="Catalog"></a>
</p>

## Lists

### Development

| List | What it collects | Entries | Open source only | Stars |
|---|---|---|---|---|
| [awesome-php](https://github.com/open-lists/awesome-php) | PHP frameworks, libraries and tools, with the Nette ecosystem covered in depth. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-php/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | yes | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-php?style=flat) |
| [awesome-dev-tools](https://github.com/open-lists/awesome-dev-tools) | Developer tools that work across languages: command line, Git, API clients, databases, containers, linters and debugging aids. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-dev-tools/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-dev-tools?style=flat) |
| [awesome-local-dev](https://github.com/open-lists/awesome-local-dev) | Local web development environments, MAMP and XAMPP alternatives and the tools that run next to them. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-local-dev/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-local-dev?style=flat) |
| [awesome-mcp-servers](https://github.com/open-lists/awesome-mcp-servers) | Model Context Protocol servers, grouped by what they give an AI client access to. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-mcp-servers/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | yes | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-mcp-servers?style=flat) |

### Apps and desktop

| List | What it collects | Entries | Open source only | Stars |
|---|---|---|---|---|
| [awesome-open-source-apps](https://github.com/open-lists/awesome-open-source-apps) | Apps for everyday use on macOS, Windows, Linux, Android and iOS. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-open-source-apps/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | yes | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-open-source-apps?style=flat) |
| [awesome-windows-to-mac](https://github.com/open-lists/awesome-windows-to-mac) | Tools that bring Windows habits to macOS for people who switched from a PC. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-windows-to-mac/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-windows-to-mac?style=flat) |

### Web and regional

| List | What it collects | Entries | Open source only | Stars |
|---|---|---|---|---|
| [awesome-privacy-analytics](https://github.com/open-lists/awesome-privacy-analytics) | Web and product analytics that work without cookies or run on your own server, with the SDKs and tools around them. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-privacy-analytics/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-privacy-analytics?style=flat) |
| [awesome-czech-slovak](https://github.com/open-lists/awesome-czech-slovak) | Software, websites and online services created by people and companies from Czechia and Slovakia. | ![Entries](https://img.shields.io/github/directory-file-count/open-lists/awesome-czech-slovak/entries?type=file&extension=json&label=&style=flat&color=3DDC97) | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-czech-slovak?style=flat) |

### Tooling

| Repository | Purpose | Stars |
|---|---|---|
| [list-kit](https://github.com/open-lists/list-kit) | Entry checks, catalog publishing, README generator and the workflows every list calls. Node.js 22, no dependencies. | ![Stars](https://img.shields.io/github/stars/open-lists/list-kit?style=flat) |
| [.github](https://github.com/open-lists/.github) | This page, the default issue forms and the code of conduct. | ![Stars](https://img.shields.io/github/stars/open-lists/.github?style=flat) |

## How an entry gets published

| Step | Done by | What happens |
|---|---|---|
| 1. Pull request | contributor | Adds or edits `entries/<slug>.json` in one list. |
| 2. Check | workflow, read-only token | Validates the file against the schema, compares it with the other entries, opens the project's address and asks the GitHub API whether the repository exists, is archived or has moved, and which licence it states. Each problem is reported with its fix. |
| 3. Merge | maintainer | Reviews and merges. Nothing is merged automatically. |
| 4. Publish | workflow on `main` | Sends the whole list to the catalog. The catalog creates the new page, links entries it already knows and hides an entry whose file was deleted. |
| 5. Links | bot | Writes the catalog links into the list's `README.md` and `catalog.lock.json`. |

The publish workflow signs in with a short-lived GitHub Actions identity token, so no secret is
stored in any repository. A weekly run checks every address again and opens an issue when a
project went away or was archived.

## Add a project

1. Pick the list whose scope fits the project and read its `AGENTS.md`. It describes the file
   format and the rules, for people and for coding agents.
2. Add `entries/<slug>.json` in a fork. One file is one project:

   ```json
   {
     "name": "gmail-cli",
     "url": "https://nks-hub.cz/reference/repo-gmail-cli",
     "repository": "https://github.com/nks-hub/gmail-cli",
     "description": "Command-line client for Gmail and Google Calendar that reads, searches, sends and organizes mail, with JSON output for scripts and a standalone binary.",
     "kind": "software",
     "section": "command-line",
     "tags": ["email", "calendar", "json", "automation", "czech"],
     "license": "MIT",
     "platforms": ["windows", "macos", "linux", "cli"]
   }
   ```

   An entry can have an icon: add the project's official icon as `icons/<slug>.png`, a square PNG
   of 128 to 512 px and at most 102400 bytes, and the catalog shows it as the project's logo. For
   your own project you can add up to 6 screenshots in `images/<slug>/` and list them in `images` of
   the entry. A longer text for the catalog page, 200 to 6000 characters of Markdown in English, goes
   to `descriptions/<slug>.md`.

3. Open a pull request with at most 3 entries and say how you relate to the project.
   [awesome-dev-tools#1](https://github.com/open-lists/awesome-dev-tools/pull/1) added this
   project, including one failed check and its fix.
4. A maintainer reviews and merges. Nothing is merged automatically.

Entries are written in English. Catalog editors add the Czech and Slovak text in the catalog.

Own projects are welcome when the pull request says so. Undisclosed self-promotion and pull
requests generated in bulk are closed.

## Report a problem

Each list has two issue forms: `Problem with an entry` for a dead address, an abandoned project or
a wrong description or licence, and `New section, tag or list` for proposals. Projects are added
with a pull request, not an issue.

## Licence

List data is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The
code of list-kit is released under the MIT License. Icons and images in the lists belong to
their projects and are covered by neither.

## Contact

Write to dev@nks-hub.cz. The lists are maintained by [NKS Hub](https://github.com/nks-hub).
