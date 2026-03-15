# Factorio Agent 设计文档

**日期：** 2026-03-15
**版本：** 1.0
**状态：** 设计阶段

## 1. 项目概述

### 1.1 目标

构建一个基于LLM的Factorio游戏agent，能够接收玩家的高层目标（如"生产100个红瓶"），自主制定计划并执行，完成游戏中的资源采集和自动化生产线建造任务。

### 1.2 核心特性

- **完全自主运行** - 玩家只需设定目标，agent独立完成所有决策和操作
- **目标驱动** - 接收目标后制定完整计划，按计划执行直到完成或遇到问题
- **玩家参与方式** - 设定高层目标和优先级；遇到无法解决的问题时，agent暂停并等待玩家介入
- **能力范围** - Phase 1覆盖基础生存（手工采矿、建造初始设施）和自动化生产线（传送带、组装机、生产配方设置）

### 1.3 技术选型

- **交互方式：** 通过RCON协议与Factorio通信
- **架构：** Agent SDK + Tool框架
- **决策引擎：** 基于LLM的推理agent（支持多厂商模型）
- **状态管理：** 无状态设计，每次决策时通过RCON按需查询
- **错误处理：** 暂停并等待玩家介入

## 2. 系统架构

### 2.1 核心组件

```
┌─────────────────────────────────────────────────────────┐
│                      玩家界面 (CLI)                      │
│                  输入目标 / 查看状态 / 介入              │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                  Factorio Agent (主程序)                 │
│  - 接收目标                                              │
│  - 制定计划 (LLM推理)                                    │
│  - 调用Tools执行                                         │
│  - 错误处理和玩家请求                                    │
└────────────────────────┬────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
┌────────▼────────┐ ┌───▼────────┐ ┌───▼──────────────┐
│  Model Provider │ │Tool Library│ │  RCON Client     │
│  (多厂商支持)   │ │(工具集)    │ │  (通信层)        │
└─────────────────┘ └────┬───────┘ └───┬──────────────┘
                         │             │
                         └──────┬──────┘
                                │
                    ┌───────────▼───────────┐
                    │  Factorio 游戏服务器  │
                    └───────────────────────┘
```

### 2.2 数据流

1. **玩家输入目标** → Agent接收
2. **Agent查询游戏状态** → 通过Tools → RCON → Factorio
3. **Agent制定计划** → LLM推理（基于状态和目标）
4. **展示计划给玩家** → 等待确认
5. **执行计划** → 循环调用Tools → RCON → Factorio
6. **遇到问题** → 暂停 → 请求玩家帮助
7. **完成目标** → 报告结果 → 等待新目标

### 2.3 技术栈

- **语言：** Python 3.10+
- **LLM SDK：** Anthropic SDK, OpenAI SDK, Google Generative AI SDK
- **RCON库：** factorio-rcon 或自实现
- **配置：** YAML
- **日志：** Python logging

## 3. Tool设计

### 3.1 Tool分类

#### 查询类Tools（只读操作）

| Tool名称 | 功能 | 参数 | 返回值 |
|---------|------|------|--------|
| `get_game_state` | 获取游戏基础状态 | 无 | 游戏时间、玩家位置、生命值、物品栏 |
| `scan_resources` | 扫描周围资源 | 扫描半径 | 附近矿石、树木、水源的位置和数量 |
| `check_inventory` | 检查物品栏 | 无 | 当前携带的所有物品及数量 |
| `get_production_stats` | 查询生产统计 | 无 | 各类物品的生产/消耗速率 |

#### 执行类Tools（修改游戏状态）

| Tool名称 | 功能 | 参数 | 返回值 |
|---------|------|------|--------|
| `move_player` | 移动玩家角色 | 目标坐标(x, y) | 移动是否成功 |
| `mine_resource` | 手工采集资源 | 资源类型、目标位置、数量 | 实际采集到的数量 |
| `craft_item` | 手工制作物品 | 物品名称、数量 | 制作是否成功 |
| `place_entity` | 放置建筑/设备 | 实体类型、位置、朝向 | 放置是否成功 |
| `connect_entities` | 连接设备（如传送带） | 起点、终点、连接类型 | 连接是否成功 |
| `configure_recipe` | 设置组装机配方 | 组装机位置、配方名称 | 配置是否成功 |

