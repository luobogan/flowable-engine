# BLADE-PATCH — SpringBlade Flowable Fork

> 分支：`main`（含本 fork 的 patch；基线为 upstream 8.1.0-SNAPSHOT）
> 用途：让 Flowable 引擎租户上下文/数据源绑定与 SpringBlade 三层多租户体系一致（改造方案 §15）。

## 1. 真实 patch 清单（以 main 为准）

| §15.3 项 | 实现方式 | 位置 | 状态 |
|---|---|---|---|
| A. TenantContext 桥接 | Flowable 原生 SPI `CurrentTenant.setTenantContext()` + Blade 实现 | `blade-tool/.../TenantUtil.java`（set/clear）、`blade-workflow/.../BladeFlowableTenantContext.java`、`FlowableConfig.processEngineConfiguration()` | ✅（Blade 侧） |
| C. 引擎侧多 schema 连接绑定 | `DbSqlSessionFactory` + `TenantAwareDataSource` 按租户绑定数据源创建 `DbSqlSession` | 本仓库 main 提交 `fee209213e`，标记 `BLADE-PATCH BEGIN/END` 于 `DbSqlSessionFactory.java` | ✅（引擎侧，commit `fee209213e`） |
| D. FlowableConfig 注入桥接 | 引擎构建前 `CurrentTenant.setTenantContext(new BladeFlowableTenantContext())` | `blade-workflow/.../FlowableConfig.java` | ✅（Blade 侧） |
| serializable 变量模式 | Flowable 8.1 默认 DISABLED 会拒绝 MI 集合变量 ArrayList → 显式 ENABLED | `FlowableConfig.java` | ✅（Blade 侧） |
| B2 异步身份 | `BladeContextAsyncExecutor` 恢复租户 + 系统身份，真实 operator 扩展点预留 | `blade-workflow/.../BladeContextAsyncExecutor.java` | ⏸ B1 默认身份已落地，B2 待接 |
| 多 schema 实际切流 | 决策：业务租户全 SHARED，平台 000000 规划 platform_ds | `blade-workflow/.../ProcessEngineProvider.java` | ⏸ 基础设施就绪，未切流 |

## 2. BLADE-PATCH 标记位置

**引擎侧（本仓库 main）**：
- `modules/flowable-engine-common/src/main/java/org/flowable/common/engine/impl/db/DbSqlSessionFactory.java`（`fee209213e`）
- `modules/flowable-engine-common/src/main/java/org/flowable/common/engine/impl/cfg/multitenant/TenantAwareDataSource.java`（`fee209213e`）

**Blade 侧（其它仓库）**：
- `blade-tool/.../TenantUtil.java`（setTenantId/clearTenantId）
- `blade-workflow/.../config/BladeFlowableTenantContext.java`、`FlowableConfig.java`、`BladeContextAsyncExecutor.java`

## 3. 构建与安装

```powershell
# 1. 本 fork 引擎源码（main 含 patch）全量构建
#    用 mvnw（Maven 3.9.12；系统 mvn 3.6.3 不兼容新插件）
cd D:\project\springbladeandreact\flowable-engine
./mvnw -DskipTests clean install

# 2. 同步到 SpringBlade 使用的两个 Maven 仓库
#    目标：D:\project\mavenLib 与 ~/.m2/repository

# 3. blade-starter-tenant patch 单独构建（blade-tool 仓库）
cd D:\project\springbladeandreact\blade-tool
mvn -o -pl blade-starter-tenant clean install -DskipTests
```

## 4. 与 upstream 同步

```bash
git fetch upstream
git checkout main
git merge upstream/main   # 保留 BLADE-PATCH 标记；冲突时确认 DbSqlSessionFactory/TenantAwareDataSource 的 patch 段仍在
grep -rn "BLADE-PATCH" . --include=*.java
```

## 5. 必跑测试（改引擎源码后）

参考改造方案 §15.6 / §16：
- `WfMultiEngineTenantSpikeTest`
- `WfSingleEngineMultiSchemaSpikeTest`
- `WfMysqlMultiSchemaSpringTxSpikeTest`
- `WfMysqlTimerMultiSchemaSpikeTest`
- `WfAsyncIdentityProbeTest`

## 6. 历史说明

曾建 `blade/flowable-8.1.x-springblade` 分支用于治理文档，但其基线在 patch 提交之前；真实引擎 patch 随后落到 `main`（`fee209213e`）。
本文件为权威治理文档，放在 main 与真实 patch 同分支。过时分支仅保留作历史，不作为 patch 来源。
