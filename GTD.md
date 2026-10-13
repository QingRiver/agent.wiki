# 设计原则

## 状态

### 任务状态

```typescript
const EXPLICIT_STATUS = {
  /** 活跃 */
  ACTIVE: 'active',
  /** 已完成 */
  COMPLETED: 'completed',
  /** 已搁置 */
  HOLD: 'hold',
  /** 回收站 */
  DELETED: 'deleted',
} as const
```
活跃、已完成、已搁置均可删除进入回收站。回收站可恢复为活跃，或清空永久删除


```mermaid
stateDiagram-v2
  [*] --> 活跃
  活跃 --> 已完成: 完成
  已完成 --> 活跃: 重开
  活跃 --> 已搁置: 搁置
  已搁置 --> 活跃: 继续
  活跃 --> 回收站: 删除
  已完成 --> 回收站: 删除
  已搁置 --> 回收站: 删除
  回收站 --> 活跃: 恢复
  回收站 --> [*]: 清空
```

### 计算状态

```typescript
const COMPUTED_STATUS = {
  /** 阻塞 */
  BLOCKED: 'blocked',
  /** 可执行 */
  AVAILABLE: 'available',
  /** 即将到期 */
  DUE_SOON: 'due_soon',
  /** 已逾期 */
  OVERDUE: 'overdue',
} as const
```

| 判定顺序 | 条件                        | 结果                 |
| ---- | ------------------------- | ------------------ |
| 1    | `effectiveStatus ∈ {已完成, 已搁置, 回收站}`  | `阻塞`（终态统一压平）       |
| 2    | `解锁时间 > 当前时间`             | `阻塞`（墙钟未解锁）        |
| 3    | 任一祖先 `计算状态 = 阻塞`          | `阻塞`（容器不可用 → 子不可用） |
| 4    | 串行容器内，前序兄弟仍有 `effectiveStatus = 活跃` | `阻塞`（前序未完成）        |
| 5    | `过期时间 < 当前时间`             | `已过期`              |
| 6    | `过期时间 ≤ 当前时间 + 过期间隔`      | `即将过期`             |
| 7    | 其余                        | `可执行`              |

### 执行状态

```mermaid
flowchart TB
  subgraph all [全部]
    subgraph remaining [未完成]
      available[可执行]
    end
  end
```

| 枚举  | 谓词                           |
| --- | ---------------------------- |
| 可执行 | `effectiveStatus` 为 `活跃` 且 `计算状态` 不为 `阻塞` |
| 未完成 | `effectiveStatus` 为 `活跃`                |
| 全部  | 全部                           |



## 约束



### 时间约束


| 名称               | 类型  | 语义          | 表现               | 作用                            |
| ---------------- | --- | ----------- | ---------------- | ----------------------------- |
| 截止时间 (DueDate)   | 客观  | 最晚什么时候必须交差？ | 临近时标黄，过期后标红      | 死线，标记需在某时间点前做完的任务             |
| 解锁时间 (DeferDate) | 客观  | 最早什么时候能开始做？ | 到达前不可用，排期内不可见    | 最早可执行时间，延迟到某天再开始，避免过早进日程分散注意力 |
| 计划时间 (PlanDate)  | 主观  | 我打算什么时候去做？  | 在计划时间内出现，不改变任务状态 | 对无明显时间约束的任务，记录个人精力与日程排期       |




### 分类约束


| 名称                          | 作用                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------ |
| 项目 (mountDirId → project 根) | 任务挂载到 dirs 节点（权威 `mountDirId`）；所属项目 = `walkToProjectRoot(mountDirId)`。无挂载则 Inbox。一个任务只挂一个 mount。 |
| 标签 (task_tag)               | 跨项目切片（如情境、主题），多对多；**目录**在线 Tags API（`TagsStore`），**绑定**为 sync `task_tag`                         |
| 旗标 (flagged)                | 注意力标记，不改变任务状态，只提高可见优先级                                                                           |




## 依赖



### 子任务

- 一个任务可以有多个子任务,通过`parent_id`进行关联
- 相应的,父任务也可以看成是子任务的容器
- 没有`parent_id`的是根任务,根任务经`mount_dir_id`挂载到 dirs（null=Inbox）
- 子任务继承父任务的`mount_dir_id`（应用层 + invariant）；所属项目由目录树 walk 派生



### 串行和并行

可以通过指定父任务的`group_type`来指定容器的完成类型

- 对于并行的任务
  子任务可以独立完成
- 对于串行的任务
  前序兄弟未完成时，后续子任务**仍可被完成**
  串行的约束只作用于「可执行性」和透视视图

## 联动



### 状态联动


- 物理属性 `status`：用户对本节点的显式意图，写库、同步、盖戳。
- 生效属性 `effectiveStatus`：沿树实时派生；UI / 透视 / `computeStatus` / 执行状态只看它。

**物理不变量**：禁止「节点物理已完成/已删除/已搁置 ∧ 存在有效活跃的直接子」。

避免出现「子的有效状态跟父的终态不一致」。

判定分两层

