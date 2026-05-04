# Tavily

> GitHub 来源: [tavily-ai/tavily-python](https://github.com/tavily-ai/tavily-python)

## 核心能力

AI原生搜索API，支持搜索、提取URL内容、深度研究三种模式。可替代或增强Agent内置的WebSearch工具，提供更精准的搜索结果和结构化数据返回，专为LLM应用场景优化。

## 最佳实践

- 搜索模式适合获取概览信息，深度研究模式适合需要综合分析的场景
- 使用`include_domains`和`exclude_domains`参数精准控制搜索范围，减少噪声
- 提取URL内容时优先选择结构化较好的页面(如文档站、Wikipedia)
- 将TAVILY_API_KEY存储在环境变量中，不要硬编码在代码或配置文件里

## 模板与示例

### 示例 Prompt

```
/search-online what are the latest developments in quantum computing
```

### 输出示例

```
Searching for: latest developments in quantum computing

Results:
1. [Nature] IBM unveils 1,121-qubit Condor processor (2024)
   → Key advancement in scaling superconducting qubit systems

2. [ArXiv] Error correction breakthrough using surface codes
   → Demonstrated below-threshold error rates for logical qubits

3. [MIT Tech Review] Google's Willow chip achieves quantum supremacy milestone
   → 105-qubit system outperforms classical supercomputers on specific benchmarks

Summary: Recent quantum computing advances focus on three areas:
qubit scaling (IBM Condor), error correction (surface code breakthroughs),
and practical quantum advantage demonstrations (Google Willow).
```

## 注意事项

- 需要TAVILY_API_KEY，免费tier有请求频率限制
- 深度研究模式消耗更多API配额，按需使用
- 搜索结果可能包含付费墙内容，提取时可能无法获取全文

## 进阶技巧

- 将搜索结果与Context7技能组合: Tavily搜索最新信息 + Context7获取精确API文档
- 在深度研究模式中使用`topic`参数指定研究领域(tech, finance, science等)以获得更聚焦的结果
