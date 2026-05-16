# AIRules -- MCP 规则引擎服务器

AIRules 是一个轻量级的**规则引擎**，以 [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) 服务器的形式对外提供能力。它允许 AI 助手（Claude Code、Codewiz 等）通过标准化的工具调用来**创建、管理和执行基于表达式的业务规则** -- 无需 REST API、无需 Spring 框架、无需数据库。

---

## 特性一览

| 特性 | 说明 |
|---|---|
| **通信协议** | MCP stdio 模式 -- 开箱即用，兼容所有 MCP 客户端 |
| **表达式引擎** | [MVEL 2](https://github.com/mvel/mvel) -- 高性能 Java 嵌入式表达式语言 |
| **数据持久化** | JSON 文件存储于 `~/.airules/` 目录，零基础设施依赖 |
| **规则链式执行** | 规则组内的规则按顺序执行，前一条规则的结果通过 `_previousResult` 传递给下一条 |
| **打包方式** | Maven Shade 插件生成单个可执行 fat JAR，一个文件即可运行 |

---

## 整体架构

### 系统架构图

```
+--------------------------------------------------+
|               MCP 客户端 (stdio)                  |
|        (Claude Code / Codewiz / 其他)             |
+------------------------+-------------------------+
                         |
              JSON-RPC over stdin/stdout
                         |
+------------------------v-------------------------+
|                                                   |
|              AIRules MCP Server                   |
|                                                   |
|  +---------------------------------------------+ |
|  |     StdioServerTransportProvider             | |
|  |     (MCP 传输层 -- 负责 stdin/stdout 通信)   | |
|  +----------------------+-----------------------+ |
|                         |                         |
|  +----------------------v-----------------------+ |
|  |            McpSyncServer (同步模式)           | |
|  |  +---------------------------------------+   | |
|  |  |     ToolDefinitions (5 个 MCP 工具)    |   | |
|  |  +-------+---------------------+---------+   | |
|  +----------|---------------------|----------+   |
|             |                     |               |
|  +----------v--------+  +--------v-----------+   |
|  |    JsonStorage     |  |    RuleEngine      |   |
|  |                    |  |                    |   |
|  |  rules.json        |  |  MVEL 表达式求值   |   |
|  |  rule_groups.json  |  |  链式执行逻辑      |   |
|  |  (~/.airules/)     |  |                    |   |
|  +--------------------+  +--------------------+   |
|                                                   |
+---------------------------------------------------+
```

### 核心模块职责

#### 1. 传输层 -- `StdioServerTransportProvider`

负责 MCP 协议的底层通信。通过 `stdin` 接收客户端的 JSON-RPC 请求，通过 `stdout` 返回响应。所有日志输出到 `stderr`，避免污染通信通道。

#### 2. 服务层 -- `McpSyncServer`

MCP SDK 提供的同步服务器。注册所有 Tool 定义，接收客户端的 `tools/call` 请求并路由到对应的处理器。

#### 3. 工具定义层 -- `ToolDefinitions`

定义了 5 个 MCP Tool，每个 Tool 包含：
- **名称和描述** -- 告诉 AI 助手这个工具能做什么
- **输入参数 Schema** -- JSON Schema 格式，定义参数类型和约束
- **处理器函数** -- 接收参数、执行业务逻辑、返回结果

#### 4. 存储层 -- `JsonStorage`

基于 JSON 文件的持久化存储。数据目录 `~/.airules/` 在首次启动时自动创建，包含两个文件：

| 文件 | 内容 |
|---|---|
| `rules.json` | 所有规则的 JSON 数组 |
| `rule_groups.json` | 所有规则组的 JSON 数组 |

#### 5. 引擎层 -- `RuleEngine`

基于 MVEL 的表达式执行引擎，支持两种执行模式：

- **单规则执行** -- 在给定上下文中对一条 MVEL 表达式求值
- **规则组链式执行** -- 按顺序执行规则组中的所有规则，每条规则的结果写入上下文的 `_previousResult` 字段，供下一条规则读取

### 数据模型

#### Rule (规则)

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "is_adult",
  "description": "判断是否成年",
  "expression": "age >= 18",
  "createdAt": "2025-01-15T10:30:00Z"
}
```

#### RuleGroup (规则组)

```json
{
  "id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
  "name": "age_check_flow",
  "description": "年龄校验流程",
  "ruleIds": [
    "550e8400-e29b-41d4-a716-446655440000",
    "7c9e6679-7425-40de-944b-e07fc1f90ae7"
  ],
  "createdAt": "2025-01-15T10:35:00Z"
}
```

### 链式执行流程

```
输入: { "age": 25, "name": "Alice" }
           |
           v
  +------------------+
  |  Rule 1: is_adult |     expression: age >= 18
  |  结果: true       |     _previousResult = true
  +--------+---------+
           |
           v
  +------------------+
  |  Rule 2: greeting |     expression: _previousResult ? "Welcome!" : "Sorry."
  |  结果: "Welcome!" |     _previousResult = "Welcome!"
  +--------+---------+
           |
           v
  +------------------+
  |  Rule 3: format   |     expression: name + ": " + _previousResult
  |  结果:             |
  |  "Alice: Welcome!" |
  +------------------+
           |
           v
  最终返回: "Alice: Welcome!"