1. **写路径（完成跟随，物理保真）**：
`complete(P)` 只改 P 自身物理状态为已完成（盖 `completedAt`）；
子的有效状态由 effectiveStatus 跟随完成（不改子物理状态）。
无需否决——完成时直接子的有效状态自动跟随完成（非活跃），物理不变量自动满足。
子孙有效变活跃（重开/新建/恢复）则把路径上**物理终态**的祖先拉回活跃。

2. **读路径（effectiveStatus）**：
  子的有效状态逐层跟随父
  a. 自身或任一祖先进回收站则有效为已删除（删除最优先）；
  b. 从根到本任务路径上第一个搁置或完成决定有效状态
  c. 路径全活跃则有效状态为自身物理状态

串行 / 并行只影响计算状态里的阻塞，不改变本公式。

有效态 删除 > 搁置 > 完成

```mermaid
flowchart TD
  S[有效状态计算] --> Q1{自身或任一祖先 DELETED?}
  Q1 -->|是| D["effective = deleted<br/>删除最优先<br/>自身可移出, 祖先挡住则否"]
  Q1 -->|否| Q2{根→本任务路径首个 HOLD/COMPLETED?}
  Q2 -->|HOLD| H["effective = hold<br/>最靠根的搁置决定<br/>操作该祖先可扭转"]
  Q2 -->|COMPLETED| C["effective = completed<br/>最靠根的完成决定<br/>操作该祖先可扭转"]
  Q2 -->|无| A["effective = active<br/>路径全活跃<br/>= 自身活跃"]
```

#### 场景

| 状态 | 父物理 | 父生效 | 子物理 | 子生效 | 解读 |
| --- | --- | --- | --- | --- | --- |
| 1 双活跃 | 活跃 | 活跃 | 活跃 | 活跃 | 无约束 |
| 2 完成父 | 已完成 | 已完成 | 活跃 | 已完成 | 终态继承 |
| 3 重开子拉回父 | 已完成 → 活跃 | 活跃 | 已完成 → 活跃 | 活跃 | 子有效变活跃，路径上已完成的祖先物理拉回活跃 |
| 4 子先完成 | 活跃 | 活跃 | 已完成 | 已完成 | 不自动完成父，等用户显式完成 |
| 5 整树已完成 | 已完成 | 已完成 | 已完成 | 已完成 | 父完成，子的有效状态跟随完成 |
| 6 搁置父 | 已搁置 | 已搁置 | 活跃 / 已完成 | 已搁置 | 父搁置，子的有效状态跟随搁置；自身状态保留 |
| 7 搁置父后继续 | 活跃 | 活跃 | 已完成 | 已完成 | 父继续后子按自身状态生效；子恢复已完成，父按自身物理活跃 |
| 8 子全搁置 | 活跃 | 活跃 | 已搁置（全部） | 已搁置 | 无活跃子，允许之后显式完成父 |
| 9 删除父 | 回收站 | 回收站 | 活跃 | 回收站 | 父删除，子的有效状态跟随删除；自身状态保留 |
| 10 子独自在回收站 | 活跃 | 活跃 | 回收站 | 回收站 | 删除是节点级；无活跃子，父保持物理活跃 |

**三层继承**：`P → C1(物理已搁置) → C2(物理活跃)`。

- complete(P) 前：C2 的有效状态跟随 C1 搁置（C1 是路径首个搁置）→ C2 有效已搁置，**物理活跃保留**（待 C1 继续时还原）。
- `complete(P)` 改 P 自身物理完成（无需否决）。complete 后 C2 的有效状态跟随 P 完成（P 比 C1 更靠根，完成覆盖搁置）——C2 有效从搁置变完成。
- 解读：放弃「办健身卡 C1」后，其下「买运动鞋 C2」即便物理活跃也已失去上下文意义。但若上层「年度健康计划 P」结案完成，C2 的有效状态跟随 P 完成（P 更靠根，覆盖 C1 搁置）。`complete(P)` 只改 P 自身物理，子的有效状态由 effectiveStatus 单点逐层派生——既符合现实上下文隔离，又保证多端同步/渲染性能。

**物理与有效分离**

- 场景：父搁置，子物理已完成。生效子显示搁置（派生样式，半透明 / 斜体，表示非本节点物理输入）；`child.status` 仍是已完成。
- 动态恢复：父继续后，子的物理已完成自动重新生效，无需重填、不会丢 `completedAt`。
- 完成也走「只改自身物理」的路：`complete(P)` 只改 P 自身物理，子的有效状态由 effectiveStatus 跟随，不改子物理状态。

**规则要点**

- 完成：
  用户对本节点物理状态显式完成；
  只改自身物理状态，子的有效状态继承完成；
  子孙有效变活跃则把路径上已完成祖先拉回活跃（被搁置/删除的祖先挡住的物理活跃子不触发）；
  子完成不自动完成父；
  不改写子孙物理状态。

- 搁置：
  父搁置时子的有效状态跟随搁置；
  子的自身状态保留待父继续后生效；
  深层活跃不向上泄漏；
  不改写子孙物理状态。

- 回收站：删除最优先；与搁置同构、状态不同，互不混名（搁置 ≠ 删除）。
- 重开/继续/移出回收站：只写本节点物理状态；生效值整树重算。重开子可能额外翻回终态的祖先。

操作时间戳只跟**显式物理操作**走（互不共用）；`effectiveStatus` 派生不盖戳、不写 `status`：

