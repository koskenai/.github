<p align="center">
  <a href="https://kosken.ai"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
    <img alt="Kosken: autonomous on-call for Linux fleets. kosken.ai" src="banner-light.svg" width="100%">
  </picture></a>
</p>

Kosken is an LLM harness for incident response on Linux fleets. Kosken watches your Linux servers, opens an incident when a signal fails, and writes a root cause report with evidence. If a fix is needed, it can run only a recipe from the catalog that Kosken signs.

Free for up to 5 machines. Every machine starts in audit mode: Kosken reads and reports, and changes nothing. Start at [kosken.ai](https://kosken.ai).

## Open source tools

| Tool | What it does | License |
|------|--------------|---------|
| [mytuner](https://github.com/koskenai/mytuner) | Tuning advice for MySQL, MariaDB and Percona Server. A Go port of MySQLTuner-perl. | GPL-3.0-or-later |
| [pgtuner](https://github.com/koskenai/pgtuner) | Tuning advice for PostgreSQL 14 to 18. | Apache-2.0 |

Both tools are one binary each. They only read from the server and they never change a setting.

## Community

- Questions, ideas and help about Kosken and its tools: [Kosken Community](https://github.com/orgs/koskenai/discussions).
- Bugs in Kosken: [Report a bug](https://github.com/koskenai/community/issues/new/choose).
- Bugs in mytuner or pgtuner: the issues of each repository.
- Security problems: [SECURITY.md](https://github.com/koskenai/.github/blob/main/SECURITY.md).
- Contact: support@kosken.ai.
