# 飞书客服提示助手技术方案（Go 语言）

## 目标概述
- **场景**：客服坐席在飞书中收到客户消息时，系统自动给出回复提示或注意事项，人工确认后发送。
- **产品路线**：先构建可跑通飞书消息 → 服务端 → 飞书回复的最小闭环（不依赖知识库/LLM）；再逐步扩展到知识检索、智能建议。
- **技术约束**：后端使用 Go，支持容器化部署，可在企业内部网络运行。

## 功能范围
- **阶段一（MVP）**：验证事件回调、消息处理、交互卡片/文本回复等基础流程。
- **阶段二（增强版）**：加入知识检索、LLM 生成的回复建议，以及反馈闭环。
- **阶段三（可选扩展）**：多渠道支持、监控告警、权限管理等（本文先列出方向，待阶段二完成后细化）。

## 顶层架构
```
飞书客户端 → 飞书开放平台 → 回调网关（Nginx） → Go 服务（事件处理、策略引擎）
                                                            ↓
                                                  （阶段二）检索/LLM 服务
                                                            ↓
                                                飞书接口（群聊/私聊消息、卡片）
```

组件说明：
- **飞书自建应用**：负责订阅消息事件、下发卡片或消息；需配置 `AppID`、`AppSecret`、`Verification Token`、`Encrypt Key`。
- **回调入口**：建议使用反向代理（Nginx/Traefik）暴露 HTTPS，转发至内网服务。
- **Go 服务**：
  - 事件签名校验、解密、幂等处理。
  - 消息解析、业务规则、回复构建。
  - 对接阶段二的检索与 LLM。
- **数据层（阶段二）**：向量数据库/全文检索库、关系型数据库（存储会话记录、反馈）。

## 阶段划分与实施计划

### 阶段一：流程验证 MVP（预计 2~3 周）
**目标**：确认飞书 → 服务端 → 飞书的闭环可用，沉淀基础基础设施。

1. **开发任务**
   - 搭建 Go Web 服务（当前仓库可复用 `cmd/bot/main.go` 与 `internal/*`）。
   - 处理飞书回调：验证 `verification token`、签名、解密逻辑。
   - 支持 `im.message.receive_v1` 事件，过滤机器人自身消息。
   - 根据消息内容生成固定模板回复（例如标准问候语、当前时间、操作指引）。
   - 返回文本消息或交互卡片（交互卡片用于后续扩展）。
   - 健康检查、基础日志。
2. **交付物**
   - 可部署的二进制/容器镜像。
   - 简易配置项（通过环境变量/配置文件提供 AppID、密钥、端口等）。
   - 阶段一测试用例（Postman/HTTP 模拟 + 飞书 Sandbox 验证步骤）。
3. **验收标准**
   - 能够在飞书测试群聊中自动回复固定内容。
   - 签名/加密校验通过；服务具备基础错误处理和日志输出。
   - 有部署说明（Docker Compose/文档）。

### 阶段二：知识检索 + LLM 增强（预计 4~6 周）
**目标**：在 MVP 基础上新增智能提示能力，并提供反馈闭环。

1. **新增组件**
   - **知识库**：选择向量数据库（如 `Weaviate`、`Milvus`、`Pinecone`）或轻量化 `ChromaDB`，并编写数据导入工具。
   - **检索服务**：Go 服务内部调用嵌入模型（如 `text-embedding-3-large`、`bge-large-zh`），实现 `Top-K` 检索。
   - **LLM 驱动**：采用企业可用的 API（如 `OpenAI` 企业版、`通义千问`、`文心一言`、`讯飞星火`），封装统一调用接口，支持超时/降级。
   - **反馈记录**：新增存储（PostgreSQL/MySQL/SQLite）保存提议内容、坐席采纳情况。
2. **流程变更**
   - 收到消息后，将上下文（消息文本、客户标识）传递到检索服务获取候选知识。
   - 将检索结果、历史会话传给 LLM 生成建议回复。
   - 生成飞书交互式卡片，提供「直接发送」「复制修改」「不合适」按钮。
   - 根据坐席操作结果更新反馈数据库，用于提示词与知识库迭代。
3. **平台能力**
   - 增加 Prometheus 指标（请求量、延迟、LLM 调用失败率）。
   - 配置灵活的策略（例如特定关键词直接返回固定模板）。
   - 增强日志与追踪（可接入 OpenTelemetry）。
4. **验收标准**
   - LLM 建议可在飞书内查看并操作。
   - 知识检索命中率满足预期（需业务方定义 KPI，如前几条命中率 ≥70%）。
   - 能够对每次交互记录采纳情况，支持导出报表。

### 阶段三（规划方向，待后续评估）
- **多渠道整合**：引入微信客服、邮件等渠道，通过统一队列进入 Go 服务，再映射回飞书。
- **权限/角色管理**：控制哪些坐席可查看敏感知识，结合飞书身份识别。
- **自动化工具箱**：在卡片内加入快捷操作（工单创建、CRM 查客户信息）。
- **模型迭代**：A/B 测试不同 Prompt、模型版本；考虑自建微调模型。

## 多渠道扩展预留设计

虽然当前首要接入飞书，但整体架构需为未来扩展到其他通信工具（如企业微信、钉钉、Slack、邮件/SMS）打好基础。建议在阶段一即规划如下抽象层：

1. **渠道适配层（Channel Adapter）**
   - 定义统一接口 `Channel`，包含事件解析、消息发送、交互组件生成等方法。
   - 飞书实现 `FeishuAdapter`，未来可新增 `SlackAdapter`、`WechatWorkAdapter` 等。
   - 适配层负责各渠道的签名校验、鉴权、消息格式转换，业务层只接触统一格式。

