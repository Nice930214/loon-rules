# Bybit Loon 分流规则

本仓库仅存放 Bybit 的 Loon 分流规则，共 44 条（41 条 `DOMAIN-SUFFIX`、1 条 `DOMAIN`、2 条 `PROCESS-NAME`），不含其他软件规则，也不含策略列。

## 在 Loon 中使用

在 Loon 配置的 `[Remote Rule]` 段加入：

```ini
[Remote Rule]
https://raw.githubusercontent.com/Nice930214/loon-rules/main/Bybit.list, policy=Bybit, tag=Bybit, enabled=true
```

同时在 `[Proxy Group]` 中定义一个名为 `Bybit` 的策略组；若你用的是别的组名，把 `policy=Bybit` 改成对应名称即可。

也可以直接把 `Bybit.list` 的内容粘贴到 Loon 配置的 `[Rule]` 段，并在每行末尾补上策略名。

## 规则来源

以官方资料为准，并用真机抓包交叉验证：

1. Bybit 官方 API 文档
   - `https://bybit-exchange.github.io/docs/v5/guide`（主网/测试网及各地区 REST 域名）
   - `https://bybit-exchange.github.io/docs/p2p/guide`
   - `https://bybit-exchange.github.io/docs/v5/ws/connect`（WebSocket 域名）
   - `https://bybit-exchange.github.io/docs/fix-api/guide`（FIX 域名）
2. `v2fly/domain-list-community` 的 `data/bybit`（辅助域名交叉验证）
3. Loon 真机抓包 Bybit App（455 条请求），补齐官方 API 文档未列出的动态轮换域名与遥测域名

## 内容说明

- **动态轮换域名**：Bybit App 启动时会从 `s3.ap-southeast-1.amazonaws.com/app.bybit.com/app/conf/proxyMaskDomain` 拉取服务端下发的代理域名配置，因此实际流量会在 `byd3c3.com`、`byabcde.com`、`bybit.biz`、`bybdc6.com`、`byapps.net`、`ng-dex.com` 等域名间轮换。静态规则会随官方调整而过时，建议定期复核。
- **遥测域名**：`ffbbbdc6d3c353211fe2ba39c9f744cd.com` 与 `ffe390afd658c19dcbf707e0597b846d.de` 为 Bybit 遥测/AB 测试上报；如不希望被追踪，可单独设为 `REJECT`。
- **共享第三方未收录**：极验验证码（`geetest.com`）、AppsFlyer、Firebase、AWS S3 等由多家服务共用的域名未纳入本规则，避免误伤。
- 规则文件不含任何账号、Cookie 或抓包敏感数据。

## 更新方式

重新按官方文档或抓包生成后，覆盖 `Bybit.list`，并同步更新头部 `# UPDATED` 与 `# TOTAL` / 各类型计数。

## 备注

Bybit 官方文档注明，来自美国或中国大陆的 IP 请求 API 会返回 `403 Forbidden`；节点落在这些地区时无法连接属于平台侧限制，与分流规则无关。
