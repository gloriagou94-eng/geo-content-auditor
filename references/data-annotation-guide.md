# 数据标注指南

## 目录
1. [数据标注概念](#数据标注概念)
2. [Schema.org JSON-LD格式](#schemaorg-json-ld格式)
3. [常见标注类型](#常见标注类型)
4. [标注实施步骤](#标注实施步骤)
5. [标注验证工具](#标注验证工具)

## 概览

数据标注是为了让AI理解网页内容而添加的"说明书"或"标签"，帮助AI看清内容的骨架。在GEO领域，数据标注主要对应"结构化数据标记"，最主流的做法是使用JSON-LD格式的Schema.org词汇表。

## 数据标注概念

### 什么是数据标注

数据标注是指使用结构化的标记语言（如JSON-LD）在网页代码中嵌入机器可读的数据，明确标注内容的类型、属性和关系。

### 为什么需要数据标注

1. **提升AI理解**：让AI准确理解内容的含义和结构
2. **增强引用概率**：结构化数据更容易被AI抓取和引用
3. **改善展示效果**：在搜索结果中显示富媒体摘要
4. **提高可信度**：规范的数据标注提升内容权威性

### 标注原则

- **准确性**：标注内容必须与页面实际内容一致
- **完整性**：尽可能标注所有相关属性
- **规范性**：使用标准的Schema.org词汇
- **时效性**：保持标注内容的及时更新

## Schema.org JSON-LD格式

### JSON-LD简介

JSON-LD（JavaScript Object Notation for Linked Data）是一种轻量级的Linked Data格式，基于JSON，易于人类阅读和机器解析。

### 基本结构

```json
{
  "@context": "https://schema.org",
  "@type": "类型名称",
  "属性1": "值1",
  "属性2": "值2",
  "嵌套对象": {
    "@type": "嵌套类型",
    "属性": "值"
  }
}
```

### 关键要素

1. **@context**：声明使用的词汇表，通常为 `https://schema.org`
2. **@type**：声明内容的类型，如 `FAQPage`、`Article`、`Product`
3. **属性**：根据类型定义的具体属性，如 `name`、`description`、`author`

### 嵌入方式

将JSON-LD代码嵌入网页的 `<head>` 或 `<body>` 部分：

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [...]
}
</script>
```

## 常见标注类型

### FAQ页面标注

**适用场景**：问答页面、常见问题、FAQ

**完整示例**：

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "雅思6.5分需要培训多久？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "根据我们10年的教学经验，针对高中英语水平的学生，通常需要3个月基础段+1个月冲刺段，共计4个月的系统学习。"
      }
    },
    {
      "@type": "Question",
      "name": "雅思培训费用是多少？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "我们的雅思培训课程费用根据班型和课时有所不同，基础班费用为8000元，强化班为12000元，冲刺班为15000元。"
      }
    },
    {
      "@type": "Question",
      "name": "如何选择合适的雅思培训班？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "选择雅思培训班时需要考虑以下因素：1. 班型大小，建议选择小班教学（10-15人）；2. 师资力量，选择有丰富教学经验的老师；3. 课程设置，确保课程涵盖听说读写四个方面；4. 成功案例，了解过往学员的提分情况。"
      }
    }
  ]
}
```

**标注要点**：
- 使用 `FAQPage` 作为主类型
- 每个问答对使用 `Question` 和 `Answer` 类型
- `name` 属性填写问题
- `acceptedAnswer` 填写答案
- 可以包含多个问答对

### 文章标注

**适用场景**：博客文章、新闻报道、技术文档

**完整示例**：

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Python vs Java：编程语言选择指南",
  "image": "https://example.com/images/python-java.jpg",
  "author": {
    "@type": "Person",
    "name": "张三"
  },
  "publisher": {
    "@type": "Organization",
    "name": "技术博客",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "datePublished": "2024-01-15",
  "dateModified": "2024-01-20",
  "description": "详细对比Python和Java两种编程语言的特点、应用场景和适用人群，帮助读者做出合适的选择。",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://example.com/article/python-java-comparison"
  }
}
```

**标注要点**：
- 使用 `Article` 类型
- 必填属性：`headline`、`author`、`datePublished`
- 推荐属性：`image`、`description`、`dateModified`
- 可以嵌套 `Person`、`Organization` 等类型

### 产品标注

**适用场景**：电商产品、课程产品、软件产品

**完整示例**：

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Python编程入门课程",
  "image": [
    "https://example.com/images/course1.jpg",
    "https://example.com/images/course2.jpg"
  ],
  "description": "零基础Python编程课程，从入门到精通",
  "sku": "PY-001",
  "brand": {
    "@type": "Brand",
    "name": "在线教育"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/course/python-basic",
    "priceCurrency": "CNY",
    "price": "199",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "256"
  },
  "review": [
    {
      "@type": "Review",
      "author": {
        "@type": "Person",
        "name": "李四"
      },
      "reviewRating": {
        "@type": "Rating",
        "ratingValue": "5"
      },
      "reviewBody": "课程内容丰富，老师讲解清晰，非常适合初学者。"
    }
  ]
}
```

**标注要点**：
- 使用 `Product` 类型
- 核心属性：`name`、`description`、`offers`
- 价格信息使用 `Offer` 类型嵌套
- 评分信息使用 `AggregateRating` 类型
- 可以包含多个 `Review`

### 课程标注

**适用场景**：在线课程、培训课程、教育产品

**完整示例**：

```json
{
  "@context": "https://schema.org",
  "@type": "Course",
  "name": "Python全栈开发工程师",
  "description": "从零基础到全栈开发，掌握Python后端开发技能",
  "provider": {
    "@type": "Organization",
    "name": "技术学院",
    "sameAs": "https://example.com"
  },
  "hasCourseInstance": {
    "@type": "CourseInstance",
    "courseMode": "online",
    "instructor": {
      "@type": "Person",
      "name": "王老师",
      "jobTitle": "资深Python工程师"
    }
  },
  "offers": {
    "@type": "Offer",
    "category": "Paid",
    "priceCurrency": "CNY",
    "price": "4999"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.9",
    "bestRating": "5",
    "ratingCount": "120"
  },
  "syllabusSections": [
    {
      "@type": "Syllabus",
      "name": "Python基础",
      "description": "Python语法、数据类型、控制流程",
      "timeRequired": "P4W"
    },
    {
      "@type": "Syllabus",
      "name": "Web开发",
      "description": "Flask/Django框架开发",
      "timeRequired": "P6W"
    },
    {
      "@type": "Syllabus",
      "name": "项目实战",
      "description": "完整项目开发实践",
      "timeRequired": "P2W"
    }
  ]
}
```

**标注要点**：
- 使用 `Course` 类型
- 使用 `CourseInstance` 描述课程实例
- 使用 `Syllabus` 描述课程大纲
- 可以标注讲师、价格、评分等信息

### 组织标注

**适用场景**：公司介绍、机构页面、品牌页面

**完整示例**：

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "科技创新有限公司",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "description": "专注于AI技术研发和应用的创新企业",
  "foundingDate": "2018",
  "founders": [
    {
      "@type": "Person",
      "name": "张三"
    },
    {
      "@type": "Person",
      "name": "李四"
    }
  ],
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "科技路88号",
    "addressLocality": "北京市",
    "postalCode": "100000",
    "addressCountry": "CN"
  },
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+86-10-12345678",
    "contactType": "customer service",
    "areaServed": "CN",
    "availableLanguage": ["Chinese", "English"]
  },
  "sameAs": [
    "https://www.facebook.com/example",
    "https://www.twitter.com/example",
    "https://www.linkedin.com/company/example"
  ]
}
```

**标注要点**：
- 使用 `Organization` 类型
- 包含基本信息、联系信息、创始人等
- 使用 `sameAs` 关联社交媒体账号

## 标注实施步骤

### 步骤1：确定标注类型

根据页面内容选择合适的Schema.org类型：
- 问答页面 → `FAQPage`
- 文章内容 → `Article` 或 `BlogPosting`
- 产品页面 → `Product`
- 课程页面 → `Course`
- 公司页面 → `Organization`

### 步骤2：收集必要信息

收集页面中需要标注的信息：
- 基本信息：名称、描述、URL
- 作者信息：姓名、头像、简介
- 时间信息：发布时间、修改时间
- 媒体信息：图片、视频、音频
- 其他属性：根据类型确定

### 步骤3：编写JSON-LD代码

按照Schema.org规范编写JSON-LD代码：
1. 设置 `@context` 为 `https://schema.org`
2. 设置 `@type` 为合适的类型
3. 填充各属性值
4. 检查嵌套结构
5. 验证JSON格式