| 操作 | 物理 status | 盖戳字段 | 反向清戳 |
|------|--------|----------|----------|
| 完成 | completed | `completedAt` | 重开 |
| 搁置 | hold（应对齐 `dropped`） | `heldAt`（列 `held_at`） | 继续 |
| 进回收站 | deleted | `droppedAt`（列 `dropped_at`，名与 OF Dropped 撞名，下场改 `trashedAt`） | 移出回收站 |

#### 协调器（reconcile）—— 防御性兜底

拉回是用户意图驱动的显式状态写（把活跃子移到已完成父下 = 父重新有事做 = 父该变活跃），与 `reopen` 同语义，故**前移到命令层**——`createTask` / `moveTask` / `reopen` / `restore` / `restore_from_trash` / 克隆都自带拉回，共用 `planUpwardActivation`（见「完成」节）。正常路径下不变量由命令通道的拉回 + effectiveStatus 自动保证。

**patch 已剥离 `status` / `parentId`**：`TaskUpsertPatchSchema` 不含此二字段（只留 title / notes / order / dates / mountDirId 等无约束字段）。状态变更与移动只走命令，patch 无法造出「物理已完成 ∧ 有效活跃直接子」违法态。此剥离**不向后兼容**——老 outbox 里含 `status` / `parentId` 的 upsert 由客户端手动清理 localStorage 解决，服务端不做转译。

故 **reconcile 退为防御性兜底**，非主路径：

- 触发场景：历史脏数据迁移、命令实现 bug、或边界情况留下违法态。
- 规则：扫「物理已完成 ∧ 有效活跃直接子」→ 拉回物理 completed 祖先（翻 active，清 `completedAt`）；逐层继承下该违法态恒不触发，reconcile 仅作兜底。
- 确定性、幂等纯函数；同一 `rows` 结果唯一，多端一致。
- `validateInvariants` 静态检测仍保留，作为最后告警。

`effectiveStatus` 派生是 reconcile 与 `computedStatus` 的共同前置依赖，须先实现。拉回发生时，UI 层可额外提示「P 因新建子任务被重开」。

### 时间联动



#### 解锁时间应早于截止时间

双侧都有值时，写路径保证 `defer ≤ due`。本仓库**不**保处理间隔联动（对齐 OF4 直接改日期不自动顺延/回拉）；冲突时 **CLAMP** 钳到相等（后写优先）。拉长窗口（推迟 Due / 提前 Defer）不触碰另一侧。


| 场景  | 操作                            | 是否联动    | 表现                                                                                   | 目的 / 原因                      |
| --- | ----------------------------- | ------- | ------------------------------------------------------------------------------------ | ---------------------------- |
| A   | 推迟 Defer（往后调晚）致 `defer > due` | 否（不保间隔） | Due **不**顺延；CLAMP 把 Due 钳到 Defer（间隔归零）。例：Defer 5/1、Due 5/5 → Defer 改 5/10 → Due=5/10 | 禁止开始晚于截止；比 OF4 更严（OF 可暂存悖论态） |
| B   | 提前 Due（往前调早）致 `defer > due`   | 否（不保间隔） | Defer **不**拉到 Due 之前；CLAMP 把 Defer 钳到 Due                                            | 同上                           |
| C   | 推迟 Due，或提前 Defer（窗口变宽）        | 否       | 另一个时间保持不变                                                                            | 无冲突，无需钳制                     |


> 窗口只能修改自身的客观时间值；父子继承的有效值由 `effectiveDue` / `effectiveDefer` 重新计算，不写回物理字段。



#### DueDate（截止 · 天花板）

父是硬性截止上限：子不能比父更晚交差。

$$\text{生效截止时间} = \min(\text{自身截止时间}, \text{父级生效截止时间})$$

```mermaid
flowchart TD
  A[检查 child.dueDate] -->|有值| B[比较 child 与 parent.effective]
  A -->|无值 / NULL| C[继承 parent.effectiveDueDate]
  B -->|child 较早| D[取 child]
  B -->|parent 较早| E[截断为 parent]
```




| 状态      | 父物理值 `parent.dueDate` | 子物理值 `child.dueDate` | 子生效值 `child.effectiveDueDate` | 解读                                   |
| ------- | --------------------- | -------------------- | ----------------------------- | ------------------------------------ |
| 1 双不设置  | `NULL`                | `NULL`               | `NULL`                        | 无约束                                  |
| 2 仅父设置  | 周五 17:00              | `NULL`               | 周五 17:00                      | **完全继承**：子无独立时间，直接用父的生效截止            |
| 3 仅子设置  | `NULL`                | 周三 12:00             | 周三 12:00                      | **绝对覆盖**：父无上限，完全由子自身决定               |
| 4 父比子紧急 | 周三 12:00              | 周五 17:00             | 周三 12:00                      | **强制截断**：子不能晚于父，生效被父「天花板」截断；物理值仍保留周五 |
| 5 子比父紧急 | 周五 17:00              | 周三 12:00             | 周三 12:00                      | **提前预警**：子作为更早里程碑保留周三，父仍是周五          |


**天花板截断（状态 4）**

