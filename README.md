# Flight Analysis System

飞行数据 / 航线分析系统（初始工程骨架）。

> 当前仓库为项目初始化阶段：目录结构已搭建，业务代码与文档尚未填充。

## 技术栈（按骨架推断）

| 层 | 技术 |
| --- | --- |
| 后端 | Python + FastAPI（`backend/app`，含 api / core / models / services / utils / workers 分层） |
| 前端 | Vite + TypeScript（`frontend`，含 components / pages / hooks / store / services 分层） |
| 编排 | Docker Compose（`docker-compose.yml`、`docker/`） |

## 目录结构

```
flight-analysis-system/
├── backend/
│   ├── app/
│   │   ├── api/          # 接口路由
│   │   ├── core/         # 配置、安全、数据库连接
│   │   ├── models/       # 数据模型
│   │   ├── services/     # 业务逻辑
│   │   ├── utils/        # 通用工具
│   │   ├── workers/      # 异步任务 / 后台作业
│   │   └── main.py       # 应用入口
│   ├── tests/            # 后端测试
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/   # 通用组件
│   │   ├── hooks/        # 自定义 hooks
│   │   ├── pages/        # 页面
│   │   ├── services/     # API 请求封装
│   │   ├── store/        # 状态管理
│   │   └── utils/
│   ├── package.json
│   └── vite.config.ts
├── docs/
│   ├── architecture.md   # 架构说明
│   └── api.md            # 接口说明
├── docker/
├── docker-compose.yml
└── README.md
```

## 快速开始

后端：

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

前端：

```bash
cd frontend
npm install
npm run dev
```

## 状态

- [ ] 后端接口实现
- [ ] 前端页面实现
- [ ] 数据分析核心逻辑
- [ ] 架构与接口文档补充
- [ ] 容器化与 CI/CD
