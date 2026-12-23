# SQL-agent 智能问数系统

SQL-agent 是一个面向业务数据库的自然语言查询（NL2SQL）项目：用户使用自然语言提问，后端通过 LangGraph 工作流完成关键词抽取、字段/指标/维度取值多路召回、上下文融合、SQL 生成与校验修正，并执行 SQL 返回查询结果；前端以对话方式流式展示处理进度和表格结果。

## 技术栈

- **后端**：Python 3.12、FastAPI、LangGraph、LangChain、DeepSeek（langchain-deepseek）、SQLAlchemy + asyncmy、Qdrant、Elasticsearch 8、jieba、OmegaConf、loguru
- **前端**：Vue 3、Vite
- **数据层**：
  - MySQL：`meta` 元数据库 + `dw` 业务数据仓库
  - Qdrant：字段/指标语义向量检索（BAAI/bge-large-zh-v1.5，1024 维）
  - Elasticsearch：维度字段取值全文检索（用于准确生成 SQL 过滤条件）

## 目录结构

```text
SQL_agent/
├── data-agent/                   # FastAPI + LangGraph 后端
│   ├── app/
│   │   ├── agent/                # LangGraph 状态、图构建与节点
│   │   │   └── nodes/            # 关键词抽取、多路召回、过滤、SQL 生成/校验/修正、执行
│   │   ├── api/                  # FastAPI 路由与依赖（POST /api/query）
│   │   ├── clients/              # MySQL / Qdrant / Elasticsearch / Embedding 客户端
│   │   ├── conf/                 # 配置加载
│   │   ├── repositories/         # MySQL / Qdrant / ES 持久层
│   │   ├── scripts/              # 元数据知识库构建脚本
│   │   └── service/              # 问数与元知识服务
│   ├── conf/                     # app_config.yaml / meta_config.yaml / text_config.yaml
│   ├── prompts/                  # 提示词模板
│   ├── main.py                   # FastAPI 启动入口
│   └── pyproject.toml
└── data-agent-fronted/           # Vue 3 + Vite 前端
    ├── src/
    ├── index.html
    ├── vite.config.js
    └── package.json
```

## 核心流程

1. 抽取用户问题的关键词，结合 LLM 进行关键词扩充。
2. 多路召回：从 Qdrant 召回字段与指标信息，从 Elasticsearch 召回维度字段的真实取值。
3. 合并、过滤并补齐主外键等上下文信息与维度取值示例。
4. 调用 LLM 生成 SQL，校验 SQL；不合法时进入修正节点。
5. 执行 SQL，并通过 SSE 流式返回执行步骤、结果表格或错误信息。

## 启动方式

### 1. 环境准备

- Python 3.12+、`uv`
- Node.js 20.19+ 或 22.12+、`npm`
- MySQL（包含 `meta` 与 `dw` 数据库及业务数据）
- Qdrant、Elasticsearch 8（按项目检索需求配置索引与分词器）
- 后端启动前需配置环境变量（`data-agent/conf/app_config.yaml` 中读取）：

```text
DEEPSEEK_API_KEY
MYSQL_HOST
MYSQL_USER
MYSQL_PASSWORD
QDRANT_HOST
EMBEDDING_HOST
ES_HOST
```

### 2. 启动后端

```bash
cd data-agent
uv sync

# 首次使用先构建元数据知识库（-c 指定构建配置文件路径）
uv run python -m app.scripts.build_meta_knowledge -c conf/meta_config.yaml

# 启动后端（默认 http://localhost:8000）
uv run fastapi dev main.py
# 或
uv run python main.py
```

后端提问接口：`POST /api/query`（SSE 流式响应）。

### 3. 启动前端

```bash
cd data-agent-fronted
npm install
npm run dev
```

开发服务器默认运行在 `http://localhost:5173`，`/api` 请求由 Vite 代理到后端 `http://localhost:8000`（可在 `vite.config.js` 的 `server.proxy` 中修改）。

构建与预览：

```bash
npm run build
npm run preview
```
