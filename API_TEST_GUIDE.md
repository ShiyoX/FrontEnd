# API测试指南

本指南将帮助您测试智能菜谱生成系统的后端API。

## 前提条件

1. ✅ 后端服务已启动在 `http://localhost:8000`
2. ✅ 前端项目已在当前目录

## 测试方法

### 方法1: 使用Swagger UI（推荐）

最简单的测试方法是使用FastAPI自动生成的交互式文档：

**访问地址**: http://localhost:8000/docs

**操作步骤**:
1. 在浏览器中打开 `http://localhost:8000/docs`
2. 你会看到所有API端点的列表
3. 点击任意端点可以展开详情
4. 点击 "Try it out" 按钮
5. 填写请求参数
6. 点击 "Execute" 执行请求
7. 查看响应结果

**替代文档**: http://localhost:8000/redoc （另一种文档风格）

---

### 方法2: 使用前端DishManager.vue

前端已经集成了所有API调用，直接使用前端界面测试：

**启动前端**:
```bash
npm run dev
```

**测试步骤**:

#### 1. 测试配置管理
- 进入"我的食材"菜单
- 添加食材（例如：鸡肉,牛肉,土豆）
- 进入"智能推荐"菜单，滚动到底部
- 点击"同步配置到后端"按钮
- 点击"从后端载入配置"按钮验证

#### 2. 测试菜谱生成
- 在"智能推荐"菜单中
- 填写配置：
  - 用餐人数：4
  - 特殊要求：少油少盐
  - 预算限制：100
- 点击"后端生成菜谱"按钮
- 等待几秒，查看生成的菜谱列表

#### 3. 测试今日菜谱
- 在"智能推荐"菜单中
- 点击"获取今日菜谱"按钮
- 查看返回的菜谱信息

#### 4. 测试系统信息
- 在"智能推荐"菜单中
- 滚动到"系统信息与调试"区域
- 点击"API信息"按钮
- 点击"根路径信息"按钮
- 点击"错误处理测试"按钮

---

### 方法3: 使用curl命令行

适合快速测试单个接口：

#### 1. 测试根路径
```bash
curl http://localhost:8000/
```

#### 2. 获取API信息
```bash
curl http://localhost:8000/api/info
```

#### 3. 获取所有配置
```bash
curl http://localhost:8000/api/config/all
```

#### 4. 更新配置（批量）
```bash
curl -X POST http://localhost:8000/api/config/all \
  -H "Content-Type: application/json" \
  -d '{
    "updates": {
      "ingredients": {
        "description": "可用食材列表",
        "value": "鸡肉,牛肉,猪肉,鸡蛋,西红柿,土豆"
      },
      "serving_count": {
        "description": "默认用餐人数",
        "value": "4"
      },
      "requirements": {
        "description": "特殊饮食要求",
        "value": "少油少盐,低热量"
      }
    }
  }'
```

#### 5. 生成菜谱
```bash
curl -X POST http://localhost:8000/api/recipes/generate \
  -H "Content-Type: application/json" \
  -d '{
    "ingredients": "鸡肉,牛肉,土豆,西红柿,鸡蛋",
    "serving_count": 4,
    "requirements": "少油少盐",
    "budget_limit": "100"
  }'
```

#### 6. 获取今日菜谱
```bash
curl http://localhost:8000/api/recipes/today
```

#### 7. 错误测试端点
```bash
curl http://localhost:8000/api/error-test
```

---

### 方法4: 使用Postman

如果你安装了Postman，可以导入以下集合：

#### 创建Postman集合

1. 打开Postman
2. 创建新集合 "Recipe API"
3. 添加以下请求：

**请求1: 获取API信息**
- Method: GET
- URL: `http://localhost:8000/api/info`

**请求2: 获取所有配置**
- Method: GET
- URL: `http://localhost:8000/api/config/all`

**请求3: 更新配置**
- Method: POST
- URL: `http://localhost:8000/api/config/all`
- Headers: `Content-Type: application/json`
- Body (raw JSON):
```json
{
  "updates": {
    "ingredients": {
      "description": "可用食材列表",
      "value": "鸡肉,牛肉,猪肉,鸡蛋,西红柿,土豆"
    },
    "serving_count": {
      "description": "默认用餐人数",
      "value": "4"
    }
  }
}
```

**请求4: 生成菜谱**
- Method: POST
- URL: `http://localhost:8000/api/recipes/generate`
- Headers: `Content-Type: application/json`
- Body (raw JSON):
```json
{
  "ingredients": "鸡肉,牛肉,土豆,西红柿,鸡蛋",
  "serving_count": 4,
  "requirements": "少油少盐",
  "budget_limit": "100"
}
```

**请求5: 获取今日菜谱**
- Method: GET
- URL: `http://localhost:8000/api/recipes/today`

---

