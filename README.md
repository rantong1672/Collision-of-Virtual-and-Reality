# CoVR (AI-JiaoHu) 架构说明

## 目录结构

```
AI-JiaoHu/
├── .venv/                     # 本地 Python 虚拟环境（独立依赖，不依赖系统 Python）
├── backend/
│   ├── app/
│   │   ├── main.py            # 入口：创建 FastAPI + 挂载路由 + 启动 uvicorn
│   │   ├── config.py          # YAML 配置加载/保存 + 环境变量展开
│   │   ├── api/               # HTTP API 路由模块（按功能拆分，互不干扰）
│   │   │   ├── motion_api.py  #   /api/motions — 动作 VMD 扫描与列表
│   │   │   ├── resource_api.py#   /api/models, /api/environments, /api/import — 模型/环境/导入
│   │   │   ├── config_api.py  #   /api/config — 配置读写
│   │   │   ├── log_api.py     #   /api/logs — 对话日志
│   │   │   ├── llm_api.py     #   /api/llm/* — LLM 提供商 CRUD + 测试
│   │   │   ├── tts_api.py     #   /api/tts/* — TTS 提供商 CRUD + 测试
│   │   │   └── import_api.py  #   导入解压逻辑（被 resource_api 调用）
│   │   ├── llm/               # LLM 适配器
│   │   │   ├── base.py                  # 抽象基类
│   │   │   ├── openai_compatible_adapter.py  # 通用 OpenAI 兼容适配器
│   │   │   ├── deepseek_adapter.py      # DeepSeek 适配器
│   │   │   ├── provider_manager.py      # LLM 提供商管理 + 安全验证
│   │   │   └── prompt_builder.py        # 系统 prompt 构建（动态注入动作列表）
│   │   ├── tts/               # TTS 适配器
│   │   │   ├── base.py                  # 抽象基类
│   │   │   ├── edge_tts_adapter.py      # Edge-TTS（免费，备用）
│   │   │   ├── doubao_tts_adapter.py    # 豆包 TTS（火山引擎）
│   │   │   ├── xiaomi_tts_adapter.py    # 小米 MiMo TTS
│   │   │   ├── gptsovits_adapter.py     # GPT-SoVITS 本地
│   │   │   ├── factory.py               # TTS 工厂
│   │   │   └── tts_provider_manager.py  # TTS 提供商管理 + 安全验证
│   │   ├── orchestrator/      # 会话编排
│   │   │   ├── orchestrator.py          # LLM → 分句 → TTS → 推送
│   │   │   └── sentence_splitter.py     # 流式分句
│   │   ├── skills/            # 技能系统
│   │   │   ├── base.py                  # 技能基类
│   │   │   ├── manager.py               # 技能发现与调度
│   │   │   └── enabled/                 # 已启用技能（自动发现）
│   │   └── ws/                # WebSocket
│   │       └── handler.py               # WS 消息处理 + 会话管理
│   └── requirements.txt       # Python 依赖
├── frontend/
│   ├── public/
│   │   ├── models/            # PMX 模型（每个子文件夹含 model.pmx + textures）
│   │   ├── environments/      # PMX 环境（同上）
│   │   ├── motions/           # VMD 动作（按分类子文件夹组织）
│   │   │   ├── emotions/      #   表情情绪动作
│   │   │   ├── idle/          #   站姿待机动作
│   │   │   └── locomotion/    #   移动行走动作
│   │   └── audio/             # TTS 生成的音频
│   ├── src/
│   │   ├── main.js            # 前端入口
│   │   ├── mmd/               # Three.js MMD 渲染
│   │   │   ├── MMDScene.js              # 场景 + 渲染循环
│   │   │   ├── ModelManager.js          # PMX 模型加载
│   │   │   ├── MotionManager.js         # VMD 动作播放
│   │   │   ├── motion_map.js            # 动作注册表（动态加载）
│   │   │   ├── MorphController.js       # 表情控制
│   │   │   ├── HeadLookController.js    # 头部朝向视角
│   │   │   ├── BlinkController.js       # 自动眨眼
│   │   │   ├── LipSync.js               # 口型同步
│   │   │   └── EnvironmentManager.js    # 环境加载切换
│   │   ├── net/
│   │   │   └── WebSocketClient.js       # WS 通信
│   │   └── chat/              # 聊天 UI 组件
│   └── index.html
├── electron/
│   ├── main.js                # Electron 主进程：启停后端/前端，窗口管理
│   ├── loading.html           # 启动加载页
│   └── config.json            # GPU 模式配置
├── config/
│   └── config.yaml            # 应用配置（LLM/TTS/角色等）
└── data/
    ├── llm_providers/          # LLM 提供商配置（每个一个 JSON）
    └── tts_providers/          # TTS 提供商配置（每个一个 JSON）
```

## 关键设计

### 1. 模块隔离
- **main.py** 只做入口，不包含业务逻辑
- 每个 API 模块（`api/` 下的文件）独立，通过 `set_root()` / `set_config_ref()` / `set_provider_manager()` 注入依赖
- 一个模块的导入错误不会导致整个应用崩溃
- handler.py 通过依赖注入获取 motion scanner 和 provider 管理器，避免循环引用

### 2. 延迟加载
- 路由模块在 `_register_routes()` 中按需导入
- 技能、适配器等在首次请求时才初始化
- 模块级重导入（如 `from app.llm.provider_manager import ValidationError`）放在函数体内

### 3. 本地环境
- Python 依赖安装在 `.venv/` 本地虚拟环境中
- Electron 启动时优先查找 `.venv/Scripts/python.exe`
- 不依赖系统全局 Python 包

### 4. 动作系统
- VMD 文件按 `emotions/`、`idle/`、`locomotion/` 分类存放
- 后端自动扫描所有子文件夹，返回分类列表
- LLM system prompt 动态注入可用动作列表
- 新增 VMD 文件只需放入对应文件夹，重启即生效

### 5. 通信流程
```
用户输入 → WebSocket → handler.py → Session(orchestrator)
  → LLM.chat() → 流式分句 → TTS.synth() → 推送音频URL+文本+情绪+动作
  → 前端播放
```