- 场景：项目（父）周三交付，子任务误设/顺手设了周五。
- 物理与有效分离：`child.dueDate` 仍存周五；UI / Forecast / 可用性看 `effectiveDueDate = 周三`。
- 动态恢复：父延期到下周后，子的物理「周五」自动重新生效，无需重填。

**里程碑提前（状态 5）**

- 场景：父周五交付，「提交初稿」子任务必须周三完成。
- 子在周三触发到期/预警；完成后父仍按周五节奏，不被打乱。
- **继承样式**：子未手填或被截断时，日期常以半透明/派生样式显示，表示非本节点物理输入。
- **Forecast**：按 `effectiveDueDate` 入列；状态 4 下父为今天、子物理为下周时，子仍会出现在今天，避免父逾期。
- **规则要点**：父是硬性截止上限；子可独立设更早节点；不改写子的物理 `dueDate`。



#### DeferDate（解锁 · 地板）

父是最早可执行下限：子不能比父更早「解锁可用」。与 Due 对称，聚合方向相反。

$$\text{生效解锁时间} = \max(\text{自身解锁时间}, \text{父级生效解锁时间})$$

```mermaid
flowchart TD
  A[检查 child.deferDate] -->|有值| B[比较 child 与 parent.effective]
  A -->|无值 / NULL| C[继承 parent.effectiveDeferDate]
  B -->|child 较晚| D[取 child]
  B -->|parent 较晚| E[抬升为 parent]
```




| 状态     | 父物理值 `parent.deferDate` | 子物理值 `child.deferDate` | 子生效值 `child.effectiveDeferDate` | 解读                                    |
| ------ | ----------------------- | ---------------------- | ------------------------------- | ------------------------------------- |
| 1 双不设置 | `NULL`                  | `NULL`                 | `NULL`                          | 无地板，立即可进入可执行判定                        |
| 2 仅父设置 | 周五 09:00                | `NULL`                 | 周五 09:00                        | **完全继承**：子无独立解锁日，跟随父的生效解锁             |
| 3 仅子设置 | `NULL`                  | 周三 09:00               | 周三 09:00                        | **绝对覆盖**：父无地板，完全由子自身决定                |
| 4 父比子晚 | 周五 09:00                | 周三 09:00               | 周五 09:00                        | **强制抬升**：子不能早于父解锁，生效被父「地板」抬高；物理值仍保留周三 |
| 5 子比父晚 | 周三 09:00                | 周五 09:00               | 周五 09:00                        | **独立延后**：子自己推迟到周五，父仍周三解锁              |


**地板抬升（状态 4）**

- 场景：容器（父）周五才开始做，子却设了周三解锁。
- 物理与有效分离：`child.deferDate` 仍存周三；可用性 / 排期看 `effectiveDeferDate = 周五`，周三之前子仍不可用。
- 动态恢复：父提前到周一时，子的物理「周三」自动重新生效。

**独立延后（状态 5）**

- 场景：父周三可开始，但「约供应商」子任务要等到周五。
- 子周五前保持不可用；父可按自己的周三节奏推进其它子项。
- **继承样式**：同 Due，派生解锁日用半透明/斜体等区分手填。
- **可用性**：`computeStatus` 看的是 `effectiveDeferDate`；状态 4 下父未解锁时，子即使物理 defer 已过也仍 blocked。
- **规则要点**：父是硬性解锁下限；子可独立设更晚解锁；不改写子的物理 `deferDate`。



#### PlanDate（计划 · coalesce 继承）

主观排期（本仓库字段为 `plannedMode` + `plannedDate`），只表达「我打算哪天做」。对齐 OF4 **Inherited Planned Date**（*Planned with container*）：子无直接赋值时继承最近祖先的计划；**不是** Due/Defer 的 min/max 约束。

$$\text{生效计划} = \begin{cases}\text{自身计划} & \text{若自身 } plannedMode \neq none  \text{最近祖先非 none 计划} & \text{否则}\end{cases}$$

```mermaid
flowchart TD
  A[检查 child.plannedMode] -->|on / rolling| B[用自身 planned]
  A -->|none| C[沿祖先找最近非 none]
  C -->|祖先 on| D[effectivePlannedDate = 祖先 plannedDate]
  C -->|祖先 rolling| E[mode=rolling；无固定日期]
  C -->|全链 none| F[无计划]
```




| 对比项  | Due / Defer                                  | Plan                                                          |
| ---- | -------------------------------------------- | ------------------------------------------------------------- |
| 物理字段 | `dueDate` / `deferDate`                      | `plannedMode` + `plannedDate`（`on` 才有日期；`rolling` 每日滚到今日）     |
| 生效字段 | `effectiveDue` / `effectiveDefer`（min / max） | `effectivePlannedMode` / `effectivePlannedDate`（**coalesce**） |
| 父子联动 | 天花板 / 地板硬约束                                  | 自身优先，否则继承容器；子可早于/晚于父，**不截断**                                  |
| 对状态  | 影响可用性 / 逾期着色                                 | **不影响** computed 着色与 blocked                                  |
| 典型用途 | 客观死线与解锁                                      | Forecast「计划」泳道、个人精力排期                                         |


