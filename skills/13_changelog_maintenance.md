# Changelog Maintenance

> GitHub 来源: [cathy-kim/skill-semver](https://github.com/cathy-kim/skill-semver)

## 核心能力

自动语义版本控制，含自动备份和Changelog生成。遵循Keep a Changelog和SemVer规范，根据代码变更类型自动判断版本号递增级别，生成结构化的变更日志。

## 最佳实践

- 每次发布前自动生成Changelog，避免事后手动补录遗漏变更
- Commit消息遵循Conventional Commits规范(feat/fix/breaking)，确保自动版本判断准确
- 版本号递增前自动创建备份(代码快照或git tag)，支持快速回滚
- Changelog按Added/Changed/Deprecated/Removed/Fixed/Security分类，保持结构化

## 模板与示例

### 示例 Prompt

```
/skill-semver Generate a changelog for the latest release and bump version to 2.1.0
```

### 输出示例

```
Analyzing commits since v2.0.0...

→ Found 47 commits (since 2024-02-01)
→ Breakdown: 8 feat, 22 fix, 5 refactor, 3 docs, 9 chore

Generating changelog for v2.1.0:

## [2.1.0] - 2024-03-15

### Added
- User avatar upload with crop and resize
- Dark mode toggle in user settings
- CSV export for analytics dashboard

### Changed
- Improved search performance by 40% (elastic indexing)
- Updated dependency versions (express, prisma)

### Fixed
- Login redirect loop on expired sessions
- Date picker timezone offset issue
- Memory leak in WebSocket connection pool

### Deprecated
- Legacy /api/v1/users endpoint (use /api/v2/users)

Creating backup:
→ Git tag created: v2.0.0-backup-20240315
→ package.json version updated: 2.0.0 → 2.1.0

Changelog generated: CHANGELOG.md (updated)
```

## 注意事项

- 自动版本判断依赖规范的commit消息，不规范的commit会导致版本判断错误
- Breaking changes必须明确标记，否则可能误判为minor版本而非major版本
- 自动备份基于git tag，未提交的更改不会被包含在备份中

## 进阶技巧

- 与Superpowers的code-review技能配合: PR合并前自动检查commit消息规范，确保Changelog质量
- 在CI/CD中集成skill-semver，实现发布流程全自动: 合并main→生成changelog→自动发版
