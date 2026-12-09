# fio_market —— Fio 组件市场索引仓

分类目录：
- `ops/` —— ConnectorOps 连接器（connectops-*）
- `system-templates/` —— system 模板（可实例化的整套系统声明）

索引：`index.json`（scheme 即索引——每个条目是一个可安装组件的声明）。

## 上架流程
1. 提交 issue 到 core_system_workservice（标签 `market-submit`），内容按 `docs/submit-template.md`
2. cored 内置 workflow `market-intake` 扫描该 issue → judge 判定是否接受（词形/判据见 docs/market-intake.md）
3. 审批通过 → 自动提交更新本仓 `index.json` + 对应目录 raw 文件
4. 安装侧：cored install 提示词内置「同步本仓 index.json → 快速判定可安装组件」