2. **标准化事件模型**
   - 内部定义 `UnifiedMessage`、`UnifiedUser`、`ConversationContext` 等结构。
   - 渠道适配层将外部原始事件映射为统一模型，业务逻辑（策略、检索、LLM）基于统一模型运作，减少耦合。

3. **可扩展的路由/策略引擎**
   - 在 `workflow` 模块中使用策略表或规则引擎，根据渠道、团队、关键字等决定处理逻辑。
   - 便于未来对不同渠道设定差异化策略（例如邮件走模版、IM 走实时回复）。

4. **消息发送抽象**
   - 定义统一的输出通道接口 `Responder`，支持发送文本、卡片、富媒体。
   - 飞书可用卡片，Slack 可用 Block Kit，邮件可用 HTML 模板；业务层只需调用 `Responder.SendSuggestion()`。

5. **配置与注册机制**
   - 在配置层支持多渠道参数（如 `FEISHU_APP_ID`、`SLACK_TOKEN`）。
   - 使用工厂或依赖注入，根据配置动态注册渠道适配器，实现按需启用。

6. **事件队列与解耦（阶段二/三可引入）**
   - 通过消息队列（Kafka/RabbitMQ/NATS）在入口层与业务处理层之间做缓冲，允许多个渠道事件汇总后统一处理。
   - 提升扩展性与可靠性，也方便增加异步任务（如消息归档、统计分析）。

7. **多渠道监控与报表**
   - 指标收集时携带渠道标签，便于对不同渠道的响应时间、建议采纳率进行对比分析。

通过上述抽象，现阶段重点仍放在飞书，但底层结构可兼容其他渠道，实现“新增适配器即可扩展”的目标。

## 推荐技术栈与组件

结合当前 Go 生态趋势，建议从阶段一开始就采用社区主流、维护活跃的库，兼顾后续扩展。

| 模块 | 推荐生态 | 阶段一用法 | 阶段二及以后 | 说明 |
| --- | --- | --- | --- | --- |
| Web 框架 | `github.com/go-chi/chi/v5` 或 `github.com/labstack/echo/v4` | 选择轻量路由框架取代直接 `net/http`，内建中间件与更清晰的路由管理 | 保持一致，可引入认证/限流/请求日志中间件 | `chi` 更贴近标准库、适合模块化；`echo` 自带更丰富的特性与性能优化 |
| 依赖注入/生命周期 | `go.uber.org/fx` 或 `google/wire` | 阶段一可用轻量的 `wire` 生成依赖；若需要生命周期管理，直接选 `fx` | 扩展多模块服务、定时任务、队列消费者时更易管理启动/关闭流程 | 便于按渠道注册不同 Adapter、服务组件 |
| 配置管理 | `github.com/knadh/koanf` 搭配 `spf13/pflag` | 支持多源（env、YAML、远程），定义结构体并自动校验 | 可按环境动态加载远程配置中心（APOLLO、Consul、Etcd） | `koanf` 支持合并/热加载，较 `viper` 更轻量且活跃 |
| 日志 | `go.uber.org/zap`（生产）+ `zapcore.EncoderConfig` 自定义 | 阶段一即可引入，统一结构化日志格式 | 接入 ELK/Graylog，按渠道/请求跟踪 | 配合 `zap.ReplaceGlobals()` 与 context kv，便于链路追踪 |
| 配置化日志/追踪 | `github.com/grpc-ecosystem/go-grpc-middleware/logging/zap`、`go.opentelemetry.io/otel` | 先只打日志；为阶段二预留 `otel` SDK 初始化 | 阶段二开始报告检索/LLM 延迟，使用 `otel` + `Prometheus` | 和 `fx`/`chi` 中间件结合实现统一追踪 |
| 观测性 | `github.com/prometheus/client_golang` + `grafana` | 阶段一暴露基础指标（请求量、错误数） | 增加检索命中率、LLM 成功率、渠道维度指标 | 可结合 `otel-collector` 一次性上报 traces/metrics/logs |
| 飞书 SDK | `github.com/larksuite/oapi-sdk-go/v3` | 继续使用最新版本，封装在 `internal/feishu` | 同上，扩展批量消息、交互卡片、工作台应用接口 | 持续关注 SDK 更新（尤其是签名/加密方法变更） |
| 渠道适配 | 自建 `internal/channel`，结合 `chi` 路由和 `fx` 注入 | 定义接口与模型，MVP 仅实现 `FeishuAdapter` | 新增 Slack/邮件等实现，注册到 `fx` Module | 方便配合未来消息队列、灰度发布 |
| 持久化 | 阶段一可无状态 | 阶段二使用 `PostgreSQL`（主要数据）+ `Redis`（限流/幂等） | 后续可引入 `TimescaleDB`/`ClickHouse` 存报表 | 使用 `sqlc` 或 `gorm`（若 CRUD 多）均可，推荐 `sqlc` 保持类型安全 |
| 知识检索 | 无 | `Weaviate`、`Milvus`、`Qdrant`、`Chroma`（视规模） | 上云可选 `Pinecone`、`Zilliz`；离线镜像 HuggingFace Embeddings | 建议以 gRPC/HTTP 服务封装，减少主进程负载 |
| LLM 接入 | 无 | `internal/llm` 统一封装，支持 `OpenAI`、`DashScope`、`Qianfan`、`Spark` | 加入多模型路由、A/B 测试、缓存层 | 使用 `resty` 或官方 SDK，注意超时和重试策略 |
| 任务/调度 | 暂无 | 引入 `github.com/hibiken/asynq` 或 `github.com/robfig/cron/v3` | 管理批量知识同步、反馈回流任务 | `asynq` 基于 Redis，便于延迟与重试控制 |
| 测试框架 | 标准库 `testing` + `testify` | 阶段一覆盖消息解析、回调处理 | 阶段二增加集成测试（`httptest` + mock LLM/检索服务） | 可引入 `golang/mock` 生成接口 mock |
| 构建工具 | 标准 `go build` | 使用 `Makefile`/`Taskfile` 管理 lint、test、build；引入 `golangci-lint` | CI 用 GitHub Actions / GitLab CI，发布镜像 | 保持 Go 1.22+ 环境，享受内建 profile 改进 |