- **表现**：子 `plannedMode=none` 时，Forecast / UI 按 `effectivePlanned`* 显示（可灰字标 *with container*）；子手填 `on|rolling` 后覆盖父。
- **物理与有效分离**：不改写子的物理 `plannedMode` / `plannedDate`；父改计划后，none 子自动跟新。
- **与 defer/due 正交**：规范化只约束 `defer ≤ due`，`plannedDate` 不参与；计划日可落在 defer/due 窗外。
- **规则要点**：计划是主观意图，不是约束；需要硬限制时用 Due/Defer。



## 透视



### 可用性轴（`availabilityFilter`）

对齐 OmniFocus **Available / Remaining / Everything** 单轴；**唯一**保留的顶层可用性持久化字段（不进 DSL）。


| 档           | 谓词（`matchesAvailability`）                      | 人话                                      |
| ----------- | ---------------------------------------------- | --------------------------------------- |
| `available` | `explicit === active` ∧ `actionable(computed)` | 可执行                                     |
| `remaining` | `explicit === active`                          | 未完成（含 defer/串行/祖先 blocked 的 active）     |
| `all`       | `effectiveStatus !== deleted`                  | 除 deleted 外全部（active / completed / hold） |


- **View Options（overlay）** 只覆盖 `availabilityFilter`；按 selection → scope 共用（projects / tags / flagged / inbox / forecast / **completed** 各自一份；project:*→projects、tag:*→tags）。
- **自定义透视** 与内置透视共用 `applyBaseFilter`；`all` 同样不含 deleted。**deleted 仅回收站透视可见**（回收站跳过 base filter，靠 DSL `status is deleted`）。
- **内置 completed**：DSL 收 `status is completed`；与 availability 正交。默认 `remaining` → 空集是正确组合；要看见完成项需切到 `all`。

**已删除的冗余列**（不做兼容、不做数据回填）：


| 字段                              | 原因                                | 替代                                                |
| ------------------------------- | --------------------------------- | ------------------------------------------------- |
| `showCompleted` / `showDropped` | All 的影子，与 `availabilityFilter` 双写 | `all` 谓词                                          |
| `flaggedOnly`                   | filter DSL 捷径                     | `filter: { field: flagged, op: is, value: true }` |


**保留**：`gtd_perspectives.deleted` — 透视 **EntityRow 的 sync 软删**，与 task 的 `EXPLICIT_STATUS.DELETED` 无关。

```mermaid
flowchart LR
  explicit[EXPLICIT_STATUS]
  computed[COMPUTED_STATUS]
  avail[availabilityFilter]
  dsl[filter DSL]
  pred[matchesAvailability]
  explicit --> pred
  computed --> pred
  avail --> pred
  pred --> base[base set]
  dsl --> list[visible tasks]
  base --> list
```





### 层级透视



#### 过滤DSL

嵌套 JSON 树，用 `op` 判别逻辑节点与叶子（取值不相交，便于 Zod discriminatedUnion）：

```ts
type FilterNode =
  | { op: 'and' | 'or', children: FilterNode[] }
  | { op: 'not', child: FilterNode }
  | { field: FilterField, op: LeafOp, value?: unknown }
```

可表达混合逻辑，例如 `(旗标 ∧ due 在区间) ∨ (项目 ∈ S ∧ ¬标签 ∈ T)`。  
顶层 **仅** `availabilityFilter` 由 `applyBaseFilter` 处理；旗标、status 等一律走 DSL，**不再**有 `showCompleted` / `showDropped` / `flaggedOnly` 并列轴。

**结构上限**（`FILTER_LIMITS`）：深度 ≤ 5、节点数 ≤ 32。

**field × op 矩阵**（`FILTER_FIELD_OPS`，校验 / UI / Prompt 共用）：


| 字段                     | 允许叶子 op                                       | value 形态                      |
| ---------------------- | --------------------------------------------- | ----------------------------- |
| status                 | is / is_not                                   | active / completed / hold（**不含 deleted**） |
| flagged                | is / is_not                                   | boolean                       |
| project / folder / tag | some / empty                                  | some → 实体 id 列表；empty 无 value |
| deferDate / dueDate    | before / after / within / exist               | 日期或区间；exist 无 value           |
| estimate               | is / is_not / before / after / within / exist | number 或数值区间                  |




#### 渲染管线

```mermaid
flowchart TD
  T[liveTasks + buildTaskTree] --> B[applyBaseFilter]
  B --> M[matchFilter DSL]
  M --> I[applyBuiltinFilter]
  I --> E[expandAncestors]
  E --> S[sortBy]
  S --> G[groupBy]
  G --> O[RenderGroup / RenderItem]
```




| 步   | 函数                   | 行为                                                                                 |
| --- | -------------------- | ---------------------------------------------------------------------------------- |
| 1   | `applyBaseFilter`    | **仅** `availabilityFilter` 谓词（见上表）；`flaggedOnly` / `show`* 已移除                     |
| 2   | `matchFilter`        | 用户/内置 filter 树；TAG 无自身标时继承最近祖先                                                     |
| 3   | `applyBuiltinFilter` | 按透视 id 追加规则（inbox 无项目；review 看 `needsReview`；forecast 两周 horizon；predicted 有 due…） |
| 4   | `expandAncestors`    | 命中子任务时补齐祖先，便于树形展示；**不**补子孙                                                         |
| 5   | `sortTasks`          | sortBy 多键                                                                          |
| 6   | `groupBy`            | project / tag / due_date 等；tag 可多归属                                                |


