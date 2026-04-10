# WORKFLOW.md - 开发工作流说明

## 角色分工

| 角色 | 负责内容 |
|------|---------|
| 碎嘴子（主 agent） | 规划、决策、拆任务、审查结果、与 Muyi 沟通、涉及密钥的操作（git push、API 调用、部署） |
| Claude Code（子 agent） | 写代码、写配置、git add/commit |

## 工作流程

1. **碎嘴子** 读 `development-queue.md`，确认当前 [NEXT] 任务
2. **碎嘴子** 启动 Claude Code，传入任务描述 + 相关规则文件
3. **Claude Code** 实现功能，自行 commit
4. **碎嘴子** 审查结果，决定是否 push / 部署
5. **碎嘴子** 更新队列，准备下一个任务

## 安全原则

- GitHub token 等敏感凭证只由碎嘴子持有，不传入 Claude Code 环境
- Claude Code 只在 `~/projects/sudoku-game/` 目录内操作

## 当前项目

- 仓库：<https://github.com/muyicui/sudoku-game>
- Pages：<https://muyicui.github.io/sudoku-game/>
- 本地路径：`~/projects/sudoku-game/`
