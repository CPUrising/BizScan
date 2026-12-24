# Tasks

## 1. 规范

- [x] 1.1 新建 `0024-contacts-save-persistence`：proposal / design / tasks
- [x] 1.2 `specs/card-detail/spec.md`：MODIFIED `存入系统通讯录`，新增 `T31 已存入状态持久化`、`T31 编辑后复位`
- [x] 1.3 `specs/card-model/spec.md`：ADDED `通讯录存入标记`（字段、默认值、复位时机、旧数据兼容）
- [x] 1.4 `openspec validate 0024-contacts-save-persistence --strict` 通过

## 2. 模型与持久化

- [x] 2.1 `BizScanCore.BusinessCard` 新增 `contactsSavedAt: Date?`（默认 `nil`）并加入 `init`
- [x] 2.2 `BusinessCardEntity` 新增 `contactsSavedAt`，在 `init(card:)`、`domainModel`、`apply(_:)` 三处同步

## 3. ViewModel

- [x] 3.1 `DetailViewModel`：`didSaveToContacts` 改为由 `contactsSavedAt` 派生，`load()` 从记录恢复
- [x] 3.2 `DetailViewModel.saveToContacts()`：`.saved` 时写回 `contactsSavedAt` 并落库（不调用 `touch()`）
- [x] 3.3 `DetailViewModel.save()`：编辑保存时复位 `contactsSavedAt = nil`

## 4. 测试

- [x] 4.1 `BizScanCoreTests/BusinessCardTests`：`contactsSavedAt` 默认 `nil`
- [x] 4.2 `DetailViewModelTests`：存入成功后落库、重进详情保持、编辑保存后复位
- [x] 4.3 `PersistenceTests`：`contactsSavedAt` 跨容器重开保持
- [x] 4.4 `BizScanApp` 种子数据：`朱宏明` 预置 `contactsSavedAt`
- [x] 4.5 `DetailUITests`：预置已存入名片的详情页显示「已存入」且不可点（首轮用 `staticTexts` 断言写错，改为按钮 `accessibilityValue`，见验证报告 D1）

## 5. 验证与文档

- [x] 5.1 `docs/traceability.md` T31 行更新（证据与等级）
- [x] 5.2 `docs/acceptance-report.md` T31 证据更新
- [x] 5.3 `docs/verification-debt.md` K2 关闭；`docs/verify/0022-save-to-contacts.md` D4 标注由本 change 关闭
- [x] 5.4 `bash scripts/verify.sh --change 0024-contacts-save-persistence` 全量通过（core 70 + L2 97、2 跳过 + UI 30，0 失败）
- [x] 5.5 `docs/verify/0024-contacts-save-persistence.md`、`docs/regression-log.md`、`README.md` 看板