## 测试场景

### 场景1: 完整工作流测试

**步骤**:
1. 配置食材和要求
2. 生成菜谱
3. 查看今日菜谱
4. 验证数据持久化

**curl命令序列**:
```bash
# 1. 配置食材
curl -X POST http://localhost:8000/api/config/all \
  -H "Content-Type: application/json" \
  -d '{
    "updates": {
      "ingredients": {
        "value": "鸡肉,土豆,西红柿,鸡蛋,洋葱"
      },
      "serving_count": {
        "value": "4"
      },
      "requirements": {
        "value": "家常菜,30分钟内"
      }
    }
  }'

# 2. 生成菜谱
curl -X POST http://localhost:8000/api/recipes/generate \
  -H "Content-Type: application/json" \
  -d '{
    "ingredients": "鸡肉,土豆,西红柿,鸡蛋,洋葱",
    "serving_count": 4,
    "requirements": "家常菜,30分钟内"
  }'

# 3. 获取今日菜谱
curl http://localhost:8000/api/recipes/today

# 4. 验证配置已保存
curl http://localhost:8000/api/config/all
```

---

### 场景2: 黑名单功能测试

测试禁用食材和菜谱黑名单：

```bash
# 设置黑名单
curl -X POST http://localhost:8000/api/config/all \
  -H "Content-Type: application/json" \
  -d '{
    "updates": {
      "ingredients": {
        "value": "鸡肉,虾仁,花生,牛肉"
      },
      "forbidden_ingredients": {
        "value": "花生"
      },
      "blacklist": {
        "value": "辣味菜品"
      }
    }
  }'

# 生成菜谱（应该避免花生和辣味）
curl -X POST http://localhost:8000/api/recipes/generate \
  -H "Content-Type: application/json" \
  -d '{
    "ingredients": "鸡肉,虾仁,牛肉",
    "forbidden_ingredients": "花生",
    "blacklist": "辣味菜品",
    "serving_count": 4
  }'
```

---

### 场景3: 预算限制测试

```bash
curl -X POST http://localhost:8000/api/recipes/generate \
  -H "Content-Type: application/json" \
  -d '{
    "ingredients": "鸡肉,土豆,胡萝卜",
    "serving_count": 4,
    "budget_limit": "50",
    "requirements": "经济实惠"
  }'
```

---

## 验证数据持久化

检查后端data目录：

```bash
# 查看配置文件
ls -la backend/data/config/

# 查看菜谱文件
ls -la backend/data/recipes/

# 查看具体配置内容
cat backend/data/config/ingredients.json

# 查看今日菜谱
cat backend/data/recipes/$(date +%Y-%m-%d).json
```

---

## 常见问题排查

### 1. 连接失败
**问题**: `Failed to connect to localhost:8000`

**检查**:
```bash
# 确认后端是否运行
curl http://localhost:8000/

# 检查端口占用
netstat -ano | findstr :8000  # Windows
lsof -i :8000                  # Mac/Linux
```

### 2. 422 验证错误
**问题**: 返回422状态码

**原因**: 请求数据格式不正确

**检查**:
- 确保Content-Type是application/json
- 检查JSON格式是否正确
- 查看错误详情中的detail字段

### 3. 菜谱生成失败
**问题**: 生成菜谱时返回错误

**检查**:
- 确认Dify API密钥是否正确配置
- 检查后端.env文件
- 查看后端控制台日志

### 4. 数据未保存
**问题**: 配置更新后未持久化

**检查**:
- 确认data目录是否存在且有写权限
- 检查后端日志中的错误信息
- 验证文件系统权限

---

## 测试检查清单

- [ ] ✅ 根路径访问正常 (GET /)
- [ ] ✅ API信息返回正常 (GET /api/info)
- [ ] ✅ 获取所有配置 (GET /api/config/all)
- [ ] ✅ 更新配置成功 (POST /api/config/all)
- [ ] ✅ 配置持久化到文件
- [ ] ✅ 生成菜谱成功 (POST /api/recipes/generate)
- [ ] ✅ 获取今日菜谱 (GET /api/recipes/today)
- [ ] ✅ 菜谱持久化到文件
- [ ] ✅ 黑名单功能正常
- [ ] ✅ 预算限制功能正常
- [ ] ✅ 错误处理正常
- [ ] ✅ 前端界面可以正常调用API

---

## 推荐测试顺序

1. **第一步**: 访问Swagger文档 (http://localhost:8000/docs)
2. **第二步**: 使用Swagger测试GET /api/info
3. **第三步**: 使用Swagger测试配置管理
4. **第四步**: 使用前端界面测试完整流程
5. **第五步**: 使用curl测试特定场景
6. **第六步**: 验证数据文件是否正确生成

---

*测试指南版本: 1.0*  
*最后更新: 2025-10-31*
