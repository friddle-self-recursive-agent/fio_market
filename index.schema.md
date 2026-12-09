# index.json 条目 scheme

| 字段 | 类型 | 说明 |
|---|---|---|
| name | string | 组件名（connectops-* / workflow 名 / system 模板名） |
| category | enum | ops / system-template / workflow-template |
| type | string | 组件类型词（connector / template / renderer / probe…） |
| origin | enum | builtin / official / third-party |
| package | string | Go 包引用路径（默认 golang 规则：github.com/<org>/<repo>[/<subpkg>]） |
| version | semver | 版本 |
| digest | sha256 | 产物摘要（P4 幂等；builtin 未 build 前留空待入账） |
| entry | string | 入口 ref（本仓相对路径：设计文档/声明文件） |
| description | string | 人话一句 |
| submittedBy | string | 上架 issue 号 |
| serves | string[] | 意图标签（#416 component-install：安装器按意图定位的扩展面——如 `[codex-terminal, auth-orchestration]`；缺省可省=按 name 精确匹配） |

## serves 字段说明（core_system_workservice#416 同步）

`requires` 的 component 型依赖（`{type: component, from: market, key: <name>}`）现按 `name`
精确匹配条目；`serves: []` 是为「按意图找组件」预留的标签面：

- 语义：该组件能服务/解决的意图词（kebab-case，如 `codex-terminal`、`auth-orchestration`）；
- 消费方：cored 侧 component-install 执行面（安装器）与 preflight 引导态——后续可按意图词
  反查在架条目，不再要求声明方记住组件名；
- 兼容：字段可省；省略时只按 `name` 匹配，行为零翻转。
