# human-like-chinese-writer

一个面向中文场景的全流程高自然度写作与存量去 AI 化（Anti-AI Tone）Agent Skill，适用于**学术论文、科研与课程实践报告、工作总结、商业方案、项目申报及深度非虚构写作**。

本技能融合了 `lieflat-less-ai-tone`（语料白名单最小改动与信息守恒）与 `humanizer-zh`（去除“无菌 AI 腔”、破除三段式与注入真实人味）两套方法论，支持**“从零起草”**与**“存量润色”**双模式，在交付前静默完成 **14 项白名单终检**与 **5 维人味校准**，直接输出干净可用的中文正文。

## 核心特性

* **双模式按需切换**：
  * **起草模式**：从逻辑骨架、真实视角与已有素材出发，起草阶段即规避套话开篇、机械“三段式”、对仗金句与职场黑话，控制长短句节奏。
  * **润色模式**：针对已有文稿执行“最小手术式”改写，严格保留原稿技术指标、核心事实、不确定性边界与未命中段落，避免整段重写导致失真。
* **语域与声线校准矩阵**：明确区分学术论文（严谨克制）、工作与商业报告（结论前置、指标驱动）、实践报告与深度非虚构（具体现场感、允许克制的第一人称视角与复杂性），既防止“一刀切口语化”，也杜绝“干净但无灵魂的百科/社论腔”。
* **事实绝对零捏造与实体豁免**：缺失数据、文献或调研案例使用 `[待补充: ...]` 占位；白名单终检明确豁免事实性实体并列与专业术语，防止误删有效信息。
* **14 项融合白名单 + 5 维内部校准**：覆盖三段式凑数、翻案腔、夸大象征拔高、肤浅点评尾句、模糊归因、虚假范围、修饰性顿号过密、相邻句同构、破折号与空泛冒号滥用、翻译腔起首、段首零回指、伪深沉收尾与情绪副词堆砌，并以直接性、节奏感、信任度、真实感、精炼度 5 维标尺静默把关。
* **默认直出成稿**：默认静默完成修订并直接交付干净正文；仅在用户明确要求时附带诊断清单或修改对比。

## 目录结构

```text
human-like-chinese-writer/
├── README.md
└── SKILL.md
```

## 安装与使用

### 1. 本地安装

将 `SKILL.md` 放入对应工具的全局或项目级技能目录中：

* **通用 Agent Skills / Antigravity / Cursor**：
  放置于项目根目录 `.agents/skills/human-like-chinese-writer/SKILL.md`（或全局技能配置目录）。
* **Claude Code**：
  放置于 `~/.claude/skills/human-like-chinese-writer/SKILL.md`（或项目内 `.claude/skills/human-like-chinese-writer/SKILL.md`）。

```bash
mkdir -p ~/.agents/skills/human-like-chinese-writer
curl -o ~/.agents/skills/human-like-chinese-writer/SKILL.md https://raw.githubusercontent.com/<你的用户名>/human-like-chinese-writer/main/SKILL.md
```

### 2. 触发示例

* **学术论文起草**：
  > “使用 human-like-chinese-writer，根据以下实验结果帮我撰写论文的‘结果与讨论’部分：[粘贴数据与核心发现]”
* **研究 / 实践 / 工作报告**：
  > “用 human-like-chinese-writer 起草一份 Q3 供应链优化阶段性复盘报告，重点说明库存周转率提升的原因与下一步计划：[粘贴要点]”
* **存量文稿最小改动润色**：
  > “用 human-like-chinese-writer 润色下面这段项目申报书背景，保留全部技术指标，去掉 AI 腔和说教感：[粘贴文本]”
* **需要查看修改明细时（可选）**：
  > “用 human-like-chinese-writer 改写这段文字，并附修改前后对比说明：[粘贴文本]”

## 致谢与参考

* 本技能的存量最小改动原则、中文句法与标点清洗参考并融合了 `lieflat-less-ai-tone` 的语料统计白名单方法论。
* 本技能的“去无菌 AI 腔”、反三段式、删金句与 5 维质量校准参考并融合了 `humanizer-zh`（基于 WikiProject AI Cleanup 总结的 AI 写作特征）的核心实践。

## License

MIT License
