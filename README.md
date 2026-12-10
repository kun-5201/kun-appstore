# kun 软件源

全能签软件源，放 limi 和 kunzt。

## 全能签里怎么加

1. 全能签 → 源 → 添加源
2. 粘贴：`https://kun-5201.github.io/kun-appstore/appstore.json`
3. 进源里找到 limi，点下载，用自己的证书签名安装

备用源地址（GitHub Pages 没开时用）：
`https://raw.githubusercontent.com/kun-5201/kun-appstore/main/appstore.json`

## 文件

- `appstore.json`：源文件，酷卡同款格式，`lock: 0`，直接下载
- `limi-icon.png`：limi 图标，1024px
- limi 的 IPA 不进仓库，走 Google Drive 直链：`limi-1.0.14.ipa`（41,994,013 B，SHA256 `429ec9f093977ef0cb1926cb3431e36976ccfb23857294c960ae69e3d41e7ea2`，已实测直链能下满）
- 注：GitHub Release 附件上传走不通（uploads.github.com 400），所以先用 Drive；以后换了更稳的直链再改 `downloadURL`。

## kunzt

- `kunzt-1.0.7.dylib` 在仓库里，走 GitHub Pages 直链（103,856 B，SHA256 `f13747534fe148f3d2cd04c07948a2023ebbd957fbd18a5cb2f422932b191f16`）。Google Drive 下不了 dylib（会弹病毒扫描警告页，confirm=t 也绕不过），所以 dylib 必须放 Pages。
- v1.0.7：文案自动展开整个删了，字体导入/切换/恢复默认、左滑删除都在。

## kunqp

- `kunqp-1.0.4.dylib` 在仓库里，走 GitHub Pages 直链（17,967,440 B，SHA256 `b64d15c4c249ed496f1b25df686bbdc7fe134aab134721cb43458ed1e5ccb957`）。dylib 不走 Google Drive，原因同 kunzt。
- `kunqp-icon.png`：新画的图标（紫粉渐变 + 白气泡笑脸），1024px，新文件名，不复用旧图标链接。
- v1.0.4：100 款动态气泡（录屏实拍 29、静态加动效 40、原创 28），四指长按出选择页，点一款立即换，本机视觉替换；白字 hook 只改自己消息；v1.0.2 三层修复全保留。

## 更新

新版 IPA 传到 Drive 后，改 `appstore.json` 里的 `version` / `versionDate` / `versionDescription` / `downloadURL` / `size` 即可，用户在全能签里刷新源就能看到。
