# 桌面端交易列表批量编辑技术需求

## 背景
- 现有桌面端交易列表只能针对单条记录执行删除、加标签等操作，效率低，且无法满足用户一次性清理或整理多条记账的需求。
- 目标是引入“批量模式”与复选框交互，支持在桌面 Web 端批量删除记账条目以及批量为选中条目添加标签，同时确保与既有筛选、分页、权限控制逻辑兼容。

## 范围与约束
- **范围**：`src/views/desktop/transactions/ListPage.vue` 所在的桌面端列表视图；Pinia 交易 store；后端交易 API 与 services；前后端 i18n 文案。
- **不在范围内**：移动端界面、批量移除标签/移动账户等附加能力、跨页面全选（仅对当前页/已加载数据生效）。
- **约束**：沿用现有交易时间编辑限制（`user.CanEditTransactionByTransactionTime`）、隐藏账户/父账户的删除限制、单条交易最多 10 个标签 (`pkg/models/transaction.go`)。

## 关键场景
1. **进入批量模式**：点击工具栏新增的“批量模式”按钮后，表格出现复选框列，顶部动作条显示“已选择 X 条”，可一键取消选择。
2. **批量删除**：勾选多条交易，点击“批量删除”按钮，弹出确认对话框，确认后并行调用后端批量删除接口，完成后列表即时移除对应条目并通过 SnackBar 提示成功/失败数量。
3. **批量添加标签**：勾选多条交易，点击“批量添加标签”，弹出新对话框提供标签多选（含快速新建标签能力），提交后调用批量标签接口，成功则在当前列表立即反映 tag chips；若部分交易失败，需要在提示中说明。
4. **筛选/分页切换**：当筛选条件、日期范围、分页等变化导致列表刷新时，应自动退出批量模式或清空选中状态，避免误操作。

## 前端实现
- **状态管理**：在 `ListPage.vue` 中新增 `isBulkMode`, `selectedTransactionIds`, `selectionBusy`, `bulkDialogState` 等 `ref`。通过 `computed` 形成 `selectedCount`, `allSelectedOnPage`, `isIndeterminate` 用于头部复选框显示。
- **选择列与全选**：
  - 表头新增一列复选框，`v-model` 绑定 `allSelectedOnPage`，`indeterminate` 根据 `isIndeterminate` 控制。
  - 每行交易新添复选框，点击行主体仍沿用原有“查看详情”行为（需确保点击复选框不触发行点击，可利用 `stopPropagation`）。
  - 批量模式关闭时隐藏复选框列，避免影响现有布局。
- **批量动作条**：
  - 在工具栏或表格上方增加一个 `v-alert`/`v-sheet` 样式的动作条，展示“已选择 X 条”与“取消选择”按钮。
  - 当 `selectedCount > 0` 时，显示“批量删除”“批量添加标签”主按钮，按钮根据 `selectionBusy` 控制 loading/disabled。
- **批量删除流程**：
  - 点击触发 `ConfirmDialog`，二次确认文案需支持 i18n（示例：`tt('format.transaction.bulkDeleteConfirm', { count: selectedCount })`）。
  - 确认后调用 `transactionsStore.bulkDeleteTransactions({ ids: selectedTransactionIds })`，操作期间设置 `selectionBusy = true`，成功后清空选择并弹出成功提示。
- **批量添加标签对话框**：
  - 可在同文件内实现简单 dialog，内部复用 `v-autocomplete multiple` + chips 的方案，与编辑弹窗一致，允许即时创建新标签（调用现有 tag store 创建逻辑）。
  - `确定` 时传回 `tagIds`，外层调用 store 的 `bulkAddTagsToTransactions({ ids, tagIds })`。
- **Store 扩展** (`src/stores/transaction.ts`)：
  - 新增 `bulkDeleteTransactions`：请求后端批量删除接口，成功后遍历当前 `transactions` 列表并移除匹配项，同时更新 `transactionListStateInvalid` 等依赖。
  - 新增 `bulkAddTagsToTransactions`：请求后端接口后，依据返回的成功条目更新本地每条交易的 `tagIds`（需要去重并限制 10 个）。
