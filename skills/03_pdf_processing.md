# PDF Processing

> GitHub 来源: [anthropics/skills](https://github.com/anthropics/skills)

## 核心能力

Anthropic官方PDF处理技能，支持PDF表单填充、文档合并、数据提取、格式转换(PPTX to PDF, PDF to images)等操作。可直接在Claude Code等Agent环境中调用，实现端到端的PDF工作流自动化。

## 最佳实践

- 对于大型PDF，先提取关键页面再处理，避免一次性加载导致内存溢出
- 表单填充前先提取字段结构，确认字段名称和类型再写入数据
- 合并文档时注意页面顺序和书签保留，使用临时文件避免源文件损坏
- 格式转换优先使用PDF/A标准以确保长期可读性

## 模板与示例

### 示例 Prompt

```
Use the PDF skill to extract the form fields from invoice.pdf
```

### 输出示例

```
Extracting form fields from invoice.pdf...

Found 8 form fields:
1. "invoice_number" (text) → Current value: "INV-2024-001"
2. "invoice_date" (date) → Current value: "2024-03-15"
3. "client_name" (text) → Current value: ""
4. "client_address" (text) → Current value: ""
5. "subtotal" (calculated) → Current value: "$0.00"
6. "tax_rate" (number) → Current value: "0.08"
7. "tax_amount" (calculated) → Current value: "$0.00"
8. "total" (calculated) → Current value: "$0.00"

Fields available for filling: client_name, client_address
Calculated fields will auto-update when dependent values change.
```

## 注意事项

- 加密或受密码保护的PDF需要先解密才能处理
- 复杂版式PDF的数据提取可能丢失部分格式信息
- 大批量PDF操作建议分批处理，避免Agent会话超时

## 进阶技巧

- 结合Skill Creator将特定PDF工作流封装为可复用技能，如"月度发票批量填充"
- 使用PDF to images与OCR技能链式组合，实现扫描件PDF的可搜索文本提取
