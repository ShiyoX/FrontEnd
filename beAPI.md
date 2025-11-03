# 后端API接口文档 (beAPI.md)

## API概览

后端系统提供6个核心API端点，支持配置管理、菜谱生成和系统信息查询功能。

## 基础信息

- **Base URL**: `http://localhost:8000`
- **Content-Type**: `application/json`
- **认证**: 当前版本无需认证
- **API版本**: 1.0.0

## API端点列表

### 1. 配置管理端点

#### GET /api/config/all
获取所有配置变量

**描述**: 获取所有可用的配置变量，包括：
- ingredients: 可用食材配置
- serving_count: 用餐人数配置  
- requirements: 特殊要求配置
- budget_limit: 预算限制配置
- forbidden_ingredients: 禁用食材配置
- blacklist: 菜谱黑名单配置

**请求**
```http
GET /api/config/all
```

**响应**
```json
{
  "ingredients": {
    "value": "当前可用食材",
    "description": "食材配置",
    "updated_at": "2024-01-01T00:00:00",
    "default_value": "默认食材列表"
  },
  "serving_count": {
    "value": "默认用餐人数",
    "description": "用餐人数配置",
    "updated_at": "2024-01-01T00:00:00",
    "default_value": "4"
  },
  "requirements": {
    "value": "特殊要求",
    "description": "特殊要求配置",
    "updated_at": "2024-01-01T00:00:00",
    "default_value": ""
  },
  "budget_limit": {
    "value": "预算限制",
    "description": "预算限制配置",
    "updated_at": "2024-01-01T00:00:00",
    "default_value": ""
  },
  "forbidden_ingredients": {
    "value": "禁用食材",
    "description": "禁用食材配置",
    "updated_at": "2024-01-01T00:00:00",
    "default_value": ""
  },
  "blacklist": {
    "value": "菜谱黑名单",
    "description": "菜谱黑名单配置",
    "updated_at": "2024-01-01T00:00:00",
    "default_value": ""
  }
}
```

**响应字段说明**
- `value`: 当前配置值
- `description`: 配置描述
- `updated_at`: 最后更新时间（ISO 8601格式）
- `default_value`: 默认值

#### POST /api/config/all
批量更新配置变量

**描述**: 批量更新配置变量

**请求**
```http
POST /api/config/all
Content-Type: application/json

{
  "updates": {
    "ingredients": {
      "description": "可用食材列表",
      "value": "鸡肉,牛肉,猪肉,鸡蛋,西红柿,土豆,胡萝卜,洋葱,青椒,蘑菇"
    },
    "requirements": {
      "description": "特殊饮食要求",
      "value": "少油少盐,低热量"
    },
    "serving_count": {
      "description": "默认用餐人数",
      "value": "4"
    }
  }
}
```

**请求参数说明**
- `updates`: 要更新的配置变量字典，键为变量名，值为包含value字段的字典
- 支持的配置变量：ingredients, serving_count, requirements, budget_limit, forbidden_ingredients, blacklist

**响应**
```json
{
  "success": true,
  "message": "操作结果消息",
  "updated_variables": ["ingredients", "requirements", "serving_count"],
  "failed_variables": []
}
```

**错误响应**
```json
{
  "success": false,
  "message": "操作结果消息",
  "updated_variables": [],
  "failed_variables": [
    {
      "variable_name": "错误信息"
    }
  ]
}
```

### 2. 菜谱生成端点

#### POST /api/recipes/generate
生成菜谱

**描述**: 生成菜谱

**请求**
```http
POST /api/recipes/generate
Content-Type: application/json

{
  "ingredients": "可用食材",
  "serving_count": 4,
  "requirements": "特殊要求",
  "budget_limit": "预算限制",
  "forbidden_ingredients": "禁用食材",
  "blacklist": "菜谱黑名单",
  "date": "2024-01-01"
}
```

