# Tooling Skills

独立工具类 skill，不属于任何书籍系列。

## plantuml

用纯文本语法生成 UML 及架构图，无需外部服务。

**触发：** 用户需要创建或调试 PlantUML 图（时序图、类图、活动图、状态图、组件图等）

**不触发：** 其他图表工具（draw.io、Mermaid）

## ddg-search

无需 API key 的网络搜索，基于 DuckDuckGo + Jina Reader。

**触发：** 搜索 web 内容、平台专项搜索（掘金、知乎、GitHub）、提取网页正文

**不触发：** 需要实时数据或登录态的搜索

## naming

为 repo、CLI 工具、开源库、品牌化产品取符合计算机隐喻风格的名字。不适用于函数、变量、模块命名（用 `clean-code-naming`）。

**两种使用方式：**

1. **Agent invoke**：在支持 agentskills 的 agent 中，说"帮我取名"或"给 xxx 起个名字"即可触发
2. **独立使用**：复制 [`prompts/naming.md`](../prompts/naming.md) 的全文，粘贴到任意 LLM 对话框直接使用
