# Goldora 在线更新中心

这是 Goldora Windows 安装程序的公开下载与更新信息站点。无需自购服务器，使用 GitHub Releases 存放 EXE，GitHub Pages 托管更新页面、JSON 清单和 Appcast。

## 首次部署

1. 仓库必须保持 Public，普通用户才能免登录下载公开 Release。
2. 本仓库已包含 GitHub Actions 部署工作流。
3. 打开 **Settings → Pages**，将 **Build and deployment → Source** 设为 **GitHub Actions**。
4. 等待 Actions 中的 **Deploy Goldora update center** 成功。
5. 网站地址：<https://cossairtcarmer-eng.github.io/goldora-updates/>

## 发布 Windows EXE

1. 打开仓库的 **Releases → Draft a new release**。
2. Tag 选择或创建 `v版本号`，例如 `v10.3.6`。
3. Release title 填写 `Goldora V版本号`。
4. 上传文件，文件名必须严格符合：`Goldora-Setup-V版本号-x64.exe`。
5. 填写更新说明并点击 **Publish release**。
6. `Publish Goldora release manifest` 工作流会自动下载 Release 资产、计算 SHA-256、更新 `latest.json` 和 `appcast/appcast.xml`。
7. Pages 工作流随后自动发布更新页面。

**注意：** V10.3.6 是当前用户提供的基线安装包。若发布的是同版本 V10.3.6，页面可用于首次下载，但不会构成对已安装 V10.3.6 用户的版本升级。真正的升级版本应使用更高版本号，例如 V10.3.7。

## Goldora 程序端接口

- Manifest：<https://cossairtcarmer-eng.github.io/goldora-updates/latest.json>
- Appcast：<https://cossairtcarmer-eng.github.io/goldora-updates/appcast/appcast.xml>

程序端接入时，应比较本机版本与清单中的 version；只有远端版本更高时才显示“下载更新”。用户点击后才下载，下载完成后必须校验 SHA-256，再提示用户手动运行安装程序。此仓库上线并不代表 Goldora 客户端已经接入该下载按钮。

## 安全要求

- 不要将 GitHub Token、密码或私钥写入仓库或 Goldora 程序。
- 发布前先在干净 Windows 环境测试安装包。
- 安装程序必须保留 Goldora 用户数据和设置。
- 不要静默安装或覆盖用户文件。
- 正式发布建议使用 Windows Authenticode 代码签名。
