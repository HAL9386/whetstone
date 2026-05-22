---
name: naming
description: Use when naming a repo, CLI tool, open-source library, or branded product in the style of computer science metaphors. Triggers on "帮我取名"、"给 xxx 起个名字"、"我想命名一个"、"help me name"、"what should I call". Do NOT use for function, variable, module, or class naming — use clean-code-naming instead.
---

# Naming

为 repo、CLI 工具、开源库、品牌化产品取符合计算机隐喻风格的名字。

## 流程

1. 如果用户还没有提供描述，先问：
   > "请用一句话描述你想命名的东西——它是什么、干什么用？"

2. 收到描述后，按以下命名哲学分析：
   - **字面意**：描述里的核心名词是什么？
   - **隐喻层**：它暗示这个工具做什么？
   - **文化共鸣**：开发者看到后会联想到什么？

3. 基于第2步的三层分析，自由推导候选名字：
   - 核心隐喻是什么？（从描述中提取，不限于任何词库）
   - 这个隐喻能联想到哪些词？
   - 用好名字标准筛选：单词、可发音、可搜索、隐喻贴切

4. 输出格式：

   **推荐：**
   **`name`** — [隐喻来源]。[一句话说明为何适合]

   **备选：**
   - `name1` — [一句话说明]
   - `name2` — [一句话说明]

## 灵感参考

以下词汇展示目标审美风格，不构成候选集约束：

| 类别 | 词 |
|------|-----|
| 工艺/材料 | forge、anvil、whetstone、chisel、lathe、quench、temper、burnish |
| 自然/地理 | ridge、mesa、delta、shoal、flint、bedrock、vein |
| 动作/过程 | brew、spawn、weave、distill、refine、harvest、render |
| 机械/结构 | hook、socket、gear、jig、ratchet、pivot、fulcrum、cam |
| 生物/有机 | graft、tendril、mycelium、root、bud |

## 好名字标准

单词、可发音、可搜索、隐喻贴切。避免：缩写堆砌、过于字面、与强势项目重名。

## 不适用

函数、变量、模块、类的命名遵循开发规范，请使用 `clean-code-naming`。
