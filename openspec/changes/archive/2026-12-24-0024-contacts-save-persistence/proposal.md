# Proposal

## Why

同伴评审（`docs/review/three-peer-reviews-comparison.md` §5.2 第二条高优先项，R2 #5、R3 #5）指出：详情页「存入通讯录」成功后按钮显示「已存入」，但该状态只是页面运行时变量，重进详情页即复位为可点击的「存入通讯录」。用户无法判断该名片是否已写入系统通讯录，可能重复保存或误以为未保存。项目文档已自认此偏差（`docs/verification-debt.md` K2、`docs/verify/0022-save-to-contacts.md` D4）。

根因：`0022-save-to-contacts` 把 `didSaveToContacts` 实现为 `DetailViewModel` 的内存状态（[DetailViewModel.swift](file:///Users/admin/Desktop/cp/BizScan/BizScan/ViewModels/DetailViewModel.swift#L73-L74)），名片记录中没有对应字段；`openspec/specs/card-detail/spec.md` 的 `T31 存入通讯录成功` 也只约束本页内的按钮状态，未定义跨重入的持久化。

## What Changes

- `BusinessCard` 与 `BusinessCardEntity` 新增可空字段 `contactsSavedAt: Date?`（默认 `nil`，旧数据读取取默认值），记录最近一次成功写入系统通讯录的时间
- 存入成功时把该时间戳落库；`DetailViewModel.didSaveToContacts` 改为由该字段派生，重进详情/重启后仍显示「已存入」
- 用户在详情页编辑并保存名片字段时复位该标记，按钮恢复可点，避免标记与当前名片数据不一致
- 更新规范：`card-detail` 的 `存入系统通讯录` 增加「跨重入保持」与「编辑后复位」两个场景；`card-model` 新增 `通讯录存入标记` 需求

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `card-detail`：`存入系统通讯录` 增加已存入状态的持久化与编辑后复位语义
- `card-model`：新增名片记录字段 `contactsSavedAt`

## Impact

- 代码：`Packages/BizScanCore/Sources/BizScanCore/BusinessCard.swift`、`BizScan/Models/BusinessCardEntity.swift`、`BizScan/ViewModels/DetailViewModel.swift`、`BizScan/App/BizScanApp.swift`（UI 测试种子数据）
- 测试：`Packages/BizScanCore/Tests/BizScanCoreTests/BusinessCardTests.swift`、`BizScanTests/DetailViewModelTests.swift`、`BizScanTests/PersistenceTests.swift`、`BizScanUITests/DetailUITests.swift`
- 文档：`docs/traceability.md`（T31）、`docs/acceptance-report.md`（T31 证据）、`docs/verification-debt.md`（K2 关闭）、`docs/verify/0024-contacts-save-persistence.md`、`docs/regression-log.md`、`README.md`
- 不在范围：真机写入系统通讯录（仍按 B 类由 `docs/verify/manual-device-checklist.md` 第 8b 节承接）；名片编辑后自动更新通讯录已有联系人（覆盖写入）；展示「已存入」的具体时间；`alreadyExists` / 权限拒绝状态不落库
