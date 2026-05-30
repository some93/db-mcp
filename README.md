# db-mcp

MCP (Model Context Protocol) 数据库网关服务器，为 Claude Desktop 等 AI 客户端提供安全、标准化的数据库访问能力。

支持 MySQL 和 TDengine，基于 Python FastMCP SDK 实现。

## 功能概览

### 11 个 MCP 工具

| 类别 | 工具 | 说明 |
|------|------|------|
| 元数据 | `listDatasources` | 列出所有数据源及健康状态 |
| 元数据 | `locateTable` | 跨数据源搜索表（精确匹配 + 模糊推荐） |
| 元数据 | `listTables` | 列出指定数据源的所有表和视图 |
| 元数据 | `listIndexesAndViews` | 列出索引和视图 |
| 元数据 | `describeObject` | 描述表/视图的列结构 |
| 执行 | `executeQuery` | 执行只读 SELECT（自动截断 500 行） |
| 执行 | `executeWrite` | 执行 INSERT/UPDATE/DELETE（MySQL 支持事务） |
| 执行 | `createTable` | 执行 CREATE TABLE 并刷新缓存 |
| 执行 | `explainQuery` | 分析 SELECT 执行计划 |
| 运维 | `refreshMetadataCache` | 手动刷新元数据缓存 |
| 运维 | `getServiceStatus` | 查看服务状态、版本、配置摘要 |

### 安全机制

- SQL 长度限制
- 危险关键字拦截（DROP / TRUNCATE / ALTER / GRANT 等）
- AST 级语句类型校验（基于 sqlglot）
- UPDATE/DELETE 必须携带 WHERE 条件
- 伪 WHERE 检测（WHERE 1=1 / WHERE TRUE）
- INSERT...SELECT 禁止
- 批量 INSERT 行数限制
- TDengine 禁止 JOIN

### 数据库支持

| 数据库 | 事务 | 连接池 | 特殊规则 |
|--------|------|--------|----------|
| MySQL | 多语句 all-or-nothing 回滚 | DBUtils.PooledDB | 权限错误自动生成 GRANT 提示 |
| TDengine | 不支持，失败后跳过后续语句 | RESTful 连接（最大 5 连接） | 禁止 JOIN |

## 快速开始

### 1. 安装

```bash
cd db-mcp
pip install -e .
```

依赖项：`mcp`, `pymysql`, `DBUtils`, `taospy`, `sqlglot`, `pyyaml`

### 2. 配置

创建 YAML 配置文件（参考 `doc/example-config.yml`）：

```yaml
datasources:
  - name: my_db
    type: mysql
    host: localhost
    port: 3306
    database: mydb
    username: root
    password: "123456"

sql:
  maxRows: 500
  timeoutSeconds: 5
  maxLength: 10000
  batchInsertMaxRows: 1000

cache:
  preloadOnStartup: true
  refreshIntervalSeconds: 300

health:
  checkIntervalSeconds: 30

timezone: Asia/Shanghai
```

TDengine 数据源示例：

```yaml
datasources:
  - name: sensor_db
    type: tdengine
    host: localhost
    port: 6041
    database: sensordb
    username: root
    password: taosdata
```

### 3. 运行

```bash
python -m db_mcp.server --config config.yml
```

### 4. Claude Desktop 集成

编辑 Claude Desktop 配置文件（`claude_desktop_config.json`）：

```json
{
  "mcpServers": {
    "db-mcp": {
      "command": "python",
      "args": ["-m", "db_mcp.server", "--config", "D:/path/to/config.yml"]
    }
  }
}
```

重启 Claude Desktop 后，即可在对话中使用数据库工具。

## 配置参考

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `sql.maxRows` | 500 | SELECT 最大返回行数 |
| `sql.timeoutSeconds` | 5 | SQL 执行超时（秒） |
| `sql.maxLength` | 10000 | SQL 最大字符长度 |
| `sql.batchInsertMaxRows` | 1000 | 批量 INSERT 最大行数 |
| `cache.preloadOnStartup` | true | 启动时预加载元数据 |
| `cache.refreshIntervalSeconds` | 300 | 元数据缓存刷新间隔（秒） |
| `health.checkIntervalSeconds` | 30 | 健康检查间隔（秒） |
| `timezone` | Asia/Shanghai | 时区 |

配置键名同时支持 camelCase（`maxRows`）和 snake_case（`max_rows`）。

## 项目结构

```
src/db_mcp/
├── server.py              # FastMCP 入口 + 11 个工具注册
├── config.py              # 配置 dataclass + YAML 加载
├── adapter/
│   ├── base.py            # 适配器抽象接口
│   ├── registry.py        # dialect → adapter 注册表
│   ├── mysql_adapter.py   # MySQL 适配器
│   └── tdengine_adapter.py
├── domain/
│   ├── sql_guard.py       # SQL 安全校验链
│   ├── cache.py           # 元数据缓存
│   ├── health.py          # 健康检查
│   └── audit.py           # 审计日志
├── service/
│   ├── metadata.py        # 5 个元数据服务
│   ├── execution.py       # 4 个执行服务
│   └── ops.py             # 2 个运维服务
└── support/
    ├── response.py        # 统一响应结构
    └── markdown.py        # Markdown 表格渲染
```

## 技术栈

| 组件 | 技术 |
|------|------|
| MCP 协议 | FastMCP (mcp SDK) |
| MySQL 驱动 | pymysql |
| 连接池 | DBUtils.PooledDB |
| TDengine 驱动 | taospy (RESTful) |
| SQL 解析 | sqlglot |
| 配置 | PyYAML |