`computeStatus`（`availability.ts`）为派生值：终态、未来 defer、祖先/项目阻塞、sequential 前序、再按 due 分 overdue / due_soon / available。

### 规则透视

规则透视 = **一份** `Perspective` **配置**（filter + groupBy + sortBy）走通用 `renderPerspective` 管线；与 Forecast 的专用日块渲染分流。`availabilityFilter` **不落** perspective 行，由 Client View Options overlay（`view-options.ts` / `resolvePerspectiveAvailability`）按 scope 覆盖。

#### 内置（代码常量，不落库）

`builtinPerspectives()`（`packages/gtd/src/view/perspective.ts`）当前 9 个：


| id          | filter / 行为摘要                    | groupBy        | sortBy                |
| ----------- | -------------------------------- | -------------- | --------------------- |
| `forecast`  | 无 DSL；step1 后早退 `renderForecast` | `[]`（禁止冒充通用分组） | `[]`                  |
| `inbox`     | `project` empty                  | —              | order asc             |
| `projects`  | `not (project empty)`            | project        | order asc             |
| `tags`      | `not (tag empty)`                | tag            | order asc             |
| `flagged`   | `flagged is true`                | —              | due asc, flagged desc |
| `completed` | `status is completed`            | due_date       | addedAt desc          |
| `hold`      | `status is hold`                 | —              | addedAt desc          |
| `trash`     | `status is deleted`（跳过 applyBaseFilter） | — | addedAt desc |
| `all`       | `null`                           | —              | order asc             |


侧栏点选 **项目 / 文件夹 / 标签** 时，`resolvePerspective` 在 base 上 `mergeFilter(entityFocusFilter)`，并去掉与 focus 同名的 `groupBy` 键（临时透视，不落库）。

#### 自定义透视

- 行：`entity: perspective`（sync）；data = name / icon / filter / groupBy / sortBy。
- UI：`GtdPerspectiveEditor` → `validatePerspectiveInput`（`mode: 'persist'`）→ upsert / delete mutation。
- **持久化 filter**：`and`/`or` 须二元树（`validateFilterNode`）；编辑器打开时可用 `toBinaryFilterTree` 把历史 n-ary 折成二元再编辑。
- 求值：`matchFilter`；`project`/`folder` 经注入的 `CatalogProjection`（`walkToProjectRoot(mountDirId)` 等）；`tag` 经 `rowStore.tagIdsOf`（live `task_tag`）。

```mermaid
flowchart LR
  Sel[侧栏 selection] --> R[resolvePerspective]
  R -->|内置 id| B[builtinPerspectives]
  R -->|自定义 id| P[perspective 行]
  R -->|focus| M[mergeFilter]
  B --> RP[renderPerspective]
  P --> RP
  M --> RP
  VO[View Options overlay] --> AF[availabilityFilter]
  AF --> RP
```





### 预测透视

Forecast **不走**通用 groupBy/sortBy。`renderPerspective` 在 `applyBaseFilter` 后若 `id === forecast`，调用 `renderForecast`（`packages/gtd/src/derived/forecast/`）。

#### 预测规则

栏位**正交**（互不整单封杀），再按 tier 去重归一块：


| 优先级（高→低） | 栏        | 命中条件（摘要）                                                                         |
| -------- | -------- | -------------------------------------------------------------------------------- |
| 1        | overdue  | `effectiveDue` 日历日 < timeslice.start，且 `includeOverdue`+`includePast` → 块 `past` |
| 2        | due      | 截止日落在 timeslice 内且 `includeDue` → 该日块                                            |
| 3        | deferred | `effectiveDefer` 日历日落在窗内且 `includeDeferred`（**不用**墙钟已解锁；过期 defer **不进** Past）    |
| 4        | planned  | `includePlanned`：选日看 `effectivePlanned*`（可进 Past）；滚动须墙钟已解锁 + 今日在窗内 → 今日块         |
| 5        | flagged  | 已旗标 + `includeFlagged` + 墙钟已解锁 + 今日在窗内 → 今日块                                     |


实现：`laneOverdueDue` / `laneDeferred` / `lanePlanned` / `laneFlagged` → `pickByTier` → `assignForecastBlock`。Due/Defer/Plan 一律看 **effective**（传入 `TaskTree`）；与 `COMPUTED_STATUS.OVERDUE`（墙钟 due < now）**禁止混用**——栏位 overdue 是日历相对 timeslice。

默认信号：`DEFAULT_FORECAST_SIGNALS` 全开；`defaultForecastOptions(now, timeZone)` 定窗。

#### 时间切片

- **TimeSlice**：`options.range`（`start` / 可选 `end`），按用户时区日历日切块。
- **块键**：`past`（吸顶）、命名「现在」= 今日、或 `YYYY-MM-DD`。
- 有限窗按日预建桶（上限约 366 天）；开窗仅预建命名日偏移。空桶：只保留「过去」「现在」吸顶，更远日无任务不占行。
- 块内：全量 `liveTasks` 建树算 depth / `computeStatus`；列表任务仅作归桶输入（通常已 `availabilityFilter=remaining`）。块内序 `flattenInTreeOrder` 保层级。