## 模块设计

### 代码结构建议
```
cmd/
  bot/
    main.go                // 程序入口，解析配置、启动 HTTP 服务
internal/
  config/                  // 配置加载与校验
  feishu/                  // 飞书 SDK 客户端、卡片构造、接口封装
  server/                  // HTTP 路由、事件处理、业务调度
  workflow/                // 阶段二引入：消息管道、策略引擎
  retrieval/               // 阶段二引入：知识检索接口
  llm/                     // 阶段二引入：LLM 统一调用层
  storage/                 // 阶段二引入：反馈持久化
pkg/                       // 可复用的通用库（可选）
```

### 关键流程（阶段二）
```
1. 飞书推送消息事件 → 服务器校验并解析
2. workflow.Dispatch(ctx, event)
   2.1 检查黑名单、关键词、工单状态
   2.2 retrieval.Search(ctx, query) 返回候选知识
   2.3 llm.Generate(ctx, prompt, retrievedDocs) 生成回复建议
3. feishu.SendCard(ctx, messageID, suggestions) 推送交互式卡片
4. 坐席操作反馈 → feishu 回调 → storage.RecordFeedback(ctx, result)
5. 周期性任务分析反馈，改进知识库和提示词
```

## 配置与部署

### 推荐配置项
- `APP_ID` / `APP_SECRET` / `VERIFICATION_TOKEN` / `ENCRYPT_KEY`
- `PORT`、`PUBLIC_URL`（供飞书回调使用）
- `TIMEZONE`（用于时间显示、日志）
- 阶段二新增：`DB_DSN`、`VECTOR_DB_URL`、`LLM_PROVIDER`、`LLM_API_KEY`

### 部署示例（阶段一）
- `docker-compose.yml`：包含 `bot` 服务、可选 `nginx` 反向代理。
- CI 流程：
  1. `golangci-lint` 静态检查。
  2. `go test ./...`。
  3. 打包镜像、推送私有仓库。
- 环境差异：
  - **测试环境**：使用飞书沙箱应用。
  - **生产环境**：企业飞书正式应用，启用 HTTPS、WAF。

## 测试策略

| 阶段 | 测试类型 | 内容 |
| --- | --- | --- |
| 一 | 单元测试 | 校验消息解析、签名验证、模板回复 |
| 一 | 集成测试 | 使用飞书 sandbox 模拟事件、验证回复正确性 |
| 一 | 性能测试 | 简单压测保证 100 RPS 内响应稳定 |
| 二 | 单元测试 | 检索、LLM 调用包装、卡片生成 |
| 二 | 集成测试 | 全链路（飞书 → 检索 → LLM → 卡片） |
| 二 | 体验测试 | 坐席试用、收集反馈、调整提示词 |

## 关键设计细节与最佳实践

### 1. 消息幂等与去重机制（阶段一必须实现）

**问题**：飞书可能因网络抖动、重试机制导致同一事件多次推送。

**方案**：
- 使用 Redis 存储已处理的 `message_id`，设置 TTL 为 5 分钟。
- 在事件处理入口检查 `EXISTS message:processed:{message_id}`，若存在则直接返回成功。
- 处理完成后 `SETEX message:processed:{message_id} 300 1`。

**代码示例**：
```go
func (s *Server) isProcessed(ctx context.Context, messageID string) (bool, error) {
    key := fmt.Sprintf("message:processed:%s", messageID)
    exists, err := s.redis.Exists(ctx, key).Result()
    if err != nil {
        return false, err
    }
    if exists > 0 {
        return true, nil
    }
    return false, s.redis.SetEx(ctx, key, 1, 5*time.Minute).Err()
}
```

### 2. 交互式卡片回调处理（阶段一/二关键）

**问题**：坐席点击卡片按钮（「直接发送」「复制修改」「不合适」）后，如何关联原始消息并执行操作。

**方案**：
- 在阶段一即设计卡片回调路由 `/feishu/card_action`，处理 `card.action.trigger` 事件。
- 发送卡片时，在 `custom_data` 字段嵌入上下文：
  ```json
  {
    "conversation_id": "oc_xxx",
    "message_id": "om_xxx",
    "suggestion_id": "sg_123",
    "timestamp": 1700000000
  }
  ```
- 收到回调时解析 `action.value` 和 `custom_data`，根据动作类型：
  - **直接发送**：调用 `feishu.SendMessage()` 发送建议内容，记录反馈。
  - **复制修改**：更新卡片为可编辑表单（`form` 组件），提交后再发送。
  - **不合适**：仅记录负反馈，不发送消息。

**注意**：
- 卡片回调无法直接触发飞书消息发送（需服务端主动调用 API）。
- "复制修改"需弹出模态框或更新卡片为输入框，体验设计需与飞书能力匹配。

### 3. 会话上下文管理（阶段二）

**问题**：LLM 需要历史消息上下文，但存储所有对话会导致成本高、检索慢。

