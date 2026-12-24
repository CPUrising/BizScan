# 验证报告：0023-tag-browsing

## 1. 基本信息

| 项 | 值 |
|---|---|
| change id | `0023-tag-browsing` |
| 执行人 | TRAE（macOS 本机） |
| 执行时间 | 2026-12-24 18:04–18:43（18:35–18:43 为 `scripts/verify.sh` 全量回归） |
| 机器 | macOS 27.0 (26A428) |
| Xcode | 26.3 (17C529) |
| 模拟器 | iPhone 16 (`iPhone17,3`) / iOS 18.0 (22A3351)，UDID `679F4F75-885E-4E0B-B28A-9282984AF2DC` |
| 真机（如有） | 未执行（无真机，沿用 B 类登记） |
| 命令 | `bash scripts/verify.sh --change 0023-tag-browsing`（core + iOS 单元 + UI 全量） |
| 日志 | `artifacts/verify-0023-tag-browsing-20261224-183528.log`（先期分项日志保留于 `artifacts/verify-0023-tag-browsing-{core,l2,ui}-20261224.log`） |
| 结果包 | `artifacts/verify-0023-tag-browsing-20261224-183528.xcresult` |

## 2. 需求覆盖

| Requirement | Scenario | 测试方法（类/方法） | 结果 | 备注 |
|---|---|---|---|---|
| `search-tags` 标签编辑与保留 | T16 添加标签并保留在编辑页 | `SearchTagsUITests.testT16TagIsShownOnDetailAndEditable`、`DetailUITests.testDetailShowsSavedTags`、`DetailViewModelTests.testSavedTagsReflectPersistedTags`、`RepositoryTests.testTagCreationIsCaseInsensitive`、`PersistenceTests.testT18TagsSurviveReopen` | PASS | 主页标签栏出现、详情展示标签、编辑页仍可维护、重启后标签保留 |
| `search-tags` 标签编辑与保留 | T16 按标签查看 | `SearchTagsUITests.testT16FilterByTagFromHome`、`HomeViewModelTests.testTagFilterShowsOnlyTaggedCards`、`testReloadResetsTagSelectionWhenTagIsDeleted` | PASS | 点选 `Customer` 只剩 David Chen；「全部」恢复；标签删除后选中态复位 |
| `search-tags` 标签编辑与保留 | 标签与分组筛选叠加 | `HomeViewModelTests.testTagFilterCombinesWithGroupFilter`、`testEmptyFilterMessageFollowsSelectedFilter` | PASS | 分组与标签取交集；空结果文案按筛选维度切换 |
| `search-tags` 标签编辑与保留 | 删除标签 | `RepositoryTests.testDeleteTagRemovesItFromCards`、`HomeViewModelTests.testReloadResetsTagSelectionWhenTagIsDeleted` | PASS | 编辑页删除按钮仍无 UI 断言，沿用仓储层覆盖（原口径） |
| `search-tags` 标签编辑与保留 | 重复标签 | `RepositoryTests.testTagCreationIsCaseInsensitive`、`TagStoreTests`（core） | PASS | — |
| `card-detail` 详情页展示 | 长文本与标签展示 | `DetailUITests.testDetailShowsSavedTags`、`DetailViewModelTests.testSavedTagsReflectPersistedTags`、`DetailUITests.testT13EmptyFieldsAreNotShown`（回归） | PASS | 无标签不渲染由 `savedTags.isEmpty` 条件与 L2 空数组断言覆盖；未单列“无标签名片详情不出现标签区块”的 UI 断言（一般，见 D4） |

## 3. 回归

| 范围 | 命令 | 结果 |
|---|---|---|
| 全量单元测试（core） | `swift test --package-path Packages/BizScanCore` | PASS，69 项 0 失败 |
| 全量单元测试（iOS L2） | `xcodebuild test -only-testing:BizScanTests` | PASS，94 项执行（2 项本机真实名片素材未提供 → skipped）0 失败 |
| 全量 UI 测试 | `xcodebuild test -only-testing:BizScanUITests` | PASS，29 项 0 失败（含临时 `SnapshotUITests` 1 项） |
| 既有通过项是否回退 | `docs/regression-log.md` 对照 | 无回退：既有 L2 89 项、UI 26 项全部通过；T16 旧断言按新规范替换（见 D2） |

## 4. 偏差与风险

| 编号 | 偏差 | 等级（阻断/严重/一般） | 处理 |
|---|---|---|---|
| D1 | 先期在 Trae 沙箱内直接执行 `xcodebuild test` 时，宿主 DTServiceHub 无法连接模拟器：`unable to connect to "com.apple.instruments.deviceservice.lockdown"`（`DTServiceHubClient failed to bless service hub`），表现为测试运行器 `hung before establishing connection`；先期改用 `launchctl submit` 在用户 launchd 域完成分项验证 | 一般（环境，已消除） | 权限放开后在普通上下文复跑 `bash scripts/verify.sh --change 0023-tag-browsing`：0 次连接错误，core 69 + L2 94（2 跳过）+ UI 29 全绿，作为本报告主证据；先期分项日志保留备查 |
| D2 | 旧 UI 用例 `SearchTagsUITests.testT16TagIsEditableAndHiddenOnHome` 断言「主页/详情不显示标签」，与新规范（`0023` delta）相反 | 一般（规范变更） | 按 delta spec 替换为 `testT16FilterByTagFromHome` 与 `testT16TagIsShownOnDetailAndEditable`；非放宽断言，`0017` 原需求文本在本 change 中被 MODIFIED |
| D3 | `SnapshotUITests` 为提交历史中的临时截图用例，计入 UI 29 项；不含该用例为 28 项 | 一般（统计口径） | 报告同时标注两种口径；是否删除该临时用例另开 change 决定 |
| D4 | 「无标签名片详情不展示标签区块」仅有 L2 空数组断言与条件渲染，无独立 UI 断言 | 一般 | 如需自动化，在 `DetailUITests` 种子数据补一张无标签名片后断言区块不存在；本次种子数据 3 张均有标签 |
| D5 | `openspec` CLI 就绪后执行 `openspec validate --all --strict`：12 项通过（含 `change/0023-tag-browsing`）；随后已归档 | 已关闭 | `openspec archive 0023-tag-browsing --yes` → `2026-12-24-0023-tag-browsing`，基线规范合并后 `openspec validate --all --strict` 11/11 通过 |
| D6 | 本机 `.xcodeproj` 由 XcodeGen 2.49.1 完整包（含 `SettingPresets`）生成；只拷贝可执行文件会丢失 `ENABLE_TESTABILITY` 等默认构建设置导致 `@testable import BizScan` 失败 | 一般（工具链） | 已按完整包方式安装到 `~/tools/xcodegen`；`project.yml` 未改动 |

## 5. 结论

- [x] Ready for archive（自动化范围）：2 个 MODIFIED Requirement 的全部场景 PASS，无阻断偏差
- [x] 已执行 `openspec validate --all --strict`（12/12 通过）与 `bash scripts/verify.sh --change 0023-tag-browsing`（0 失败）
- [x] 已归档为 `openspec/changes/archive/2026-12-24-0023-tag-browsing`（基线 `openspec/specs/search-tags` 与 `card-detail` 已合并，归档后 validate 11/11 通过）
- [ ] 需修复后复验（列出待修项）
- [ ] 需人类决策（列出选项）

补充说明：

- 真机、通讯录、相机、分享面板等 B 类项不受本 change 影响，仍按 `docs/verification-debt.md` 登记。
