---
name: ddg-search
description: Use when searching the web without API keys, doing platform-specific searches, or extracting webpage content. Triggers on "搜索 xxx"、"查一下 xxx"、"帮我搜 xxx"、"search for xxx"、"找一下 xxx"、"掘金搜索"、"知乎搜索"、"GitHub搜索"、"提取页面内容". Uses DuckDuckGo + Jina Reader — no API key required.
---

# ddg-search 搜索

## 快速开始

```bash
# 全局搜索
python3 {baseDir}/scripts/search.py search "搜索内容"
python3 {baseDir}/scripts/search.py search "AI Agent" -n 5

# 平台站内搜索
python3 {baseDir}/scripts/search.py search "RAG最佳实践" --platform juejin
python3 {baseDir}/scripts/search.py search "LLM Agent" --platform github

# 提取页面完整内容（Jina Reader，无需 Key）
python3 {baseDir}/scripts/search.py extract "https://example.com"
python3 {baseDir}/scripts/search.py extract "https://example.com" --raw
```

## 支持的平台站内搜索

| 参数 | 平台 | 说明 |
|------|------|------|
| `juejin` | 掘金 | 技术文章 |
| `zhihu` | 知乎 | 问答/文章 |
| `weibo` | 微博 | 社交动态 |
| `blog` | 博客（CSDN/博客园/51CTO）| 技术博客 |
| `wechat` | 微信公众号 | 公众号文章 |
| `xiaohongshu` | 小红书 | 生活/攻略 |
| `github` | GitHub | 项目/README |

> 原理：在查询词前拼接 `site:` 语法，如 `site:juejin.cn RAG最佳实践`

## 返回格式

```json
{
  "results": [
    {"title": "...", "url": "https://...", "snippet": "...", "source": "duckduckgo"}
  ],
  "engine_used": "duckduckgo",
  "query": "原始查询词",
  "platform": "掘金",
  "error": null
}
```

## 说明

- **搜索**：DuckDuckGo Instant Answer API，无需 Key，结果为摘要和相关话题
- **页面提取**：Jina Reader（`https://r.jina.ai/{url}`），无需 Key 可用，配置 `JINA_API_KEY` 可提升速率限制

## 依赖

**零外部依赖**：仅 Python 标准库（`urllib`、`json`、`ssl`），Python 3.6+ 即可运行。
