# SU-UTP 子规格 B｜Linux Airflow 批处理接入

**评审稿 0.1 · 2026-12-16**　关联[团队应用主 PRD](./2026-12-16-su-utp-workbench.md)。交付边界为 Open Mercato 与 Airflow 之间的批处理适配。Linux 基础服务的安装、业务接入和整体验收分别记录。

## TLDR

管理员在 Open Mercato 画布里选择已登记的批处理能力，运营只看任务、进度和素材。Airflow 在 Linux 独立运行，处理机器任务，生成待审结果，不能批准或交付。使用预部署的示例 DAG 与模拟素材可独立验证，不依赖 Windows 节点。

## Overview｜首版范围

DAG 指由步骤及其依赖组成的批处理流程。首个示例 `su_utp_asset_batch_v1` 读取已冻结的商品引用，按 SKU 分组处理，校验每项输出，汇总私有候选包与清单。首版按需触发，示例 DAG 自身不定时。架构允许以后增加经审核的流程白名单。Linux 服务器负责执行，浏览器只访问 Open Mercato。

| 使用者 | 期望 | 验收 |
|---|---|---|
| 管理员 | 选择团队允许的批处理，在发布模板前测试连接 | 连接不可用、参数超界、DAG 不在白名单时禁止发布该版本 |
| 运营 | 只提交一次，看到排队、部分失败或结果待审 | 刷新页面不产生重复批次，运行号能追溯至原请求 |
| 运维 | 检查服务健康、任务状态和恢复情况 | 停用适配器后普通工具可用，在途任务可查可对账 |

## Problem Statement

一次 HTTP 成功仅代表请求送达。批处理可能排队、部分失败、结果回传超时或与取消请求交叉。若多个调度器同时重试，可能重复生成素材或错把未审核文件交给用户。

## Proposed Solution｜固定 DAG 与受控参数

后台管理模板和审批，Airflow 仅执行受控批次。运营保存的局部拖拽顺序经主服务验证后，转换为已知操作 ID 的有序清单；执行器只在审核通过的代码分支中解释清单，禁止导入任意 Python、Shell、SQL、网址或新 DAG。模板若需要未支持的排序或工具版本，在预览时拒绝并标明节点。选择此方式可保留调度可观察性，又能避免每次拖动都发布代码。

