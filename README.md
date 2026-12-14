# laoma-app

「老马自用」App 的更新清单仓库。

App 里点「我的 → 软件更新」时，会来读本仓库根目录的 `version.json`，比对 `versionCode`：

- 比手机上的新 → 显示版本号和 `notes`，点「下载并安装」直接下载 `url` 并拉起安装器
- 不比手机上大 → 提示「已经是最新版」

`version.json` 里 `url` 指向安装包（豆包 CDN），`sha256` 是包的指纹，`size` 是字节数。

App 端读清单会依次试：GitHub API → gh-proxy.com → ghproxy.net → raw.githubusercontent.com → jsDelivr。

改版本只需要改 `version.json`，App 下次进来就能看到，不用重新打包 App。此仓库只放清单，不放源码和 APK。
