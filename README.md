# WSGR 客户端下载与更新

本仓库只发布客户端安装包、签名清单和分块附件，不包含私有项目源码。

## 首次安装

在 Releases 下载对应平台的完整包，解压到可写目录。Linux 运行顶层 `wgr-client`，Windows 运行顶层 `wgr-client.exe`。保持完整目录结构，通过稳定启动器进入 GUI。

当前稳定版为 **0.9.8**。本版修复游戏更新后出征可能在起点解析地图失败的问题。主线与活动按本场条件和权重寻路，迂回与移动使用同一目标。已有客户端可在“软件更新”中下载并按提示重启。账号和游戏资源目录与安装目录分离。

[Windows 完整包](https://github.com/Polyisoprene/wsgr-releases/releases/download/v0.9.8/wsgr-client-v0.9.8-windows.zip) · [Linux 完整包](https://github.com/Polyisoprene/wsgr-releases/releases/download/v0.9.8/wsgr-client-v0.9.8-linux.tar.gz) · [Gitee 国内下载](https://gitee.com/DMC_der/wsgr-releases/releases/tag/v0.9.8)

旧 Windows 0.9.0 / 0.9.1 的安装根启动器若提示“无法确认客户端或服务进程身份”，请先正常退出客户端，按[独立启动器补丁说明](https://github.com/Polyisoprene/wsgr-releases/releases/tag/windows-launcher-fix-6f56d37f3df6)替换最外层 `wgr-client.exe`，然后继续在线更新。新解压的 0.9.8 完整包已包含修复。

- [GitHub Releases](https://github.com/Polyisoprene/wsgr-releases/releases)
- [Gitee 国内发布仓](https://gitee.com/DMC_der/wsgr-releases/releases)

客户端匿名检查和下载，不需要 GitHub 或 Gitee 登录、Cookie 或发布令牌。来源可选自动、Gitee 或 GitHub，网络失败会保留已验证缓存并退避重试；也可手动检查。

## 更新协议

稳定渠道入口：

- [GitHub Pages 清单](https://polyisoprene.github.io/wsgr-releases/latest.json)
- [Gitee 清单](https://gitee.com/DMC_der/wsgr-releases/raw/main/latest.json)

两个入口发布同一份 v1 Ed25519 签名信封：`envelope_version`、`key_id`、`payload`、`signature`。`payload` 为原始 JSON 字节的 Base64 编码，签名覆盖解码后的原始字节。签名位于信封内部。

客户端使用内置 `release-1` 公钥验签，再检查版本、时效、平台、安装布局、来源与大小上限。安装包按 4 MiB 分块，末块可短于 4 MiB。逐块与整包的 SHA-256 全部通过后才允许安装。历史版本完整包请从 [GitHub 发布页](https://github.com/Polyisoprene/wsgr-releases/releases)下载。

公开 Ed25519 公钥（hex）：

```text
3c418ae8d735d45cfa719922c5044a3c147f003562f6d619ae360187feb38478
```

发布私钥只保存在维护者本机。不要向客户端添加发布凭据或替换信任公钥。

## 附件

- `wsgr-client-v<版本>-linux.tar.gz` / `wsgr-client-v<版本>-windows.zip`：首次安装完整包。
- `<版本>-client-<平台>-x64-chunk-NNNN.bin`：自动更新分块。
- `envelope.json`：该版本签名信封，稳定渠道提升时原样复制为 `latest.json`。
- `payload.json`：签名对应的原始清单字节。
- `SHA256SUMS`：附件完整性摘要；手动校验时在同一目录执行 `sha256sum -c SHA256SUMS --ignore-missing`。

SHA-256 文件用于检查下载完整性；客户端的发布身份校验由内置公钥和签名完成。
