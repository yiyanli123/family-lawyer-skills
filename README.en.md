# Family Lawyer Skills

[中文](README.md) | [Trust & Safety](TRUST.en.md) | [Contributing](CONTRIBUTING.en.md)

Chinese-first legal triage instruction sets for mainland China users. This repository is designed for Codex Skills and can also be used by Claude Code, Cursor, Windsurf, Cline, Roo Code, and other agent apps that can read repository-level Markdown instructions.

> Legal safety note: this repository does not replace a licensed lawyer, police, courts, arbitration bodies, or government authorities. If there is immediate danger, violence, coercion, unlawful detention, or other urgent safety risk, call `110` first.

## Recommended Repository Name

For compatibility with GitHub URLs, shells, and developer tools, it is better to use pinyin rather than Chinese characters in the repository name.

Recommended:

```text
jiating-lvshi-skills
```

## Suggested GitHub Description

```text
面向中国大陆用户的家庭法律分流 skills，适用于 Codex、Claude Code、Cursor、Windsurf、Cline、Roo Code 等 agent 工具。
```

## Version

| Skill | Language | Best for |
| --- | --- | --- |
| `family-lawyer-zh` | Simplified Chinese | Mainland China household legal problems, evidence preservation, police/legal-aid/complaint/arbitration/litigation routing |
| `family-lawyer-en` | English | English interaction for mainland China legal-routing questions |

## What It Does

- Helps users quickly sort household legal problems by urgency
- Checks safety risk and deadline risk before ordinary procedure advice
- Suggests what evidence to preserve first
- Helps route users to the right official path, such as `110`, `12348`, `12315`, `12333`, `12368`, mediation, arbitration, or litigation

## Installation

```bash
cp -R family-lawyer-zh ~/.codex/skills/
cp -R family-lawyer-en ~/.codex/skills/
```

Then restart Codex or reload skills.

## Use With Codex

```text
Please use family-lawyer-en to help me figure out what to do first in this mainland China legal dispute, whether I should call police, seek legal aid, complain, mediate, arbitrate, or sue, and what evidence I need to preserve.
```

```text
请使用 family-lawyer-zh，帮我判断这类中国大陆法律纠纷现在最该做什么，是否需要报警、申请法律援助、调解、仲裁或起诉，以及证据该怎么保留。
```

## Other Agent Apps

Use:

- `CLAUDE.md`
- `AGENTS.md`
- `family-lawyer-en/SKILL.md`
- `family-lawyer-zh/SKILL.md`
- relevant files under the matching skill's `references/`

## Trust And Contribution

- [Trust & Safety](TRUST.en.md)
- [Contributing](CONTRIBUTING.en.md)
