# 智服在线 - 智能客服系统

基于 Rasa CALM 框架构建的电商智能客服对话系统，支持订单查询、物流跟踪、售后处理等场景。

## 技术栈

- **对话框架**: Rasa CALM (Conversational AI with Language Models)
- **大模型**: 通义千问 (Qwen)
- **数据库**: MySQL
- **ORM**: SQLAlchemy

## 项目结构

```
├── actions/           # 自定义 Action（订单、物流、售后）
├── data/              # 对话流程定义
│   └── flows/
├── domain/            # 领域配置
├── finetuning/        # 模型微调相关
├── ecs.sql            # 数据库建表脚本
├── gen_data.py        # 测试数据生成
├── config.yml         # Rasa 配置
├── credentials.yml    # 通道凭证
└── endpoints.yml      # 服务端点配置
```

## 快速开始

### 1. 环境要求

- Python 3.10+
- MySQL 5.7+
- Rasa Pro / Rasa CALM

### 2. 安装依赖

```bash
pip install rasa rasa-sdk sqlalchemy pymysql faker
```

### 3. 初始化数据库

```bash
mysql -u root -p < ecs.sql
```

### 4. 配置环境变量

创建 `.env` 文件：

```
API_KEY=your_qwen_api_key
LLM_API_HEALTH_CHECK=true
```

### 5. 生成测试数据（可选）

```bash
python gen_data.py
```

### 6. 启动服务

```bash
# 启动 Rasa 服务
rasa run

# 另开终端启动 Action 服务
rasa run actions
```

## 功能模块

- **订单管理**: 查询订单、订单详情、订单状态
- **物流跟踪**: 物流信息查询、物流投诉
- **售后处理**: 退货、换货、退款申请

## License

MIT
