# kun 软件源

全能签软件源，先只放 limi。

## 全能签里怎么加

1. 全能签 → 源 → 添加源
2. 粘贴：`https://kun-5201.github.io/kun-appstore/appstore.json`
3. 进源里找到 limi，点下载，用自己的证书签名安装

备用源地址（GitHub Pages 没开时用）：
`https://raw.githubusercontent.com/kun-5201/kun-appstore/main/appstore.json`

## 文件

- `appstore.json`：源文件，酷卡同款格式，`lock: 0`，直接下载
- `limi-icon.png`：limi 图标，1024px
- IPA 不进仓库，走 GitHub Release：`limi-1.0.13.ipa`（42,731,413 B，SHA256 `3499bd0bba2c901dea8d8a0b61b84a8b03fe25af845c9bc18a97c992c4155995`）

## 更新

新版 IPA 发到 Release 后，改 `appstore.json` 里的 `version` / `versionDate` / `versionDescription` / `downloadURL` / `size` 即可，用户在全能签里刷新源就能看到。
