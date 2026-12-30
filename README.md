# youshu-release

有数 App 的应用内更新清单。App 读取 `version.json` 判断是否有新版本。

- App 内的读取地址（多源回退）：
  - https://cdn.jsdelivr.net/gh/dcYU-45678/youshu-release@main/version.json
  - https://fastly.jsdelivr.net/gh/dcYU-45678/youshu-release@main/version.json
  - https://raw.githubusercontent.com/dcYU-45678/youshu-release/main/version.json

字段：versionName / versionCode / url（APK 直链）/ sha256 / size / notes