**请求参数说明**
- `ingredients`: **必需**，可用食材
- `serving_count`: 用餐人数（1-20人）
- `requirements`: 特殊要求
- `budget_limit`: 预算限制
- `forbidden_ingredients`: 禁用食材
- `blacklist`: 菜谱黑名单
- `date`: 日期（YYYY-MM-DD格式），不指定时使用当前日期

**响应**
```json
{
  "success": true,
  "data": {
    "menu_summary": {
      "total_recipes": 0,
      "nutrition_balance": "营养搭配分析",
      "dietary_coverage": "饮食覆盖面分析",
      "cost_summary": "成本汇总",
      "recommendations": "额外建议"
    },
    "quality_assurance": {
      "ingredient_compliance": "食材合规性检查",
      "blacklist_compliance": "黑名单合规性检查",
      "safety_compliance": "安全合规性检查"
    },
    "recipes": [
      {
        "name": "菜谱名称",
        "category": "菜品类别（主菜/汤品/素菜/荤菜）",
        "description": "详细描述营养价值和特色",
        "prep_time": 15,
        "cooking_time": 45,
        "serving_size": 50,
        "difficulty_level": 1,
        "ingredients_used": [
          {
            "name": "食材名称",
            "quantity": "用量",
            "unit": "单位",
            "cost": "预估成本"
          }
        ],
        "cooking_instructions": [
          "步骤1：详细制作步骤",
          "步骤2：注意事项和技巧",
          "步骤3：质量控制要点"
        ],
        "nutritional_info": {
          "calories_per_serving": "每份卡路里",
          "protein": "蛋白质含量",
          "carbohydrates": "碳水化合物",
          "fat": "脂肪含量",
          "fiber": "纤维含量",
          "vitamins": ["维生素列表"],
          "minerals": ["矿物质列表"]
        },
        "cost_analysis": {
          "ingredient_cost": "食材成本",
          "labor_cost": "人工成本",
          "total_cost": "总成本",
          "cost_per_serving": "每份成本"
        },
        "food_safety": [
          "食品安全注意事项",
          "储存要求",
          "制作注意事项"
        ],
        "allergen_info": ["过敏原信息"],
        "storage_instructions": "储存说明",
        "reheating_instructions": "加热说明",
        "tags": ["菜品标签"]
      }
    ]
  },
  "error": null,
  "generated_at": "2024-01-01T00:00:00Z"
}
```

**错误响应**
```json
{
  "success": false,
  "data": null,
  "error": "错误信息",
  "generated_at": "2024-01-01T00:00:00Z"
}
```

#### GET /api/recipes/today
获取今日菜谱

**描述**: 获取今日菜谱

**请求**
```http
GET /api/recipes/today
```

**响应**
```json
{
  "success": true,
  "recipe": {
    "text": "菜谱内容",
    "title": "菜谱名称",
    "ingredients": ["食材1", "食材2"],
    "steps": ["步骤1", "步骤2"],
    "cooking_time": "30分钟",
    "difficulty": "中等"
  },
  "config_snapshot": {
    "ingredients": {"value": "鸡肉,蔬菜"},
    "serving_count": {"value": "4"},
    "requirements": {"value": "少油少盐"}
  },
  "generated_at": "2024-01-01T00:00:00Z",
  "error": null
}
```

**响应字段说明**
- `recipe`: 菜谱对象
  - `text`: 菜谱完整文本内容
  - `title`: 菜谱标题
  - `ingredients`: 食材列表数组
  - `steps`: 制作步骤数组
  - `cooking_time`: 烹饪时间
  - `difficulty`: 难度等级
- `config_snapshot`: 生成时的配置快照，包含所有配置变量
- `generated_at`: 生成时间（ISO 8601格式）
- `error`: 错误信息（如有）

**错误响应**
```json
{
  "success": false,
  "recipe": null,
  "config_snapshot": null,
  "generated_at": "2024-01-01T00:00:00Z",
  "error": "错误信息"
}
```

