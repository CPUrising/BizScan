## ADDED Requirements

### Requirement: 通讯录存入标记

系统 SHALL 在名片记录中保存「最近一次成功写入系统通讯录」的时间标记 `contactsSavedAt: Date?`，默认 `nil` 表示未存入。该字段 MUST 可空；旧数据读取时 MUST 取默认值 `nil`；更新该标记 MUST NOT 改变 `updatedAt`。

标记的取值时机：仅在写入系统通讯录成功时 MUST 更新；权限被拒绝或联系人已存在时 MUST NOT 更新；名片字段被编辑保存时 MUST 复位为 `nil`。

#### Scenario: 存入成功后标记持久化

- **GIVEN** 名片的 `contactsSavedAt` 为 `nil`
- **WHEN** 用户成功把该名片存入系统通讯录，并重启应用后再次打开该名片
- **THEN** 记录的 `contactsSavedAt` MUST 非空
- **AND** 详情页 MUST 据此显示「已存入」
- **AND** `updatedAt` MUST NOT 因该次写入而变化

#### Scenario: 旧数据读取默认未存入

- **GIVEN** 旧版本保存的名片不含 `contactsSavedAt`
- **WHEN** 新版本读取该记录
- **THEN** `contactsSavedAt` MUST 为 `nil`
- **AND** MUST NOT 触发数据清空或崩溃

#### Scenario: 编辑保存后标记复位

- **GIVEN** 名片的 `contactsSavedAt` 非空
- **WHEN** 用户在详情页编辑并保存该名片
- **THEN** 记录的 `contactsSavedAt` MUST 复位为 `nil`
