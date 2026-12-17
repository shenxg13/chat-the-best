# TiDB：小表建索引卡住、CANCEL/KILL 无法退出与 Spring 长事务

- 现场日期：2026-12-15；整理日期：2026-12-17
- 适用版本：现场为 TiDB 6.5.5（Kubernetes 部署），Java 应用使用 MySQL Connector/J 和 `@Transactional`。不同版本的 DDL 调度、MDL 可观测性需要重新核对。
- 状态：**现场恢复成功**。已确认业务事务阻塞 MDL、终止阻塞连接后 DDL 进入回滚、停应用后回滚完成，最终索引创建成功。具体 Java 事务边界、重试机制及最初的阻塞者未确认。
- 本仓库公开，以下使用脱敏的任务 A/B、事务 A/B、表名和 SQL 示例；不保留内部 IP、账号、原始连接 ID、事务 TSO、业务数据或截图。

## 1. 故障现象与证据链

### 上午：悲观事务 TTL 超时（8229）

应用日志：

```text
TTL manager has timed out, pessimistic locks may expire,
please commit or rollback this transaction
```

在 TiDB 的 `command dispatched failed` 日志中，连续报错 SQL 的 `conn`、非零 `timestamp` 均一致；`status` 显示 `inTxn:1, autocommit:0`，`txn_mode=PESSIMISTIC`。对应 session JSON 中的 `txn` 也一致。事务已持续约一小时，报错之后仍向数据库发送 SQL，连 Connector/J 为执行语句而查询的 `SELECT @@session.transaction_read_only` 也报 8229。

- `conn` 是连接 ID，不是事务 ID；同一物理连接可依次承载多个事务。
- v6.5.5 `server/conn.go` 中该条错误日志的 `timestamp` 取自 `TxnCtx.StartTS`，而不是日志时间或每条 SQL 的执行时间。可用 `conn + 非零 start_ts` 追踪同一事务。
- `SELECT TIDB_PARSE_TSO(<start_ts>);` 可还原事务开始时间；注意会话时区。
- 8229 表示事务锁存活时间已超限，不代表事务或连接已被自动终止。事务不能继续正常执行普通 SQL，应回滚并按业务幂等性重新开启事务；COMMIT 虽可尝试但不保证成功。尚未提交的修改不能当作成功持久化，也不能仅凭 8229 认定已经回滚。
- `performance.max-txn-ttl` 默认 3,600,000 ms；实际配置须核实。悲观数据锁 TTL 与 MDL 是不同的机制，TTL 过期不等于事务上下文结束或 MDL 立即释放。

上午与晚上不是同一事务；两者可能有共同的应用长事务设计原因，尚未从应用源码验证。

### 晚上：约 60,400 行的表建索引执行超一小时

原 DDL（任务 A）在一条 ALTER 中建立两个独立索引。该语法在现场 TiDB 6.5.5 被接受，任务类型为 `alter table multi-schema change`，不是语法错误。后续重复提交其中一个单列索引（任务 B），排队等待。

| 现场顺序 | 观测 |
| --- | --- |
| 19:00 左右 | 任务 A 开始；第一 ADD INDEX 子任务停在 `write only / running`，第二子任务 `none / queueing`，ROW_COUNT=0 |
| 19:51 左右 | 已知阻塞事务 A 开始；此后 MDL 视图明确将其与任务 A 关联，事务执行过目标表的逐条 UPDATE 及其他表的读写 |
| 20:00 后 | 任务 B 重复提交，处于 `queueing`；取消 B、KILL B 对应 DDL 会话后仍 `cancelling`；取消/KILL A 后主任务也停在 `cancelling` |
| 随后 | 通过 CLUSTER_PROCESSLIST 找到事务 A 对应的业务会话，虽是 `Sleep / in transaction / INFO=NULL`，TxnStart 与 MDL 记录完全相同 |
| 终止业务连接 A 后 | 任务 A 主任务进入 `rollingback`，第一子任务推进到 `delete reorganization`，第二子任务已 `cancelled` |
| 回滚仍未结束 | 发现另一个事务 B，20:44 左右开始，访问同一表，SQL digest 对应相同的逐条 UPDATE，MEM_BUFFER_KEYS=2214（不是 2214 行的证明） |
| 停止应用后 | DDL 回滚完成；最终重新建索引成功 |

