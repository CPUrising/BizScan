# Design

## Context

- `0022-save-to-contacts` 的 `DetailViewModel` 用内存变量 `var didSaveToContacts = false` 表达「已存入」，`load()` 不恢复该状态，因此重进详情即复位（K2 / D4）。
- `BusinessCard` 是 OCR、字段解析、人工校正、持久化与导出的唯一契约；`BusinessCardEntity` 与之一一映射，`domainModel` / `apply(_:)` / `init(card:)` 三处做双向转换。
- 既有同类先例：`isFavorite`、`unverifiedValues` 都是「在名片上记录非用户输入的状态」，并在 `.modelContainer` 中通过可选/默认值实现旧数据兼容。

## Decisions

### 1. 新字段与命名

```swift
// BizScanCore.BusinessCard
public var contactsSavedAt: Date?

public init(..., unverifiedValues: [String] = [], contactsSavedAt: Date? = nil, notes: String? = nil, ...)
```

- 用 `Date?` 而非 `Bool`：`nil` 与「已存入」二态足够表达需求，且时间戳保留了「何时写入」的信息，便于后续排查，不额外增加 UI 展示。
- 默认 `nil`，属可选字段新增，符合 `persistence` 规范 `新增可选字段后旧数据可读`，由 SwiftData 轻量迁移承接。

### 2. 状态派生而非独立内存标记

```swift
// DetailViewModel
private(set) var contactsSavedAt: Date?

/// 是否已写入系统通讯录；由持久化字段派生，重进详情/重启后保持。
var didSaveToContacts: Bool { contactsSavedAt != nil }
```

- `load()` 从 `card.contactsSavedAt` 恢复；`didSaveToContacts` 由存储派生，`DetailView` 的按钮三态逻辑无需改动。
- `saveToContacts()` 的 `!didSaveToContacts` 前置条件保留，防止重复提交。

### 3. 写入成功即落库

```swift
case .saved:
    try markSavedToContacts(card)

/// 记录已写入系统通讯录的时间戳并落库。
private func markSavedToContacts(_ card: BusinessCard) throws {
    var updated = card
    updated.contactsSavedAt = Date()
    try repository.save(updated)
    self.card = updated
    contactsSavedAt = updated.contactsSavedAt
}
```

- 只更新 `contactsSavedAt`，MUST NOT 调用 `touch()`：按 `card-model` 规范，`updatedAt` 只在字段/标签/备注/分组变化时更新，`updatedAt` 变化会改变主页日期分组与排序，与本 change 无关。
- `alreadyExists` 与权限拒绝（`denied`）都不落库，状态仍为未存入；这是既有行为，保持不变。

### 4. 编辑保存后复位

`save()`（编辑保存路径）在写库前显式置空：

```swift
card.contactsSavedAt = nil
```

- 语义：通讯录中的副本对应的是「保存时」的名片数据；一旦字段被编辑保存，该副本不再对应当前数据，标记必须复位，按钮恢复可点，用户可重新存入。
- 采用「任何编辑保存都复位」而非「比较联系方式是否变化」：实现简单、无歧义，且不会出现「标记残留但数据已变」的静默不一致。

### 5. 规范与测试落点

- `card-detail` MODIFIED `存入系统通讯录`：新增 `T31 已存入状态持久化`、`T31 编辑后复位` 两个场景。
- `card-model` ADDED `通讯录存入标记`：定义字段、默认值与复位时机，含旧数据兼容场景。
- 测试分层：core（字段默认值）、L2（ViewModel 状态派生、落库、复位、SwiftData 往返）、UI（种子数据预置 `contactsSavedAt` 的名片，详情页显示「已存入」且不可点）。
- UI 测试不改用真实通讯录：模拟器无法稳定同意通讯录权限（`0022` D1），因此预置已存入的名片作为展示层证据，真实写入仍按 B 类由真机清单承接。

## Risks / Trade-offs

- **SwiftData 迁移**：新增可选属性属轻量迁移；风险是旧 store 打开失败，由 `PersistenceTests` 的「同 URL 重开容器」与 T18 用例兜底。
- **编辑即复位的粒度**：仅改备注也会复位「已存入」，用户可能需重新存入一次。选择该行为的理由是「宁可多提一次，也不谎报已同步」。
- **不复位 `alreadyExists`**：已存在（同名同号）的名片仍不落库，重进详情后按钮仍可点；这是既有语义，若要改为「已存在即视为已存入」需另开 change。
- **种子数据变化**：`朱宏明` 预置为已存入，供 UI 断言；不影响其它以 `David Chen` / `Alice Wu` 为对象的用例。

## Migration Plan

无数据迁移脚本；`contactsSavedAt` 为可选字段，SwiftData 轻量迁移自动为旧记录填充 `nil`。

## Open Questions

无。
