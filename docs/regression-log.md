# 回归基线

每次验证通过后追加一行。任何一次 change 归档前必须与最近基线对照。

| 日期 | change | 通过用例 | 失败用例 | 跳过 | 证据 |
|---|---|---|---|---|---|
| 2026-10-27 | `0010-toolchain-compile-fixes` | 69 unit（core 62 + iOS 7），无 Txx | 0 | UI 全量（本 change 未改 View） | [verify/0010](verify/0010-toolchain-compile-fixes.md) |
| 2026-10-27 | `0009-acceptance-hardening` | T01,T02,T08,T09,T10,T13,T14,T15,T16,T17,T19(L1),T20(中途退出) + 62 unit + 11 UI | 0 | T03–T07,T11,T12,T18,T19(UI),T20(重拍/空名片)；iOS 单元本轮未跑 | [verify/0009](verify/0009-acceptance-hardening.md) |

| 2026-10-27 | `0013-service-layer-coverage` | T06,T07,T20(旋转/回退) + 62 core + 50 L2（新增 19） | 0 | UI（本轮 `--scope unit`）；T03–T05,T18 真机,T19 分享面板 | [verify/0013](verify/0013-service-layer-coverage.md) |
| 2026-10-27 | `0014-ocr-eval-baseline` | T07 + 评估基线 15 例（虚构字段 0） + 62 core + 50 L2 + 11 UI | 0 | T03–T05,T18 真机,T19 分享面板 | [verify/0014](verify/0014-ocr-eval-baseline.md) |
| 2026-10-27 | `0015-real-card-eval` | T07 + 真实名片基线 14 例（虚构字段 0） + 62 core + 52 L2 + 11 UI | 0 | CamCard 对比、30–50 张、T03–T05/T18/T19 真机 | [verify/0015](verify/0015-real-card-eval.md) |
| 2026-11-03 | `0016-persistence-hardening` | T18(模拟器 terminate/relaunch) + 62 core + 52 L2 + 12 UI | 0 | 2（真实名片评估，无本机素材） | [verify/0016](verify/0016-persistence-hardening.md) |
| 2026-11-06 | `local-20261106` | 62 core + 54 L2（新增 2：传真号空卡判定、备注增改清空） | 0 | UI 全量（本轮 `--scope unit`）；T03–T05/T18 真机/T19 分享面板 | [verify/local-20261106](verify/local-20261106.md) |
| 2026-11-06 | `local-20261106-ui` | T01,T02,T13,T14,T15,T16,T17,T18(模拟器重启),T20(中途退出) + 62 core + 12 UI | 0 | T03–T05,T18 真机,T19 分享面板 | [verify/local-20261106](verify/local-20261106.md) |
| 2026-11-06 | `0021-review-flags` | T29 + T30(L2) + 69 core + 81 L2 + 26 UI | 0 | T31–T33 真机通讯录 | [verify/0021](verify/0021-review-flags.md) |
| 2026-11-06 | `0022-save-to-contacts` | T31–T33(L2) + 69 core + 89 L2 + 26 UI | 0 | 真实通讯录写入（B 类） | [verify/0022](verify/0022-save-to-contacts.md) |
| 2026-12-24 | `0023-tag-browsing` | T16（按标签查看/详情标签）+ 69 core + 94 L2 + 29 UI | 0 | 2（本机真实名片素材未提供，跳过）；真实通讯录/相机/分享面板（B 类） | [verify/0023](verify/0023-tag-browsing.md) |
| 2026-12-24 | `0024-contacts-save-persistence` | T31（已存入状态持久化/编辑后复位）+ 70 core + 97 L2 + 30 UI | 0 | 2（本机真实名片素材未提供，跳过）；真实通讯录写入（B 类） | [verify/0024](verify/0024-contacts-save-persistence.md) |

## 使用规则

1. **基线只增不改**：历史行不得修改，只追加。
2. `通过用例` 记录 Txx 编号与单测数量，例：`T01,T02,T12 + 24 unit`。
3. 失败用例必须链接到 `docs/verify/<change>.md` 的偏差编号。
4. 归档前若失败数 > 基线，必须说明原因并新开修复 change。