```

---

## MCP 工具详细说明

### 1. `create_rule` -- 创建规则

创建一条新规则，包含一个 MVEL 表达式。创建成功后返回规则 ID，后续可将该规则添加到规则组中。

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `name` | string | 是 | 规则名称 |
| `description` | string | 否 | 规则的自然语言描述 |
| `expression` | string | 是 | MVEL 表达式（如 `age > 18`、`price * quantity`） |

### 2. `create_rule_group` -- 创建规则组

创建一个空的规则组作为规则容器。之后可以向其中添加规则并按顺序执行。

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `name` | string | 是 | 规则组名称 |
| `description` | string | 否 | 规则组的自然语言描述 |

### 3. `add_rule_to_group` -- 向规则组添加规则

将一条已存在的规则添加到指定规则组中。可以指定插入位置，不指定则追加到末尾。

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `groupId` | string | 是 | 目标规则组 ID |
| `ruleId` | string | 是 | 要添加的规则 ID |
| `position` | integer | 否 | 插入位置（0 开始），不指定则追加到末尾 |

**校验逻辑：**
- 规则必须存在
- 规则组必须存在
- 同一规则不能重复添加到同一规则组
- position 必须在合法范围内（0 到当前规则数）

### 4. `reorder_rules_in_group` -- 调整规则顺序

重新排列规则组中的规则执行顺序。需要提供完整的规则 ID 列表，必须包含原有的所有规则。

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `groupId` | string | 是 | 目标规则组 ID |
| `ruleIds` | string[] | 是 | 新顺序的完整规则 ID 列表 |

**校验逻辑：**
- 提供的规则 ID 集合必须与当前规则组中的完全一致（不能多也不能少）

### 5. `execute_rule_group` -- 执行规则组

按顺序执行规则组中的所有规则，返回最后一条规则的执行结果。

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `groupId` | string | 是 | 要执行的规则组 ID |
| `input` | object | 是 | 输入数据（键值对），作为初始执行上下文 |

**执行逻辑：**
1. 将 `input` 复制为执行上下文
2. 按顺序取出规则组中的每条规则
3. 用 MVEL 引擎在当前上下文中对规则表达式求值
4. 将结果写入上下文的 `_previousResult` 字段
5. 继续执行下一条规则
6. 返回最后一条规则的执行结果

---

## 快速开始

### 环境要求

| 工具 | 最低版本 |
|---|---|
| Java (JDK) | 21 |
| Maven | 3.9 |

### 第一步：构建项目

```bash
# 克隆代码
git clone <repo-url>
cd AIRules

# 编译打包（生成 fat JAR）
mvn clean package
```

构建成功后，会在 `target/` 目录下生成 `AIRules-1.0-SNAPSHOT.jar`，这是一个包含所有依赖的可执行 JAR 文件。

### 第二步：注册到 MCP 客户端

#### 方式一：注册到 Codewiz

编辑 `~/.codewiz/mcp.json`（或项目目录下的 `.codewiz/mcp.json`），添加以下配置：

```json
{
  "mcpServers": {
    "ai-rules": {
      "command": "java",
      "args": ["-jar", "/你的绝对路径/AIRules/target/AIRules-1.0-SNAPSHOT.jar"]
    }
  }
}
```

#### 方式二：注册到 Claude Desktop

编辑 `~/Library/Application Support/Claude/claude_desktop_config.json`，添加以下配置：

```json
{
  "mcpServers": {
    "ai-rules": {
      "command": "java",
      "args": ["-jar", "/你的绝对路径/AIRules/target/AIRules-1.0-SNAPSHOT.jar"]
    }
  }
}
```

### 第三步：开始使用

注册完成后，重启 MCP 客户端，AI 助手就可以调用 AIRules 提供的 5 个工具了。

---

## 使用示例

### 示例 1：简单年龄校验

```
用户: 帮我创建一个规则，判断用户是否成年（age >= 18）

AI:   [调用 create_rule]
      参数: name="is_adult", expression="age >= 18", description="判断是否成年"
      结果: 规则创建成功，ID = a1b2c3d4...

用户: 再创建一个规则，根据上一条规则的结果返回不同的欢迎语

AI:   [调用 create_rule]
      参数: name="greeting",
            expression="_previousResult ? '欢迎，尊贵的成年用户！' : '抱歉，未成年用户暂不可用'"
      结果: 规则创建成功，ID = e5f6g7h8...

用户: 把这两个规则组成一个规则组，然后用 age=25 执行

AI:   [调用 create_rule_group]  参数: name="age_check_flow"
      [调用 add_rule_to_group]  参数: groupId=..., ruleId=a1b2c3d4
      [调用 add_rule_to_group]  参数: groupId=..., ruleId=e5f6g7h8
      [调用 execute_rule_group] 参数: groupId=..., input={"age": 25}

      执行结果: "欢迎，尊贵的成年用户！"