#### 特殊Tools

| Tool名称 | 功能 | 参数 | 行为 |
|---------|------|------|------|
| `request_player_help` | 请求玩家介入 | 问题描述、当前状态、建议操作 | 暂停agent，等待玩家响应 |

### 3.2 Tool实现原则

- 每个tool都是原子操作，要么成功要么失败
- Tool内部处理RCON通信细节，对agent透明
- 返回结构化数据（JSON），便于LLM理解
- 包含错误处理和重试逻辑
- 后续可扩展更多tools

### 3.3 Tool基类设计

```python
class Tool(ABC):
    @property
    @abstractmethod
    def name(self) -> str:
        """Tool名称"""
        pass

    @property
    @abstractmethod
    def description(self) -> str:
        """Tool描述（供LLM理解）"""
        pass

    @property
    @abstractmethod
    def parameters(self) -> dict:
        """参数schema（JSON Schema格式）"""
        pass

    @abstractmethod
    def execute(self, **kwargs) -> ToolResult:
        """执行tool操作"""
        pass
```

## 4. Agent工作流程

### 4.1 目标接收与规划

1. **玩家输入目标**
   - 示例："生产100个自动化科技包（红瓶）"
   - Agent接收并理解目标

2. **Agent制定计划**
   - 查询当前状态（`get_game_state`、`check_inventory`）
   - 分析目标需求：
     - 需要哪些原材料？
     - 需要建造哪些设施？
     - 执行顺序是什么？
   - 使用LLM生成执行计划（步骤列表）

3. **向玩家展示计划**
   - 显示完整的执行步骤
   - 显示预计耗时
   - 等待玩家确认或修改

### 4.2 执行循环

```
while 目标未完成:
    1. 查询当前游戏状态（无状态，每次重新获取）
    2. 根据计划确定下一步操作
    3. 调用对应的tool执行
    4. 检查执行结果：
       - 成功 → 更新进度，继续下一步
       - 失败 → 分析原因：
           * 可重试 → 重试当前步骤（最多3次）
           * 需要调整计划 → 重新规划
           * 无法解决 → 调用request_player_help
    5. 定期向玩家报告进度
```

### 4.3 错误处理策略

**可自动恢复的错误（重试）：**
- 资源暂时不足 → 等待或先采集资源
- 路径被阻挡 → 寻找替代路径
- 物品栏满 → 清理或存储物品

**需要玩家介入的情况（暂停）：**
- 遇到敌人攻击（超出当前能力范围）
- 关键资源完全耗尽且无法获取
- 多次尝试失败的操作
- 需要玩家决策的选择（如建造位置冲突）

### 4.4 进度报告

Agent定期向玩家报告：
- 当前正在执行的步骤
- 已完成的进度百分比
- 遇到的问题和解决方式

## 5. 模型配置系统

### 5.1 配置文件设计

**config.yaml**
```yaml
rcon:
  host: localhost
  port: 27015
  password: your_password

# 模型配置
models:
  # 当前使用的模型（启动时读取）
  active: claude-sonnet

  # 模型定义
  providers:
    # Anthropic Claude
    claude-sonnet:
      provider: anthropic
      model: claude-sonnet-4-6
      api_key: ${ANTHROPIC_API_KEY}  # 从环境变量读取
      max_tokens: 4096
      temperature: 0.7

    claude-opus:
      provider: anthropic
      model: claude-opus-4-6
      api_key: ${ANTHROPIC_API_KEY}
      max_tokens: 4096
      temperature: 0.7

    # OpenAI GPT
    gpt-4:
      provider: openai
      model: gpt-4-turbo
      api_key: ${OPENAI_API_KEY}
      max_tokens: 4096
      temperature: 0.7

    # Google Gemini
    gemini-pro:
      provider: google
      model: gemini-1.5-pro
      api_key: ${GOOGLE_API_KEY}
      max_tokens: 4096
      temperature: 0.7

    # 本地模型 (Ollama)
    local-llama:
      provider: ollama
      model: llama3.1:70b
      base_url: http://localhost:11434
      max_tokens: 4096
      temperature: 0.7

agent:
  max_retries: 3
  report_interval: 30  # 秒

logging:
  level: INFO
  file: factorio_agent.log
```

