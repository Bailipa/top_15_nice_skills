# Context7

> GitHub 来源: [upstash/context7](https://github.com/upstash/context7)

## 核心能力

实时拉取最新库文档，消除LLM的API幻觉和过时代码。两种使用模式: CLI+Skills(无需MCP)和MCP(原生工具调用)，确保Agent始终基于最新官方文档生成代码。

## 最佳实践

- 在prompt末尾添加"use context7"触发文档拉取，确保引用的API与最新版本一致
- 指定具体库名和版本号(如"next.js 14")，避免拉取错误版本的文档
- CLI模式适合轻量场景，MCP模式适合深度集成和频繁调用
- 对于多库项目，分别拉取各库文档而非一次性全量加载

## 模板与示例

### 示例 Prompt

```
Create a Next.js middleware that checks for a valid JWT. use context7
```

### 输出示例

```
Fetching latest Next.js middleware documentation via Context7...

→ Retrieved docs for next.js 14.2 (middleware, NextRequest, NextResponse)

Generated middleware:
```typescript
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token')?.value
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  try {
    verifyJWT(token)
    return NextResponse.next()
  } catch {
    return NextResponse.redirect(new URL('/login', request.url))
  }
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/protected/:path*'],
}
```

→ Based on Next.js 14.2 docs (retrieved via Context7)
```

## 注意事项

- 首次拉取文档需要网络连接，离线环境下无法使用
- 不同库的文档质量和覆盖度存在差异，核心库文档通常最完整
- MCP模式需要Agent框架支持MCP协议

## 进阶技巧

- 在项目CLAUDE.md或Skills配置中设置常用库列表，每次会话自动拉取最新文档
- 结合Frontend Design技能: Context7确保API正确 + Frontend Design确保UI质量
