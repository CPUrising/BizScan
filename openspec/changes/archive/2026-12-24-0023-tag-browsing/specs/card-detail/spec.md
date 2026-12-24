## MODIFIED Requirements

### Requirement: 详情页展示

系统 SHALL 以自定义深色详情页展示名片：蓝色顶栏、姓氏头像与核心资料、分组、标签、备注与全部已保存字段；空字段与空标签 MUST NOT 出现。名片原图 SHALL 通过「查看原图」入口按需展示。

#### Scenario: T13 Detail

- **GIVEN** 本地存在一条已保存名片
- **WHEN** 用户打开其详情页
- **THEN** MUST 展示姓名（缺失时回退公司）、职务与公司
- **AND** MUST 展示全部非空字段
- **AND** 空字段 MUST NOT 以占位符或空行出现
- **AND** 顶部 MUST 展示「名片详情」标题与返回入口

#### Scenario: 长文本与标签展示

- **GIVEN** 名片地址较长且包含多个标签
- **WHEN** 打开详情页
- **THEN** 地址 MUST 完整可读（可换行，不截断为省略号）
- **AND** 全部已保存标签 MUST 在详情页以标签样式展示
- **AND** 无标签的名片 MUST NOT 出现标签区块
- **AND** 该名片所属分组 MUST 可见
