## 1. 架构设计

```mermaid
flowchart TB
    subgraph "浏览器端"
        UI["HTML/CSS 用户界面"]
        JS["原生JavaScript 逻辑层"]
        Canvas["Canvas 绘图引擎"]
        LS["localStorage 持久化"]
    end
    UI --> JS
    JS --> Canvas
    JS <--> LS
```

纯前端单文件架构，无后端、无外部依赖。

## 2. 技术说明

- **前端**：纯原生 HTML5 + CSS3 + JavaScript（ES6+），不使用任何框架或库
- **构建工具**：无，直接打开 index.html 即可运行
- **后端**：无
- **数据存储**：浏览器 localStorage，按日期分 key 存储

## 3. 路由定义

单页面应用，无路由。所有功能在一个页面内完成。

## 4. API定义

不适用（无后端）。

## 5. 服务器架构图

不适用（无后端）。

## 6. 数据模型

### 6.1 数据模型定义

```mermaid
erDiagram
    FOOD {
        string name
        number calories
        number protein
        number fat
        number carbs
    }
    INTAKE_RECORD {
        string id
        string foodName
        number grams
        number calories
        number protein
        number fat
        number carbs
        string timestamp
    }
    DAILY_DATA {
        string date
        array records
        number totalCalories
        number totalProtein
        number totalFat
        number totalCarbs
    }
    NUTRITION_TARGETS {
        number calories
        number protein
        number fat
        number carbs
    }
    DAILY_DATA ||--o{ INTAKE_RECORD : contains
    FOOD ||--o{ INTAKE_RECORD : generates
```

### 6.2 数据定义语言

**localStorage 键设计：**

| 键名 | 类型 | 说明 |
|------|------|------|
| `nutrition_targets` | JSON | 营养目标值 `{calories, protein, fat, carbs}` |
| `nutrition_2026-05-28` | JSON | 某日数据 `{date, records: [...]}` |

**每条摄入记录结构：**
```json
{
  "id": "唯一ID（时间戳）",
  "foodName": "鸡胸肉",
  "grams": 200,
  "calories": 330,
  "protein": 62,
  "fat": 7.2,
  "carbs": 0
}
```

**100种内置食物数据结构（每100g）：**
```json
{
  "name": "鸡胸肉",
  "calories": 165,
  "protein": 31,
  "fat": 3.6,
  "carbs": 0
}
```