### 5.2 模型切换

- **方式：** 修改config.yaml中的`models.active`值，重启程序
- **抽象层：** 通过ModelProvider接口统一不同厂商的API
- **扩展性：** 添加新模型只需在配置文件中定义，实现对应的Provider类

### 5.3 模型抽象层

```python
# models/base.py
class ModelProvider(ABC):
    @abstractmethod
    def generate(self, prompt: str, tools: list) -> Response:
        pass

# models/factory.py
def create_provider(config: dict) -> ModelProvider:
    """根据配置创建对应的provider"""
    provider_type = config['provider']
    if provider_type == 'anthropic':
        return AnthropicProvider(config)
    elif provider_type == 'openai':
        return OpenAIProvider(config)
    elif provider_type == 'google':
        return GoogleProvider(config)
    elif provider_type == 'ollama':
        return OllamaProvider(config)
    else:
        raise ValueError(f"Unknown provider: {provider_type}")
```

## 6. 玩家交互界面

### 6.1 CLI界面流程

**启动和配置**
```
$ python factorio_agent.py

Factorio Agent v0.1
加载配置: config.yaml
使用模型: claude-sonnet-4-6 (Anthropic)
连接到游戏服务器: localhost:27015
连接成功！

请输入你的目标：
> 生产100个自动化科技包（红瓶）
```

**计划展示**
```
Agent正在分析目标...

执行计划：
1. 采集铁矿石 (需要50个)
2. 采集铜矿石 (需要50个)
3. 手工制作10个铁板
4. 手工制作10个铜板
5. 手工制作5个铁齿轮
6. 建造2个石炉
7. 建造1个组装机1型
8. 设置组装机生产红瓶
9. 等待生产完成

预计耗时：约15分钟

是否开始执行？(y/n/edit)
```

**执行过程显示**
```
[12:30:15] 开始执行...
[12:30:16] ✓ 步骤1/9: 采集铁矿石 (50/50)
[12:30:45] ✓ 步骤2/9: 采集铜矿石 (50/50)
[12:31:02] ✓ 步骤3/9: 手工制作铁板 (10/10)
[12:31:15] ⚠ 步骤4/9: 手工制作铜板 - 铜矿石不足
[12:31:15] → 重新采集铜矿石...
[12:31:30] ✓ 步骤4/9: 手工制作铜板 (10/10)
...
进度: ████████░░░░░░░░ 45% (4/9步骤完成)
```

**请求帮助界面**
```
[12:35:20] ⛔ Agent遇到问题，需要你的帮助

问题：无法在计划位置(100, 50)放置组装机
原因：该位置已有其他建筑

建议操作：
1. 手动清理该位置的建筑
2. 让Agent选择新的位置
3. 取消当前任务

请选择 (1/2/3):
```

**完成提示**
```
[12:45:30] ✅ 目标完成！

总结：
- 耗时：15分32秒
- 执行步骤：9个
- 遇到问题：2个（已解决）
- 当前库存：红瓶 x100

继续下一个目标？(y/n)
```

## 7. 状态管理

### 7.1 设计原则

采用**无状态设计**：agent不持久化游戏状态，每次决策时通过tools按需查询RCON获取最新状态。

### 7.2 数据模型

**基础游戏状态（高频查询）：**
```python
@dataclass
class GameState:
    tick: int                    # 游戏时间
    player_position: tuple       # 玩家位置 (x, y)
    player_health: float         # 生命值
    inventory: dict              # 物品栏 {item_name: count}
```