事务 A 开始晚于 DDL 提交约 51 分钟，因此它只能解释当时的阻塞，不能证明它是最初的阻塞者。事务 B 已确认访问相同表，且停止应用后恢复；未取得回滚阶段其独占直接阻塞证据，不能断言 B 是唯一阻塞者或一定来自自动重试。

现场 `HOST` 是经过 VPC Gateway 地址转换的地址，不可直接把地址差异解释为不同应用实例，也不可直接用 NAT 后 IP 反查 Pod。要结合网关映射、应用日志、连接属性或任务标识定位真实来源。

## 2. 机制：为什么杀掉连接后 DDL 仍可能等待

TiDB 从 v6.3 引入 MDL，v6.5 默认开启。事务在首次访问某个元数据对象时确定其表结构版本，并在事务上下文保留相关信息。DDL 每次推进元数据状态时需要各 TiDB 节点完成相应版本协调，避免不兼容的版本并存。

正常 ADD INDEX 的典型状态：

```text
none -> delete only -> write only -> write reorganization -> public
```

- `write only` 允许新写入维护索引，但未进入历史数据回填；小表停留在此状态且 ROW_COUNT=0，优先排查 MDL/状态同步，不要直接归因于 TiKV 回填速度。
- MDL 不像 MySQL 常见的待定排他 MDL 队列那样阻止后续普通 DML 进入。TiDB 的设计尽量不打断业务 DML；DDL 不一定能在杀掉一个旧事务后完成其所有后续状态转换。
- 新事务即使晚于 DDL 提交，也可能在后续状态转换中成为需要等待的事务；并不是所有新事务都必然阻塞当前阶段。
- 取消 ADD INDEX 同样涉及元数据状态回退（现场观测到 `delete reorganization`），可能再次等待版本同步。残余索引 KV 的后台清理与 DDL 元数据回滚完成不是同一件事。
- `KILL QUERY` 不保证结束业务事务；`KILL CONNECTION` 对准真正的阻塞业务连接，结束其事务，未提交数据需要回滚。不会一次性清除其他连接的事务。生产操作必须先经业务授权并评估该事务涉及的所有表和批次。

### 为什么 CANCEL 后还是 cancelling，KILL DDL 会话也不退出

`ADMIN CANCEL DDL JOBS` 是请求取消，`cancelling` 不是完成态。现场同表前置任务仍在等待 MDL，后置任务无法及时被调度处理取消。v6.5.5 `ddl/job_table.go` 的 `getGeneralJob()` / `getReorgJob()` 对同表正在 processing 的任务做互斥检查。v6.5.5 `ddl/ddl.go` 的 `DoDDLJob()` 在检测 Killed 标记后调用 CancelJobs，正常等待任务结果的路径不会因为 KILL 命令返回 OK 就保证立即退出。该函数也存在 context 取消等退出路径，不能泛化为所有 KILL 永远等 DDL 历史表。

因此，反复 KILL 发起 DDL 的会话不能替代解除业务事务阻塞。KILL 返回 OK 本身也不证明目标连接已立即退出；要用全局连接视图重新核实，跨节点时检查 Global Kill 配置。

## 3. 应急排查 SQL（TiDB 6.5.5）

示例中的数字 10001、10002（DDL JOB_ID）、20001（SESSION_ID）、30001（TABLE_ID）均为占位示例，必须替换为现场查询的实际值。不要把 JOB_ID 当作 SESSION_ID 执行 KILL。以下查询优先使用只读诊断。

### 3.1 看 DDL 状态、原始 SQL、Owner

```sql
ADMIN SHOW DDL JOBS 10\G
ADMIN SHOW DDL JOB QUERIES 10001,10002;
ADMIN SHOW DDL\G
SHOW GLOBAL VARIABLES LIKE 'tidb_enable_metadata_lock';
```

