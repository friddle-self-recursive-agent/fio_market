# market-intake workflow 判据（cored 内置扫描）

## 发布口径（三类统一）
**发布 = 设计文档 + scheme**。workflow 发布的就是设计文档与 scheme 声明；ops/system-template 同理。依赖不需要在发布时齐全。

## 安装口径：一步步问
安装时的依赖缺口不是拒绝理由，是**询问清单**——逐项让用户补：
- 缺 ops → 问「装不装」（从市场/包地址拉取安装）
- ops 装了缺 provider → 问「提供 provider 凭据/配置」（对话录入→secret）
- 缺 cli → 问「装不装 CLI」
- 缺 auth → 问「录入凭据」（对话录入→secretstore，零明文回显）
全部补齐 → 组件启用。任何一步跳过 → 保持未启用态并留清单（可回来续装）。

## judge 判据（上架审批时）
- package 可解析（golang 规则）/ 同名去重
- 设计文档在仓（entry 指向的 md 存在且非空）
- origin=third-party 额外要求：来源链接 + 许可证
- digest 与提交物一致（有 build 产物时）
- 通过 → apply-doc 更新 index.json + 对应目录 raw → 关闭 issue（Closes 词形）
- 拒绝 → 回评判据词形，defer 账本同口径
