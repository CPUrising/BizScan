# Design

## Context

- `0017-card-grouping` 移除了「按标签筛选」，标签只保留在编辑页。
- 仓储层 `BusinessCardRepository.allTags()` 已存在；`BizScanCore.TagStore.cards(_:taggedWith:)` 已实现且 L1 已测，但无调用点。
- 主页筛选项目前只有分组：`HomeViewModel.selectedGroup` + `visibleCards`，`HomeView.groupBar` 提供分组菜单。

## Decisions

### 1. 主页筛选模型

`HomeViewModel` 新增：

```swift
private(set) var tags: [String] = []
var selectedTag: String?

var visibleCards: [BusinessCard] {
    var result = cards
    if let selectedTag {
        result = TagStore(tags: tags).cards(result, taggedWith: selectedTag)
    }
    if let selectedGroup {
        result = result.filter { $0.group?.caseInsensitiveCompare(selectedGroup) == .orderedSame }
    }
    return result
}
```

- `reload()` 读取 `repository.allTags()`；若 `selectedTag` 已不在标签列表中（标签被删除）则复位为 `nil`，与 `selectedGroup` 的复位规则一致。
- 标签匹配走 `TagStore`，大小写与全半角按既有规则归一，不在 ViewModel 重复实现。
- 组合语义为「与」：先按标签过滤再按分组过滤，与先分组后标签等价。

### 2. 主页标签栏

- 位置：`HomeView` 的 `searchField` 与 `groupBar` 之间？否——放在 `groupBar` 之下、列表之上，避免挤压搜索入口。
- 形式：横向滚动胶囊按钮，第一项固定为「全部」，其后为 `viewModel.tags`；仅当 `tags` 非空时渲染整栏，避免空态页面多一行空白。
- 选中态：背景 `Theme.blue`，文字白色；未选中：背景 `Theme.control`，文字 `Theme.textSecondary`。
- 可访问性标识：`BizScan.Home.Tag.All`、`BizScan.Home.Tag.<tagName>`；选中态通过 `accessibilityValue` 暴露「已选中 / 未选中」。
- 筛选结果为空时，沿用分组空态文案机制：选中标签时显示「该标签暂无名片」（`AppCopy.emptyTag`），否则显示「该分组暂无名片」。

### 3. 详情页标签展示

- `DetailViewModel` 新增只读计算属性 `savedTags: [String] { card?.tags ?? [] }`，与编辑态草稿 `tags` 区分，避免编辑取消后详情串值。
- `DetailView` 在 `groupRow` 之后、备注卡片之前渲染标签行：左侧标签图标，右侧横向滚动的标签胶囊；`savedTags` 为空时不渲染。
- 可访问性标识：区块 `BizScan.Detail.Tags`，单个标签 `BizScan.Detail.Tag.<tagName>`。

### 4. 规范与测试

- T16 场景名保持 `Txx` 前缀：`T16 添加标签并保留在编辑页` 继续覆盖编辑与持久化，新增 `T16 按标签查看` 覆盖筛选闭环，新增 `标签与分组筛选叠加` 覆盖组合语义。
- UI 测试原 `testT16TagIsEditableAndHiddenOnHome` 断言的「主页/详情不显示标签」与新行为相反，按新规范改为筛选与展示断言，同时保留编辑页可见标签的验证。

## Risks / Trade-offs

- **主页多一行高度 40pt**：在 iPhone 16 模拟器上列表首屏少一行，可接受；不使用分组菜单折叠标签栏，避免发现性问题。
- **标签数据源为 `allTags()`**：`TagEntity` 表可能保留已不被任何名片使用的标签，点选后列表为空并显示空态文案；与分组「空分组可见」的既有行为一致。
- **基线规范尚未合并**：`openspec/specs/` 仍是 0017 版本，需人类批准后 `openspec archive 0023-tag-browsing` 才会合并本增量。
- **旧 UI 测试断言反转**：属于规范变更带来的预期变化，在验证报告中登记为偏差而非“放宽断言”。

## Migration Plan

无数据迁移；仅 View 与 ViewModel 行为变化。

## Open Questions

无。
