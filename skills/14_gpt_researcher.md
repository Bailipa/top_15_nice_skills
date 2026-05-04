# GPT Researcher

> GitHub 来源: [assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher)

## 核心能力

自主深度研究代理，生成带引用的详细研究报告。采用planner→execution agents→publisher三阶段架构，支持本地文档和web研究，可从多源信息综合分析并产出结构化报告。

## 最佳实践

- 明确研究范围和深度要求，过于宽泛的课题会导致报告聚焦不足
- 指定输出格式(报告、摘要、要点列表)，不同格式适合不同使用场景
- 对于需要引用精确数据的任务，指定数据来源的权威性要求
- 研究本地文档时确保文档格式可解析(PDF、Markdown、TXT优先)

## 模板与示例

### 示例 Prompt

```
/gpt-researcher Conduct research on the current state of AI agents in production
```

### 输出示例

```
Initiating deep research: AI agents in production

📋 Planning phase:
→ Generated 5 research sub-questions
→ 1. What AI agent frameworks are used in production today?
→ 2. What are the main challenges deploying AI agents at scale?
→ 3. Which companies have successfully deployed autonomous agents?
→ 4. What safety and guardrail mechanisms are industry standard?
→ 5. What is the ROI and business impact of AI agent adoption?

🔍 Execution phase:
→ Scraping 23 sources (web search + documentation)
→ Analyzing: LangChain survey 2024, McKinsey AI report, Anthropic safety paper...

📝 Publishing phase:

# AI Agents in Production: State of the Field (March 2024)

## Executive Summary
AI agent adoption in production has grown 340% YoY, with
framework maturation and safety tooling as key enablers...

## Key Findings
1. **Framework Landscape**: LangChain/LangGraph (45% market share),
   CrewAI (18%), AutoGen (15%) [1][3]
2. **Deployment Challenges**: Reliability (87% cite), cost management
   (72%), observability (68%) [2][5]
3. **ROI**: Average 3.2x productivity improvement for documented
   deployments [4]

## Citations
[1] LangChain State of AI Agents Survey 2024
[2] McKinsey: AI in Enterprise Report Q1 2024
...

Research complete: 1,850 words, 8 citations, 3 tables
```

## 注意事项

- 深度研究需要较长时间(通常2-5分钟)，不适合实时交互场景
- 网络研究的结果受搜索源质量影响，可能包含过时或错误信息
- 引用来源需要人工验证关键数据的准确性

## 进阶技巧

- 与Tavily技能组合: GPT Researcher负责深度分析，Tavily补充实时最新动态
- 安装为Claude Skill: `npx skills add assafelovic/gpt-researcher`，可直接在Claude Code中触发
