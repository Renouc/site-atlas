# WI-005 验收标准

- `docs/_meta/manifest.yaml` 已将当前活动工作单切换为 `WI-005`
- `README.md` 已同步当前活动工作单入口
- `data/sites.ts` 已新增本轮确认的站点条目，且未引入新的数据字段或分类
- 候选链接已按官方入口或更合适的规范化地址落库
- `docs/delivery/work-items/WI-005-site-curation/review.md` 已记录本轮增补结果、保留意见与影响范围

## 存量整理验收

- 对比整理前后的数据，仅 4 个站点迁移分类、另 5 个站点调整标签，所有 ID、URL、顺序和状态保留
- 在“全部”搜索“UI 组件”，能找到 Ant Design 和 shadcn/ui。搜索“Mock”，能找到 JSONPlaceholder、MSW 和 Whistle
- 搜索“Pinterest”后切到“开发”应显示空状态，切到“设计”能找到 Pinterest，期间分类按钮与顺序不变
- 仅有草稿或归档站点的分类保持隐藏。加入首个在用站点后分类按原顺序出现。全库无在用站点时只显示“全部”
- 置顶 Wallhaven 后刷新，切到“设计”仍排在首位，取消置顶后恢复原排序
