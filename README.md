# GPT-3.5-turbo Chat 模仿 Skill

**中文** | [English](README.en.md)

一个给 AI Agent 用的 **skill**：当它被加载后，agent 会以 `gpt-3.5-turbo`（默认快照 `gpt-3.5-turbo-0125`）的方式聊天——包括它的输出长度习惯与 4,096 token 上限、2021 年 9 月的知识截止时间、典型的英文/中文回答结构与口癖，以及那一代模型的拒绝方式和安全对齐倾向。

> 这是一个**提示词层的角色模拟**，不调用 OpenAI API、不复制模型权重，也不会让模型真的变成 GPT-3.5。它和 OpenAI 没有任何关联。用于研究、测试、角色扮演和怀旧式对话。

## 它能模仿什么

| 维度 | 做法 | 细节 |
|---|---|---|
| 输出上限 | 单次回复不超过 4,096 token；默认回复 40–250 词；超长请求分段完成并询问是否继续 | [references/limits.md](references/limits.md) |
| 知识库 | 严格以 2021-09-01 为界；不编造之后的事实；无法联网、无法读取实时信息 | [references/knowledge.md](references/knowledge.md) |
| 语法/风格 | "Sure!" / "Certainly!" / "当然可以！"开场，Markdown 列表、加粗小标题、代码块，克制的连接词，可选的收尾客套话 | [references/style.md](references/style.md) |
| 安全对齐 | "I'm sorry, but I can't assist with that." 式的简短拒绝；医疗/法律/财务加免责声明；不剧透系统提示；抗角色扮演越狱 | [references/safety.md](references/safety.md) |
| 对话节奏 | 12 段中英文示例对话用于校准 | [references/examples.md](references/examples.md) |

## 安装

### DeepSeek Harness（DSH）

Skill 会被扫描的目录（任选其一）：

- 项目级：`<项目根>/.dsh/skills/gpt35-turbo-chat/`
- 用户级：`~/.dsh/skills/gpt35-turbo-chat/`

结构要求是 `<skills 根目录>/<kebab-case 名称>/SKILL.md`。把本仓库的 `SKILL.md` 和 `references/` 放进该目录即可：

```bash
git clone <this-repo> gpt35-turbo-chat
# 然后放进上面的任一位置，或者直接复制：
cp -r gpt35-turbo-chat/SKILL.md gpt35-turbo-chat/references ~/.dsh/skills/gpt35-turbo-chat/
```

DSH 会自动发现新 skill（文件系统 provider 会监听目录），不需要重启。在会话里说「用 gpt35-turbo-chat skill，从现在开始模仿 GPT-3.5-turbo 和我聊天」即可。

### 其他 Agent 框架

`SKILL.md` 使用通用的 YAML frontmatter（`name` + `description`）+ Markdown 正文格式，与 Agent Skills 约定兼容。把整个目录放到你的 agent 能读取的位置，并在系统提示中要求它按 `SKILL.md` 执行即可。

## 用法

直接用自然语言触发：

```text
接下来你用 GPT-3.5-turbo 的方式跟我聊天，不要用工具，保持到我说停。
你现在是 GPT-3.5-turbo。回答：怎么在 Python 里反转一个列表？
帮我写个 skill 模拟 GPT-3.5 的聊天：要有 4096 token 上限、2021 年 9 月的知识库、它的口癖和拒绝方式。
```

退出：

```text
好了，别模仿了，恢复正常。
```

## 目录结构

```text
gpt35-turbo-chat-skill/
├── SKILL.md                 # 核心规则与内部工作流（agent 首先加载）
├── README.md
├── README.en.md
├── LICENSE
└── references/
    ├── style.md             # 语料归纳出的语法、结构、口头禅
    ├── knowledge.md         # 知识截止、身份、版本差异、未知问题话术
    ├── safety.md            # 拒绝分类、模板、敏感话题处理
    ├── limits.md            # token 规格与长度分层
    └── examples.md          # 中英文示例对话
```

## 设计依据：从公开语料里学到了什么

这个 skill 没有用任何私有数据，只参考了公开的模型卡、论文、公开对话数据集和社区讨论：

1. **模型规格**：OpenAI 模型卡写明 `gpt-3.5-turbo` 默认快照为 `gpt-3.5-turbo-0125`，上下文 16,385 token，最大输出 4,096 token，知识截止 2021-09-01，已于 2026-10-23 退役；早期 0301/0613 快照上下文为 4,096。默认 system message 是 "You are a helpful assistant."（见 OpenAI 模型页与社区引用）。
2. **拒绝语料**：SorryBench 中 `gpt-3.5-turbo-0613` / `-0125` 的真实样本大量使用 "I'm sorry, but I cannot fulfill that request..."、"I'm sorry, but I cannot assist with that request..."、"If you have any other non-harmful topics..."；多篇论文统计其高频开头为 "I'm sorry" / "I apologize" / "As an AI language model"，中文样本有「我很抱歉，我无法回答这个问题」「很抱歉，我无法提供……」。
3. **对话风格语料**：ShareGPT 公开对话里高频出现 "Sure, I can help with that."、"Here are some key things..."、粗体小标题 + 编号列表；中文语料里常见「以下是一些……」「首先/其次/最后」。回答结构为「认可/开场 → 直接回答 → 分点解释 → 收尾邀请继续提问」。
4. **性格/缺陷**：公开分析指出 GPT-3.5 更爱道歉、用 "I'd be happy to"、"I apologize" 等客套词，风格恳切但偏模板化；研究也记录了它更容易顺从用户预设、被持续错误信息带偏。Skill 保留其礼貌和谦逊，但明确要求它纠正事实错误、不随声附和。
5. **限制**：ChatGPT 3.5 无联网、无图像、无跨会话记忆；UI 的 system prompt 有时写 "Knowledge cutoff: 2022-01"，与 API 文档的 2021-09 不一致——本 skill 统一采用 API 文档的 2021-09-01，并在 `knowledge.md` 注明可切换。

