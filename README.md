# 智能菜谱生成系统 - 后端

基于Dify AI的智能菜谱生成系统后端API服务。

## 功能特性

- 🍳 智能菜谱生成（基于Dify AI）
- ⚙️ 配置变量管理
- 💾 JSON文件数据存储
- 🔄 批量配置更新
- 📊 菜谱统计信息
- 🚀 FastAPI高性能API框架
- 📝 自动API文档生成

## 项目结构

```
backend/
├── main.py                 # 主应用入口
├── requirements.txt        # Python依赖
├── .env                   # 环境变量配置
├── data/                  # 数据存储目录
│   ├── config/           # 配置变量JSON文件
│   └── recipes/          # 菜谱JSON文件
├── config/               # 配置模块
│   ├── __init__.py
│   ├── settings.py       # 应用配置
│   └── constants.py      # 常量定义
├── api/                  # API层
│   ├── __init__.py
│   ├── routes.py         # API路由
│   └── models.py         # 数据模型
├── services/             # 服务层
│   ├── __init__.py
│   ├── config_service.py # 配置管理服务
│   ├── dify_service.py   # Dify API服务
│   └── recipe_service.py # 菜谱管理服务
└── storage/              # 存储层
    ├── __init__.py
    ├── json_storage.py   # JSON存储服务
    └── file_manager.py   # 文件管理工具
```

## 快速开始

### 1. 环境要求

- Python 3.8+
- Dify API密钥和端点

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

### 3. 配置环境变量

复制`.env.example`为`.env`并配置：

```env
# Dify API配置
DIFY_API_ENDPOINT=https://api.dify.ai/v1
DIFY_API_KEY=your_dify_api_key_here

# 应用配置
DATA_STORAGE_PATH=./data
CONFIG_DIR=config
RECIPES_DIR=recipes
```

### 4. 启动服务

```bash
# 开发模式（自动重载）
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# 生产模式
uvicorn main:app --host 0.0.0.0 --port 8000
```

### 5. 访问API文档

启动后访问：
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## API端点

### 配置管理

- `GET /api/config/all` - 获取所有配置变量
- `POST /api/config/all` - 批量更新配置变量

### 菜谱生成

- `POST /api/recipes/generate` - 生成菜谱
- `GET /api/recipes/today` - 获取今日菜谱

### 系统状态

- `GET /api/info` - API信息

## 数据存储

### 配置变量存储

每个配置变量存储在单独的JSON文件中：
```json
{
  "value": "当前值",
  "description": "变量描述",
  "updated_at": "2024-01-01T00:00:00",
  "default_value": "默认值"
}
```

### 菜谱存储

每日菜谱按日期存储：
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
    "requirements": {"value": "..."}
  }
}
```

## 开发指南

### 添加新的配置变量

1. 在`config/constants.py`中定义新变量：
```python
CONFIG_VARIABLES = {
    "new_variable": {
        "default_value": "默认值",
        "description": "变量描述"
    }
}
```

2. 在`api/models.py`中添加变量名称常量

### 扩展API功能

1. 在`api/models.py`中定义数据模型
2. 在`services/`中添加业务逻辑
3. 在`api/routes.py`中注册路由

### 测试API

使用Postman或curl测试API：

```bash
# 获取所有配置
curl http://localhost:8000/api/config/all

# 生成菜谱
curl -X POST http://localhost:8000/api/recipes/generate \
  -H "Content-Type: application/json" \
  -d '{"ingredients": "鸡肉,蔬菜", "serving_count": 4}'
```

## 部署说明

### Docker部署

```dockerfile
FROM python:3.9

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 环境变量配置

生产环境需要配置：
- `DIFY_API_ENDPOINT`
- `DIFY_API_KEY`
- `DATA_STORAGE_PATH`

## 故障排除

### 常见问题

1. **Dify API连接失败**
   - 检查API密钥和端点配置
   - 验证网络连接

2. **数据文件权限问题**
   - 确保应用有数据目录的读写权限

3. **端口被占用**
   - 更改端口或停止占用端口的进程

### 日志查看

应用日志输出到控制台，包含：
- 启动信息
- API请求日志
- 错误信息

## 许可证

MIT License

## 联系方式

如有问题请联系开发团队。