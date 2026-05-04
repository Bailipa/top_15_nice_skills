# Tmux

> GitHub 来源: [cosformula/resilient-coding-agent-skill](https://github.com/cosformula/resilient-coding-agent-skill)

## 核心能力

在tmux会话中运行Agent，支持会话持久化和断线重连。Agent在后台独立运行，不受终端断开或网络中断影响，确保长时间编码任务可靠完成。

## 最佳实践

- 始终为Agent会话使用命名tmux session，便于后续attach和管理
- 在tmux会话中设置合理的工作目录，确保Agent任务中断后可恢复上下文
- 定期检查tmux会话状态，长时间运行的Agent可能需要人工干预
- 使用tmux的pane分割同时监控多个Agent任务

## 模板与示例

### 示例 Prompt

```
/tmux Start a resilient coding session to refactor the authentication module
```

### 输出示例

```
Creating tmux session: agent-auth-refactor-20240315
→ Session started in detached mode
→ Working directory: /project/src/auth

Agent running in background:
→ Reading authentication module structure...
→ Identified 12 files for refactoring
→ Starting systematic refactoring...

Session details:
  Name: agent-auth-refactor-20240315
  Attach: tmux attach -t agent-auth-refactor-20240315
  Status: Active ✓

You can safely disconnect. Reconnect anytime with:
  tmux attach -t agent-auth-refactor-20240315
```

## 注意事项

- 需要系统安装tmux(大多数Linux/macOS预装，Windows需WSL)
- tmux会话中的Agent无法处理需要交互式输入的命令(如密码提示)
- 服务器重启后tmux会话会丢失，关键任务建议配合git自动保存

## 进阶技巧

- 使用tmux的hook机制在Agent任务完成时发送通知(如Slack webhook)
- 配合Systematic Debugging技能: tmux保持调试会话持久化，断线后继续排查
