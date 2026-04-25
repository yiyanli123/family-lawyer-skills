# 家庭律师 Skills

[English](README.en.md) | [信任与安全](TRUST.md) | [贡献指南](CONTRIBUTING.md)

这是一个面向中国大陆用户的家庭法律分流指令集。它既可以作为 Codex Skill 使用，也可以被 Claude Code、Cursor、Windsurf、Cline、Roo Code 等会读取 Markdown 指令的 agent app 使用。

> 法律安全提醒：这个仓库不能替代执业律师、公安、法院、仲裁委、检察机关或行政机关。遇到人身安全风险、家暴、威胁、非法拘禁、暴力催收等紧急问题，请优先拨打 `110`。

## 仓库名称建议

为了兼容 GitHub 地址、命令行和各类工具链，**不建议使用中文字符作为仓库名**。更稳妥的做法是：

- 仓库页面内容全部中文
- 仓库名使用中文拼音

推荐仓库名：

```text
jiating-lvshi-skills
```

如果你更想突出“面向中国大陆”，也可以用：

```text
zhongguo-jiating-lvshi-skills
```

## 仓库介绍（GitHub Description）

推荐填写：

```text
面向中国大陆用户的家庭法律分流 skills，适用于 Codex、Claude Code、Cursor、Windsurf、Cline、Roo Code 等 agent 工具。
```

## 版本

| Skill | 语言 | 适合场景 |
| --- | --- | --- |
| `family-lawyer-zh` | 简体中文 | 中国大陆家庭常见法律纠纷、证据保全、报警/法律援助/投诉/仲裁/诉讼分流 |
| `family-lawyer-en` | English | 面向英文用户，但法律场景仍以中国大陆正式渠道和程序为核心 |

## 能做什么

- 帮助用户快速判断家庭法律问题的紧急程度
- 在一般程序建议前，先检查人身安全风险和期限风险
- 告诉用户优先保留什么证据
- 帮助分流到合适的官方渠道，例如 `110`、`12348`、`12315`、`12333`、`12368`
- 覆盖中国大陆家庭常见法律场景：
  - 婚姻、离婚、抚养、继承、家暴
  - 欠薪、辞退、劳动合同、社保、劳动仲裁
  - 租房押金、房东/物业纠纷
  - 消费纠纷、预付费、平台交易
  - 民间借贷、欠款、催收骚扰

## 不做什么

- 不提供正式律师代理
- 不出具最终法律意见
- 不保证胜诉
- 不提供实质刑事辩护策略
- 不提供伪造证据、转移财产、逃避执行、暴力报复等违法建议

## 安装

把你需要的 skill 目录复制到你的 Codex skills 目录：

```bash
cp -R family-lawyer-zh ~/.codex/skills/
cp -R family-lawyer-en ~/.codex/skills/
```

然后重启 Codex，或重新加载 skills。

## 其他 Agent App

这个仓库不只适合 Codex，也可以被其他 agent app 当作 Markdown 指令集使用：

- `CLAUDE.md`：给 Claude Code
- `AGENTS.md`：给通用 agent 工具
- `family-lawyer-zh/SKILL.md`：主要指令本体
- `family-lawyer-en/SKILL.md`：英文指令本体
- 对应 skill 下 `references/`：按纠纷类型拆分的法律分流细节

Claude Code、Cursor、Windsurf、Cline、Roo Code 等工具可以先读取 `AGENTS.md`，再根据语言选择 `family-lawyer-zh/SKILL.md` 或 `family-lawyer-en/SKILL.md`，然后按需加载对应 `references/` 中的相关文件。

## 如何使用

### 在 Codex 中使用

安装 `family-lawyer-zh` 后，直接这样提问：

```text
请使用 family-lawyer-zh，帮我判断这类中国大陆法律纠纷现在最该做什么，是否需要报警、申请法律援助、调解、仲裁或起诉，以及证据该怎么保留。
```

如果你希望英文交互，可以这样提问：

```text
Please use family-lawyer-en to help me figure out what to do first in this mainland China legal dispute, whether I should call police, seek legal aid, complain, mediate, arbitrate, or sue, and what evidence I need to preserve.
```