**方案**：
- 定义 `Conversation` 模型存储在 PostgreSQL：
  ```sql
  CREATE TABLE conversations (
      id SERIAL PRIMARY KEY,
      conversation_id VARCHAR(64) UNIQUE NOT NULL,
      user_id VARCHAR(64),
      channel VARCHAR(32),
      messages JSONB,
      created_at TIMESTAMPTZ DEFAULT NOW(),
      updated_at TIMESTAMPTZ DEFAULT NOW()
  );
  CREATE INDEX idx_conv_user ON conversations(user_id, updated_at DESC);
  ```
- 每次收到消息时：
  1. 根据 `chat_id` 或 `user_id` 查询最近 30 分钟内的会话。
  2. 若超过时间窗口或消息数 > 20 条，创建新会话。
  3. 将当前消息追加到 `messages` JSONB 数组。
- LLM 调用时传入最近 5~10 轮消息（控制 token 成本）。
- 定期清理 7 天前的会话数据（GDPR 合规）。

**Redis 缓存优化**：
- 活跃会话缓存到 Redis（`conv:{conversation_id}`），TTL 30 分钟。
- 优先从 Redis 读取，未命中再查 PostgreSQL。

### 4. LLM 调用成本控制与降级（阶段二）

**风险**：LLM 调用费用高、延迟不可控、可能超时或失败。

**成本控制**：
- **Token 预估**：调用前统计输入 token 数（用 `tiktoken` 或简化算法），超过阈值（如 4000）拒绝请求。
- **语义缓存**：对用户消息计算嵌入向量，若与最近 1 小时内已处理的问题相似度 > 0.95，直接返回缓存回复。
- **速率限制**：使用 Redis 实现滑动窗口限流（如每用户每分钟 5 次 LLM 调用）。

**降级策略**（优先级递减）：
1. LLM 超时（3s）→ 返回知识库检索到的 Top-1 原文。
2. 知识库无结果 → 返回预设模板（"您的问题已记录，稍后由专人回复"）。
3. 连续失败 > 5 次 → 熔断器开启，10 分钟内直接走模板回复，并触发告警。

**代码框架**：
```go
type LLMClient interface {
    Generate(ctx context.Context, prompt string, opts ...Option) (string, error)
}

func (s *Service) GetSuggestion(ctx context.Context, msg string) (string, error) {
    // 1. 语义缓存检查
    if cached := s.checkCache(ctx, msg); cached != "" {
        return cached, nil
    }
    
    // 2. 熔断器检查
    if s.breaker.State() == breaker.Open {
        return s.getFallbackTemplate(msg), nil
    }
    
    // 3. LLM 调用
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()
    
    result, err := s.llm.Generate(ctx, prompt)
    if err != nil {
        s.breaker.RecordFailure()
        return s.retrievalFallback(ctx, msg) // 降级到检索
    }
    
    s.breaker.RecordSuccess()
    s.saveCache(ctx, msg, result)
    return result, nil
}
```

### 5. 向量数据库选型与私有化部署（阶段二）

**企业内网部署推荐**：

| 数据库 | 部署复杂度 | 规模支持 | 私有化友好度 | 建议场景 |
| --- | --- | --- | --- | --- |
| **Weaviate** | 低（Docker 单机） | < 100 万向量 | ⭐⭐⭐⭐⭐ | MVP、中小规模、需要多租户 |
| **Milvus Standalone** | 中（需 etcd + MinIO） | < 1000 万向量 | ⭐⭐⭐⭐ | 需要高性能、GPU 加速 |
| **Qdrant** | 低（单二进制） | < 500 万向量 | ⭐⭐⭐⭐⭐ | Rust 实现、内存占用低 |
| **Chroma** | 低（SQLite/DuckDB） | < 10 万向量 | ⭐⭐⭐ | 快速原型、嵌入式场景 |

**阶段一建议**：若知识库 < 5 万条，可用 **Qdrant** 单机版（`docker run -p 6333:6333 qdrant/qdrant`），Go 客户端成熟。

**嵌入模型选择**：
- 离线部署：`bge-large-zh`（中文）、`gte-large-zh`（阿里达摩院），可用 FastAPI + transformers 封装 HTTP 服务。
- 在线 API：`text-embedding-3-large`（OpenAI）、`DashScope Embedding`（通义）。

### 6. 降级与熔断器实现（阶段二）

**使用 `sony/gobreaker`**：
```go
import "github.com/sony/gobreaker"

var llmBreaker = gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "LLM",
    MaxRequests: 3,               // 半开状态最多 3 次请求
    Interval:    time.Minute,     // 统计周期 1 分钟
    Timeout:     10 * time.Second, // 熔断后 10 秒进入半开
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
        return counts.Requests >= 5 && failureRatio >= 0.6 // 5 次请求中失败率 > 60%
    },
})

func callLLM(ctx context.Context, prompt string) (string, error) {
    result, err := llmBreaker.Execute(func() (interface{}, error) {
        return llmClient.Generate(ctx, prompt)
    })
    if err != nil {
        return "", err
    }
    return result.(string), nil
}
```

### 7. 飞书签名校验边界处理（阶段一）

**常见问题**：
- 飞书开放平台历史上调整过签名算法（v1 → v2）。
- 测试环境可能不发送签名头，生产环境强制校验。

**健壮方案**：
```go
func (s *Server) verifySignature(r *http.Request, body []byte) error {
    if s.cfg.EncryptKey == "" {
        log.Warn("ENCRYPT_KEY 未配置，跳过签名校验（仅限测试环境）")
        return nil
    }
    
    signature := r.Header.Get("X-Lark-Signature")
    timestamp := r.Header.Get("X-Lark-Request-Timestamp")
    nonce := r.Header.Get("X-Lark-Request-Nonce")
    
    if signature == "" {
        return errors.New("缺少签名头")
    }
    
    // 记录原始数据便于排查（脱敏处理）
    log.Debug("signature_check", 
        zap.String("signature", signature),
        zap.String("timestamp", timestamp),
        zap.String("body_sha256", fmt.Sprintf("%x", sha256.Sum256(body))[:16]),
    )
    
    expected := larkevent.Signature(timestamp, nonce, s.cfg.EncryptKey, string(body))
    if signature != expected {
        return fmt.Errorf("签名不匹配 expected=%s got=%s", expected, signature)
    }
    
    return nil
}
```

