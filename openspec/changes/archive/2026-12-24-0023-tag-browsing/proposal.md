# Proposal

## Why

同伴评审（`docs/review/three-peer-reviews-comparison.md` §5.2 高优先项，R3 #4）指出：标签只能创建和删除，名片夹与详情页都看不到标签，也没有「按标签查看」入口，`TagStore.cards(_:taggedWith:)` 在视图层没有任何调用点。

追溯原因：`0017-card-grouping` 把标签降级为「仅数据保留」，并在 `search-tags` 规范中明文写明「主页与详情 MUST NOT 展示标签或提供标签筛选入口」。但作业原文 `要求/01.md` 第十一节的闭环是「创建标签 → 给名片添加标签 → 按照标签查看 → 删除标签」，第十七章 T16 要求「增加标签 → 按标签筛选 → 返回正确结果」。项目规范与课程要求相反，需要恢复闭环。

## What Changes

- 主页新增标签筛选栏（「全部」+ 已有标签），点击标签后列表只显示包含该标签的名片，可与分组筛选叠加；标签被删除后选中态自动复位
- 详情页展示该名片已保存的标签；无标签时不出现标签区块
- 标签筛选复用 `TagStore.cards(_:taggedWith:)`，区分大小写与全半角
- 更新 T16 场景：由「标签仅在编辑页可见」改为「编辑页可维护 + 主页可按标签查看 + 详情可读」

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `search-tags`：`标签编辑与保留` 需求改为允许并新增主页按标签查看
- `card-detail`：`详情页展示` 改为详情页展示标签

## Impact

- 代码：`BizScan/ViewModels/HomeViewModel.swift`、`BizScan/Views/HomeView.swift`、`BizScan/ViewModels/DetailViewModel.swift`、`BizScan/Views/DetailView.swift`、`BizScan/App/AppCopy.swift`
- 测试：`BizScanTests/HomeViewModelTests.swift`、`BizScanTests/DetailViewModelTests.swift`、`BizScanUITests/SearchTagsUITests.swift`
- 文档：`docs/traceability.md`（T16）、`docs/acceptance-report.md`（T16 证据）、`docs/verify/0023-tag-browsing.md`、`docs/regression-log.md`、`README.md`
- 不在范围：列表行内展示标签、标签管理页（重命名/批量删除）、按标签导出、分组与标签合并为同一维度
