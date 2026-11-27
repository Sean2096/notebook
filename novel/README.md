# AI 写小说探索

本文件夹是 AI 辅助小说创作的专门工作区，与 `notes/`、`demos/` 笔记体系分开。已安装的创作类 skill 位于 [.agents/skills/](<../.agents/skills/>),本产品会自动读取该目录。

## 已安装的 Skills

| Skill | 来源（安装量） | 定位 | 适用场景 |
| --- | --- | --- | --- |
| `novel-writer-cn` | yangsonhung/awesome-agent-skills（2.3K） | 全流程中文写作助手 | 新建小说 / 续写章节 / 角色设计 / 世界观构建 / 润色修改，自带大纲、角色卡、世界圣经等模板 |
| `chinese-novelist` | penglonghuang/chinese-novelist-skill（7.1K） | 流水线长篇创作 | 问答定题 → 大纲 + 人物档案 → 逐章连续创作（每章 3000-5000 字）→ 自动字数与质量校验；支持中断续写 |
| `novel-revision` | jwynia/agent-skills（716） | 多层级修订管理 | 已有初稿后的系统性改稿：主题 / 结构 / 文稿三层分离，追踪改动级联影响 |

## 怎么用

- **自动触发**：直接描述任务即可，如「帮我写一部都市悬疑小说」「给这个故事续写一章」「构建一个修真世界观」。
- **明确点名**：如「用 chinese-novelist 的流程写」「按 novel-revision 的方法做这轮修订」。
- 两个中文 skill 流程不同：`chinese-novelist` 适合一口气产出整本（过程少打扰）；`novel-writer-cn` 适合交互式逐步打磨。探索期建议先各试一次，留下用得顺手的。
- 作品放本目录：`novel/<书名>/`。`chinese-novelist` 会自动维护 `.chinese-novelist/` 状态目录，并在创作时启动本地「书房」预览页（`127.0.0.1:5112`，只读）。

## 候选未安装

生态里还有这些，需要时一句话即可装：

- `zenstory-ai/drama-skills@short-drama-novel-analyze`（2.1K）：长篇原著 → 竖屏短剧改编的段落功能分析。
- `wordflowlab/novel-writer-skills@romance-novel-conventions / mystery-novel-conventions`：言情 / 悬疑类型套路约定。
- `junaid18183/novel-architect-skills@novel-architect`（2.3K）：英文文学向、15 步逐节确认；默认输出写到用户主目录 `~/writing/novels/`，与本项目工作区约定不符，未装。

## 安全审查记录（skill-vetter）

- `novel-writer-cn`、`novel-revision`：纯 Markdown 指导与模板，🟢 低风险。
- `chinese-novelist`：🟡 中风险，审查通过。附带本地 Node 脚本：字数校验 / 项目校验（仅读写项目文件）、书房本地服务（仅绑定 `127.0.0.1:5112`、页面只读）、Windows 目录选择弹窗（`powershell.exe`，仅 Windows 生效）。已确认无对外网络请求、无凭据 / 环境变量窃取、无混淆代码。
