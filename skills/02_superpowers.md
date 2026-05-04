# Superpowers

> GitHub 来源: [obra/superpowers](https://github.com/obra/superpowers)

## 核心能力

完整的软件开发方法论，覆盖从brainstorming到finish的全流程。内置技能包括brainstorming、test-driven-development、systematic-debugging、writing-plans、subagent-driven-development、requesting-code-review等，确保每一步都有系统化方法论支撑。

## 最佳实践

- TDD优先: 先写失败测试，再实现功能，最后重构，确保每行代码都有测试保障
- 系统化优于临时: 遇到问题时走investigate→analyze→hypothesize→verify流程，而非凭直觉猜测
- 复杂度降低: 优先选择简单方案，避免过度工程化，通过subagent分解大任务
- 证据优于声明: 每个断言都用测试或日志验证，避免基于假设推进开发
- 使用subagent-driven-development将大型任务拆分为可并行的独立子任务

## 模板与示例

### 示例 Prompt

```
/superpowers help me build a REST API for user management
```

### 输出示例

```
🧠 Brainstorming user management REST API...
→ Identified core resources: Users, Roles, Sessions
→ Defined endpoints: POST /users, GET /users/:id, PUT /users/:id, DELETE /users/:id

📋 Writing plan...
→ Phase 1: Define data models and validation schemas
→ Phase 2: Write test suite (TDD) for CRUD operations
→ Phase 3: Implement route handlers with auth middleware
→ Phase 4: Integration tests and code review

🔴 TDD Phase - Writing failing tests first...
→ tests/user.routes.test.ts: 6 tests written (all failing as expected)

🟢 Implementation Phase...
→ Implementing user routes, validation, and middleware
→ All 6 tests now passing

🔍 Requesting code review...
→ Review: Consider adding rate limiting to POST /users
→ Applied suggestion, added rate limiter middleware
```

## 注意事项

- 方法论流程较严格，简单任务可能不需要完整流程，根据实际情况裁剪
- subagent模式需要Agent框架支持并行执行能力
- TDD在某些快速原型场景下可能降低初期迭代速度

## 进阶技巧

- 利用writing-plans技能生成详细实施计划后，用subagent-driven-dev将计划拆分为可并行执行的子任务
- 结合systematic-debugging和code-review形成闭环: 调试→修复→审查→验证
