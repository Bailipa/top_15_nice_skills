# Skill Creator

> GitHub 来源: [anthropics/skills](https://github.com/anthropics/skills)

## 核心能力

将任何工作流转化为可复用的AI Agent技能，支持14+平台(Claude Code, Cursor, OpenCode等)。自动验证、安全扫描、发布技能，让重复性工作流一键触发，无需每次手动描述完整指令。

## 最佳实践

- 描述工作流时要具体到每个步骤的输入输出，模糊描述会生成不精确的技能
- 为技能编写清晰的触发词和简短描述，便于日后检索和调用
- 生成后先在测试环境中验证技能执行效果，再发布到生产环境
- 利用安全扫描功能检查技能中是否包含敏感信息或危险操作

## 模板与示例

### 示例 Prompt

```
/agent-skill-creator Every week I pull sales data from our CRM, clean duplicates, and generate a PDF report
```

### 输出示例

```
Analyzing workflow: Weekly sales report generation
→ Step 1: Pull sales data from CRM API
→ Step 2: Clean duplicate entries
→ Step 3: Aggregate metrics (total revenue, top products, regional breakdown)
→ Step 4: Generate formatted PDF report
→ Step 5: Email report to stakeholders

Generating skill files:
→ skill.md (main skill definition with trigger: /weekly-sales-report)
→ instructions.md (step-by-step workflow logic)
→ .env.example (CRM_API_KEY, REPORT_RECIPIENTS)

Security scan: ✓ No sensitive data exposed
Validation: ✓ All steps tested with sample data

Skill installed successfully!
Usage: /weekly-sales-report
Platforms: Claude Code, Cursor, OpenCode, Codex (+11 more)
```

## 注意事项

- 自动生成的技能可能需要微调，特别是涉及特定业务逻辑的步骤
- 包含外部API调用的技能需要正确配置认证信息
- 复杂工作流建议拆分为多个子技能，而非创建单一大型技能

## 进阶技巧

- 将生成的技能组合为技能链: 上游技能输出作为下游技能输入，形成自动化流水线
- 版本控制技能文件，使用git追踪技能演进历史，支持回滚到稳定版本
