# Frontend Design

> GitHub 来源: [anthropics/skills](https://github.com/anthropics/skills)

## 核心能力

Anthropic官方前端设计技能，生成专业级UI，避免通用AI审美。支持shadcn/ui等现代组件库集成，输出生产可用、设计精良的前端代码，而非千篇一律的模板化页面。

## 最佳实践

- 明确指定组件库(如shadcn/ui)和设计系统，确保输出与项目技术栈一致
- 提供参考网站或设计风格描述，避免生成"AI味"的通用界面
- 将设计拆分为独立组件逐一生成，而非一次性生成完整页面
- 响应式设计应作为默认要求，而非额外添加

## 模板与示例

### 示例 Prompt

```
Design a modern dashboard with sidebar navigation using shadcn components
```

### 输出示例

```
Creating dashboard layout with shadcn/ui...

→ Generated components:
  - Sidebar with collapsible navigation groups
  - Header with breadcrumb and user avatar
  - Main content area with responsive grid layout
  - Cards with KPI metrics using Chart.js integration

→ Key design decisions:
  - Dark mode support via next-themes
  - Sidebar collapses to icon-only on mobile
  - Lucide icons for consistent iconography
  - CSS variables for brand color customization

Files created:
  src/components/dashboard/sidebar.tsx
  src/components/dashboard/header.tsx
  src/components/dashboard/kpi-cards.tsx
  src/app/dashboard/layout.tsx
```

## 注意事项

- 生成的UI仍需设计审查，AI对视觉层次和间距的判断有时不够精确
- 动画和微交互需要额外指定，默认输出偏静态
- 复杂布局(如拖拽、看板)建议分步骤生成

## 进阶技巧

- 与Context7技能配合使用，确保shadcn/ui等组件库的使用方式与最新版本一致
- 先生成设计系统文件(colors, typography, spacing tokens)，再基于token生成组件，保持全局一致性
