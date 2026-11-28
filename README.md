# Cohort 005 Project

本仓库是独立维护的课程平台代码，使用 React Router、TypeScript、SQLite、Drizzle ORM 和 Tailwind CSS。代码源自 [Software Factories for Real Engineers](https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m) 的练习项目。

## 本地运行

需要 Node.js 22 或更新版本，以及 npm。

```bash
npm install
npm run db:migrate
npm run db:seed
npm run dev
```

打开 `http://localhost:5173`。页面中的 DevUI 面板可切换测试用户。

## 常用命令

| 命令 | 用途 |
| --- | --- |
| `npm run dev` | 启动开发服务器 |
| `npm run build` | 构建应用 |
| `npm run typecheck` | 类型检查 |
| `npm run test` | 运行测试 |
| `npm run db:generate` | 生成数据库迁移 |
| `npm run db:migrate` | 执行数据库迁移 |
| `npm run db:seed` | 重建测试数据，会清空现有本地数据库 |

问题和开发任务记录在[本仓库的 Issues](https://github.com/wozhendeshifwa/cohort-005-project-fork-3/issues)。

## 版权

原课程项目由 Matt Pocock 提供，原仓库声明保留所有权利。本仓库保留该说明。
