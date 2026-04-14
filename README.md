
## 功能特性

- [x] 创建待办事项
- [x] 查询所有待办
- [x] 查询单条待办
- [x] 更新待办状态/标题
- [x] 删除待办
- [x] 全局异常处理
- [x] 日志记录

## 快速开始

### 环境要求

- Node.js 18+
- PostgreSQL 12+

### 1. 安装依赖

```bash
npm run install:all
```

### 2. 配置数据库

修改 `backend/src/app.module.ts` 中的数据库密码。

### 3. 启动开发服务器

```bash
npm run dev
```

- 前端: http://localhost:3001
- 后端: http://localhost:3000

## API 接口

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/todos` | 获取所有待办 |
| GET | `/todos/:id` | 获取单条待办 |
| POST | `/todos` | 创建待办 |
| PATCH | `/todos/:id` | 更新待办 |
| DELETE | `/todos/:id` | 删除待办 |

## 可用脚本

| 命令 | 描述 |
|------|------|
| `npm run dev` | 同时启动前后端 |
| `npm run dev:fe` | 仅启动前端 |
| `npm run dev:be` | 仅启动后端 |
| `npm run install:all` | 安装所有依赖 |