关注 JOB_ID、JOB_TYPE、SCHEMA_STATE、ROW_COUNT、STATE、START_TIME、END_TIME，以及 Owner 地址。多索引 ALTER 的多个子任务可共享一个 JOB_ID；主任务 `none` 不代表第一个子任务没有推进。区分排队、状态转换等待与真实回填进度。

### 3.2 确认 MDL 候选阻塞事务

```sql
SELECT DISTINCT JOB_ID, DB_NAME, TABLE_NAME, SESSION_ID, TxnStart
FROM mysql.tidb_mdl_view
WHERE JOB_ID = 10001;
```

需要 SQL 历史时再查询完整视图。重复行可能是多子任务或关联产生，不代表多个物理事务。视图需要 PROCESS 权限。

**v6.5.5 特别注意**：`session/bootstrap.go` 中 CreateMDLView 定义按 `ddl_jobs.STATE = 'running'` 过滤，并按 `TABLE_ID` 与 `RELATED_TABLE_IDS` 关联事务。它不是精确列出每个事务 schema version 的底层锁表。主任务进入 cancelling / rollingback 后，视图为空不能排除 MDL；应检查实际 `SHOW CREATE VIEW mysql.tidb_mdl_view`（不同版本、升级路径可能不同）、相关事务和 Owner 日志。关联到目标表的事务是候选阻塞者，并非自动证明正在阻塞当前版本。

### 3.3 连接是否还持有事务？是否仍在执行 SQL？

```sql
SELECT INSTANCE, ID, USER, HOST, COMMAND, TIME, STATE, INFO, TxnStart
FROM information_schema.cluster_processlist
WHERE ID = 20001\G

SELECT INSTANCE, SESSION_ID, ID AS TXN_ID, START_TIME,
       TIMESTAMPDIFF(SECOND, START_TIME, NOW()) AS AGE_SEC,
       STATE, WAITING_START_TIME, MEM_BUFFER_KEYS, MEM_BUFFER_BYTES,
       CURRENT_SQL_DIGEST, CURRENT_SQL_DIGEST_TEXT, RELATED_TABLE_IDS
FROM information_schema.cluster_tidb_trx
WHERE SESSION_ID = 20001\G
```

- `INFO LIKE '%目标表%'` 只能找到当前语句含该表名的会话，漏掉 Sleep 或执行其他表语句的长事务。
- `TIME` 是当前 command/state 的时间，不是事务年龄；`TxnStart` / `START_TIME` 才是事务起点。
- `Sleep / in transaction` 不表示无事务；`TIME=0` 也可能只是连续短 SQL 的间隙。
- 同一个连接和相同的 TSO 是同一事务；比较两个时点的 STATE、当前 SQL、MEM_BUFFER_KEYS，判断是否仍有活动。Key 数不等于行数，也不单凭不增长就认定停止（可能反复修改同一 Key）。
- `ALL_SQL_DIGESTS` 最多记录最初 50 条 SQL，解码得到归一化文本，不保证能找回所有 digest 或具体参数。只对目标事务调用，避免全表解码的开销。

```sql
SELECT TIDB_DECODE_SQL_DIGESTS(ALL_SQL_DIGESTS) AS SQL_HISTORY
FROM information_schema.cluster_tidb_trx
WHERE SESSION_ID = 20001\G
```

### 3.4 回滚卡住时查所有访问目标表的事务

```sql
SELECT INSTANCE, SESSION_ID, ID AS TXN_ID, START_TIME,
       STATE, MEM_BUFFER_KEYS, CURRENT_SQL_DIGEST_TEXT
FROM information_schema.cluster_tidb_trx
WHERE FIND_IN_SET('30001', RELATED_TABLE_IDS)
ORDER BY START_TIME\G

SELECT * FROM mysql.tidb_mdl_info
WHERE job_id = 10001\G

SELECT job_id, reorg, schema_ids, table_ids, processing
FROM mysql.tidb_ddl_job
WHERE job_id IN (10001,10002);
```

