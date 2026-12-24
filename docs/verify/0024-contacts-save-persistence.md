# 验证报告：0024-contacts-save-persistence

## 1. 基本信息

| 项 | 值 |
|---|---|
| change id | `0024-contacts-save-persistence` |
| 执行人 | TRAE（macOS 本机） |
| 执行时间 | 2026-12-24 19:00–19:06（全量回归；先期 18:58 单用例定向复跑） |
| 机器 | macOS 27.0 (26A428) |
| Xcode | 26.3 (17C529) |
| 模拟器 | iPhone 16 (`iPhone17,3`) / iOS 18.0 (22A3351)，UDID `679F4F75-885E-4E0B-B28A-9282984AF2DC` |
| 真机（如有） | 未执行（无真机，真实通讯录写入沿用 B 类登记） |
| 命令 | `bash scripts/verify.sh --change 0024-contacts-save-persistence`（core + iOS 单元 + UI 全量） |
| 日志 | `artifacts/verify-0024-contacts-save-persistence-20261224-190032.log`（首轮断言写错的全量日志保留于 `artifacts/verify-0024-contacts-save-persistence-20261224-185423.log`） |
| 结果包 | `artifacts/verify-0024-contacts-save-persistence-20261224-190032.xcresult` |

## 2. 需求覆盖

| Requirement | Scenario | 测试方法（类/方法） | 结果 | 备注 |
|---|---|---|---|---|
| `card-model` 通讯录存入标记 | 存入成功后标记持久化 | `DetailViewModelTests.testSaveToContactsSuccessDisablesButton`、`testContactsSavedStateSurvivesDetailReload`、`PersistenceTests.testContactsSavedStateSurvivesReopen`、`DetailUITests.testT31SavedToContactsStatePersists` | PASS | 落库后新 ViewModel 重载仍为已存入；SwiftData 容器重开后 `contactsSavedAt` 不变；同一用例断言 `updatedAt` 未变化 |
| `card-model` 通讯录存入标记 | 旧数据读取默认未存入 | `BizScanCoreTests.BusinessCardTests.testContactsSavedAtDefaultsToNil`、`PersistenceTests.testContactsSavedStateSurvivesReopen` | PASS | 旧记录新增字段为可选，取默认 `nil`；未单独构造「旧版本 store 文件」样本（见 D5） |
| `card-model` 通讯录存入标记 | 编辑保存后标记复位 | `DetailViewModelTests.testEditingCardResetsContactsSavedState` | PASS | 编辑保存后 `viewModel.contactsSavedAt` 与仓储记录双空 |
| `card-detail` 存入系统通讯录 | T31 存入通讯录成功 | `DetailViewModelTests.testSaveToContactsSuccessDisablesButton`、`ContactsMapperTests`（5 项）、`DetailUITests.testT31SavedToContactsStatePersists` | PASS | 字段映射、状态流转与按钮禁用为 L2 + UI；真实写入系统通讯录仍未验证（B） |
| `card-detail` 存入系统通讯录 | T31 已存入状态持久化 | `DetailUITests.testT31SavedToContactsStatePersists`、`DetailViewModelTests.testContactsSavedStateSurvivesDetailReload`、`PersistenceTests.testContactsSavedStateSurvivesReopen` | PASS | UI 用例进入详情 → 返回列表 → 再次进入，按钮可访问性值仍为「已存入」且不可点 |
| `card-detail` 存入系统通讯录 | T31 编辑后复位 | `DetailViewModelTests.testEditingCardResetsContactsSavedState` | PASS | 编辑后按钮恢复可提交；UI 层未单列该断言（见 D4） |
| `card-detail` 存入系统通讯录 | T32 权限拒绝时引导设置 | `DetailViewModelTests.testSaveToContactsDeniedNeedsSettings` | PASS | 拒绝时 `contactsNeedsSettings` 且不置为已存入；权限弹窗交互仍需真机（B） |
| `card-detail` 存入系统通讯录 | T33 重复联系人提示已存在 | `DetailViewModelTests.testSaveToContactsAlreadyExistsShowsMessage`、`ContactsMapperTests.testComparableValuesNormalizePhonesAndEmails` | PASS | 已存在时不落库、不显示「已存入」；真实通讯录比对仍需真机（B） |

## 3. 回归

