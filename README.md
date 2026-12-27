# 每日认知拓展 · Daily Cognitive Expansion

一个可复用的 Agent Skill，帮助 AI 结合你已有的知识与近期思考，每天选择一个你可能还没有接触、但能通过适当引导理解的概念。

## 适合谁

- 想拓展知识边界、而不只是追热点或刷信息流的人。
- 希望用轻量阅读理解陌生领域，并联系自己的工作或生活的人。
- 已经在和 AI 交流，希望把对话中的真实问题转化为学习机会的人。

它不是百科问答、新闻日报、专业课程或自动诊断工具；也不保证读完就掌握。

## 工作方式

1. 根据可用的学习记录和近期对话选择一个有意义的新概念，避免重复。
2. 先讲具体例子，再解释机制、跨学科联系和适用边界。
3. 核查关键事实和一手或权威来源，明确区分证据与推论。
4. 留下三道理解题，分别检验主动回忆、机制理解和新情境迁移。
5. 按自愿反馈调整难度；如有授权，可把文章与真实反馈保存到学习日志。

默认中文、每天一篇、5–8 分钟阅读；也可以按需调用，不要求每天打卡。

## 使用示例

> 请用每日认知拓展 Skill，根据我们最近的对话，为我选一个今天值得学的新知识。不要选我已经学过的，附可靠来源和三道理解题。

如果还没有对话历史，可以补充自己熟悉的领域和最近的兴趣；技能不会凭空声称了解你。

## 安装

### WorkBuddy
下载 [WorkBuddy 独立技能 ZIP](https://github.com/alajojo/daily-cognitive-expansion/raw/main/daily-cognitive-expansion-workbuddy-0.1.0.zip)（不是 GitHub 的源码 ZIP），打开「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，按界面导入和启用。新建对话，输入上面的调用示例。实际导入、识别和自动触发取决于 WorkBuddy 版本，需在自己的客户端验证。

### Codex
将 `daily-cognitive-expansion/` 文件夹放到用户或项目受支持的 Skills 目录，例如 `~/.agents/skills/` 或项目 `.agents/skills/`。在新的对话中输入 `$daily-cognitive-expansion` 或上述示例；在支持 Skills 自动选择的环境下，相关任务也可能按描述自动触发。以客户端实际发现和执行为准。

### 其他兼容 Agent Skills 的工具
按平台的 Skill 导入方法使用包含 `SKILL.md` 的目录。支持联网、对话历史、定时任务或笔记同步与否因平台而异。本技能不包含凭据、个人路径或自动发消息的权限。只有支持独立定时任务的工具，且用户明确配置了日程，才能自动每天运行。

## 灵感来源

受 [数字生命卡兹克 (@khazix0918) 于 2026 年 12 月 23 日分享的 X 帖子](https://x.com/khazix0918/status/2135563695250092493) 启发，其核心思想是基于维果茨基的最近发展区，利用 AI 主动探索此前未形成的兴趣和知识盲区。这里是依据实际使用场景独立整理的 Skill，而非原帖 Prompt 的复制。

## Files

- `daily-cognitive-expansion/SKILL.md`: Skill entrypoint and trigger description.
- `daily-cognitive-expansion/references/record-format.md`: Optional Markdown logging and scheduling guidance.
- `daily-cognitive-expansion/agents/openai.yaml`: Optional Codex interface metadata.

## License

MIT. Attribution links are retained; the original X post is not included or relicensed.
