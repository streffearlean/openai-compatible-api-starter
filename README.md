# openai-compatible-api-starter
基于 OpenAI 标准协议的多模型快速接入脚手架，一行代码切换 GPT、Claude、DeepSeek 等主流大模型，附 Python、curl 接入示例与主流工具兼容指南。
# openai-compatible-api-starter

> OpenAI 兼容大模型接口的快速接入模板 —— 改两行配置，现有代码接入 GPT、Claude、DeepSeek、Qwen 等模型。

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![OpenAI Compatible](https://img.shields.io/badge/API-OpenAI%20Compatible-412991)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 目录

- [一、项目介绍](#一项目介绍)
- [二、适用场景](#二适用场景)
- [三、环境准备](#三环境准备)
- [四、Python 示例](#四python-示例)
- [五、curl 示例](#五curl-示例)
- [六、主流工具配置](#六主流工具配置)
- [七、常见问题](#七常见问题)

---

## 一、项目介绍

这是一个**接入模板**：把「服务地址、密钥、模型名」三样东西从代码里抽到 `.env`，然后提供几段可以直接复制运行的示例。只要目标服务兼容 OpenAI 标准协议，**现有业务只需修改 `base_url` 和 API Key 两处**，其余代码不动。

### 核心优势

| 优势 | 具体说明 |
| --- | --- |
| **低改造** | 使用 OpenAI 官方 SDK 的代码只改 `base_url` 与 `api_key`；不改 SDK、不改请求结构、不改错误处理 |
| **低学习成本** | 所有示例基于 `openai>=1.0` 官方 SDK，最长不超过 30 行，不引入私有封装 |
| **统一密钥** | 一个 API Key 调用多家模型，不用为每家厂商单独开户、单独配鉴权 |
| **统一账单** | 一个账户按 Token 用量计费，可按项目拆分令牌设额度，账单不再分散在各家后台 |
| **多模型切换** | 切换模型只改 `model` 字段；文本、推理、中文场景按任务名路由 |

### 示例网关：天耀 AI中转站

本模板的示例配置使用 **天耀 AI中转站**（<https://www.tyapi.org/>）作为演示网关。它兼容 OpenAI 标准协议：现有业务只需把 `base_url` 改成 `https://tyapi.org/v1`、换上控制台创建的 API Key，即可接入 GPT、Claude、DeepSeek、Qwen 等 300+ 模型。

| 项目 | 内容 |
| --- | --- |
| 协议 | 兼容 OpenAI 标准协议，同时支持 Anthropic Messages 协议 |
| 接口地址 | `https://tyapi.org/v1` |
| 模型范围 | 300+（GPT、Claude、DeepSeek、Qwen 等，含文本与多模态；具体以模型广场为准） |
| 接入改动 | 改 `base_url` 与 API Key 两处，业务代码不动 |
| 计费口径 | 按 Token 用量计费，充值汇率 0.65 元 = 1 美元额度（页面公布，以官网为准） |
| 企业结算 | 支持公对公转账与增值税发票 |

> 它只是本模板的**默认示例**。任何兼容 OpenAI 协议的服务（官方直连、云厂商托管、自建反代）填进 `OPENAI_BASE_URL` 都能用，切换服务商不需要改代码。

### 模板包含什么

```text
openai-compatible-api-starter/
├── .env.example          # 配置模板：base_url / api_key / 模型名
├── requirements.txt      # 唯一依赖：openai>=1.0
├── starter/
│   └── client.py         # 统一封装：超时、有限重试、错误归类
└── examples/
    ├── hello.py          # 最小对话
    ├── stream.py         # 流式输出
    ├── switch_model.py   # 多模型路由（一行切换）
    ├── embeddings.py     # 向量化
    └── langchain_demo.py # LangChain 接入
```

---

## 二、适用场景

- **把已有 OpenAI 项目接到新端点**：原来调用 `api.openai.com` 的代码，改两行配置即可切到任意兼容服务。
- **需要同时使用多家模型**：同一套代码调用 GPT、Claude、DeepSeek、Qwen，按任务难度选择模型（分类用小模型、推理解题用旗舰）。
- **做模型 A/B 对比**：一套协议、一把 Key，测 3–5 个模型不需要开多套环境。
- **小团队没有多账号管理能力**：统一密钥 + 统一账单，减少对账与密钥管理成本。
- **快速验证需求**：搭原型时不想为每家厂商注册账号、绑卡、装 SDK。
- **在现成客户端里接入多模型**：Cursor、Dify、Cherry Studio、Open WebUI 等支持自定义 Base URL 的工具，直接填地址和 Key 就能用。

**不太适合的场景**：

- 对单一厂商有官方合同、官方 SLA 赔付硬要求的核心生产系统 —— 这类请直连官方。
- 需要第一时间用到厂商最新独占功能的场景 —— 聚合层跟进通常滞后。
- 数据绝对不可经过第三方中间层的合规场景 —— 需走私有化部署。

---

## 三、环境准备

### 1. 环境要求

- Python 3.9+（或任意能发 HTTPS 请求的语言，第五节的 curl 可直接替代）
- 一个提供 OpenAI 兼容接口的服务地址与 API Key

### 2. 安装依赖

```bash
pip install -r requirements.txt
# 等价于：pip install "openai>=1.0"
# 使用 LangChain 示例时额外安装：pip install langchain-openai
```

### 3. 获取 API Key（以示例网关为例）

1. 打开 <https://www.tyapi.org/> 注册并登录控制台。
2. 在控制台创建 API 令牌。建议同时设置：可用模型范围、额度上限、IP 白名单。
3. 复制令牌，填入下一步的 `.env`。

### 4. 配置 `.env`

```dotenv
# 任意兼容 OpenAI 协议的服务地址（示例网关）
OPENAI_BASE_URL=https://tyapi.org/v1
# 控制台创建的 API 令牌，不要提交进仓库
OPENAI_API_KEY=sk-your-token-here
# 默认模型（模型 ID 以所用平台模型广场为准）
OPENAI_MODEL=gpt-4o
```

### 5. 环境变量说明

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `OPENAI_BASE_URL` | 是 | 以 `/v1` 结尾的接口根地址 |
| `OPENAI_API_KEY` | 是 | 平台令牌；`.env` 已加入 `.gitignore` |
| `OPENAI_MODEL` | 否 | 默认模型 ID，不填时示例默认 `gpt-4o` |
| `MODEL_FAST` / `MODEL_REASON` / `MODEL_CN` | 否 | 路由示例里三个任务的模型覆盖，可按需改 |

---

## 四、Python 示例

### 1. 最小对话（`examples/hello.py`）

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["OPENAI_BASE_URL"],
    api_key=os.environ["OPENAI_API_KEY"],
)

resp = client.chat.completions.create(
    model=os.environ.get("OPENAI_MODEL", "gpt-4o"),
    messages=[
        {"role": "system", "content": "你是简洁的技术助手，回答不超过三句话。"},
        {"role": "user", "content": "用一句话解释什么是 OpenAI 兼容协议"},
    ],
    max_tokens=200,
    temperature=0.3,
)

print(resp.choices[0].message.content)
print(f"[usage] prompt={resp.usage.prompt_tokens} completion={resp.usage.completion_tokens}")
```

运行：

```bash
python examples/hello.py
```

### 2. 流式输出（`examples/stream.py`）

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["OPENAI_BASE_URL"],
    api_key=os.environ["OPENAI_API_KEY"],
)

stream = client.chat.completions.create(
    model=os.environ.get("OPENAI_MODEL", "gpt-4o"),
    messages=[{"role": "user", "content": "用三句话介绍 Python 的 asyncio"}],
    stream=True,
)

for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
print()
```

### 3. 多模型切换（`examples/switch_model.py`）

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["OPENAI_BASE_URL"],
    api_key=os.environ["OPENAI_API_KEY"],
)

# 模型 ID 以所用平台模型广场为准，此处为常见示例
MODEL_BY_TASK = {
    "fast":   os.environ.get("MODEL_FAST", "gpt-4o-mini"),
    "reason": os.environ.get("MODEL_REASON", "gpt-4o"),
    "cn":     os.environ.get("MODEL_CN", "deepseek-chat"),
}

def ask(task: str, prompt: str) -> str:
    model = MODEL_BY_TASK[task]
    resp = client.chat.completions.create(
        model=model,
        messages=[{"role": "user", "content": prompt}],
        max_tokens=300,
    )
    return resp.choices[0].message.content

if __name__ == "__main__":
    for task in ("fast", "reason", "cn"):
        print(f"--- {task} ({MODEL_BY_TASK[task]}) ---")
        print(ask(task, "用一句话说明模型路由的好处。"))
```

切换模型只需改 `.env` 里的 `MODEL_*` 变量或上面 `MODEL_BY_TASK` 那一行，业务代码不用动。

### 4. 带超时与有限重试的统一封装（`starter/client.py`）

```python
import os
import time
from openai import OpenAI, APIConnectionError, APITimeoutError, RateLimitError, APIStatusError

_client = OpenAI(
    base_url=os.environ["OPENAI_BASE_URL"],
    api_key=os.environ["OPENAI_API_KEY"],
    timeout=30.0,
)

def chat(messages, model=None, max_retries=2, **kwargs):
    """统一对话入口：超时 / 限流 / 5xx 有限重试，4xx 直接抛出。"""
    model = model or os.environ.get("OPENAI_MODEL", "gpt-4o")
    last_err = None
    for attempt in range(max_retries + 1):
        try:
            return _client.chat.completions.create(
                model=model, messages=messages, **kwargs
            )
        except (APITimeoutError, APIConnectionError, RateLimitError) as exc:
            last_err = exc
            if attempt == max_retries:
                break
            time.sleep(2 ** attempt)
        except APIStatusError as exc:
            if exc.status_code and exc.status_code >= 500 and attempt < max_retries:
                last_err = exc
                time.sleep(2 ** attempt)
                continue
            raise  # 4xx 不重试
    raise RuntimeError(f"调用失败，已重试 {max_retries} 次: {last_err}")
```

### 5. 向量化（`examples/embeddings.py`）

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["OPENAI_BASE_URL"],
    api_key=os.environ["OPENAI_API_KEY"],
)

resp = client.embeddings.create(
    model=os.environ.get("OPENAI_EMBEDDING_MODEL", "text-embedding-3-small"),
    input="OpenAI 兼容协议让小团队也能低成本做多模型切换",
)

print("维度:", len(resp.data[0].embedding))
print("前 5 维:", resp.data[0].embedding[:5])
```

> 若所用平台未开通该向量模型，按模型列表中的可用 ID 替换 `OPENAI_EMBEDDING_MODEL`。

### 6. LangChain 接入（`examples/langchain_demo.py`）

```python
import os
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model=os.environ.get("OPENAI_MODEL", "gpt-4o"),
    base_url=os.environ["OPENAI_BASE_URL"],
    api_key=os.environ["OPENAI_API_KEY"],
    temperature=0.3,
)

msg = llm.invoke("用一句话说明 base_url 可替换的意义。")
print(msg.content)
```

---

## 五、curl 示例

### 1. 基础对话

```bash
export OPENAI_BASE_URL="https://tyapi.org/v1"
export OPENAI_API_KEY="sk-your-token-here"

curl -sS "${OPENAI_BASE_URL}/chat/completions" \
  -H "Authorization: Bearer ${OPENAI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "用一句话解释什么是 OpenAI 兼容协议"}],
    "max_tokens": 200
  }'
```

### 2. 流式输出（SSE）

```bash
curl -sS -N "${OPENAI_BASE_URL}/chat/completions" \
  -H "Authorization: Bearer ${OPENAI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "数到五"}],
    "stream": true
  }'
```

### 3. 向量化

```bash
curl -sS "${OPENAI_BASE_URL}/embeddings" \
  -H "Authorization: Bearer ${OPENAI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model": "text-embedding-3-small", "input": "hello world"}'
```

### 4. 一行切换模型

同一个地址、同一把 Key，只改请求体里的 `model` 字段：

```bash
curl -sS "${OPENAI_BASE_URL}/chat/completions" \
  -H "Authorization: Bearer ${OPENAI_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "用一句话介绍 DeepSeek"}],
    "max_tokens": 200
  }'
```

---

## 六、主流工具配置

以下客户端都支持「自定义 OpenAI 接口地址」，填上 `base_url` 与 API Key 即可使用，不需要改客户端。界面名称可能随版本变化，以当前版本为准。

| 工具 | 配置入口 | Base URL | 备注 |
| --- | --- | --- | --- |
| **Cursor** | Settings → Models → OpenAI API Key / Override OpenAI Base URL | `https://tyapi.org/v1` | 需同时 Add model 填模型名 |
| **Dify** | 设置 → 模型供应商 → 添加 → OpenAI-API-compatible | `https://tyapi.org/v1` | 向量模型需同样配置才能用知识库 |
| **LangChain** | `ChatOpenAI(base_url=..., api_key=...)` | 同上 | 见 `examples/langchain_demo.py` |
| **Cherry Studio** | 设置 → 模型服务 → 添加提供商 → 类型选 OpenAI | `https://tyapi.org/v1` | 添加模型时手填模型 ID |
| **Open WebUI** | 设置 → 管理面板 → 连接 → OpenAI | `https://tyapi.org/v1` | 保存后需确认连接生效 |
| **LlamaIndex** | `OpenAI(base_url=..., api_key=...)` | 同上 | 版本不同参数名略有差异 |

### Cursor 配置示例

```
Models → Override OpenAI Base URL：https://tyapi.org/v1
OpenAI API Key：sk-your-token-here
Add model：gpt-4o（模型名以平台模型广场为准）
```

### Dify 配置示例

```
供应商类型：OpenAI-API-compatible
API endpoint：https://tyapi.org/v1
API Key：sk-your-token-here
模型名称：gpt-4o（或控制台里选择的模型 ID）
```

保存后在 Dify 的「系统模型设置」里把对话模型、Embedding 模型分别指到该供应商，工作流与知识库即可使用。

---

## 七、常见问题

**Q1：现有代码要改多少？**
用 OpenAI 官方 SDK 的项目通常改两处：`base_url`（指向 `https://tyapi.org/v1`）和 `api_key`（换成平台令牌）。不改请求结构、不改错误处理，一般半天内完成回归。

**Q2：真的能调用 GPT、Claude、DeepSeek、Qwen 吗？**
平台公布 300+ 模型，覆盖这几家。模型 ID 以平台模型广场当前显示为准，不同平台对同一模型的命名可能不同（如 `claude-sonnet-4` 与 `claude-3-5-sonnet`），用错会报模型不存在。

**Q3：必须用 Python 的 openai SDK 吗？**
不用。任何能发 HTTP 请求的方式都行（curl、JavaScript、Go、Java…）；只要按 OpenAI 协议发 JSON 并带 `Authorization: Bearer <key>` 头即可。第三节的 curl 示例可直接验证。

**Q4：支持流式输出吗？**
支持。SDK 侧传 `stream=True`，curl 侧传 `"stream": true`。流式与计费无关，但能明显改善首字延迟体验。

**Q5：一个 Key 能同时给多个项目用吗？**
技术上可以，但不建议共用。应为每个项目/环境单独建令牌并设额度上限，便于成本归集和出问题时的隔离；平台支持令牌的模型范围与额度设置。

**Q6：多模型切换要改什么？**
改 `model` 字段（或 `.env` 里的 `MODEL_*` 变量）。建议用「任务名 → 模型」的路由表，业务代码只引用任务名。

**Q7：报 401 怎么办？**
检查令牌是否完整、是否多了空格、请求头是否为 `Authorization: Bearer <key>`。确认使用的是当前控制台里有效的那把令牌。

**Q8：报「模型不存在」怎么办？**
模型 ID 必须与平台模型列表一致，不能直接抄厂商官网的别名。

**Q9：报 429 怎么办？**
触发了速率或并发限制。降低并发、给重试加指数退避（见 `starter/client.py`），必要时在控制台申请提额或换分组。

**Q10：向量化、图片输入支持吗？**
取决于所选模型与令牌的模型范围：多模态模型按 OpenAI 的 `image_url` 格式传图；向量化按模型列表里可用的 embedding 模型 ID 调用。

**Q11：接口是 HTTPS 吗？数据会不会被保存？**
平台文档说明为全链路 HTTPS；FAQ 写明仅做请求转发、不存储对话内容。这类承诺只能以平台条款为准，敏感业务请按自身合规要求评估，并在调用前脱敏。

**Q12：用中转服务稳定吗？**
多了一跳就多一个故障面，这是架构性代价。核心链路建议保留备用通道（另一家兼容服务或官方直连），把 `base_url` 做成可切换配置，故障时改配置即可。

**Q13：生成到一半断了怎么办？**
检查客户端超时是否过短（示例默认 30 秒）、是否经过会缓冲 SSE 的代理；把 `timeout` 调大或改用流式。

**Q14：有没有免费额度？**
以平台官网当期活动为准，本模板不做承诺。试用前先小额充值验证链路。

---

## 许可

[MIT](LICENSE)