**对照方案**　[Airflow HTTP 组件](https://airflow.apache.org/docs/apache-airflow-providers-http/stable/operators.html)可用于 DAG 内访问已知服务。本期主路径采用 Open Mercato 主动调用 [Airflow 公共 REST API](https://airflow.apache.org/docs/apache-airflow/stable/stable-rest-api-ref.html)，直接在服务端核权和对账，减少依赖工作站在线的环节。暂不开发完整 Python Provider、双向通用编译或在后台嵌入 Airflow 管理界面。

## Architecture｜独立适配与业务时序

```mermaid
sequenceDiagram
    participant O as Open Mercato
    participant P as 批处理适配器
    participant A as Linux Airflow
    participant V as 私有产物库
    O->>P: 派发已校验运行与输入摘要
    P->>P: 事务登记关联记录
    P->>A: 按稳定批次 ID 触发
    A->>V: 写入隔离的分项文件及结果清单
    P->>A: 查询相同批次
    P->>V: 核对对象归属、数量与摘要
    P-->>O: 返回成功或失败的去重回执
    O->>O: 成功后才进入人工审核
```

1. **模块**。拟设 `packages/su-utp-airflow/src/modules/airflow_batches/`。在提供方声明 integration.ts、连接配置、健康检查、权限、服务注册及 workers。凭证由 integrations 管理，按环境预配置的逻辑归该包，密钥字段使用 secret，日志与错误清除认证信息。原核心模块不导入提供方。
2. **隔离**。由提供方订阅主应用的批处理请求，使用 createModuleEvents 定义 `airflow_batches.batch.completed`、`airflow_batches.batch.failed`。可选能力通过 DI 发现，缺失时给出未配置状态。跨模块引用仅用 ID、摘要和事件，默认拒绝执行没有合法主运行的请求。UI 不直接请求 Linux 主机。
3. **调度**。业务启动与人工审批由原生工作流所有。Airflow 只对 DAG 内已声明可重试的计算步骤重试。适配器通过框架队列做延迟状态查询，使用受控退避、最大等待和按批次合并，不建常驻轮询进程，禁止把同一批次再登记为定时工作。定时触发后续只能选一个所有者。
4. **接口收口**。只允许服务端部署配置中的指定 Airflow 地址。内网目标由受信连接器及网络策略限定，不能通过用户参数覆盖域名、凭证、目标端口或重定向。不得打开工作流全局私网 URL 放行开关。
5. **分项执行**。源输入通过私有存储的不可猜引用提供，Airflow 服务身份只访问本批所需前缀。结果含实际 SKU、文件摘要与逐项状态。核对每个期望 SKU 恰好出现一次、无额外对象、归属正确且输出齐全。失败项可另建运行，原运行不得自动放行。不在任务配置、XCom 或日志存文件内容、原始个人数据或长期凭证。

## Data Models｜关联和状态

`AirflowBatch` 记录 id、tenant_id、organization_id、created_at、updated_at、deleted_at、is_active、run_id、step_id、operation_key、connection_id、dag_id、dag_run_id、input_digest、result_ref、state、next_check_at、deadline_at、last_error_code。租户和组织内 operation_key 唯一，同一连接与 DAG 下只允许一个 dag_run_id。按组织、状态和 next_check_at 索引，按 run_id 与 step_id 定点查询。外部 ID 使用随机业务运行 UUID 生成，不包含员工或店铺名。

`BatchReceipt` 按批次和分项唯一，记录结果摘要、接收时间、分项状态和尝试次数。对象引用等敏感列在 encryption.ts 声明 defaultEncryptionMaps，读取经 findWithDecryption。连接管理页面使用原有组织权限及乐观锁，新实体仅供命令写入。服务端读不缓存，队列只携带不透明 ID。批量查回执，单批最多 100 个 SKU，列表沿用游标与 pageSize 上限 100。

| 观察结果 | 适配器决定 | 产品显示 |
|---|---|---|
| 触发响应不明 | 保留原 ID 查询，不能确认前不另起批次 | 核对中 |
| queued / running | 仅更新观测值和下一检查时间 | 排队或处理中 |
| success 且清单完整 | 同一事务记录摘要、回执与待发事件，交给主流程 | 等待人工审核 |
| success 但摘要错误、缺件或部分失败 | 隔离输出，记录具体项，无成功信号 | 校验失败 |
| failed 或超过截止时间 | 失败或待对账，禁止自动重新执行整个批次 | 失败或超时待核对 |
| 已请求取消后成功 | 阻止交付并隔离迟到结果，记录外部实际状态 | 已取消，外部可能已完成 |

## API Contracts｜调用和幂等

主应用沿用 `POST /api/su_utps/runs`、`GET /api/su_utps/runs/{id}` 和 `POST /api/su_utps/runs/{id}/cancel`。不新增运营直连 Airflow 的路由。参数、变更守卫、Zod、openApi 和错误格式见主规格。管理员使用 integrations 已有凭证与健康检查机制。内部派发契约要求 runId、stepId、operationKey、inputRef、inputDigest、已登记的批处理配置版本。租户及组织从可信派发记录恢复。

| Airflow 3 公共接口 | 用法与验证 |
|---|---|
| GET /api/v2/monitor/health | 读取数据库、调度器及启用组件的状态和心跳，不能只判断 HTTP 200 |
| POST /api/v2/dags/{dag_id}/dagRuns | 服务端按白名单选取已发布 DAG，提交稳定 dag_run_id、logical_date 和引用，检查响应 ID |
| GET /api/v2/dags/{dag_id}/dagRuns/{dag_run_id} | 查询原批次状态及关联信息。成功仍需独立校验私有结果；不能仅凭 DAG 状态关闭审批 |

请求示例，全部值为示例数据。实际字段以部署版本的 OpenAPI 与集成测试为准，认证信息不出现在正文里。

```json
{
  "dag_run_id": "su_utp__68ce94f7-e61a-45c6-869d-bf1c9aba2128__assets",
  "logical_date": null,
  "conf": {
    "contractVersion": "1.0",
    "batchRef": "batch-example-01",
    "inputRef": "input-example-01",
    "inputDigest": "sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  }
}
```

派发命令 `airflow_batches.batch.submit` 先事务登记，后异步请求。409 或发送超时时按旧 ID 查询并比对摘要，一致则复用，冲突则隔离。401/403 暂停该连接并通知管理员，404 区分未登记 DAG 和尚未可见的运行，422 返回配置问题。429、5xx 仅对安全查询退避，超预算转人工核对。`airflow_batches.batch.reconcile` 按观察结果提交唯一回执。`airflow_batches.batch.cancel` 为业务取消，不承诺强杀远端进程；不把手改状态当作任务已停止。外部文件写入不可原子撤销，隔离和授权回收为补偿。使用服务身份及最小 DAG 权限，路径逐段编码，响应按白名单解析。

## UI/UX · Internationalization

管理员在模板页选择批处理别名、查看能力、配置输入映射及超时。运营在主运行页仅见中文阶段、分项结果和可执行操作。运维按授权查看 DAG 运行编号。文案使用 `airflow_batches.health.*` 与 `airflow_batches.status.*`。复用主 PRD 的组件、语言和路由预算，无新增 Next.js 页面根。

## Linux 部署与可操作性

目标为用户指定的内网 Linux 开发服务器。实际地址、凭证位置、宿主机目录与端口留在受限运维交接中，不写进上游仓库。此处是部署要求与验收路径。

- 独立部署命名空间、固定镜像版本、独立 PostgreSQL 元数据库与持久卷。API 服务、Scheduler、DAG Processor 和执行器分别核验。单机开发可选 LocalExecutor，按实际延迟任务需求启用 Triggerer。DAG 代码和依赖只能由管理员发布。
- 预检磁盘、内存、端口和已有业务。默认只允许本机或受控内网访问，启用认证，不开放公网。保留数据库、DAG 代码、日志和必要配置，密钥放受限存储。不得使用示例口令。
- 验收分三层。A 为检查进程、[组件健康状态](https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/logging-monitoring/check-health.html)与无副作用测试 DAG。B 为服务账号触发、查询、断线对账。C 为主应用生成候选包并通过审核。完成 A 不能代表 B 或 C 成功。
- 维护时暂停新派发，记录在途 ID，备份元数据库与必要配置，再升级并复测。回退先关闭连接器，恢复兼容版本和已验证备份，保留日志和卷，不删除其他服务数据。[官方 Compose 快速入门](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html)用于开发探索，正式生产需单独审查。

## Migration & Backward Compatibility

提供方默认关闭，按组织启用，新表和权限为增量，无历史数据回填。版本切换时保留旧 DAG 和输入契约直至旧批次收尾，禁止将旧 runId 指向新流程。迁移中断保持开关关闭，重新校验数据库快照后恢复。启用时检查既有租户的角色授权。

## Implementation Plan｜独立退出条件

1. **环境**。完成 A 级验证，确认隔离、认证、持久化配置、健康与一次测试运行。报告实际版本及访问边界。
2. **适配器**。用本地模拟端点逐一验证健康、触发与查询成功，及 401、403、404、409、422、429、5xx、超时。覆盖事件重复、跨组织、队列 local/async、模拟模式无真实调用。再以独立验证凭证完成 B。
3. **业务联调**。验证管理员连接与预览、运营提交、运行详情和取消。模拟丢回执、清单不齐、失败、审批驳回、晚到成功、禁用组件。成功时仅一份候选包，人工批准后才能下载。完成 C 才可报告业务已接通。真实外部验证显式启用，其余测试自建夹具并清理。

## Risks & Impact Review

| 场景 | 严重性与影响 | 缓解及探测 | 剩余风险 |
|---|---|---|---|
| 调度器失联但 API 可访问 | 高 · 批处理积压 | 监测心跳、最长排队时长、失败率，暂停派发 | 恢复后需分批消化 |
| 超时、回执重放或取消竞争 | 高 · 重复处理与误交付 | 唯一键、结果核验、取消优先、异常状态审计 | 远端计算可能仍有成本 |
| 内网地址或对象引用被替换 | 严重 · 连接与数据 | 管理员白名单、来源和摘要校验、短期授权、异常告警 | 需轮换被撤销凭证 |
| 单组织高并发、日志增长或升级不兼容 | 中 · 节点和存储 | 池与并发上限、告警、日志轮转、旧 DAG 保留和可恢复备份 | 共用主机仍有资源竞争 |

## Final Compliance Report｜2026-12-16

| 依据 | 核查结论 |
|---|---|
| 根、.ai/specs、.ai/qa、packages/core、core/src/modules/integrations、core/src/modules/workflows 的 AGENTS.md | 独立提供方，凭证和健康检查归适配包，跨模块通过事件和 ID。无直接数据库关联或全局私网例外 |
| packages/queue、events、cache 的 AGENTS.md | worker 导出 queue、id、concurrency，重算按批次合并；事件在 events.ts 声明，持久订阅者每个只处理一种副作用。无读缓存或金额字段 |
| 内部一致性 | 状态、回执、清单、取消和审核边界与主 PRD 对齐。安全、性能、迁移和端到端通过情况以实际验收记录为准 |

## Changelog

### 2026-12-16
- 初稿。确定 Linux 独立运行、按需触发、官方 REST 接口、原批次对账及三层验收。

### Review — 2026-12-16
- Reviewer：规格自审及独立范围复审。适配器范围通过，A 为部署前提，C 为联调。Security：隔离与凭证方案已列。Performance：需按主机资源实测。Cache：不缓存。Commands：补偿和幂等已定义。Risks：见登记表。Verdict：供评审，未宣称业务已接通。