- **i18n 文案**：更新多语言资源（`src/locales/**`) ，新增键包括“批量模式”、“已选择 {count} 条”、“批量删除”、“批量添加标签”、“请选择至少一条交易”等。

## 后端接口与数据模型
- **批量删除**：
  - 路由：`POST v1/transactions/delete_batch.json`（`cmd/webserver.go` 注册）。
  - 请求体：`TransactionDeleteBatchRequest`（新增模型，含 `Ids []int64`，限制数量如 ≤200）。
  - 响应：`TransactionBatchResult`，字段 `success`, `deleted`, `skipped`, `errors`（可选，用于前端展示部分失败原因）。
  - 处理逻辑：`TransactionsApi.TransactionDeleteBatchHandler` 循环校验每个交易（复用单条删除的权限/时间/账户限制），调用 service 新方法。推荐在 service 层一次查询所需交易并在事务中批量处理，以确保账户余额更新一致；若任意删除失败，可选择“逐条 best-effort + 返回失败列表”策略。
- **批量添加标签**：
  - 路由：`POST v1/transactions/tags/add_batch.json`。
  - 请求体：`TransactionTagAddBatchRequest`，包含 `Ids []int64`, `TagIds []int64`, `NewTags []string (optional)`。
  - 响应：同样使用 `TransactionBatchResult`，`updated` 字段记录成功数量，必要时返回 `createdTagIds`。
  - 逻辑：在 API 层校验标签归属、隐藏状态、数量限制。Service 层新建 `AddTagsToTransactions`，对每条交易读取现有 tagIds，合并去重，不得超过 10 个；需同时更新交易关联表与缓存。

## 权限与一致性
- 删除/修改仍需校验：交易不属于 transfer-in、可编辑时间窗口内、账户未隐藏/父账户不可删除。
- 批量标签添加需确保标签属于当前用户，且对隐藏标签应遵循现有策略（若不允许对隐藏标签操作则直接报错）。
- 操作完成后应通知相关 store/模块刷新：`transactionReconciliationStatementStateInvalid`、`accountsStore.accountListStateInvalid`、`overviewStore.transactionOverviewStateInvalid`、`statisticsStore.transactionStatisticsStateInvalid` 与单条删除保持一致。

## 错误处理与提示
- 若请求体为空或超过上限，返回 `400` 并提示“超出批量数量限制”。
- 对单条失败的情况，后端应在 `errors` 列表中附上 `transactionId` 与 `message`；前端在 SnackBar 中展示“成功 X 条 / 失败 Y 条”，并提供“查看详情”按钮（可选）以列出失败原因。
- 网络/接口错误需回退 UI 状态（`selectionBusy=false`）并保留选择，方便用户再次重试。

## 测试要求
- **前端**：
  - 新增单元测试覆盖状态切换、行/全选逻辑、批量动作可见性。
  - 若有 E2E（Cypress/Playwright），补充流程：进入批量模式、选择多条、删除成功、标签添加成功/失败提示。
- **后端**：
  - 为新 API handler 及 Service 方法编写表驱动测试，覆盖：全部成功、部分失败（超时、权限、隐藏账户）、无效输入。
  - 若 service 采用事务，验证失败时所有变更回滚。
- **手动验证**：
  1. 选择同一天/不同天的交易批量删除，看列表与统计是否同步。
  2. 批量添加标签后刷新页面，确认标签仍存在。
  3. 触发部分失败（例如包含过期不可编辑的交易），检查提示信息准确。

## 后续扩展留档
- 若未来需要“批量移除标签”“批量移动账户”“跨页全选”，可在当前状态管理上继续扩展，只需再增加接口与操作按钮。
- 可考虑在批量动作条加入“选中当前筛选全部”提示，但需后端支持基于过滤条件的批量操作，暂不实施。
