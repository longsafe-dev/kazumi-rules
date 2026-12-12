# kazumi-rules

映巢动漫端（Kazumi 2.4.9 定制）自建规则仓库。

- `index.json`：规则目录（客户端启动时先拉这个）
- `<源名>.json`：每条规则本体，文件名必须与 `name` 字段一致

客户端默认仓库地址：

```
https://raw.githubusercontent.com/longsafe-dev/kazumi-rules/main/
```

## 改规则

1. 改对应 `<源名>.json`
2. 同时把 `index.json` 里那一条的 `version` 加一点（如 1.1 → 1.2），客户端才会提示更新
3. 提交到 `main`

本机可用 `动漫端\工具\发布规则仓库.ps1 -GitHub` 自动完成生成与推送。