### 3. 系统信息端点

#### GET /api/info
API信息端点

**描述**: 获取API系统信息和状态

**请求**
```http
GET /api/info
```

**响应**
```json
{
  "name": "智能菜谱生成系统",
  "version": "1.0.0",
  "api_version": "v1",
  "description": "基于Dify AI的智能菜谱生成系统后端API服务",
  "endpoints": {
    "config": "/api/config/all",
    "recipes_generate": "/api/recipes/generate",
    "recipes_today": "/api/recipes/today"
  },
  "status": "running",
  "uptime": "运行时长",
  "storage": {
    "type": "JSON文件",
    "config_dir": "data/config",
    "recipes_dir": "data/recipes"
  }
}
```

**响应字段说明**
- `name`: API系统名称
- `version`: 系统版本号
- `api_version`: API版本
- `description`: 系统描述
- `endpoints`: 可用API端点列表
- `status`: 服务状态
- `uptime`: 运行时长
- `storage`: 数据存储信息

#### GET /api/error-test
错误测试端点（用于调试）

**描述**: 错误测试端点（用于调试）

**请求**
```http
GET /api/error-test
```

**响应**
```json
{}
```

#### GET /
根路径

**描述**: 根路径

**请求**
```http
GET /
```

**响应**
```json
{}
```

## 配置变量说明

### 支持的配置变量

| 变量名                  | 类型    | 描述                   | 示例                                                    |
| ----------------------- | ------- | ---------------------- | ------------------------------------------------------- |
| `ingredients`           | string  | 可用食材配置           | "鸡肉,牛肉,猪肉,鸡蛋,西红柿,土豆,胡萝卜,洋葱,青椒,蘑菇" |
| `serving_count`         | integer | 用餐人数配置（1-20人） | 4                                                       |
| `requirements`          | string  | 特殊要求配置           | "少油少盐,低热量"                                       |
| `budget_limit`          | string  | 预算限制配置           | "200"                                                   |
| `forbidden_ingredients` | string  | 禁用食材配置           | "花生,虾仁"                                             |
| `blacklist`             | string  | 菜谱黑名单配置         | "海鲜,辣味"                                             |

## 数据模型定义

### 请求模型

#### BatchConfigUpdateRequest
批量更新配置请求模型
```json
{
  "updates": {
    "变量名": {
      "value": "变量值",
      "description": "变量描述"
    }
  }
}
```

#### RecipeGenerateRequest
菜谱生成请求模型
```json
{
  "ingredients": "可用食材",
  "serving_count": 4,
  "requirements": "特殊要求",
  "budget_limit": "预算限制",
  "forbidden_ingredients": "禁用食材",
  "blacklist": "菜谱黑名单",
  "date": "2024-01-01"
}
```

### 响应模型

#### AllConfigResponse
获取所有配置响应模型
```json
{
  "ingredients": {
    "value": "当前可用食材",
    "description": "食材配置"
  },
  "serving_count": {
    "value": "默认用餐人数",
    "description": "用餐人数配置"
  },
  "requirements": {
    "value": "特殊要求",
    "description": "特殊要求配置"
  },
  "budget_limit": {
    "value": "预算限制",
    "description": "预算限制配置"
  },
  "forbidden_ingredients": {
    "value": "禁用食材",
    "description": "禁用食材配置"
  },
  "blacklist": {
    "value": "菜谱黑名单",
    "description": "菜谱黑名单配置"
  }
}
```

#### BatchConfigUpdateResponse
批量更新配置响应模型
```json
{
  "success": true,
  "message": "操作结果消息",
  "updated_variables": ["变量列表"],
  "failed_variables": []
}
```

#### RecipeGenerateResponse
菜谱生成响应模型
```json
{
  "success": true,
  "data": {
    "menu_summary": {},
    "quality_assurance": {},
    "recipes": []
  },
  "error": null,
  "generated_at": "2024-01-01T00:00:00Z"
}
```

