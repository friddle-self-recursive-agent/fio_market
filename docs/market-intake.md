# market-intake workflow 判据（cored 内置扫描）

- 触发：issue 打 `market-submit` 标签（gh-issue-trigger 派生）
- judge 判据：package 可解析（golang 规则）/ digest 与提交物一致 / origin=third-party 需额外链接与许可证 / 同名去重
- 通过 → apply-doc 更新 index.json + ops/<name>.md 或 system-templates/<name>.md raw → 关闭 issue（Closes 词形）
- 拒绝 → 回评判据词形，defer 账本同口径（defer≥3 拍立案）