**订阅开放平台公告**：在飞书开发者后台关注 API 变更通知。

### 8. 敏感数据脱敏（阶段一/二）

**需要脱敏的场景**：
- 日志输出（避免泄露客户隐私）。
- LLM 调用（防止敏感信息传递给第三方）。

**实现**：
```go
var (
    phoneRegex = regexp.MustCompile(`1[3-9]\d{9}`)
    idCardRegex = regexp.MustCompile(`\d{17}[\dXx]`)
    emailRegex = regexp.MustCompile(`[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}`)
)

func maskSensitiveData(text string) string {
    text = phoneRegex.ReplaceAllString(text, "***手机号***")
    text = idCardRegex.ReplaceAllString(text, "***身份证***")
    text = emailRegex.ReplaceAllString(text, "***邮箱***")
    return text
}

// 日志输出前脱敏
log.Info("received_message", zap.String("content", maskSensitiveData(msg.Content)))

// LLM 调用前检测敏感词
if containsSensitivePattern(msg.Content) {
    return "", errors.New("消息包含敏感信息，请人工处理")
}
```

### 9. 数据库迁移管理（阶段二）

**推荐工具**：`golang-migrate/migrate`

**集成方式**：
```bash
# 安装 CLI
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest

# 创建迁移文件
migrate create -ext sql -dir migrations -seq create_conversations_table
```

**在代码中嵌入迁移**：
```go
import (
    "github.com/golang-migrate/migrate/v4"
    _ "github.com/golang-migrate/migrate/v4/database/postgres"
    _ "github.com/golang-migrate/migrate/v4/source/file"
)

func runMigrations(dbURL string) error {
    m, err := migrate.New("file://migrations", dbURL)
    if err != nil {
        return err
    }
    if err := m.Up(); err != nil && err != migrate.ErrNoChange {
        return err
    }
    return nil
}
```

**CI/CD 中自动执行**：
```yaml
# .gitlab-ci.yml
deploy:
  script:
    - migrate -path=./migrations -database=$DB_URL up
    - ./app
```

### 10. 监控指标细化（阶段二）

**分层指标设计**（基于 Prometheus）：

**业务指标**：
```go
var (
    messagesReceived = promauto.NewCounterVec(prometheus.CounterOpts{
        Name: "messages_received_total",
        Help: "收到的消息总数",
    }, []string{"channel", "message_type"})
    
    suggestionsAdopted = promauto.NewCounterVec(prometheus.CounterOpts{
        Name: "suggestions_adopted_total",
        Help: "坐席采纳建议次数",
    }, []string{"action"}) // action: direct_send, modified, rejected
    
    retrievalHits = promauto.NewHistogramVec(prometheus.HistogramOpts{
        Name: "retrieval_hit_count",
        Help: "知识库检索命中数量分布",
        Buckets: []float64{0, 1, 3, 5, 10},
    }, []string{"query_type"})
)
```

**服务指标**：
```go
var (
    llmLatency = promauto.NewHistogramVec(prometheus.HistogramOpts{
        Name: "llm_request_duration_seconds",
        Help: "LLM 调用延迟",
        Buckets: prometheus.DefBuckets,
    }, []string{"provider", "model"})
    
    llmErrors = promauto.NewCounterVec(prometheus.CounterOpts{
        Name: "llm_errors_total",
        Help: "LLM 调用失败次数",
    }, []string{"provider", "error_type"}) // error_type: timeout, rate_limit, server_error
)
```

**告警规则**（Prometheus Alertmanager）：
```yaml
groups:
  - name: assistant_alerts
    rules:
      - alert: HighLLMErrorRate
        expr: rate(llm_errors_total[5m]) > 0.1
        for: 2m
        annotations:
          summary: "LLM 错误率过高 ({{ $value }})"
      
      - alert: LowAdoptionRate
        expr: rate(suggestions_adopted_total{action="direct_send"}[1h]) / rate(messages_received_total[1h]) < 0.3
        for: 10m
        annotations:
          summary: "建议采纳率 < 30%，需检查提示词质量"
```

### 11. 人工介入触发规则（阶段二）

**场景**：复杂投诉、退款、法律咨询等不适合 AI 处理。

**策略引擎设计**：
```go
type Rule struct {
    Name      string
    Condition func(msg UnifiedMessage) bool
    Action    string // "manual", "template", "llm"
}

var defaultRules = []Rule{
    {
        Name: "投诉关键词",
        Condition: func(msg UnifiedMessage) bool {
            keywords := []string{"投诉", "退款", "法律", "律师"}
            for _, kw := range keywords {
                if strings.Contains(msg.Content, kw) {
                    return true
                }
            }
            return false
        },
        Action: "manual",
    },
    {
        Name: "低置信度",
        Condition: func(msg UnifiedMessage) bool {
            return msg.LLMConfidence < 0.6 // 需 LLM 返回置信度分数
        },
        Action: "manual",
    },
}

func (w *Workflow) Dispatch(ctx context.Context, msg UnifiedMessage) error {
    for _, rule := range defaultRules {
        if rule.Condition(msg) {
            log.Info("触发人工介入规则", zap.String("rule", rule.Name))
            return w.sendManualPrompt(ctx, msg)
        }
    }
    return w.processWithLLM(ctx, msg)
}
```