最后两张是内部系统表；只读、版本相关。v6.5.5 并发 DDL 源码中实际任务表名为单数 `mysql.tidb_ddl_job`，不要照搬其他版本的名字。processing=1/0 可辅助判断是否已被调度；mdl_info 有记录不单独等价于某个事务正在阻塞。**不要直接修改或删除任何内部任务/MDL 表记录。**

### 3.5 日志溯源

通过 Owner 节点的 TiDB 日志搜准确 JOB_ID 并覆盖轮转日志，必要时检查历史 Owner。关注 `wait latest schema version`、DDL 状态推进及错误。v6.5.5 `ddl/ddl_worker.go` 的 `waitSchemaSyncedForMDL()` 调用 `OwnerCheckAllVersions()`。

通过 `CLUSTER_SLOW_QUERY` 的时间范围与 `TXN_START_TS` 追历史慢 SQL；没有超过慢日志阈值的 SQL 不一定有记录。查看现场日志时注意敏感参数。若无相关业务事务而状态仍不推进，再查 Owner、各 TiDB 节点的元数据同步及通信异常。必要时评估官方支持的 Owner resign/重选方案（先查本版本和运行环境接口）；不要先重启 Pod、关 MDL 或调整回填线程。

## 4. 推荐恢复流程（现场已验证的核心操作是暂停应用）

1. 通过 DDL jobs/queries 核对原任务和重复任务，明确是保留原 DDL 还是取消重建。
2. 确认目标表访问事务及业务影响，协调暂停批处理入口、调度器及重试，防止继续产生新事务；尽量让已有事务正常结束。
3. 经业务确认必须强制回滚时，核对正确的业务 SESSION_ID，执行 `KILL CONNECTION <SESSION_ID>`（这里不是 DDL JOB_ID），然后复查连接及事务是否消失。若跨节点 KILL 异常，核实 `enable-global-kill` 并连接目标 TiDB 节点处理。
4. 对明确要取消的 DDL 使用 `ADMIN CANCEL DDL JOBS <JOB_ID>`；已经 cancelling/rollingback 时无需反复提交。观察 MDL、相关事务及 DDL 终态（cancelled / rollback done 等）。
5. 确认旧任务结束、无遗留冲突，通过 `SHOW INDEX FROM ...` 核实现有索引；业务静默窗口内重新建必要索引（一次一个便于观察），核验 DDL synced/public、索引定义及 EXPLAIN 后恢复应用。

原始案例最终以停止应用、旧 DDL 回滚、创建索引成功收尾。并未通过关闭 MDL、修改 TiDB 系统表或重启节点恢复。

## 5. Spring @Transactional 到 TiDB 的事务边界

以下是常见 Spring JDBC 本地事务模型（DataSourceTransactionManager/JdbcTransactionManager，受 Spring 代理拦截且 JDBC 访问正确参与同一数据源事务），不是已取得的现场 Java 源码：

```text
@Transactional 方法进入
 -> Spring 获取/复用连接，绑定到线程
 -> Connection.setAutoCommit(false)（如果需要）
 -> Connector/J 经 MySQL 协议设置 autocommit 等会话属性
 -> TiDB 在 SQL 需要时建立事务，分配 start_ts
 -> 循环 SELECT/UPDATE 等共用物理事务
 -> 外层事务成功结束: connection.commit()
 -> 满足回滚规则: connection.rollback()
 -> 恢复连接属性、释放/归还连接池
```

TiDB 不知道 Java 注解或方法边界，只看到数据库协议和事务。常见默认 `REQUIRED` 会加入现有事务，内部多个被代理的 @Transactional 方法也不等于多次提交；数据库隔离级别使用默认，默认读写，timeout 继承事务系统设置或无显式限制。默认回滚规则通常是 RuntimeException / Error（项目可能覆盖），受检 SQLException 若未经转换/配置则不一定触发回滚。Spring 的事务超时也不等于数据库在到点时强制断开空闲连接。

