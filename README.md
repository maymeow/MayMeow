<div align="center">

# Hi, I'm May 👋

**I build small, focused open-source tools: a CLI for Forgejo, Obsidian plugins, and workflows for AI coding agents.**

[![fjo](https://img.shields.io/github/v/release/maymeow/fjo?label=fjo&color=7c3aed)](https://github.com/maymeow/fjo/releases)
[![X](https://img.shields.io/badge/X-%40maymeow-000000?logo=x)](https://x.com/maymeow)
[![Blog](https://img.shields.io/badge/blog-maymeow.blog-7c3aed)](https://maymeow.blog)

</div>

I like tools that do one job well, stay out of the way, and are easy to script. Most of my recent work is about developer tooling and making AI agents useful without giving them more access than they need.

- 🛠️ **Now:** building [**fjo**](https://github.com/maymeow/fjo), a `gh`-style command-line client for Forgejo.
- 🧩 **Also:** Obsidian plugins for task IDs and for posting notes to omg.lol.
- 🤖 **Exploring:** AI coding agents with approval gates, scoped permissions, and review workflows.
- 🌱 **Open source since 2013:** PHP and .NET libraries, Docker images, and small web tools.

## 🚀 Featured projects

### [fjo](https://github.com/maymeow/fjo): Forgejo CLI

A command-line interface for [Forgejo](https://forgejo.org), designed as an alternative to GitHub CLI (`gh`): same command style, flags, JSON output and exit codes where Forgejo supports the feature, with Forgejo-native behaviour where it differs.

- Works with any number of self-hosted Forgejo instances
- Tokens live in the OS credential store, never in config files
- Stable `--json` output and predictable exit codes, so it scripts well
- Linux, macOS and Windows · MIT · no telemetry

```bash
go install github.com/maymeow/fjo/cmd/fjo@latest
fjo auth login --hostname forgejo.example.com
fjo issue list
```

📖 [Docs](https://fjo.0x0.sk/) · 🤝 [Contributing guide](https://github.com/maymeow/fjo/blob/main/CONTRIBUTING.md) · 🐛 [Issues](https://github.com/maymeow/fjo/issues)

### Obsidian plugins

| Plugin | What it does |
| --- | --- |
| [**Task ID**](https://github.com/maymeow/obsidian-task-id) | Automatically gives Markdown tasks unique IDs in the Tasks-style `🆔 identifier` format, so tools such as Morgen can track each task. It never changes an existing ID and works without the Tasks plugin. |
| [**omg.publish**](https://github.com/maymeow/obsidian-omglol-statuslog) | Posts selected text from an Obsidian note to your [omg.lol](https://omg.lol) statuslog. |

### AI agents

[**Senior Coder Agent**](https://github.com/maymeow/senior-coder-agent) is an approval-gated coding agent built on the Mistral Agents SDK. It works in an isolated sandbox with repository-scoped GitHub access, prepares tested branches and draft pull requests, and never merges or pushes to the default branch. Its skills cover code review, test strategy and systematic debugging.

Beyond that repository, I work on agent workflows and tooling: GitHub App authentication for bots, automated pull-request review, and keeping agents' permissions narrow and auditable.

## 🧰 Open-source libraries

| Project | Language | What it is |
| --- | --- | --- |
| [MayMeow.Cryptography](https://github.com/maymeow/MayMeow.Cryptography) | C# | Wrapper around the .NET cryptography library ([NuGet](https://www.nuget.org/packages/MayMeow.Cryptography/)) |
| [php-cryptography](https://github.com/maymeow/php-cryptography) | PHP | Small cryptography library for PHP, in maintenance mode |
| [license](https://github.com/maymeow/license) | PHP | Issue and validate signed licenses for PHP apps using elliptic-curve cryptography |
| [uuid](https://github.com/maymeow/uuid) | PHP | RFC 4122 version 3, 4 and 5 UUID generator |
| [excel-importer](https://github.com/maymeow/excel-importer) | PHP | Load data from Excel (.xlsx) files into objects, with simple validation |

## 🧑‍💻 Tech I work with

**Go** · **TypeScript** · **PHP** · **Python** · C# / .NET · Docker · Linux · GitHub Actions

## 🤝 Let's collaborate

I'm open to collaborating on:

- **fjo**: Forgejo CLI features, bug reports from real Forgejo instances, docs, and packaging
- **Obsidian plugins**: ideas, bug reports, and compatibility with other plugins and sync tools
- **AI agent tooling**: safe permissions, review automation, and developer workflows around coding agents
- **Small open-source projects** in Go, TypeScript or PHP

**How to start**

1. Open an issue on the project with a bug, idea, or a question.
2. For code, open a pull request. For `fjo`, please read the [contributing guide](https://github.com/maymeow/fjo/blob/main/CONTRIBUTING.md) first: one scoped change per PR, with tests.
3. Or say hi on X: [@maymeow](https://x.com/maymeow).

Bug reports and "this didn't work on my setup" issues are just as welcome as pull requests.

## 📫 Find me elsewhere

[Website](https://maymeow.com) · [Blog](https://maymeow.blog) · [X @maymeow](https://x.com/maymeow) · [GitLab](https://gitlab.com/MayMeow) · [Codeberg](https://codeberg.org/MayMeow)
