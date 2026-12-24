## MODIFIED Requirements

### Requirement: 标签编辑与保留

系统 SHALL 允许在编辑页创建、删除标签并持久化；主页 SHALL 提供标签筛选栏（含「全部」与全部标签），详情页 SHALL 展示该名片已保存的标签。

#### Scenario: T16 添加标签并保留在编辑页

- **GIVEN** 用户打开某张名片的编辑页
- **WHEN** 用户新建标签 `Conference` 并保存
- **THEN** 重新打开编辑页 MUST 仍能看到该标签
- **AND** 重启应用后标签 MUST 仍存在
- **AND** 主页标签栏 MUST 出现该标签
- **AND** 该名片详情页 MUST 展示该标签

#### Scenario: T16 按标签查看

- **GIVEN** 名片夹中存在带标签 `Customer` 的名片与其他名片
- **WHEN** 用户在主页选择标签 `Customer`
- **THEN** 列表 MUST 只展示包含该标签的名片
- **AND** MUST NOT 展示不含该标签的名片
- **AND** 选择「全部」后 MUST 恢复展示全部名片

#### Scenario: 标签与分组筛选叠加

- **GIVEN** 已选择分组 `客户`，且列表中同时存在带标签 `Customer` 的分组内名片与其他名片
- **WHEN** 用户再选择标签 `Customer`
- **THEN** 列表 MUST 只展示同时满足分组与标签的名片
- **AND** 清除标签筛选后 MUST 恢复该分组的筛选结果

#### Scenario: 删除标签

- **GIVEN** 标签 `Conference` 已被两张名片使用
- **WHEN** 用户在编辑页删除该标签
- **THEN** 两张名片的该标签 MUST 被移除
- **AND** 其余字段 MUST 不受影响
- **AND** MUST NOT 删除名片记录
- **AND** 主页标签栏 MUST 不再出现该标签

#### Scenario: 重复标签

- **GIVEN** 已存在标签 `Customer`
- **WHEN** 用户再次创建同名标签
- **THEN** 系统 MUST 复用已有标签
- **AND** MUST NOT 产生重复项
