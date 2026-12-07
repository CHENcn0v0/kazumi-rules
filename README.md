# kazumi-rules

Kazumi 自定义规则仓库，可通过 raw 地址订阅。

## 订阅地址

```
https://raw.githubusercontent.com/CHENcn0v0/kazumi-rules/main/
```

带 `index.json` 也可以：

```
https://raw.githubusercontent.com/CHENcn0v0/kazumi-rules/main/index.json
```

## 在 Kazumi 里订阅

设置 → 规则管理 → 添加规则 → 浏览规则仓库 → 填上面的地址（目录形式即可）→ 在列表里安装 `xifannext`。

## 规则列表

| 名称 | 站点 | 版本 | 说明 |
| --- | --- | --- | --- |
| xifannext | next.xifanacg.com | 1.2 | 稀饭动漫新版（React SPA）；搜索/选集接口走 `supa.xifanacg.com` |

## 为什么有这条规则

官方 `xfdmnext` 用的接口域名 `api.xifanacg.com` 已经停止服务（TCP 连接被直接关闭），站点上线时公布的备用主机是 `supa.xifanacg.com`。本仓库的 `xifannext` 就是把官方规则的两个接口地址切到 `supa`，其余字段（apikey、JSONPath、播放页模板）与官方一致。

## 文件结构

- `index.json`：规则目录（Kazumi 订阅入口）
- `xifannext.json`：规则本体（Kazumi `Plugin` 结构）

## 注意

- Kazumi 自定义仓库不走「规则仓库加速」，是直连拉取的；如果本地访问 `raw.githubusercontent.com` 不畅，可在 Kazumi 网络设置里开代理，或把地址换成你自己的反代前缀。
- 规则依赖第三方站点，站点改版后可能需要跟着更新版本号。
