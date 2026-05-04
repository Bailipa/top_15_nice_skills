# WebApp Testing

> GitHub 来源: [anthropics/skills](https://github.com/anthropics/skills)

## 核心能力

Web应用测试与QA自动化，支持Playwright、Cypress、Selenium等主流测试框架。包含20+测试技能(表单测试、API测试、视觉回归、可访问性检查等)，兼容27+AI编码Agent，实现从测试规划到执行的全流程自动化。

## 最佳实践

- 优先使用Playwright进行跨浏览器测试，其自动等待机制减少flakey测试
- 编写测试时遵循AAA模式(Arrange-Act-Assert)，保持测试结构清晰
- 将测试分层: 单元测试→集成测试→E2E测试，按金字塔比例分配
- 视觉回归测试应对关键页面截图，避免全站截图导致维护成本过高
- 可访问性测试应作为默认流程的一部分，而非事后补充

## 模板与示例

### 示例 Prompt

```
/webapp-testing Test the checkout flow on staging.example.com
```

### 输出示例

```
Setting up WebApp test suite for checkout flow...

→ Framework: Playwright (detected from project config)
→ Target: https://staging.example.com
→ Browser targets: Chromium, Firefox, WebKit

Generating test scenarios:
1. Add item to cart → Verify cart badge count
2. Proceed to checkout → Fill shipping form → Validate address
3. Enter payment details → Submit order → Verify confirmation page
4. Test error states: Invalid card, Missing required fields
5. Accessibility scan on checkout page

Running tests:
✓ Add to cart flow (1.2s)
✓ Shipping form validation (2.1s)
✓ Payment submission (3.4s)
✗ Invalid card error handling — Expected error message not displayed
✓ Accessibility scan: 0 critical, 2 warnings

Results: 4 passed, 1 failed
→ Fix needed: Invalid card error handling in payment step
```

## 注意事项

- E2E测试依赖稳定的测试环境，staging环境数据变化可能导致测试失败
- 视觉回归测试在不同操作系统上可能因字体渲染差异产生误报
- 并行测试时注意共享状态隔离(数据库、缓存、session)

## 进阶技巧

- 与Agent Browser技能组合: 用Agent Browser生成测试脚本，WebApp Testing执行和验证
- 利用AI Agent的subagent能力并行运行多浏览器测试，将E2E测试时间压缩到1/N
