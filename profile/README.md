# open-lists

Curated lists of software, websites and services, kept as one JSON file per project. Anyone can
propose a project with a pull request. After a maintainer merges it, the project also gets a page
in the [NKS Hub catalog](https://katalog.nks-hub.cz), and the list's README links to that page.

## Lists

| List | What it collects | Open source only | Stars |
|---|---|---|---|
| [awesome-czech-slovak](https://github.com/open-lists/awesome-czech-slovak) | Software, websites and online services created by people and companies from Czechia and Slovakia. | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-czech-slovak?style=flat) |
| [awesome-dev-tools](https://github.com/open-lists/awesome-dev-tools) | Developer tools that work across languages: command line, Git, API clients, databases, containers, tunnels, linters and debugging aids. | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-dev-tools?style=flat) |
| [awesome-local-dev](https://github.com/open-lists/awesome-local-dev) | Local web development environments, MAMP and XAMPP alternatives and the tools that run next to them. | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-local-dev?style=flat) |
| [awesome-mcp-servers](https://github.com/open-lists/awesome-mcp-servers) | Open-source Model Context Protocol servers, grouped by what they give an AI client access to. | yes | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-mcp-servers?style=flat) |
| [awesome-open-source-apps](https://github.com/open-lists/awesome-open-source-apps) | Open-source apps for everyday use on macOS, Windows, Linux, Android and iOS. | yes | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-open-source-apps?style=flat) |
| [awesome-php](https://github.com/open-lists/awesome-php) | Open-source PHP frameworks, libraries and tools, with the Nette ecosystem covered in depth. | yes | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-php?style=flat) |
| [awesome-privacy-analytics](https://github.com/open-lists/awesome-privacy-analytics) | Web and product analytics that work without cookies or run on your own server, with the SDKs and tools around them. | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-privacy-analytics?style=flat) |
| [awesome-windows-to-mac](https://github.com/open-lists/awesome-windows-to-mac) | Tools that bring Windows habits to macOS for people who switched from a PC. | no | ![Stars](https://img.shields.io/github/stars/open-lists/awesome-windows-to-mac?style=flat) |

## Tools

| Repository | Purpose | Stars |
|---|---|---|
| [list-kit](https://github.com/open-lists/list-kit) | Entry checks, catalog publishing, README generator and the workflows every list calls. Node.js 22, no dependencies. | ![Stars](https://img.shields.io/github/stars/open-lists/list-kit?style=flat) |

## Add a project

1. Pick the list whose scope fits the project and read its `AGENTS.md`. It describes the file
   format and the rules, for people and for coding agents.
2. Add `entries/<slug>.json` in a fork. One file is one project.
3. Open a pull request with at most 3 entries. The `Check` workflow validates the files and
   reports each problem together with the fix.
4. A maintainer reviews and merges. Nothing is merged automatically.

After the merge a workflow publishes the entry to the NKS Hub catalog and regenerates the list's
README, so nobody edits a README by hand. Catalog editors add the Czech and Slovak text there.

If the project is yours, say so in the pull request. Own projects are welcome; undisclosed
self-promotion and pull requests generated in bulk are closed.

## Licence

List data is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The
code of list-kit is released under the MIT License.