#### TodayRecipeResponse
今日菜谱响应模型
```json
{
  "success": true,
  "recipe": {},
  "config_snapshot": {},
  "generated_at": "2024-01-01T00:00:00Z",
  "error": null
}
```

## 错误处理

### 错误码说明

| 状态码 | 错误类型         | 描述         |
| ------ | ---------------- | ------------ |
| 200    | SUCCESS          | 请求成功     |
| 422    | VALIDATION_ERROR | 数据验证失败 |

### 验证错误格式

```json
{
  "detail": [
    {
      "loc": ["字段路径"],
      "msg": "错误消息",
      "type": "错误类型"
    }
  ]
}
```

## 菜谱数据结构

### 菜谱对象结构

每个菜谱包含以下字段：

| 字段名                   | 类型    | 描述             |
| ------------------------ | ------- | ---------------- |
| `name`                   | string  | 菜谱名称         |
| `category`               | string  | 菜品类别         |
| `description`            | string  | 详细描述         |
| `prep_time`              | integer | 准备时间（分钟） |
| `cooking_time`           | integer | 烹饪时间（分钟） |
| `serving_size`           | integer | 份量             |
| `difficulty_level`       | integer | 难度等级         |
| `ingredients_used`       | array   | 使用的食材列表   |
| `cooking_instructions`   | array   | 烹饪步骤         |
| `nutritional_info`       | object  | 营养信息         |
| `cost_analysis`          | object  | 成本分析         |
| `food_safety`            | array   | 食品安全信息     |
| `allergen_info`          | array   | 过敏原信息       |
| `storage_instructions`   | string  | 储存说明         |
| `reheating_instructions` | string  | 加热说明         |
| `tags`                   | array   | 菜品标签         |

### 菜单汇总结构

| 字段名              | 类型    | 描述           |
| ------------------- | ------- | -------------- |
| `total_recipes`     | integer | 总菜谱数量     |
| `nutrition_balance` | string  | 营养搭配分析   |
| `dietary_coverage`  | string  | 饮食覆盖面分析 |
| `cost_summary`      | string  | 成本汇总       |
| `recommendations`   | string  | 额外建议       |

### 质量保证结构

| 字段名                  | 类型   | 描述             |
| ----------------------- | ------ | ---------------- |
| `ingredient_compliance` | string | 食材合规性检查   |
| `blacklist_compliance`  | string | 黑名单合规性检查 |
| `safety_compliance`     | string | 安全合规性检查   |

## 数据存储

### 配置变量存储

每个配置变量存储在单独的JSON文件中（位于 `data/config/` 目录）：

**文件路径**: `data/config/{variable_name}.json`

**文件格式**:
```json
{
  "value": "当前值",
  "description": "变量描述",
  "updated_at": "2024-01-01T00:00:00",
  "default_value": "默认值"
}
```

**字段说明**:
- `value`: 配置变量的当前值
- `description`: 配置变量的描述信息
- `updated_at`: 最后更新时间（ISO 8601格式）
- `default_value`: 配置变量的默认值

**示例**: `data/config/ingredients.json`
```json
{
  "value": "鸡肉,牛肉,猪肉,鸡蛋,西红柿,土豆",
  "description": "可用食材配置",
  "updated_at": "2024-01-01T12:00:00",
  "default_value": ""
}
```

### 菜谱存储

每日菜谱按日期存储在独立文件中（位于 `data/recipes/` 目录）：

**文件路径**: `data/recipes/{YYYY-MM-DD}.json`

**文件格式**:
```json
{
  "recipe": {
    "text": "菜谱内容",
    "title": "菜谱名称",
    "ingredients": ["食材1", "食材2"],
    "steps": ["步骤1", "步骤2"],
    "cooking_time": "30分钟",
    "difficulty": "中等"
  },
  "generated_at": "2024-01-01T00:00:00",
  "config_snapshot": {
    "ingredients": {"value": "..."},
    "serving_count": {"value": "..."},
    "requirements": {"value": "..."},
    "budget_limit": {"value": "..."},
    "forbidden_ingredients": {"value": "..."},
    "blacklist": {"value": "..."}
  }
}
```