**人工提示卡片**：
```json
{
  "msg_type": "interactive",
  "card": {
    "header": { "title": { "tag": "plain_text", "content": "⚠️ 需人工处理" } },
    "elements": [
      { "tag": "div", "text": { "tag": "lark_md", "content": "检测到投诉关键词，建议人工回复" } },
      { "tag": "action", "actions": [
        { "tag": "button", "text": { "tag": "plain_text", "content": "标记已处理" }, "value": "manual_resolved" }
      ]}
    ]
  }
}
```

### 12. 审计日志与合规（阶段二）

**需记录的操作**：
- 坐席采纳/拒绝建议（包括操作人、时间、原始消息、建议内容、最终发送内容）。
- 敏感数据访问（谁在何时查询了客户信息）。
- 配置变更（知识库更新、策略调整）。

**数据模型**：
```sql
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    event_type VARCHAR(50) NOT NULL,  -- suggestion_adopted, manual_override, config_change
    operator_id VARCHAR(64),
    operator_name VARCHAR(128),
    resource_id VARCHAR(128),         -- message_id, config_key
    action VARCHAR(32),               -- create, update, delete, view
    details JSONB,
    ip_address INET,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_audit_operator ON audit_logs(operator_id, created_at DESC);
CREATE INDEX idx_audit_event ON audit_logs(event_type, created_at DESC);
```

**自动记录**：
```go
func (s *Storage) RecordFeedback(ctx context.Context, feedback Feedback) error {
    // 存储反馈
    if err := s.db.Save(&feedback).Error; err != nil {
        return err
    }
    
    // 同时写入审计日志
    audit := AuditLog{
        EventType:    "suggestion_adopted",
        OperatorID:   feedback.OperatorID,
        OperatorName: feedback.OperatorName,
        ResourceID:   feedback.MessageID,
        Action:       feedback.Action,
        Details:      feedback.ToJSON(),
        IPAddress:    getIPFromContext(ctx),
    }
    return s.db.Create(&audit).Error
}
```

**导出与留存**：
- 每月导出审计日志到冷存储（S3/OSS），保留 3 年（根据行业合规要求）。
- 提供查询接口供内审使用。

## 风险与应对

### 技术风险

| 风险 | 影响 | 缓解措施 | 责任人 |
| --- | --- | --- | --- |
| 飞书接口变更/限流 | 服务中断 | 订阅开放平台公告；实现队列缓冲；监控调用频率 | 后端负责人 |
| LLM 服务不稳定 | 回复延迟/失败 | 熔断降级；多 provider 备份；语义缓存 | AI 工程师 |
| 向量库性能瓶颈 | 检索慢 | 分片/索引优化；缓存热门查询；限制 Top-K 数量 | 架构师 |
| Redis/DB 故障 | 幂等失效/数据丢失 | 主从/哨兵模式；定期备份；降级到无状态模式 | 运维 |

### 业务风险

| 风险 | 影响 | 缓解措施 |
| --- | --- | --- |
| AI 建议质量差 | 坐席不信任，采纳率低 | A/B 测试提示词；人工反馈闭环；灰度发布 |
| 敏感信息泄露 | 合规/法律风险 | 强制脱敏；LLM 调用前审查；审计日志 |
| 知识库过期 | 回答错误 | 版本管理；定期审查；坐席可标记错误知识 |
| 多渠道一致性 | 不同渠道体验差异大 | 统一事件模型；策略引擎差异化配置 |

### 安全与合规

- **数据加密**：
  - 传输层：强制 HTTPS（TLS 1.3）。
  - 存储层：PostgreSQL 敏感字段加密（`pgcrypto`）；Redis 启用 AUTH。
- **访问控制**：
  - 飞书应用权限最小化（仅申请消息读写、卡片发送）。
  - 数据库使用只读/读写账号分离。
  - API 内部调用需 JWT 鉴权（阶段三若暴露管理后台）。
- **数据出境**：
  - 若使用国外 LLM（OpenAI），需评估数据出境合规要求（如金融、政务行业）。
  - 优先选择国内 provider（通义、文心）或私有化部署开源模型。
- **日志脱敏**：
  - 禁止记录完整消息内容，仅记录 `message_id`、摘要、脱敏后关键字。
  - 定期扫描日志检查是否误记录敏感信息。

## 故障排查与运维手册

### 常见问题诊断

#### 1. 飞书回调无响应

**症状**：飞书后台显示回调 URL 验证失败或超时。

**排查步骤**：
1. 检查服务是否正常运行：`curl http://localhost:8080/healthz`
2. 查看 Nginx/Traefik 日志，确认请求是否到达反向代理。
3. 验证飞书应用配置中的回调 URL 是否正确（需 HTTPS）。
4. 检查防火墙/安全组是否放行飞书 IP 段（查看飞书开放平台文档获取最新 IP 列表）。
5. 查看应用日志中的签名校验错误：`grep "签名" /var/log/app.log`

**应急措施**：
- 临时关闭签名校验（仅测试环境）：`ENCRYPT_KEY=""`
- 使用飞书开放平台的"事件订阅测试"功能，查看详细错误信息。

#### 2. LLM 调用超时/失败

**症状**：飞书回复延迟 > 5s 或无回复，日志显示 LLM 错误。

**排查步骤**：
1. 检查 LLM provider 状态页面（OpenAI Status / 通义千问公告）。
2. 验证 API Key 是否过期：手动调用 LLM API 测试。
3. 查看 Prometheus 指标：`llm_errors_total{error_type="timeout"}`
4. 检查熔断器状态：`curl http://localhost:8080/debug/breaker`（需预先实现调试接口）
5. 检查网络连接：`curl -I https://api.openai.com`