```mermaid
flowchart TD
  B[applyBaseFilter] --> F{id=forecast?}
  F -->|是| L[各栏正交贡献]
  L --> T[pickByTier]
  T --> K[日块 / past / now]
  K --> O[RenderGroup[]]
  F -->|否| G[通用 matchFilter → sort → group]
```





## 重复

重复规则**内联**在 task 行：`data.repeatRuleId` + `data.repeatRule`（PG `gtd_tasks.repeat_rule` jsonb）。配置：`GtdRepeatEditor` → `setTaskRepeat`（upsert）；`anchor=due` 须已有 due，`anchor=defer` 须已有 defer。


| 字段                       | 含义                                |
| ------------------------ | --------------------------------- |
| cycle                    | daily / weekly / monthly / yearly |
| interval                 | ≥ 1                               |
| anchor                   | completion / due / defer          |
| daysOfWeek               | weekly 可选；其它周期 `[]`               |
| endDate / maxOccurrences | 结束条件                              |
| completedOccurrences     | 已完成次数（克隆时 ++）                     |




### 按周期重复

纯日期推算：`computeNextDates`（`packages/gtd/src/command/repeat.ts`），UTC `addCycle`，避免时区漂移。

```
base =
  completion → now
  due        → 旧 dueDate（缺则 now）
  defer      → 旧 deferDate（缺则 now）

nextBase = addCycle(base, cycle, interval, daysOfWeek)
gap = 旧 due − 旧 defer（两侧都有时）

anchor=defer → 新 defer = nextBase；新 due = nextBase+gap（或保留旧 due）
anchor=due|completion → 新 due = nextBase；新 defer = nextBase−gap（或保留旧 defer）
```

weekly 且指定 `daysOfWeek` 时，`alignToNextDayOfWeek` 对齐到允许的星期（含当天）。

终止：`shouldStop`（`time/date-math.ts`）——`completedOccurrences >= maxOccurrences` 或 `now > endDate` → 完成时**只**标 completed，不克隆。

### 按状态重复

权威路径是 command `complete`（非独立「生成下一期」mutation）：`completeTask`（`command/state-machine.ts`）在 Client / Server 同语义。

1. 仅 `active` 可 complete；已 completed → noop；其它终态 → reject。
2. `willClone = repeatRuleId && repeatRule && !shouldStop`。
3. 若 willClone：要求 `clientGenerated.nextTaskId`；异源占用 → reject；同源软删 → 复活覆盖；同源未删 → 幂等（不建第二实例）。
4. 旧任务：`status=completed`，`completedAt=clientTs`；克隆时 `completedOccurrences++`。
5. 新任务：新 defer/due，`repeatedFromTaskId=旧 id`；复制旧实例 live `task_tag`（`cloneNextInstance`）。

Client 完成前预读 rule 预判 willClone，预生成 `nextTaskId` 再入 outbox，保证双端离线完成时下一实例 id 一致。完成只写本节点物理状态；子孙不改写，`effectiveStatus` 整树重算（见「状态联动」）。

```mermaid
flowchart TD
  A[complete command] --> B{task active?}
  B -->|否| R[noop 或 rejected]
  B -->|是| C{willClone?}
  C -->|否| D[旧任务 completed]
  C -->|是| E{有 nextTaskId?}
  E -->|否| R
  E -->|是| F[旧 completed + occurrences++]
  F --> G[克隆新 task + 复制 task_tag]
  G --> H[拉回已完成祖先 planUpwardActivation]
```

克隆的新实例是 `active`，挂在与原任务相同的 `parentId` 下。若该祖先物理已完成，新实例即「活跃子挂已完成父」→ 调 `planUpwardActivation` 拉回祖先（与 `createTask` 同路径）。这是缺口二的修复：重复任务克隆不再在已完成父下遗留违法态。





## 持久化



### 表设计

定义：`apps/server/src/db/schema/gtd.ts`（业务行）+ `project.ts`（`dirs`）+ `tags.ts`（公共标签目录）。**目录不进 GTD sync**；sync 实体仅 `task | task_tag | perspective | attachment`。

```mermaid
erDiagram
  dirs ||--o{ dirs : parent_id
  dirs ||--o{ gtd_tasks : mount_dir_id
  gtd_tasks ||--o{ gtd_tasks : parent_id
  gtd_tasks ||--o{ gtd_task_tags : task_id
  tags ||--o{ gtd_task_tags : tag_id
  gtd_tasks ||--o{ gtd_attachments : task_id
  gtd_tasks ||--o| repeat_rule : "jsonb 内联"
```




