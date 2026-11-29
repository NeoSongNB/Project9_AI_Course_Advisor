# Project9 · AI 咨询顾问与教学自进化系统

这是一个基于 **Agent Loop 的售前咨询演示项目**，以课程销售为场景。客户可以询问课程价格、周期和学员案例，顾问根据对话上下文调用工具。遇到需要人工跟进的问题，系统会创建工单，运营人员补充的答案可以在后续咨询中被检索和复用。

**自进化**指运营人员持续更新应答样本和业务规则，Agent 在运行时读取这些更新。样本、规则和工单保存在 SQLite 中，整个过程无需重新训练模型。

## 核心功能

| 功能 | 用户能做什么 |
| --- | --- |
| 多轮咨询与工具调用 | 连续追问课程信息和学员案例，在页面查看 Agent 的工具调用、参数、返回结果和最终回复。 |
| 转人工与工单补教 | 在后台查看待处理问题，录入标准答案和应答说明。提交后写入套路库，并关闭工单。 |
| 教学与实测纠偏 | 在教学模式录入示范问答，或对某条回复提交点评，生成修正版后选择将它保存为新的应答样本。 |
| 应答规则管理 | 编辑顾问人设、语气和业务规则。支持查看、编辑和重新归纳套路总纲，已保存的规则会进入后续对话的系统提示词。 |
| 运行指标 | 查看咨询次数、样本数、转人工率和套路命中率。命中统计记录有样本召回且未转人工的咨询。 |

## 系统架构

```mermaid
flowchart LR
    UI["浏览器 · 咨询 / 教学 / 工单"] --> API["FastAPI"]
    API --> Chat["对话服务 · 会话与系统提示词"]
    Chat --> Loop["Agent Loop"]
    Loop <-->|"工具调用或最终回复"| Model["LLM Provider · Mock / 火山方舟"]
    Loop <-->|"调用与结果回填"| Tools["工具 · 召回样本 / 查课程 / 查案例 / 转人工"]
    Tools --> Data["内置课程与学员案例"]
    Tools --> DB[("SQLite · 样本 / 工单 / 规则 / 指标")]
    API --> Ops["教学、工单与设置服务"]
    Ops --> DB
    Chat --> DB
```

[对话服务](ai-customer-service/app/services/chat_service.py)按会话 ID 在进程内保存用户消息和最终回复，每轮重新组装系统提示词。提示词包含工具使用流程、业务设定和已保存的套路总纲。

[Agent Loop](ai-customer-service/app/agent/loop.py)把上下文和工具定义交给 `LLMProvider`。模型请求工具时，循环从注册表取出对应实现，将执行结果放回同一轮上下文，继续请求模型决策，直到产生最终回复或触发循环边界。循环最多执行 **6 步**，在每步开始前检查 **30 秒**的时间预算。

[套路召回](ai-customer-service/app/services/playbook_service.py)将提问和样本问句向量化，按余弦相似度排序，有查询文本时默认返回最相关的 **5 条以内**。普通咨询按需取样，生成总纲时读取全部样本。Mock 模式使用本地特征哈希，方舟模式可使用豆包 Embedding 和 OpenAI 兼容的工具调用接口。

### 代码入口

| 目录或文件 | 职责 |
| --- | --- |
| [`app/main.py`](ai-customer-service/app/main.py) 与 [`static/`](ai-customer-service/static/) | FastAPI 接口和原生 HTML、CSS、JavaScript 页面 |
| [`app/agent/`](ai-customer-service/app/agent/) 与 [`app/llm/`](ai-customer-service/app/llm/) | 循环调度、工具注册和可替换的模型适配器 |
| [`app/services/`](ai-customer-service/app/services/) 与 [`app/knowledge/`](ai-customer-service/app/knowledge/) | 对话、样本、工单、业务设置和向量化 |
| [`app/db.py`](ai-customer-service/app/db.py) 与 [`app/data/`](ai-customer-service/app/data/) | SQLite 初始化与读写、内置课程和案例数据 |

## 本地运行

在仓库根目录执行以下 PowerShell 命令，需要 Python 3.10 或更高版本。

```powershell
cd ai-customer-service
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:LLM_PROVIDER = "mock"
.\.venv\Scripts\python.exe run.py
```

打开 [咨询页面](http://127.0.0.1:8000/) 或 [API 文档](http://127.0.0.1:8000/docs)。首次启动会创建 `ai-customer-service/data.db`。默认 Mock 模式可以离线演示，无需 API Key。配置真实模型时，参考 [`.env.example`](ai-customer-service/.env.example) 创建本地 `.env`，设置 `LLM_PROVIDER=ark`，填写 `ARK_API_KEY` 和 `ARK_CHAT_MODEL`，并将 `ARK_BASE_URL` 指向方舟 API 地址（代码内置默认地址为 `https://ark.cn-beijing.volces.com/api/v3`）。

### 体验工单补教

1. 使用新建的演示数据库，在咨询页问 **“AI 课程适合零基础学员吗？”**。套路库为空时，Mock 会创建人工工单。
2. 进入「后台」，在这条工单中补教一个标准答案，例如“可以先了解你的基础和学习目标，再选择合适的学习路线。”
3. 回到咨询页再问一次。打开工具轨迹，查看 `recall_playbook` 召回刚补充的样本，以及 `course_search` 查询课程事实。回复会带上补教的答案。

进阶阅读可查看课程配套的 [Claude Code 原理解析](claude-code-原理解析/README.md)。
