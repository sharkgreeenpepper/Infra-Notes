# Infra Notes

\> 改代码前先看；项目说明见 `README.md`。使用中文，简洁、准确、结果导向。

## Git 协作

- 任何代码更新走分支 + PR，包括中心负责人和 code agent；禁止直推或 force push `main`。
- clone 后执行 `git config core.hooksPath .githooks`，启用本地推送拦截；`guard-main` Action 对直推 main 开 Issue 记录，不会阻止推送本身。
- 改完推工作分支、开 PR。commit 格式为 `<类型>: <摘要>`；PR 写明改动、验证命令和结果，不能只写“已测试”。
- `main` 由仓库负责人合并；agent 未经用户授权，不擅自合并或推送重要分支。