**资源状态（按需查询）：**
```python
@dataclass
class ResourceScanResult:
    """scan_resources tool的返回结果"""
    resources: list[Resource]
    scan_center: tuple           # 扫描中心点
    scan_radius: int             # 扫描半径

@dataclass
class Resource:
    type: str                    # 资源类型: iron-ore, copper-ore, coal, stone
    position: tuple              # 位置 (x, y)
    amount: int                  # 剩余数量
```

**生产状态（按需查询）：**
```python
@dataclass
class ProductionStats:
    """get_production_stats tool的返回结果"""
    items: dict[str, ItemStats]  # {item_name: stats}

@dataclass
class ItemStats:
    production_rate: float       # 生产速率（个/分钟）
    consumption_rate: float      # 消耗速率（个/分钟）
    current_stock: int           # 当前库存
```

**电力状态（按需查询，未来扩展）：**
```python
@dataclass
class PowerStats:
    """get_power_stats tool的返回结果"""
    production: float            # 发电量（MW）
    consumption: float           # 用电量（MW）
    satisfaction: float          # 满足率（0-1）
    networks: list[PowerNetwork] # 电网列表
```

### 7.3 状态查询流程

```python
class FactorioAgent:
    def execute_step(self, step: Step):
        # 1. 每次执行前，查询必要的状态
        game_state = self.tools['get_game_state'].execute()

        # 2. 根据step类型，查询额外状态
        context = {'game_state': game_state}

        if step.needs_resources:
            # 需要资源信息时才查询
            resources = self.tools['scan_resources'].execute(radius=100)
            context['resources'] = resources

        if step.needs_production_info:
            # 需要生产信息时才查询
            production = self.tools['get_production_stats'].execute()
            context['production'] = production

        # 3. 将context传给LLM做决策
        decision = self.model_provider.generate(
            prompt=f"执行步骤: {step.description}",
            context=context,
            tools=self.tools
        )

        # 4. 执行决策
        return self.execute_tool(decision.tool_name, decision.parameters)
```

### 7.4 为什么选择无状态？

1. **简化设计** - 不需要状态同步逻辑
2. **数据准确** - 每次都是最新的游戏状态
3. **易于调试** - 状态来源单一（RCON查询）
4. **符合设计原则** - 与前期确定的架构一致

**性能考虑：** 如果RCON查询频繁导致性能问题，可以在tool层面添加短期缓存（5-10秒），但这是实现细节，不影响整体架构。

## 8. 项目结构

### 8.1 目录结构

```
factorio_agent/
├── config.yaml              # 配置文件
├── requirements.txt         # Python依赖
├── README.md               # 项目说明
├── main.py                 # 程序入口
│
├── agent/
│   ├── __init__.py
│   ├── core.py             # Agent核心逻辑
│   └── planner.py          # 目标规划器
│
├── models/
│   ├── __init__.py
│   ├── base.py             # ModelProvider抽象基类
│   ├── anthropic_provider.py
│   ├── openai_provider.py
│   ├── google_provider.py
│   ├── ollama_provider.py
│   └── factory.py          # Provider工厂
│
├── rcon/
│   ├── __init__.py
│   ├── client.py           # RCON客户端
│   └── commands.py         # Lua命令模板
│
├── tools/
│   ├── __init__.py
│   ├── base.py             # Tool基类
│   ├── query_tools.py      # 查询类tools
│   ├── action_tools.py     # 执行类tools
│   └── registry.py         # Tool注册表
│
├── ui/
│   ├── __init__.py
│   └── cli.py              # 命令行界面
│
└── utils/
    ├── __init__.py
    ├── config.py           # 配置加载
    └── logger.py           # 日志工具
```

### 8.2 核心类设计

