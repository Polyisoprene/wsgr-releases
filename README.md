# WSGR Core 发布产物

本仓库**只存放发布产物**（release assets）与更新清单，不包含源码。

源码维护在私有仓库 `Polyisoprene/wsgr`。此处公开是为了让客户端能匿名检查更新和下载，
避免依赖任何需要鉴权或随时可能失效的第三方存储。

## 客户端如何检查更新

```
GET https://polyisoprene.github.io/wsgr-releases/latest.json
```

清单结构：

```jsonc
{
  "version": "0.8.2",              // 语义化版本，对应 tag v0.8.2
  "released_at": "2026-12-01T00:00:00Z",
  "channel": "stable",             // stable | beta
  "notes_url": "https://github.com/Polyisoprene/wsgr-releases/releases/tag/v0.8.2",
  "artifacts": {
    "daemon-linux-x64": {
      "url": "https://github.com/Polyisoprene/wsgr-releases/releases/download/v0.8.2/wgr-daemon-linux-x64",
      "sha256": "…",
      "size": 19535728
    }
  }
}
```

`latest.json` 与 `latest.json.sig` 成对发布。**客户端必须验证签名后才信任清单内容**，
不能只依赖 HTTPS 或 GitHub 的完整性——账号或 DNS 被劫持时，签名是最后一道防线。

## 签名公钥

```
ed25519: 3c418ae8d735d45cfa719922c5044a3c147f003562f6d619ae360187feb38478
```

私钥仅由维护者本地持有，不进入任何仓库。

## 产物命名

```
wgr-daemon-linux-x64
wgr-daemon-windows-x64.exe
wgr-web-linux-x64
wsgr-client-<tag>-linux.tar.gz     # 含 Qt GUI 的完整客户端
wsgr-client-<tag>-windows.zip
```

## 手动验证

```bash
curl -fsSLO https://polyisoprene.github.io/wsgr-releases/latest.json
curl -fsSLO https://polyisoprene.github.io/wsgr-releases/latest.json.sig
sha256sum -c <<< "$(jq -r '.artifacts["daemon-linux-x64"].sha256' latest.json)  wgr-daemon-linux-x64"
```

