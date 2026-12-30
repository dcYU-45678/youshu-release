# youshu-release

「有数」App 的应用内更新清单仓库。App 读取 `version.json` 判断是否有新版本，有新版本时下载安装包并校验。

## 清单地址（按顺序回退）

1. `https://gh-proxy.com/https://raw.githubusercontent.com/dcYU-45678/youshu-release/main/version.json`
2. `https://ghproxy.net/https://raw.githubusercontent.com/dcYU-45678/youshu-release/main/version.json`
3. `https://raw.githubusercontent.com/dcYU-45678/youshu-release/main/version.json`

> jsDelivr 已弃用：`@main` 有 12 小时缓存，不同边缘节点还会返回旧内容。

## version.json 字段

| 字段 | 说明 |
|---|---|
| versionName | 版本名，如 6.1.2 |
| versionCode | 版本号，整数且只增不减 |
| url | APK 下载直链 |
| sha256 | APK 校验值 |
| size | 字节数 |
| notes | 更新说明 |

## 发布流程

1. 打包 APK 并上传，取得下载直链
2. 更新 `version.json`，versionCode 加一
3. App 端检查更新即可收到
