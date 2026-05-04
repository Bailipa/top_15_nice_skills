# Agent Browser

> GitHub 来源: [disler/bowser](https://github.com/disler/bowser)

## 核心能力

四层架构(Skill→Subagent→Command→Just)的浏览器自动化和UI测试系统，支持两种模式: Playwright(Headless/并行)和Chrome MCP(个人浏览器)。技能层驱动浏览器，子代理层并行执行，命令层编排，Justfile层一键复用。

## 最佳实践

- 优先使用Playwright模式进行CI/CD中的无头并行测试，Chrome MCP模式适合个人浏览器交互场景
- 为每个Subagent分配独立的浏览器上下文，避免状态污染和资源竞争
- 利用Justfile将常用测试流程参数化，实现一键复用和团队共享
- 在Skill层定义高阶意图，让Command层处理具体编排，保持职责分离

## 模板与示例

### 示例 Prompt

```
/playwright-bowser test the login flow on localhost:3000
```

### 输出示例

```
Running Playwright bowser test suite for login flow on localhost:3000...
→ Navigating to http://localhost:3000/login
→ Filling username field with "testuser"
→ Filling password field with "****"
→ Clicking "Sign In" button
→ Waiting for navigation to /dashboard
✓ Login flow completed successfully (2.3s)
✓ Dashboard loaded with correct user context
All 4 assertions passed.
```

## 注意事项

- Playwright模式需要预先安装浏览器二进制文件，首次运行会自动下载
- Chrome MCP模式依赖本地Chrome浏览器实例，仅适用于有头环境
- 四层架构带来一定学习曲线，建议从简单Skill开始逐步理解各层职责

## 进阶技巧

- 将多个Subagent组合为并行测试套件，显著缩短E2E测试耗时
- 通过Justfile变量化环境配置(如base URL、凭据)，实现一套脚本多环境运行
