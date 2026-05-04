# Code Refactoring

> GitHub 来源: [LerianStudio/ring](https://github.com/LerianStudio/ring)

## 核心能力

代码重构技能，支持简化、提取方法、内联变量、UI重构、架构迁移等操作。包含dev-refactor和dev-simplify子技能，确保重构行为安全、渐进、可验证，在不改变外部行为的前提下改善代码内部结构。

## 最佳实践

- 重构前确保有足够的测试覆盖，测试是重构的安全网
- 每次只做一种重构操作(提取方法或内联变量)，避免混合重构导致难以定位问题
- 使用dev-simplify优先简化复杂逻辑，再用dev-refactor调整结构，降低重构风险
- 重构后立即运行全部测试，确保行为不变
- 大规模重构先创建feature branch，逐步合并而非一次性大改

## 模板与示例

### 示例 Prompt

```
/code-refactoring Simplify the UserService class by extracting the email validation logic
```

### 输出示例

```
Analyzing UserService class...

→ Found: UserService.ts (247 lines, complexity score: 18)
→ Identified email validation logic at lines 45-67 (nested in register method)

Refactoring plan:
1. Extract email validation → EmailValidator class
2. Extract email normalization → EmailValidator.normalize()
3. Simplify register() method by delegating to EmailValidator

Applying refactoring:

→ Created: src/validators/EmailValidator.ts
  - validate(email: string): ValidationResult
  - normalize(email: string): string
  - isDisposableDomain(domain: string): boolean

→ Modified: src/services/UserService.ts
  - register() method: 47 lines → 18 lines
  - Imported EmailValidator, removed inline validation

Running tests:
✓ All 23 existing tests passing
✓ UserService.register() behavior unchanged
✓ Added 5 new tests for EmailValidator

Complexity: UserService 18 → 9 (50% reduction)
Lines of code: 247 → 189 (shared with new validator)
```

## 注意事项

- 没有测试覆盖的代码重构风险极高，建议先补充测试再重构
- 自动重构可能改变代码的隐式行为(如闭包捕获、执行顺序)
- UI重构涉及样式变更时，视觉回归测试比单元测试更重要

## 进阶技巧

- 与Systematic Debugging配合: 重构引入Bug时，立即切换到调试模式定位根因
- 使用dev-simplify子技能作为日常代码提交前检查: 每次提交前自动检测可简化的代码
