# Systematic Debugging

> GitHub 来源: [obra/superpowers](https://github.com/obra/superpowers)

## 核心能力

4阶段根因分析方法论: investigate→analyze→test hypothesis→implement fix with test。包含root-cause-tracing、defense-in-depth、condition-based-waiting等专业技术，与superpowers框架的verification-before-completion配合使用，确保Bug真正被修复而非被掩盖。

## 最佳实践

- 始终从investigate阶段开始，收集日志、错误信息、复现步骤，而非直接猜测原因
- 每个假设都必须通过测试验证，未经验证的假设不应作为修复依据
- 修复后必须添加回归测试，确保同一Bug不会再次出现(Defense in Depth)
- 使用condition-based-waiting替代固定sleep，提高测试稳定性和可靠性

## 模板与示例

### 示例 Prompt

```
/systematic-debugging The API returns 500 errors intermittently on the /users endpoint
```

### 输出示例

```
🔍 Phase 1: Investigate
→ Checking error logs: "NullPointerException in UserService.getProfile()"
→ Checking /users endpoint metrics: 500 errors occur during peak traffic (12-2pm)
→ Reproducing: Confirmed error occurs under concurrent load (>100 req/s)

🔬 Phase 2: Analyze
→ Hypothesis 1: Database connection pool exhausted under load
→ Hypothesis 2: Race condition in UserService caching logic
→ Hypothesis 3: Memory leak causing GC pauses

🧪 Phase 3: Test Hypotheses
→ H1: Pool size is 10, monitoring shows all connections active during peak ✓ PLAUSIBLE
→ H2: No synchronization on cache read/write ✓ PLAUSIBLE
→ H3: Heap dump shows no unusual growth ✗ REJECTED

✅ Phase 4: Implement Fix with Test
→ Fix 1: Increased pool size to 50 with dynamic scaling
→ Fix 2: Added @Synchronized to cache read/write methods
→ Added regression test: LoadTest for /users at 200 req/s
→ All tests passing, 500 errors eliminated under load
```

## 注意事项

- 间歇性Bug的复现可能需要条件触发(特定负载、时序、数据状态)，investigate阶段要耐心
- 不要在未完成根因分析前实施临时补丁，这会增加后续调试难度
- 系统化调试流程对简单Bug可能显得过重，根据问题严重程度灵活调整

## 进阶技巧

- 结合condition-based-waiting编写确定性测试: 等待实际条件满足而非超时，消除flakey tests
- 在subagent中并行验证多个假设，加速调试过程
