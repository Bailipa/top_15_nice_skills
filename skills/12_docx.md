# DOCX

> GitHub 来源: [anthropics/skills](https://github.com/anthropics/skills)

## 核心能力

Word文档创建、编辑、修订追踪(红字批注)、OOXML操作。支持添加批注、修改文档结构、保留原有格式、文本提取等操作，适用于合同编辑、报告生成、文档审阅等专业场景。

## 最佳实践

- 编辑现有文档时始终启用修订追踪(tracked changes)，保留修改历史便于审阅
- 使用样式(Styles)而非直接格式化，确保文档结构一致且易于维护
- 添加批注时关联到具体文本范围，而非整个段落，提高审阅精确度
- 操作OOXML前备份原始文件，XML修改不可逆且容易引入格式错误

## 模板与示例

### 示例 Prompt

```
Edit this contract document and add tracked changes for the new terms
```

### 输出示例

```
Processing contract.docx...

→ Loaded document: 23 pages, 8,450 words
→ Enabling tracked changes mode

Modifications:
1. Section 3.2 (Payment Terms):
   [DELETED] Net 30 days
   [INSERTED] Net 45 days
   Comment: "Extended payment window per client request"

2. Section 5.1 (Liability):
   [DELETED] liability shall not exceed $50,000
   [INSERTED] liability shall not exceed $100,000
   Comment: "Increased cap to match industry standard"

3. Section 7.4 (Termination):
   [INSERTED] Either party may terminate with 60 days written notice
   Comment: "Added mutual termination clause"

Output: contract_revised.docx
→ 3 tracked changes
→ 2 inline comments
→ Original formatting preserved
```

## 注意事项

- 复杂的Word格式(嵌套表格、SmartArt、嵌入对象)可能无法完美保留
- 修订追踪在多次编辑后可能导致文档体积膨胀，定期接受/拒绝修订
- OOXML操作需要理解Word的XML结构，直接编辑可能破坏文档的打开兼容性

## 进阶技巧

- 与PDF Processing技能组合: 对合同文档先进行DOCX修订追踪编辑，再转换为PDF正式版
- 使用模板文档(含预定义样式和占位符)批量生成报告，避免每次从零构建文档结构
