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
