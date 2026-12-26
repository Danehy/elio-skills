# elio-skills

**English** | [简体中文](#简体中文)

A small collection of agent skills, distilled from daily real-world use of a personal AI agent. None of these were written in a vacuum: each one was forged by actual tasks, actual failures, and actual corrections — then generalized so anyone running an agent (Muse, Codex, or any skill-based agent runtime) can use them.

## Skills

| Skill | What it does |
|---|---|
| [repo-vetting](skills/repo-vetting/) | A five-step workflow for evaluating an open-source repo/skill before adopting it: identify what it really is, diff against your current stack, scan for security red flags, do the cost accounting (including "value depends on placement"), then reach one of four verdicts — adopt / distill / shelve / release. Includes capability-alignment and bundled-asset checks, cheap-model pre-screening for batch vetting, and a proactive merge-and-distill method for keeping your skill shelf lean. |
| [qa-self-check](skills/qa-self-check/) | A pre-delivery QA checklist for your own agent's work — UIs, pages, scripts, scheduled jobs, documents. Focused on *usability* bugs (entry semantics, scroll/gesture isolation, layout hierarchy, state lifecycle, data integrity, light/dark modes), not security vulnerabilities. Includes pre-build hard gates (hard-constraints list, horizontal sweep, spec sections, risk tiers) and verification discipline (evidence gate, recurrence escalation, three-state reporting). Verdicts are PASS / HOLD only. |
| [brain-tidy](skills/brain-tidy/) | A recurring 24-check maintenance pass for a personal agent: ledger reconciliation, doc dedup, staleness scan, backup coverage, capability gaps, failure retrospectives, memory-size audit, convention landing audit, and scripted workspace checks. Report first, merge/delete only after the user approves. |

Each skill is published in English and Simplified Chinese (`SKILL.md` / `SKILL.zh-CN.md`), with identical content.

## How these skills are maintained

Each skill here is the **public edition** of a privately used one. The private edition may contain personal workflows and project-specific cases; the public edition keeps the method and anonymized lessons only. If a skill improves in daily use, the public edition is updated from the private one — never the other way around.

## Provenance

These skills stand on the shoulders of the open-source community: ideas were cross-checked against many public projects, and each skill file keeps a provenance note where a specific source shaped a section. If you spot your project's idea here without credit, open an issue and it will be fixed.

## License

MIT — see [LICENSE](LICENSE). (The license text is the canonical English version; a Chinese summary is included in the Chinese section below for convenience only.) Individual skills may carry additional attribution notes in their own files; bundled third-party material is never included.

---

## 简体中文

[English](#elio-skills) | **简体中文**

这里收集的技能，都来自一个个人 AI agent 的日常实战：被真实任务磨过、被失败教训敲打过，再脱敏、通用化之后发布。它们不是凭空写出来的说明书——每一条规矩背后都有一件真事。任何在用 agent（Muse、Codex 等技能型 agent 运行时）的人都可以直接拿去用。

## 技能清单

| 技能 | 干什么 |
|---|---|
| [仓库验货 repo-vetting](skills/repo-vetting/) | 在采用一个开源仓库/技能之前的五步验货流程：看清它是什么、与现有能力对照、安全扫描、算成本账（包括「价值由位置决定」的用法账），最后四选一——采用／提炼／备用／放生。另含能力对位与附带资产检查、批量验货的廉价模型初筛、主动触发的同类技能融合方法。 |
| [自家质检 qa-self-check](skills/qa-self-check/) | 交付自家成品之前的检查清单，覆盖界面、页面、脚本、定时任务与文档。查的是功能与体验 bug（入口语义、滚动手势隔离、主次布局、状态生命周期、数据口径、昼夜双模式），不是安全漏洞。另含开工硬门（硬约束清单、横扫预检、规格四节、风险分档）与验收纪律（证据门、复发升级、三态汇报）。结论只有 PASS / HOLD。 |
| [大脑规整 brain-tidy](skills/brain-tidy/) | 每 10 天给个人 agent 做一趟二十四查体检对账：台帐、去重、陈旧、备份、能力缺口、翻车复盘、记忆体积、约定落地、脚本体检。先出方案，用户点头才合并删除。 |

每个技能都有英文版与简体中文版（`SKILL.md` / `SKILL.zh-CN.md`），内容一致。

## 维护方式

本仓每个技能都是某个在用技能的**公开版**。自家版可以包含个人工作流与具体项目案例；公开版只保留方法与匿名化的教训。技能在日常使用中改进时，公开版从自家版脱敏导出更新——永不反向。

## 出处

这些技能站在开源社区的肩膀上：想法与许多公开项目交叉验证过；某个具体来源塑造了某一节的，技能文件里都留了出处说明。如果你发现自己项目的想法出现在这里却没有署名，请开 issue，会立即补上。

## 许可证

MIT —— 见 [LICENSE](LICENSE)（许可证正文以英文为准，本节中文仅为大意说明）。个别技能文件里可能另有署名说明；本仓从不打包任何第三方素材。
