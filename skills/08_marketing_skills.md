# Marketing Skills

> GitHub 来源: [guanyang/antigravity-skills](https://github.com/guanyang/antigravity-skills)

## 核心能力

全栈Agent技能框架，包含营销内容生成、品牌策略、文案优化等能力。支持多平台(Claude Code, Cursor, OpenCode, Codex等)，一套技能跨平台运行，专注于商业营销场景的AI辅助创作。

## 最佳实践

- 提供品牌调性指南(voice & tone)作为上下文，确保生成内容与品牌调性一致
- 明确目标受众和营销渠道，不同渠道的内容风格和长度差异显著
- 生成长文案时先产出大纲，确认方向后再展开完整内容
- A/B测试文案变体，不要依赖单一输出的首次生成

## 模板与示例

### 示例 Prompt

```
/marketing-skills Write a product launch email for our new SaaS feature
```

### 输出示例

```
Subject: Your team just got supercharged 🚀 — [Feature Name] is here

Hi [First Name],

We built something we think you'll love.

[Feature Name] is now live — and it solves the [pain point] problem
you've been telling us about.

What it does:
→ [Key benefit 1 in <10 words]
→ [Key benefit 2 in <10 words]
→ [Key benefit 3 in <10 words]

The result? [Specific measurable outcome, e.g., "3x faster onboarding"].

See it in action: [CTA Button: Watch 2-min Demo]

Best,
[Sender Name]
[Company]

---
Email Variants: 3 versions generated (A/B/C)
Channel: Product launch email
Word count: ~85 words (optimal for 25%+ open rate)
CTA: Single clear action → reduces decision fatigue
```

## 注意事项

- AI生成的营销文案需要人工审核品牌合规性和法律合规性
- 不同地区和文化的营销表达差异较大，需指定目标市场
- 自动化内容生成可能导致同质化，需要持续注入差异化创意

## 进阶技巧

- 将营销技能与Tavily搜索组合: 先调研竞品文案趋势，再生成差异化内容
- 创建品牌模板Skill，将品牌指南、常用话术、视觉风格封装为可复用技能