```

### 示例 2：价格计算流水线

```
用户: 我需要一个价格计算流程：
      1. 先计算小计 = price * quantity
      2. 再打折 = 小计 * (1 - discount)
      3. 最后加税 = 打折后价格 * (1 + taxRate)

AI:   [创建三条规则]
      Rule 1: expression = "price * quantity"
      Rule 2: expression = "_previousResult * (1 - discount)"
      Rule 3: expression = "_previousResult * (1 + taxRate)"

      [创建规则组，按顺序添加三条规则，然后执行]
      input = {"price": 100, "quantity": 3, "discount": 0.1, "taxRate": 0.08}

      执行过程:
      Rule 1: 100 * 3 = 300
      Rule 2: 300 * 0.9 = 270
      Rule 3: 270 * 1.08 = 291.6

      最终结果: 291.6
```

### 示例 3：条件分级

```
用户: 根据考试分数给出等级评定

AI:   [创建规则]
      expression = "score >= 90 ? 'A' : (score >= 80 ? 'B' : (score >= 60 ? 'C' : 'F'))"

      [创建规则组，添加规则，执行]
      input = {"score": 85}
      结果: "B"
```

---

## MVEL 表达式参考

MVEL 是一个功能强大的 Java 嵌入式表达式语言。以下是在规则中常用的表达式写法：

### 基本运算

```java
// 比较运算
age >= 18
price > 100 && quantity > 0

// 算术运算
price * quantity * (1 - discount)
(a + b) / 2

// 逻辑运算
isVip || totalSpent > 10000
!isBlocked && isVerified
```

### 条件表达式

```java
// 三元运算符
score >= 60 ? "通过" : "不通过"

// 嵌套条件
level == 1 ? "青铜" : (level == 2 ? "白银" : (level == 3 ? "黄金" : "未知"))
```

### 字符串操作

```java
// 拼接
name + " - " + department

// 方法调用
name.toUpperCase()
email.contains("@gmail.com") ? "Gmail用户" : "其他邮箱"
```

### 使用上一条规则的结果

```java
// _previousResult 是链式执行时的特殊变量
_previousResult > 100 ? "高" : "低"
_previousResult + " 已处理"
_previousResult * 1.08
```

---

## 项目结构

```
AIRules/
  pom.xml                                          # Maven 构建配置
  README.md                                        # 本文档
  src/main/java/org/example/
    Main.java                                      # MCP Server 启动入口
    model/
      Rule.java                                    # 规则数据模型
      RuleGroup.java                               # 规则组数据模型
    engine/
      RuleEngine.java                              # MVEL 表达式求值 + 链式执行
    storage/
      JsonStorage.java                             # JSON 文件持久化存储
    tools/
      ToolDefinitions.java                         # 5 个 MCP Tool 定义和处理器
  src/main/resources/
    simplelogger.properties                        # SLF4J 日志配置（输出到 stderr）
  target/
    AIRules-1.0-SNAPSHOT.jar                       # 构建产物（fat JAR）
```

---

## 技术栈

| 组件 | 版本 | 用途 |
|---|---|---|
| [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) | 1.1.2 | MCP 协议服务端实现 |
| [MVEL 2](https://github.com/mvel/mvel) | 2.5.2.Final | 表达式语言，用于规则求值 |
| [Jackson 3](https://github.com/FasterXML/jackson) | 3.0.3 | JSON 序列化/反序列化（MCP SDK 内置） |
| [SLF4J Simple](https://www.slf4j.org/) | 2.0.16 | 轻量级日志框架，输出到 stderr |
| Java | 21+ | 运行时环境 |
| Maven | 3.9+ | 项目构建工具 |

### 为什么选择这些技术？

- **MCP stdio 模式** -- 最简单的集成方式，无需网络配置，直接通过进程间通信与 AI 客户端交互
- **MVEL** -- 比 JavaScript/Groovy 引擎更轻量，无外部依赖，编译速度快，适合规则引擎场景
- **JSON 文件存储** -- 零部署成本，数据可读可编辑，适合本地工具级别的使用场景
- **Fat JAR** -- 一个文件包含一切，注册到 MCP 客户端只需配置一行 java -jar 命令

---

## 常见问题

### Q: 数据存储在哪里？

所有数据保存在 `~/.airules/` 目录下，包含 `rules.json` 和 `rule_groups.json` 两个文件。首次启动时自动创建。

### Q: 如何查看或手动编辑规则？

直接用文本编辑器打开 `~/.airules/rules.json` 或 `~/.airules/rule_groups.json` 即可查看和编辑，格式为带缩进的 JSON。

### Q: stdio 模式下为什么日志要输出到 stderr？

因为 stdio 模式下 `stdout` 是 MCP 协议的通信通道（用于发送 JSON-RPC 消息），如果日志也输出到 `stdout` 会破坏协议通信。所以通过 `simplelogger.properties` 配置将 SLF4J 日志重定向到 `stderr`。

### Q: 表达式执行失败怎么办？

`execute_rule_group` 工具会捕获执行异常并返回错误信息，包括出错的规则名称、表达式内容和具体的错误原因，方便排查。

---

## License

MIT