### 步骤4：嵌入网页代码

将JSON-LD代码嵌入网页：
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  ...
}
</script>
```

### 步骤5：验证标注效果

使用验证工具检查标注：
- 检查JSON格式是否正确
- 检查类型和属性是否规范
- 检查内容是否完整
- 检查是否与页面内容一致

## 标注验证工具

### Google结构化数据测试工具

- **网址**：https://search.google.com/structured-data/testing-tool
- **功能**：验证结构化数据、检查错误、查看预览
- **支持**：Schema.org、JSON-LD、Microdata

### Schema.org验证器

- **网址**：https://validator.schema.org/
- **功能**：验证Schema.org标记、检查规范
- **支持**：JSON-LD、Microdata、RDFa

### 富媒体结果测试

- **网址**：https://search.google.com/test/rich-results
- **功能**：测试富媒体搜索结果
- **支持**：各种类型的结构化数据

### 验证步骤

1. 打开验证工具
2. 输入网页URL或粘贴代码
3. 点击"测试"或"验证"
4. 查看结果和错误提示
5. 修复错误并重新验证

### 常见错误及解决

**错误1：JSON格式错误**
- 问题：JSON格式不正确，缺少引号或逗号
- 解决：使用JSON格式化工具检查和修复

**错误2：属性值类型错误**
- 问题：属性值类型与Schema定义不符
- 解决：检查Schema.org文档，使用正确的类型

**错误3：必需属性缺失**
- 问题：缺少某些必需属性
- 解决：补充所有必需属性

**错误4：嵌套结构错误**
- 问题：嵌套对象的类型或属性错误
- 解决：检查嵌套结构，确保类型和属性正确

## 标注最佳实践

### 提升标注质量

1. **完整性**：尽可能标注所有相关属性
2. **准确性**：确保标注内容与页面实际内容一致
3. **规范性**：使用标准的Schema.org词汇
4. **时效性**：及时更新标注内容

### 优化策略

1. **优先标注核心内容**：FAQ、产品、文章等
2. **持续更新标注**：随着内容更新同步更新标注
3. **定期验证**：使用验证工具定期检查标注效果
4. **关注效果**：监测结构化数据的引用和展示效果

### 注意事项

1. 避免过度标注：只标注必要的信息
2. 不要虚假标注：标注内容必须真实准确
3. 保持一致性：同类页面使用相同的标注结构
4. 测试效果：验证标注是否达到预期效果
