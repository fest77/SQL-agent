# 数据查询助手前端

基于 Vue 3 + Vite 的 NL2SQL 对话前端，通过 `/api/query` 调用后端流式接口。

## 环境要求

- Node.js 20.19+ 或 22.12+
- npm

## 启动

1. 先启动后端服务（默认 `http://localhost:8000`）。
2. 安装依赖并启动开发服务器：

```bash
npm install
npm run dev
```

开发服务器默认运行在 `http://localhost:5173`，`/api` 请求会由 Vite 代理到 `http://localhost:8000`。

## 构建与预览

```bash
npm run build
npm run preview
```

## 说明

- 后端地址在 `vite.config.js` 的 `server.proxy` 中配置。
- 后端 `conf/app_config.yaml` 中的敏感配置已改为环境变量，启动后端前需设置 `DEEPSEEK_API_KEY`、`MYSQL_HOST`、`MYSQL_USER`、`MYSQL_PASSWORD` 等变量。