| 范围 | 命令 | 结果 |
|---|---|---|
| 全量单元测试（core） | `swift test --package-path Packages/BizScanCore` | PASS，70 项 0 失败（`0023` 基线 69 + 1 新增） |
| 全量单元测试（iOS L2） | `xcodebuild test -only-testing:BizScanTests` | PASS，97 项执行（2 项本机真实名片素材未提供 → skipped）0 失败（`0023` 基线 94 + 3 新增） |
| 全量 UI 测试 | `xcodebuild test -only-testing:BizScanUITests` | PASS，30 项 0 失败（`0023` 基线 29 + 1 新增；含临时 `SnapshotUITests` 1 项） |
| 既有通过项是否回退 | `docs/regression-log.md` 对照 | 无回退：既有 core 69 / L2 94 / UI 29 全部通过；`0022` 的 T31–T33 断言语义未变，仅 T31 增加持久化断言 |

## 4. 偏差与风险

| 编号 | 偏差 | 等级（阻断/严重/一般） | 处理 |
|---|---|---|---|
| D1 | 首轮 UI 断言写错：`app.staticTexts["已存入"]` 不存在——SwiftUI 把 Button 的 Text 合并为按钮本身的可访问性标签，不产生独立 `StaticText`；`artifacts/verify-0024-...-185423.log:2072` 记录 `XCTAssertTrue failed`（UI 30 项 1 失败） | 一般（测试自身错误） | 属 AGENTS.md 允许的「修测试」情形：给底部按钮补 `accessibilityValue`（与 `BizScan.Detail.Favorite` 的既有口径一致），用例改为断言 `value == "已存入"` 与 `isEnabled == false`；先 18:58 单用例定向复跑通过，再全量复跑通过 |
| D2 | 编辑保存「任何字段」都复位已存入标记，仅改备注也需重新存入 | 一般（设计取舍） | 选择「宁可多提一次，也不谎报已同步」；已在 `design.md` 记录，如需按联系方式变化精细判定需另开 change |
| D3 | 真实写入系统通讯录（写入成功、权限弹窗、重复比对）仍未验证 | 一般（B 类，非本 change 引入） | 模拟器无通讯录数据库，沿用 `docs/verify/manual-device-checklist.md` 第 8b 节承接 |
| D4 | 「编辑后复位」在 UI 层无独立断言（UI 用例只覆盖已存入状态的展示与跨重入保持） | 一般 | 该行为由 L2 全覆盖（`testEditingCardResetsContactsSavedState`）；如需 UI 断言，可在 `DetailUITests` 打开种子的已存入名片后编辑保存再断言按钮恢复 |
| D5 | 「旧版本 store 不含 `contactsSavedAt`」未用真实旧库文件验证，仅由可选字段默认值与 `PersistenceTests` 往返覆盖 | 一般 | `persistence` 规范 `新增可选字段后旧数据可读` 由字段可空 + SwiftData 轻量迁移承接；如需强证据，可用 `0016` 方式构造旧 schema 库文件后重开 |
| D6 | `SnapshotUITests` 为提交历史中的临时截图用例，计入 UI 30 项；不含该用例为 29 项 | 一般（统计口径） | 报告同时标注两种口径；是否删除该临时用例另开 change 决定 |
| D7 | `openspec` 校验与归档 | 已关闭 | `openspec validate 0024-contacts-save-persistence --strict` 通过；人类批准后 `openspec archive 0024-contacts-save-persistence --yes` 执行成功 → `2026-12-24-0024-contacts-save-persistence`，`card-detail` MODIFIED 1 项、`card-model` ADDED 1 项并入基线；`openspec validate --all --strict` 11/11 通过，`openspec list` 显示 `No active changes found.` |

## 5. 结论

- [x] Ready for archive（自动化范围）：2 个 delta spec（`card-model` ADDED、`card-detail` MODIFIED）的全部场景 PASS，无阻断偏差
- [x] 已执行 `openspec validate 0024-contacts-save-persistence --strict`（通过）与 `bash scripts/verify.sh --change 0024-contacts-save-persistence`（exit 0，0 失败）
- [ ] 需修复后复验（列出待修项）
- [x] 已归档：人类批准后执行 `openspec archive 0024-contacts-save-persistence --yes`（`2026-12-24-0024-contacts-save-persistence`），基线 `openspec validate --all --strict` 11/11 通过

补充说明：

- 本 change 关闭 `docs/verification-debt.md` K2 与 `docs/verify/0022-save-to-contacts.md` D4；真机通讯录、相机、分享面板等 B 类项不受影响，仍按 `verification-debt.md` 登记。
- 首轮失败日志与修复后通过的日志均保留，供对照 D1。
