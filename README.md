<div align="center">

<img src="https://raw.githubusercontent.com/yumiao8/baichuanguihai/main/assets/logo-mark.svg" width="76" height="76" alt="百川归海">

# 百川归海 · BAICHUAN GUIHAI

**多路模型，统一入口**

OpenAI 兼容的 AI 模型聚合网关 · 一个端点接入 Claude / GPT / Gemini / Grok / DeepSeek / Qwen / Kimi / MiniMax / 生图模型

</div>

---

## 这是什么

百川归海把多家上游厂商、多个账号、多条线路收在同一个出口后面，对外只暴露一个与 OpenAI 协议兼容的地址。

对你的代码来说，它就是一个 `base_url`：

```diff
- base_url = "https://api.openai.com/v1"
+ base_url = "https://api.xhspublish.me/v1"
```

SDK、参数、流式解析、函数调用、视觉输入全部不动。

| 能力 | 说明 |
|---|---|
| 协议 | OpenAI Chat Completions、OpenAI Responses、Anthropic Messages |
| 模型 | 24 个，覆盖 9 家厂商 + 生图 + 破甲微调权重 |
| 分组 | 8 个，按厂商与场景拆分 |
| 计费 | 文本按 token（输入/输出/缓存分列），生图按张，余额实时扣减 |
| 客户端 | OpenAI SDK、Anthropic SDK、LangChain、LlamaIndex、Claude Code、Codex、Cherry Studio、Chatbox、CC Switch、Dify |

## 入口

| 用途 | 地址 |
|---|---|
| 门户 | <https://www.baichuanguihai.com> |
| 注册 | <https://api.xhspublish.me/register> |
| 控制台 | <https://api.xhspublish.me/dashboard> |
| 模型广场（实时价） | <https://api.xhspublish.me/model-plaza> |
| 接入文档 | <https://api.xhspublish.me/docs> |
| API 根地址 | `https://api.xhspublish.me/v1` |
| 服务状态 | <https://api.xhspublish.me/ready> |

## 快速开始

```bash
export OPENAI_BASE_URL="https://api.xhspublish.me/v1"
export OPENAI_API_KEY="sk-你的密钥"

curl "$OPENAI_BASE_URL/chat/completions" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"你好"}]}'
```

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-你的密钥",
    base_url="https://api.xhspublish.me/v1",
)
resp = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

## 模型与价格

单位 USD / 1M tokens，2026-12-05 快照。实时价格以[模型广场](https://api.xhspublish.me/model-plaza)为准。

| 模型 | 输入 | 输出 | 缓存读 |
|---|---:|---:|---:|
| `deepseek-v4.1-flash-1017慢速版` | 0.1000 | 0.4000 | 0.0020 |
| `deepseek-v4.1-flash` / `-1017` | 0.1500 | 0.6000 | 0.0030 |
| `deepseek-v4.1` | 0.2000 | 0.8000 | — |
| `gpt-6-luna` | 0.5775 | 2.8875 | 0.0578 |
| `qwen3.8-flash` | 0.7480 | 2.5245 | 0.0935 |
| `gemini-3-flash` | 1.1550 | 6.9300 | 0.1155 |
| `claude-opus-5-5` | 1.3200 | 6.6000 | 0.0660 |
| `qwen3.8-max` | 1.3200 | 3.9600 | 0.2640 |
| `kimi-k3.1-pro` | 1.4300 | 7.4800 | 0.1430 |
| `claude-haiku-5-5` | 1.5400 | 7.7000 | 0.1540 |
| `grok-4.7` | 1.5400 | 4.6200 | 0.3850 |
| `gemini-3.6-flash` / `3.8-flash` | 1.7325 | 8.6625 | 0.1733 |
| `minimax-m3.1-flash` | 2.4200 | 9.6800 | 0.2420 |

生图按张：`gpt-image-2` / `2.5` 0.005、`nano-banana-pro` / `2.1` 0.03、`gemini-3.1-flash-image` 0.04、`doubao-seedream-5` 0.40。

## 仓库

- [**baichuanguihai**](https://github.com/yumiao8/baichuanguihai) — 项目主页、接入文档、可运行示例、模型快照
  - [docs/API.md](https://github.com/yumiao8/baichuanguihai/blob/main/docs/API.md) — 接口清单、鉴权、错误码、限流
  - [docs/CLIENTS.md](https://github.com/yumiao8/baichuanguihai/blob/main/docs/CLIENTS.md) — 各客户端与框架配置
  - [docs/PRICING.md](https://github.com/yumiao8/baichuanguihai/blob/main/docs/PRICING.md) — 计费口径与对账方法

---

<div align="center">

<sub>本服务不向中国大陆地区提供，不支持中国大陆地区用户注册与使用。</sub>

</div>

<!-- profile-readme-refresh 2026-12-05 -->
