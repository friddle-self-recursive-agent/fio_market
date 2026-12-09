# cored-bug-report —— 发现 cored bug 自动提交 gh issue（标准版内置，默认不开启）

- category: system-template
- type: template
- origin: official
- package: github.com/friddle-self-recursive-agent/core_system_workservice
- version: v0.1.0
- digest: 待首次 build 入账

## 设计
- 触发面：订阅失败族信号（run failed / panic 词形 / healthz 异常 / verify 硬 gate Escalate）+ 人工对话报障
- 去重判据：失败词形+堆栈首帧哈希做 dedupKey（同一 bug 不重复提单；dedup 窗口 24h）
- 动作：汇集证据（run 号、日志词形、版本 commit、复现步骤若可判定）→ gh issue 提交（模板：现象/证据/版本/复现）
- 判据：零编造——证据不足只出「疑似」词形并附采集命令，不虚构复现步骤
- 默认 enabled: false——安装者显式开启并配置 gh token（secret ref）后才生效