| 表                    | 权威方式               | 要点                                                                                                                             |
| -------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `dirs`               | REST / `DirStore`  | kind=project|dir；`project_id` 为树内缓存；task 不挂 `project_id` 列                                                                     |
| `tags`               | REST / `TagsStore` | 扁平目录；无 sync_id                                                                                                                 |
| `gtd_tasks`          | sync               | `mount_dir_id` 权威挂载；Inbox CHECK：`(mount IS NULL ∧ parent IS NULL) ∨ mount IS NOT NULL`；`repeat_rule` jsonb；`sort_order` float8 |
| `gtd_task_tags`      | sync               | PK `(task_id, tag_id)`；冗余 `user_id`；独立 sync_id/deleted                                                                         |
| `gtd_perspectives`   | sync               | filter jsonb；group_by text[]；sort_by jsonb                                                                                     |
| `gtd_attachments`    | sync               | task_id, kind, url, filename                                                                                                   |
| `gtd_sync_clocks`    | 服务端                | 每用户单调 clock；push 时 `FOR UPDATE` 发号                                                                                             |
| `gtd_sync_mutations` | 服务端                | mutation/command.id 幂等；status=applied|rejected                                                                                 |


约定摘录：

- 日期列 `timestamptz`（defer/due/planned）。
- 自引用 FK `DEFERRABLE INITIALLY DEFERRED`（task.parent、dirs）。
- `sort_order` fractional indexing；**不加**同级唯一约束。
- **删除两意（用户）**：`status=deleted` ≡ 回收站（trashed，可 `restore_from_trash`）；**purge** = 在线永久删 → `envelope.deleted=true` 不可复活 tombstone。
- **协议层**：`envelope.deleted` 仅 sync 收敛；用户不讲「第三种删」。回收站 live 行 `envelope.deleted=false`。

Client IndexedDB（`apps/client/src/gtd/row-store.ts`）：`rows` / `outbox` / `meta`（含 `lastSyncId`），行形与 wire/PG 同构 `EntityRow`。

### 同步机制

契约：`packages/gtd/src/data/sync-schema.ts` + `packages/gtd/src/sync/apply.ts`。Client：`SyncEngine`（`apps/client/src/gtd/sync-engine.ts`）≈0.4s debounce；**outbox 非空只 push、空才 pull**。

```mermaid
flowchart LR
  UI[Client UI] --> Store[GtdStore]
  Store --> IDB[(IndexedDB)]
  Store --> Eng[SyncEngine]
  Eng -->|POST /gtd/sync/push| API[Server]
  Eng -->|POST /gtd/sync/pull| API
  API --> PG[(Postgres)]
  Tags[TagsStore] -->|REST /tags| API
  Dirs[DirStore] -->|REST dirs| API
  Trash[purgeTrash] -->|POST /gtd/trash/purge| API
```

**通道划分原则**：一切触发状态联动的操作（`status` 变更、`parentId` 变更带动的拉回）走命令，命令自带拉回、按 syncId 顺序应用；无约束字段（title / notes / order / dates / mountDirId 等）走 upsert patch（LWW 合并）。`status` 与 `parentId` **不在 patch 范围**——只走命令。

| 通道 | 形态 | 用途 |
|------|------|------|
| **command** | complete / drop / reopen / restore / delete / restore_from_trash / **createTask** / **moveTask** | 状态语义操作；自带拉回；按 syncId 顺序应用。delete=进回收站 |
| **mutation** | upsert / delete + patch | 无约束字段（**不含 status、parentId**）；task_tag 增删 |
| **REST purge** | `POST /gtd/trash/purge` | 永久删除；**旁路 outbox**；仅 online |

- `createTask`（新建）：带必需字段（title / parentId / order / mountDirId）建行 + 拉回已完成祖先；其余字段后续 upsert 补。
- `moveTask`（移动）：改 parentId + 拉回已完成祖先（与 createTask 共用 `planUpwardActivation`）。
- patch schema 已剥离 status / parentId，**不向后兼容**，老 outbox 含此二字段的 upsert 由客户端手动清理 localStorage 解决。

`applyPush`：**先 commands，后 mutations**；每条独立捕获，违规进 `rejected`。对已 purge（`envelope.deleted` + `status=deleted`）的 upsert/command → `REMOTE_PURGED:<name>`（软 reject：toast + 本地内容 fork 新 id 进回收站 + 清旧 outbox；**不** LWW 写活旧 id）。

目录（tags/dirs）在线权威；绑定与任务位置仍走 sync。软拒（tag not found / REMOTE_PURGED）不锁死整个 sync。

omnifoucus4是如何设计的
sqlite原表 effective

lww 异步sync与实时计算

## AI



### MCP

包内已备 Agent 契约，**尚未**挂到独立 MCP server 工具面（以代码检索为准）：

- Prompt：`PERSPECTIVE_PROMPT_TEMPLATE` / `renderPerspectivePrompt`（`packages/gtd/src/view/perspective-prompt.ts`）——约定工具名 `gtd_list_context` / `gtd_query_tasks` / `gtd_upsert_perspective`。
- 校验：`validatePerspectiveInput`（`mode: 'query' | 'persist'`）与 UI 共用；query 允许相对日期 token，persist 仅绝对 ISO；`and`/`or` 二元。
- 错误码：`FILTER_ERROR_CODE`（含 `BUILTIN_ID_RESERVED` 等），便于模型按 code 重试。



### 衍生功能

- 自然语义识别

智能语义识别：在 Todoist 中输入“下周五下午3点和张三开会 #工作 p1”，系统会自动识别日期、时间、标签和优先级，秒级完成录入。

现行实现侧：透视 DSL + Prompt 模板可承接「自然语言 → 结构化 Perspective」；快速录入自然语言解析（Todoist 式）**尚未**作为独立 parser 落地。