重点风险：

- 整个批处理方法、外层调用者或类被事务注解包裹，逐条更新数万记录仍使用一个长事务。
- 内部 catch SQLException 或其他异常只写日志继续循环，Spring 代理可能看不到异常。即使设置 rollbackFor，异常被吞也不能依赖它回滚；应向事务边界抛出，必要时显式标记 rollback-only 并终止失败批次。
- KILL 原物理连接使当前事务失效，Connector/J/连接池可能在后续报连接错误或重新分配连接。**@Transactional 本身不会自动重试或无损恢复旧事务**；新事务可能来自应用调度、并发、重试或下一批次。实际要查应用配置和日志。
- 默认 proxy 模式下同类 self-invocation 不能依赖内部方法的 @Transactional 建立独立事务；REQUIRES_NEW 只是挂起外层事务，外层若已访问该表，仍可能持有 MDL，还需考虑连接池容量。

### 建议（尚未确认实施）

优先核查注解的实际作用范围、事务管理器、传播方式、异常处理、调度与重试；结合实际 SQL EXPLAIN 判断是否缺少有效索引造成长事务。将每次提交的业务单元缩短到可接受时间，而不是一味调高 max-txn-ttl。

若业务允许分批原子性、支持检查点/幂等重跑，可采用无外层大事务的调度层，调用独立 Spring Bean 的小批事务：

```java
// 调度层：不持有覆盖整批任务的数据库事务。
for (List<Row> batch : batches) {
    batchService.processBatch(batch);
}

// 独立 Bean，经 Spring 代理调用。
@Transactional(rollbackFor = Exception.class, timeout = 120)
public void processBatch(List<Row> batch) {
    for (Row row : batch) {
        update(row);
    }
}
```

500/1000 行及 120 秒只是评估起点，不是通用固定值。必须评估跨表一致性、日终业务原子性、失败后恢复、重复处理及并发。若业务必须全批原子提交，优先缩短耗时、优化 SQL、协调 DDL 窗口，不可擅自拆分事务。

原案例 UPDATE 通过事件标识字段定位，宜验证单列索引；另有多等值过滤加 ORDER BY 的分页查询，可评估“等值过滤列在前、排序列在后”的联合索引，但应依据现有索引、选择性、EXPLAIN 和业务负载验证。缺索引导致全表扫描仍是待验证假设。

## 6. 参考（文档及版本源码）

- [TiDB 6.5：Metadata Lock](https://docs.pingcap.com/tidb/v6.5/metadata-lock/)
- [TiDB 6.5：TIDB_TRX 字段及诊断](https://docs.pingcap.com/tidb/v6.5/information-schema-tidb-trx/)
- [TiDB 6.5：错误码 8229](https://docs.pingcap.com/tidb/v6.5/error-codes/)
- [TiDB 6.5：配置 max-txn-ttl](https://docs.pingcap.com/tidb/v6.5/tidb-configuration-file/#max-txn-ttl)
- v6.5.5 源码（整理时核对）：[server/conn.go](https://github.com/pingcap/tidb/blob/v6.5.5/server/conn.go#L1177-L1187)、[session/bootstrap.go：CreateMDLView](https://github.com/pingcap/tidb/blob/v6.5.5/session/bootstrap.go#L441-L444)、[ddl/job_table.go：调度](https://github.com/pingcap/tidb/blob/v6.5.5/ddl/job_table.go#L127-L157)、[ddl/ddl.go：KILL/CancelJobs](https://github.com/pingcap/tidb/blob/v6.5.5/ddl/ddl.go#L1049-L1065)、[ddl/ddl_worker.go：MDL 同步](https://github.com/pingcap/tidb/blob/v6.5.5/ddl/ddl_worker.go#L1401-L1425)。
- [Spring：Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)、[声明式回滚规则](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)、[DataSourceTransactionManager 源码示例（v5.3.39，非现场版本确认）](https://github.com/spring-projects/spring-framework/blob/v5.3.39/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceTransactionManager.java)。