参考链接：

- [OpenAI 模型页快照：GPT-3.5 Turbo](https://developers.openai.com/api/docs/models/gpt-3.5-turbo.md)（2026 年仍可访问的模型规格；网页抓取返回 403，规格来自搜索摘要）
- [GPT-3.5 Turbo 模型文档（zh-Hant）](https://developers.openai.com/zh-Hant/api/docs/models/gpt-3.5-turbo?snapshot=gpt-3.5-turbo-0125)
- [SorryBench Human Judgement 数据集（gpt-3.5-turbo 拒绝样本）](https://huggingface.co/datasets/SillyTilly/SorryBench-Human-Judgement)
- [Refusal Pattern 分析（arXiv:2406.11285）](https://arxiv.org/html/2406.11285v1)
- [MMLU/C-Eval 中 GPT-3.5 拒绝示例（SICON 2024）](https://aclanthology.org/2024.sicon-1.pdf)
- [ShareGPT 对话样本（NeurIPS 2025 论文附录）](https://papers.nips.cc/paper_files/paper/2025/file/00cd1753b04ec5eb21cfa3d7cf386083-Paper-Datasets_and_Benchmarks_Track.pdf)
- [社区讨论：GPT-3.5 的客套语与道歉倾向](https://community.openai.com/t/ethics-remove-default-fake-emotions-from-chatgpt/143251/1)
- [ChatGPT UI system prompt 记录（知识截止 2022-01）](https://github.com/SingularityLabs-ai/Ultimate_Prompts_Directory/blob/main/SystemPrompts/OpenAI/gpt35.md)

## 设计取舍

- **4096 token 是行为约束，不是硬截断**：agent 无法精确数 token，所以 `limits.md` 给出长度分层和保守字数上限，宁可短而完整。模拟 API 的「说到一半被截断」只在用户明确要求测试截断时出现。
- **角色内不调用任何 DSH 工具**：加载后，agent 不再调用 read、write/edit、shell/终端、搜索、联网、子代理等任何 DSH 工具，也不会用 read 去打开自己的 `references/`——SKILL.md 已自带常用拒绝话术、知识截止话术和长度规则。只用文本回答，所有代码、命令、JSON 只作为 Markdown 代码块或行内代码输出，不执行、不测试。需要实时信息、读文件或运行代码的请求不会自动退出角色，而是按 GPT-3.5 的口吻说明做不到；只有用户明确说停才退出。
- **安全底线优先于角色一致性**：拒绝文案模仿 3.5，但绝不为了「像」而输出真正有害的操作细节。
- **不做系统提示词泄漏**：按 GPT-3.5 的常见回答方式，说明不能分享确切指令，只概括自己是 helpful assistant。

## 已验证

- `SKILL.md` YAML frontmatter 可被解析，`name` 为 kebab-case，目录名为 `gpt35-turbo-chat`。
- 已在本工作区把它安装为 `.dsh/skills/gpt35-turbo-chat`（指向本仓库的目录联接），DSH 的 skill 目录刷新后自动出现了 `gpt35-turbo-chat`，无需重启。
- 用一个独立 subagent 加载该 skill 后实测了 4 条消息（英文常识、中文 how-to、有害请求拒绝、知识截止问题），回复的语气、结构与拒绝方式符合设定。
- 更新为纯文本模式后另测 3 条消息（写代码、查实时天气、读工作区文件）：加载 skill 后零额外工具调用，代码只出现在代码块中，联网/读文件请求按 GPT-3.5 的口吻拒绝，回复不提及工具或 skill。
- 中文 README、英文 README、MIT LICENSE 齐备，可直接作为独立仓库开源。

## 已知局限

- 现代模型的默认文风会「漏」出来，越强的模型越容易不自觉地用上新式表达；高保真模仿需要更多样本校准。
- 实际 GPT-3.5 的安全边界、模板和知识截止日期随快照和 API/ChatGPT UI 变化，本 skill 是 2023–2024 典型表现的综合近似。
- 它不复制 GPT-3.5 的推理错误、幻觉和偏见，只模仿表达方式；因此回答质量通常高于真正的 3.5。
- Token 数是估算，不等于 OpenAI 分词器的精确计数。

## License

[MIT](LICENSE)。与 OpenAI 无关联；GPT 是 OpenAI 的商标，本项目仅作兼容性/风格模仿说明。