**应急措施**：
- 手动开启熔断器，强制走降级逻辑：`redis-cli SET breaker:llm:state open EX 600`
- 切换到备用 provider（需提前配置多 provider）。
- 临时降低 LLM 超时时间，加快降级触发。

#### 3. 知识库检索无结果

**症状**：所有消息都返回模板回复，日志显示检索命中数为 0。

**排查步骤**：
1. 检查向量数据库服务状态：`docker ps | grep qdrant`
2. 验证知识库是否已导入：
   ```bash
   curl http://localhost:6333/collections/knowledge/points/count
   ```
3. 测试嵌入模型服务：`curl -X POST http://embedding-service:8000/embed -d '{"text":"测试"}'`
4. 检查检索阈值配置是否过高：`RETRIEVAL_SIMILARITY_THRESHOLD`
5. 查看检索日志中的查询向量维度是否匹配。

**应急措施**：
- 降低相似度阈值（如从 0.8 降到 0.6）。
- 临时切换到关键词检索（Elasticsearch/PostgreSQL 全文搜索）。
- 重建向量索引（需提前准备重建脚本）。

#### 4. Redis 连接失败

**症状**：幂等检查失败，消息重复回复。

**排查步骤**：
1. 检查 Redis 服务：`redis-cli ping`
2. 验证连接配置：`REDIS_URL` 环境变量是否正确。
3. 检查 Redis 内存是否耗尽：`redis-cli INFO memory`
4. 查看 Redis 慢查询日志：`redis-cli SLOWLOG GET 10`

**应急措施**：
- 降级到无状态模式（允许短期内消息重复，记录到日志待后续去重）。
- 清理 Redis 过期 key：`redis-cli --scan --pattern "message:*" | xargs redis-cli DEL`
- 重启 Redis（确保有持久化）。

### 日志查询示例

#### 查找特定消息的处理链路

```bash
# 假设 message_id 为 om_abc123
grep "om_abc123" /var/log/app.log | jq '.'
```

#### 统计最近 1 小时 LLM 错误

```bash
journalctl -u assistant-bot --since "1 hour ago" | grep "LLM调用失败" | wc -l
```

#### 按错误类型分组

```bash
tail -n 10000 /var/log/app.log | jq -r 'select(.level=="error") | .error_type' | sort | uniq -c
```

### 应急预案

#### LLM 服务完全中断

1. 手动开启全局熔断：
   ```bash
   redis-cli SET circuit:llm:global open EX 3600
   ```
2. 更新配置切换到纯知识库模式：
   ```bash
   kubectl set env deployment/assistant-bot LLM_ENABLED=false
   ```
3. 通知坐席当前仅提供知识库检索，建议人工补充回复。
4. 联系 LLM provider 技术支持，获取恢复时间。

#### 数据库故障

1. 只读模式：允许查询历史会话，禁用反馈写入。
2. 降级到内存缓存（仅保留最近 1 小时会话）。
3. 触发数据库主从切换（需提前配置）。

#### 飞书限流

1. 启用消息队列缓冲（Kafka/RabbitMQ），削峰填谷。
2. 调整发送频率，批量合并回复。
3. 联系飞书开放平台申请提高限流配额。

### 监控告警联系人

| 告警类型 | 严重程度 | 联系人 | 响应时间 |
| --- | --- | --- | --- |
| 服务完全不可用 | P0 | on-call 工程师 | 15 分钟 |
| LLM 错误率 > 50% | P1 | 后端负责人 | 30 分钟 |
| 采纳率 < 20% | P2 | 产品经理 | 2 小时 |
| 数据库连接池耗尽 | P1 | 运维/DBA | 30 分钟 |

## 接口规范与模块契约

### 内部模块接口定义

#### 1. 渠道适配器接口（`internal/channel/interface.go`）

```go
package channel

import "context"

// Adapter 定义统一的渠道适配器接口
type Adapter interface {
    // Name 返回渠道名称（如 "feishu", "slack"）
    Name() string
    
    // ParseEvent 解析原始事件为统一消息模型
    ParseEvent(ctx context.Context, rawEvent []byte) (*UnifiedMessage, error)
    
    // SendMessage 发送文本消息
    SendMessage(ctx context.Context, target string, content string) error
    
    // SendCard 发送交互式卡片
    SendCard(ctx context.Context, target string, card *InteractiveCard) error
    
    // VerifyRequest 校验请求签名/Token
    VerifyRequest(ctx context.Context, headers map[string]string, body []byte) error
}

// UnifiedMessage 统一消息模型
type UnifiedMessage struct {
    MessageID       string            `json:"message_id"`
    ConversationID  string            `json:"conversation_id"`
    UserID          string            `json:"user_id"`
    UserName        string            `json:"user_name"`
    Content         string            `json:"content"`
    MessageType     string            `json:"message_type"` // text, image, file
    Channel         string            `json:"channel"`      // feishu, slack, email
    Timestamp       int64             `json:"timestamp"`
    Metadata        map[string]string `json:"metadata"`
}

// InteractiveCard 交互式卡片抽象
type InteractiveCard struct {
    Title       string
    Content     string
    Actions     []CardAction
    CustomData  map[string]interface{}
}

type CardAction struct {
    Label string
    Value string
    Type  string // button, input, select
}
```

#### 2. 知识检索接口（`internal/retrieval/interface.go`）

