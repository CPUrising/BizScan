# Tasks

## 1. 规范

- [x] 1.1 新建 `0023-tag-browsing`：proposal / design / tasks
- [x] 1.2 `specs/search-tags/spec.md`：MODIFIED「标签编辑与保留」，新增 `T16 按标签查看`、`标签与分组筛选叠加`
- [x] 1.3 `specs/card-detail/spec.md`：MODIFIED「详情页展示」，标签由不可见改为展示

## 2. ViewModel

- [x] 2.1 `HomeViewModel` 增加 `tags`、`selectedTag`、标签过滤与组合过滤、`reload()` 复位已删除标签
- [x] 2.2 `HomeViewModel` 提供空态文案区分（标签/分组）
- [x] 2.3 `DetailViewModel` 增加 `savedTags` 只读计算属性

## 3. View

- [x] 3.1 `HomeView` 增加横向标签筛选栏（全部 + 标签），选中态与可访问性标识
- [x] 3.2 `HomeView` 空态按当前筛选维度选择文案
- [x] 3.3 `DetailView` 在分组行下展示标签区块，无标签不渲染
- [x] 3.4 `AppCopy` 增加「该标签暂无名片」

## 4. 测试

- [x] 4.1 `HomeViewModelTests`：按标签过滤、大小写归一、标签+分组叠加、标签删除后复位、空标签列表不显示
- [x] 4.2 `DetailViewModelTests`：`savedTags` 反映已保存标签
- [x] 4.3 `SearchTagsUITests`：T16 按标签查看、详情展示标签、编辑页标签可维护
- [x] 4.4 `DetailUITests`：详情展示标签（种子数据 David `Customer`）

## 5. 文档与校验

- [x] 5.1 `docs/traceability.md` T16 行更新
- [x] 5.2 `docs/acceptance-report.md` T16 证据更新
- [x] 5.3 `docs/verify/0023-tag-browsing.md` + `docs/regression-log.md` + `README.md` 看板
- [x] 5.4 `bash scripts/verify.sh --change 0023-tag-browsing` 全量通过（core 69 + L2 94、2 跳过 + UI 29，0 失败）
- [x] 5.5 `openspec validate --all --strict` 通过（12/12，含 `0023-tag-browsing`）