**Agent核心类：**
```python
class FactorioAgent:
    def __init__(self, config: dict):
        self.model_provider = create_provider(config['models'])
        self.rcon_client = RCONClient(config['rcon'])
        self.tools = ToolRegistry.load_all()

    def execute_goal(self, goal: str):
        """执行玩家目标"""
        # 1. 制定计划
        plan = self.create_plan(goal)

        # 2. 展示计划，等待确认
        if not self.confirm_plan(plan):
            return

        # 3. 执行计划
        self.execute_plan(plan)

    def create_plan(self, goal: str) -> Plan:
        """使用LLM制定执行计划"""
        game_state = self.get_game_state()
        prompt = f"目标: {goal}\n当前状态: {game_state}\n请制定执行计划"
        response = self.model_provider.generate(prompt, self.tools)
        return parse_plan(response)

    def execute_plan(self, plan: Plan):
        """执行计划中的每个步骤"""
        for step in plan.steps:
            try:
                result = self.execute_step(step)
                if not result.success:
                    self.handle_failure(step, result)
            except Exception as e:
                self.request_player_help(step, e)
```

### 8.3 数据模型

**执行计划：**
```python
@dataclass
class Plan:
    goal: str                    # 目标描述
    steps: list[Step]            # 执行步骤
    estimated_time: int          # 预计耗时（秒）

@dataclass
class Step:
    id: int
    description: str             # 步骤描述
    tool_name: str              # 使用的tool
    parameters: dict            # tool参数
    status: str                 # pending/running/completed/failed
```

**Tool执行结果：**
```python
@dataclass
class ToolResult:
    success: bool
    data: dict                  # 返回数据
    error: str | None           # 错误信息
```

## 9. 测试策略

### 9.1 测试方法

**1. Tool单元测试**
- Mock RCON响应，测试每个tool的逻辑
- 验证参数校验、错误处理、返回格式

**2. RCON集成测试**
- 连接真实Factorio服务器
- 测试基本命令执行和状态查询

**3. Agent端到端测试**
- 简单目标测试（如"采集10个铁矿"）
- 验证完整的目标→计划→执行流程

**4. 模型对比测试**
- 同一目标在不同模型下的表现
- 记录决策质量、执行效率、成本

## 10. 开发计划

### 10.1 开发阶段

**Phase 1: 基础设施（1-2周）**
- RCON客户端实现
- Tool框架和基础tools（查询类）
- 配置系统和日志

**Phase 2: Agent核心（2-3周）**
- 模型抽象层和provider实现
- Agent核心逻辑（目标→计划→执行）
- CLI界面

**Phase 3: 执行能力（2-3周）**
- 执行类tools实现
- 错误处理和重试逻辑
- 玩家介入机制

**Phase 4: 优化和扩展（持续）**
- 性能优化（缓存、并发）
- 新tools添加
- 模型效果调优

### 10.2 部署要求

**环境准备：**
- Python 3.10+
- Factorio服务器（启用RCON）
- API密钥（Anthropic/OpenAI/Google等）

**配置步骤：**
1. 安装依赖：`pip install -r requirements.txt`
2. 配置config.yaml（RCON地址、模型选择）
3. 设置环境变量（API密钥）
4. 启动：`python main.py`

## 11. 风险和限制

### 11.1 当前设计的限制

- 仅支持单人游戏（一个agent控制一个玩家）
- 不处理战斗和防御（超出A+B范围）
- 依赖RCON，需要服务器支持
- LLM调用有延迟和成本

### 11.2 未来可扩展方向

- 多agent协作
- 视觉识别辅助决策
- 离线规划模式
- 更复杂的生产优化算法
- 扩展到完整工厂规划（电力、物流网络）
- 从零到火箭的全流程支持

## 12. 总结

这个Factorio Agent的核心特点：

1. **完全自主** - 玩家只需设定目标，agent独立完成
2. **基于LLM** - 使用大模型进行智能决策和规划
3. **工具驱动** - 通过tools与游戏交互，易于扩展
4. **无状态设计** - 每次按需查询，简化架构
5. **多模型支持** - 灵活切换不同厂商的模型
6. **玩家可控** - 遇到问题时暂停并请求帮助

该设计提供了清晰的架构和实现路径，为后续开发奠定了坚实基础。