**字段说明**:
- `recipe`: 菜谱内容对象
  - `text`: 菜谱的完整文本描述
  - `title`: 菜谱标题
  - `ingredients`: 所需食材列表
  - `steps`: 制作步骤列表
  - `cooking_time`: 预计烹饪时间
  - `difficulty`: 难度等级
- `generated_at`: 菜谱生成时间（ISO 8601格式）
- `config_snapshot`: 生成菜谱时使用的配置快照，保存所有配置变量的当时值

**示例**: `data/recipes/2024-01-01.json`
```json
{
  "recipe": {
    "text": "宫保鸡丁是一道经典川菜...",
    "title": "宫保鸡丁",
    "ingredients": ["鸡胸肉300g", "花生米50g", "干辣椒10个", "葱姜蒜适量"],
    "steps": [
      "将鸡胸肉切成小丁，用料酒、盐、淀粉腌制15分钟",
      "热锅冷油，炒香花生米，盛出备用",
      "锅内留底油，爆香干辣椒和葱姜蒜",
      "倒入鸡丁快速翻炒至变色",
      "加入调好的宫保汁，翻炒均匀",
      "最后加入花生米，翻炒几下即可出锅"
    ],
    "cooking_time": "30分钟",
    "difficulty": "中等"
  },
  "generated_at": "2024-01-01T18:30:00",
  "config_snapshot": {
    "ingredients": {"value": "鸡肉,花生,辣椒,葱姜蒜"},
    "serving_count": {"value": "4"},
    "requirements": {"value": "川菜,适度辣"},
    "budget_limit": {"value": "50"},
    "forbidden_ingredients": {"value": ""},
    "blacklist": {"value": ""}
  }
}
```

### 存储特性

1. **文件系统存储**: 使用JSON文件进行数据持久化，无需数据库
2. **独立文件**: 每个配置变量和每日菜谱都存储在独立的JSON文件中
3. **配置快照**: 菜谱文件中保存生成时的配置快照，确保可追溯性
4. **自动创建**: 系统会自动创建所需的目录结构
5. **易于备份**: 可直接复制data目录进行备份
6. **版本控制友好**: JSON格式便于版本控制和查看修改历史

## 技术架构

### 系统组件

1. **API层** (`api/`): 处理HTTP请求和响应
   - 路由定义
   - 请求验证
   - 响应格式化

2. **服务层** (`services/`): 业务逻辑处理
   - 配置管理服务
   - Dify AI集成服务
   - 菜谱管理服务

3. **存储层** (`storage/`): 数据持久化
   - JSON文件读写
   - 文件系统管理

4. **配置层** (`config/`): 系统配置
   - 环境变量管理
   - 常量定义

### 依赖服务

- **Dify AI**: 智能菜谱生成核心引擎
- **FastAPI**: 高性能Web框架
- **Uvicorn**: ASGI服务器

## 注意事项

1. **配置管理**: 所有配置变量通过API进行管理，支持批量更新
2. **菜谱生成**: 基于Dify AI的智能菜谱生成，需要提供必要的食材信息
3. **数据验证**: 所有输入数据都会进行严格的验证
4. **错误处理**: 支持详细的错误信息和验证错误
5. **日期格式**: 日期参数使用YYYY-MM-DD格式
6. **数据存储**: 使用JSON文件存储，确保data目录有适当的读写权限
7. **配置快照**: 菜谱生成时会保存配置快照，便于追溯和审计

---

*文档版本: 3.0*  
*更新日期: 2025-10-30*  
*基于OpenAPI规范: 3.1.0*  
*对应后端README版本: 1.0.0*
