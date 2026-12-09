# builtin-devops-core

- category: system-template
- type: template
- origin: builtin
- package: github.com/friddle-self-recursive-agent/core_system_workservice
- version: v0.1.0
- digest: 待首次 build 入账

领单→写码→verify→合并修复主流程模板

## plan-design executor ref 词形（#418 本体回改）

```yaml
phases:
  - name: plan-design
    unit: agent
    op: plan-design
    executor: {ref: "provider-ops/global/<组件>"}   # 弃 dsh 内联（唯一泄漏点）——供给端可替换
    outputs: [PlanDoc, ImplDoc]
spec:
  supplyChain:
    - {component: connectops-codex, pin: v0.1.0}    # Apply 前 preflight 在账校验
  planItem: {doc: <设计文档 diff>, scheme: <scheme diff>}   # 成对落稿成对 verify（R-ENG-22）
```

### 供给端可替换

换供给端 = 改 executor ref 指向 + supplyChain 对应行，phases/transitions/审批/verify 等其余
声明零 diff（swap 零改动口径）；组件经 component-install 落位后 ref 命中（查无对象 fail-closed）。
契约详见 cored 仓 docs/workflow-supply-chain.md。