```go
package retrieval

import "context"

// Retriever 知识检索服务接口
type Retriever interface {
    // Search 语义搜索，返回 Top-K 结果
    Search(ctx context.Context, query string, topK int) ([]Document, error)
    
    // Index 添加/更新文档到索引
    Index(ctx context.Context, docs []Document) error
    
    // Delete 删除文档
    Delete(ctx context.Context, docIDs []string) error
}

// Document 知识文档
type Document struct {
    ID          string                 `json:"id"`
    Content     string                 `json:"content"`
    Title       string                 `json:"title"`
    Metadata    map[string]interface{} `json:"metadata"`
    Score       float64                `json:"score"`        // 检索相似度分数
    Embedding   []float32              `json:"-"`            // 向量（不序列化）
}
```

#### 3. LLM 调用接口（`internal/llm/interface.go`）

```go
package llm

import "context"

// Client LLM 统一调用接口
type Client interface {
    // Generate 生成回复
    Generate(ctx context.Context, req *GenerateRequest) (*GenerateResponse, error)
    
    // Provider 返回 provider 名称（openai, qianwen, etc.）
    Provider() string
}

// GenerateRequest 生成请求
type GenerateRequest struct {
    SystemPrompt    string              `json:"system_prompt"`
    UserMessage     string              `json:"user_message"`
    Context         []Message           `json:"context"`          // 历史会话
    RetrievedDocs   []string            `json:"retrieved_docs"`   // 检索到的知识
    MaxTokens       int                 `json:"max_tokens"`
    Temperature     float64             `json:"temperature"`
    Metadata        map[string]string   `json:"metadata"`
}

// GenerateResponse 生成响应
type GenerateResponse struct {
    Content         string  `json:"content"`
    Confidence      float64 `json:"confidence"`      // 置信度（0-1）
    TokensUsed      int     `json:"tokens_used"`
    FinishReason    string  `json:"finish_reason"`   // stop, length, error
    Provider        string  `json:"provider"`
}

type Message struct {
    Role    string `json:"role"`    // user, assistant, system
    Content string `json:"content"`
}
```

#### 4. 反馈存储接口（`internal/storage/interface.go`）

```go
package storage

import "context"

// FeedbackStore 反馈数据存储接口
type FeedbackStore interface {
    // Record 记录坐席反馈
    Record(ctx context.Context, feedback *Feedback) error
    
    // Query 查询反馈记录
    Query(ctx context.Context, filter *FeedbackFilter) ([]*Feedback, error)
    
    // Stats 统计采纳率等指标
    Stats(ctx context.Context, timeRange TimeRange) (*FeedbackStats, error)
}

// Feedback 反馈记录
type Feedback struct {
    ID              string    `json:"id"`
    MessageID       string    `json:"message_id"`
    OperatorID      string    `json:"operator_id"`
    OperatorName    string    `json:"operator_name"`
    Action          string    `json:"action"`           // direct_send, modified, rejected
    SuggestedText   string    `json:"suggested_text"`
    FinalText       string    `json:"final_text"`       // 若修改，记录最终内容
    Timestamp       int64     `json:"timestamp"`
}

// FeedbackStats 反馈统计
type FeedbackStats struct {
    TotalCount      int     `json:"total_count"`
    AdoptedCount    int     `json:"adopted_count"`
    ModifiedCount   int     `json:"modified_count"`
    RejectedCount   int     `json:"rejected_count"`
    AdoptionRate    float64 `json:"adoption_rate"`
}
```

### API 端点规范（内部调试用）

若阶段三需要管理后台，可参考以下设计：

| 端点 | 方法 | 说明 | 鉴权 |
| --- | --- | --- | --- |
| `/api/v1/knowledge` | POST | 添加知识条目 | JWT |
| `/api/v1/knowledge/:id` | PUT | 更新知识 | JWT |
| `/api/v1/knowledge/:id` | DELETE | 删除知识 | JWT |
| `/api/v1/feedback` | GET | 查询反馈记录 | JWT |
| `/api/v1/stats` | GET | 获取采纳率等统计 | JWT |
| `/api/v1/config` | GET/PUT | 读取/更新配置 | JWT + Admin |

## 里程碑与交付

| 时间节点 | 里程碑 | 交付成果 | 验收要点 |
| --- | --- | --- | --- |
| T0 + 1 周 | MVP 架构完成 | 回调服务骨架、部署脚本、初版文档 | 服务可启动、健康检查通过、代码通过 lint |
| T0 + 2~3 周 | 阶段一验收 | 可用 Demo、操作指南、测试报告 | 飞书消息可触发回复、签名校验通过、有幂等机制 |
| T0 + 6~8 周 | 阶段二验收 | 知识检索与 LLM 集成、反馈系统、监控 | 采纳率 > 30%、P99 延迟 < 3s、有降级策略 |
| 之后 | 阶段三规划 | 基于试点反馈确定多渠道与自动化计划 | 完成多渠道 PoC、审计日志完整、故障手册完善 |

## 附录：飞书应用配置清单

### 必需权限

- `im:message` - 接收消息事件
- `im:message:send_as_bot` - 以应用身份发送消息
- `im:message.group_msg` - 接收群消息（若需要）

### 事件订阅

- `im.message.receive_v1` - 接收消息事件
- `card.action.trigger` - 接收卡片交互事件（阶段二）

### 回调配置

- **Request URL**：`https://your-domain.com/feishu/events`
- **Encrypt Key**：保存到 `ENCRYPT_KEY` 环境变量
- **Verification Token**：保存到 `VERIFICATION_TOKEN` 环境变量

### 机器人配置

- 启用"消息卡片"能力
- 配置应用头像、名称、描述
- 设置可用范围（全员 / 指定部门）

---

> **文档版本**：v1.2  
> **最后更新**：2025-11-16  
> **维护人**：技术团队  
> 
> 本文档将随着每个阶段的实施细节、组件选型结果、实际故障案例进一步补充完善。欢迎在讨论中指出特定的业务要求或约束。
