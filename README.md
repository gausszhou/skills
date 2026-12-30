# Skills For Gauss Zhou

A collection of reusable AI assistant skill prompts for software engineering workflows. Each skill is a `SKILL.md` file that instructs an AI coding assistant on how to behave in a specific scenario.

```bash
npx skills@latest add gausszhou/skills
```

Forked from [mattpocock/skills](https://github.com/mattpocock/skills). Browse online at [skills.sh](https://skills.sh/gausszhou/skills).

`security-audit` is a fork of [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT, see [its LICENSE](skills/security-audit/LICENSE)), based on commit `b76cf16` (2026-12-09). The fork removes the six-phase workflow, makes `quick` the default tier, and caps one batch at 24 agents; the differences are recorded in [UPSTREAM.md](skills/security-audit/UPSTREAM.md).

## Skills

| Skill | Origin | Language | Description |
|---|---|---|---|
| [code-review](skills/code-review/SKILL.md) | upstream | Chinese | 双轴评审固定点以来的改动——标准（仓库成文规范与 Fowler 坏味道基线）与规格（是否忠实实现最初的 issue），并行评审、分开报告。 |
| [domain-modeling](skills/domain-modeling/SKILL.md) | upstream | Chinese | 构建并打磨项目的领域模型——术语表、统一语言与架构决策记录（ADR）。 |
| [grilling](skills/grilling/SKILL.md) | upstream | Chinese | 对用户进行无情盘问，逐一压力测试方案或设计的每个分支决策。 |
| [grill-me](skills/grill-me/SKILL.md) | upstream | Chinese | `grilling` 技能的委托封装，直接触发一次盘问会话。 |
| [grill-with-docs](skills/grill-with-docs/SKILL.md) | upstream | Chinese | 结合 `grilling` 与 `domain-modeling`——边访谈边产出 ADR 与术语表。 |
| [handoff](skills/handoff/SKILL.md) | upstream | Chinese | 将当前对话精简为一份交接文档，供其他代理接手继续工作。 |
| [retro](skills/retro/SKILL.md) | upstream | Chinese | 复盘编码会话，按严重程度提出改善代理工作环境的建议。 |
| [security-audit](skills/security-audit/SKILL.md) | fork | English | 源码安全审计——按 48/24/12 文件三档分批审查、二次检查、跨 unit 汇总；默认 `quick`，单批 ≤24 个子代理，不执行目标代码。 |
| [takeover](skills/takeover/SKILL.md) | original | Chinese | 读取交接文档并接手上一代理的工作，保持交接链不断。 |
| [to-spec](skills/to-spec/SKILL.md) | upstream | Chinese | 将已有讨论整理为规格，确认测试接缝后发布到项目 issue 跟踪器。 |
| [to-tickets](skills/to-tickets/SKILL.md) | upstream | Chinese | 将计划或规格拆成带阻塞依赖的纵向任务，确认后发布到跟踪器或本地文件。 |
| [use-appimage](skills/use-appimage/SKILL.md) | original | Chinese | AppImage 的安装、运行与集成——应用菜单入口、开机自启与故障排查。 |
| [use-linux-app](skills/use-linux-app/SKILL.md) | original | Chinese | Linux 桌面应用的安装、桌面/Dock 集成与验收——安装包结构、StartupWMClass、Wayland 截图与进程陷阱。 |
| [writing-for-agents](skills/writing-for-agents/SKILL.md) | upstream | Chinese | 为代理编写技能和指导文档：组织上下文、设计完成标准、精简指令。 |

**Origin 含义**

- `original` — 本仓库原创，fork 父仓库中不存在对应技能。
- `upstream` — 源自 [mattpocock/skills](https://github.com/mattpocock/skills) 的中文译本；上游对应位置为 `skills/engineering/` 与 `skills/productivity/` 目录。其中 `handoff` 改了交接文档存放位置（`.tmp/handoff`）、`domain-modeling` 后来整篇重译、`grilling` 已与上游改版分叉；`to-spec` 和 `to-tickets` 改为从项目配置或用户处确定 issue 跟踪器与标签。
- `vendored` — 第三方技能整包引入，未做修改，版权与许可见各自目录。
- `fork` — 第三方技能的分叉，保留原版权与许可证；与基线的差异（删了什么、改了什么、怎么同步）见技能目录下的 `UPSTREAM.md`。


