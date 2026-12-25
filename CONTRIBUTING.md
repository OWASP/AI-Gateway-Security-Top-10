# Contributing to the OWASP AI Gateway Security Top 10

Thank you for helping improve this project. All contributors are credited in [tab_acknowledgements.md](tab_acknowledgements.md).

## Ways to Contribute

- **Propose a precedent:** a public advisory in an AI gateway product that fits an existing risk.
- **Improve a risk page:** clearer descriptions, better checklists, prevention guidance and scenarios.
- **Challenge the list:** propose new categories, merges and ranking changes with evidence.
- **Review:** comment on open pull requests and issues.

## Evidence Rules

1. Every precedent links to a **public** advisory. Accepted sources are vendor advisories, GitHub Security Advisories, CVE records and PYSEC entries.
2. State the product, identifier and severity exactly as published. Do not infer severity.
3. Summarize only behavior the advisory describes. Do not add impact the advisory does not state.
4. Do not submit undisclosed vulnerabilities. Report them to the vendor first.

## Style

- One risk per file, under the year folder, named `AIGNN-YYYY-Title-With-Hyphens.md`.
- Keep the section order used by existing risk pages.
- Write in plain, precise English with short sentences and concrete examples.
- Write certain statements. Avoid hedging words.
- Use American English spelling.
- Link CWEs to cwe.mitre.org and advisories to their canonical page.

## Issue Forms

- [New precedent](https://github.com/OWASP/AI-Gateway-Security-Top-10/issues/new?template=1-new-precedent.yml): propose a public advisory for a risk.
- [Risk page change](https://github.com/OWASP/AI-Gateway-Security-Top-10/issues/new?template=2-risk-page-change.yml): propose a change to a risk page with evidence.
- [Checklist pilot report](https://github.com/OWASP/AI-Gateway-Security-Top-10/issues/new?template=3-checklist-pilot-report.yml): report results from a real gateway assessment.

## Process

1. Open an issue with the matching issue form. Comment on an existing issue when one already covers it.
2. Fork the repository and create a branch.
3. Submit a pull request that references the issue.
4. A project leader reviews and merges.

## Community

- [#project-ai-gateway-top-10](https://owasp.slack.com/archives/C0D0C15S6KW) on OWASP Slack. New to OWASP Slack? [Get an invite](https://owasp.org/slack/invite).
- [YouTube channel of the project leaders](https://www.youtube.com/@peachycloudsecurity)

## Code of Conduct

All contributors must follow the [OWASP Code of Conduct](https://owasp.org/www-policy/operational/code-of-conduct).
