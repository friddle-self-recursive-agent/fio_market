# cored-self-update —— cored 自动更新（标准版内置，默认不开启）

- category: system-template
- type: template
- origin: official
- package: github.com/friddle-self-recursive-agent/core_system_workservice
- version: v0.1.0
- digest: 待首次 build 入账

## 设计（对齐 #372 内部版，抽象为通用形态）
- 触发面：timer（检查上游 release/index）或人工点名
- 动作链：查新版（版本+digest）→ 构建/拉取产物 → 原子换装 → READY 校验（healthz+版本注入词形）→ 失败回滚（备份恢复）
- 安全闸：digest 不匹配拒绝换装；换装前自动备份；失败自动回滚并出 Escalate
- 默认 enabled: false——换装属高风险动作，安装者显式开启