### 在 Claude Code 中使用

用 Claude Code 打开这个仓库。Claude Code 会读取 `CLAUDE.md`。然后可以这样问：

```text
请根据这个仓库里的 family-lawyer-zh 指令，帮我分流这个中国大陆家庭法律问题：……
```

### 在 Cursor、Windsurf、Cline、Roo Code 等工具中使用

用这些 app 打开仓库后，让 agent 读取：

- `AGENTS.md`
- `family-lawyer-zh/SKILL.md`
- `family-lawyer-en/SKILL.md`
- 对应语言版本下 `references/` 中的相关文件

示例：

```text
请先读取 AGENTS.md，然后使用 family-lawyer-zh/SKILL.md 和相关 references 文件，帮我分流这个中国大陆家庭法律纠纷：……
```

英文示例：

```text
Read AGENTS.md, then use family-lawyer-en/SKILL.md and relevant reference files to help triage this mainland China legal dispute: ...
```

## 提问时建议提供

- 你在中国大陆哪个省/市
- 问题类型：婚姻、劳动、租房、消费、借贷等
- 事情发生的时间线
- 对方是谁：个人、公司、平台、房东、配偶、物业、用人单位等
- 金额大概多少
- 现在手里有哪些证据
- 是否已经报警、调解、投诉、仲裁，或收到法院/仲裁通知
- 是否有未成年人、老人、残障人士或人身安全风险

## 示例

```text
请用 family-lawyer-zh 帮我判断：我老公最近反复威胁我，还摔东西，我有聊天记录和录音，但还没报警。我现在应该先报警还是先找律师？孩子还在家里。
```

```text
请用 family-lawyer-zh 帮我判断：公司拖欠我两个月工资，今天又口头让我不用来了，但没有书面通知。我现在先投诉还是先申请劳动仲裁？需要保留什么证据？
```

```text
请用 family-lawyer-zh 帮我判断：我退租后房东不退押金，说墙面有损坏，但入住和退房我都有照片视频。我现在先协商、投诉还是起诉？
```

```text
请用 family-lawyer-zh 帮我判断：朋友借了我 5 万，有转账记录和微信聊天，但没有正式借条。现在一直拖着不还，我应该先发催款通知还是直接起诉？
```

## 输出风格

这个 skill 会优先输出：

1. 法律问题类型和风险等级
2. 现在最该做的事
3. 必须先保留的证据
4. 推荐的官方或法律路径
5. 不要做什么
6. 期限和程序提醒
7. 咨询律师 / 投诉 / 仲裁 / 起诉时要准备什么

## 目录结构

```text
.
├── family-lawyer-en/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
│       ├── routing-red-flags.md
│       ├── channels-and-time-limits.md
│       ├── marriage-family-violence.md
│       ├── labor-employment.md
│       ├── housing-consumer-debt.md
│       ├── civil-procedure-evidence.md
│       └── output-patterns.md
├── family-lawyer-zh/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
│       ├── routing-red-flags.md
│       ├── channels-and-time-limits.md
│       ├── marriage-family-violence.md
│       ├── labor-employment.md
│       ├── housing-consumer-debt.md
│       ├── civil-procedure-evidence.md
│       └── output-patterns.md
├── README.md
├── README.en.md
├── TRUST.md
├── TRUST.en.md
├── CONTRIBUTING.md
├── CONTRIBUTING.en.md
├── AGENTS.md
└── CLAUDE.md
```

## 安全原则

这个仓库采用保守分流：帮助用户决定下一步，而不是替代律师或官方结论。如果问题涉及暴力、胁迫、刑事风险或人身安全，现实世界的安全行动和正式渠道优先。

更多说明见：[信任与安全](TRUST.md)。

## 贡献

欢迎提交 issue 或 pull request，尤其是：

- 更清晰的中文法律分流表达
- 更好的证据保全清单
- 更好的报警 / 法律援助 / 投诉 / 仲裁 / 诉讼分流逻辑
- 中国大陆官方渠道更新
- 更安全的边界和警示

贡献规则见：[贡献指南](CONTRIBUTING.md)。
