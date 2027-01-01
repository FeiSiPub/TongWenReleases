<div align="center">

  <h1>同文 (Tongwen)</h1>
  <p><b>AutoCAD 图纸翻译、人工审校与受控写回</b></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Windows-blue.svg?style=flat-square" alt="Platform">
    <img src="https://img.shields.io/badge/CAD-AutoCAD%202019–2026-brightgreen.svg?style=flat-square" alt="AutoCAD 2019–2026">
  </p>
</div>

---

**同文 3.0.2** 可在 AutoCAD 中翻译图纸文字，也可在 CAD 和 Studio 之间接续审校。译文写入独立图层，保留原文。标准功能免费，无需注册同文。**首次使用请入群领取授权码，默认每两个月免费续期一次。**

[产品页](https://fscad.xyz/products/dwg-translator/) · [3.0 快速入门](https://fscad.xyz/products/dwg-translator/manual/getting-started/) · [问题反馈](https://github.com/FeiSiPub/TongWenReleases/issues)

## 下载

| 版本 | 发布日期（北京时间） | 主下载 | 备用下载 | 说明与校验文件 |
| --- | --- | --- | --- | --- |
| **同文 v3.0.2** | 2027-01-02 | [下载 MSI](https://tongwen-download.278848.xyz/releases/v3.0.2/TongWen_Installer_v3.0.2.msi) | [GitHub 下载](https://github.com/FeiSiPub/TongWenReleases/releases/download/v3.0.2/TongWen_Installer_v3.0.2.msi) | [v3.0.2](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v3.0.2) |
| 经典版 v0.2.31（历史兼容） | 2026-11-21 | [下载 MSI](https://tongwen-download.278848.xyz/releases/v0.2.31/TongWen_Installer_v0.2.31.msi) | [GitHub 下载](https://github.com/FeiSiPub/TongWenReleases/releases/download/v0.2.31/TongWen_Installer_v0.2.31.msi) | [v0.2.31](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v0.2.31) |

安装包没有发布者签名，Windows 可能显示“未知发布者”。请从上表下载，安装前用同版本的 `SHA256SUMS.txt` 核对文件摘要。

普通用户交互安装、真实 AutoCAD 图纸操作和在线翻译服务尚未实测。请先在图纸副本上试用。

## 全新安装同文 3.0.2

需要 64 位 Windows、x64 .NET 8 Desktop Runtime 和 AutoCAD 2019–2026。

1. 保存图纸、备份工作区，关闭 AutoCAD、同文和工作台连接。**如已安装 3.0.1、3.0.0、其他旧版或测试包，请先卸载。** 本版不支持直接升级或迁移旧工作区。
2. 运行 MSI，按向导完成安装。在 Studio 的“启动器”核对插件自动加载设置。
3. 用 AutoCAD 打开已保存的图纸副本，输入 `TW_STATUS` 核对版本，再输入 `TW_SHOW_PANEL` 打开侧栏。离线帮助见安装目录中的 `resources/USER_GUIDE.html`。

## 群授权与续期

**3.0.1 的当期授权码在 3.0.2 中继续有效，截止日期不变。** 如提示授权，直接输入原码即可。

1. 在 AutoCAD 同文侧栏或翻译工作区顶部展开“群授权与续期”，也可在 Studio 左侧栏点“群授权与续期”。
2. 用微信扫码添加好友，备注“同文 3.0 入群”，由管理员邀请入群。已入群可直接查看群公告。
3. 只复制群公告中以 `TW3.` 开头的本期授权码这一行，粘贴后点“确认授权”，核对截止日。同一电脑、同一 Windows 用户的 CAD 插件和 Studio 共用授权，另一端可点“刷新状态”。

默认每两个自然月一期，同期共用截止日（北京时间，含当天）。到期前 7 天会提醒，请在新码生效后再次确认授权。同文不会自动续期，重复输入不叠加。到期后仍可查阅、备份已有数据，已开始的任务可继续收尾。

群授权与翻译服务的 API Key、外部 AI 读取授权和赞赏相互独立。经典版授权码不能用于同文 3.0.2。

## 第一次翻译

- 新用户默认使用内置百度翻译，共享免费额度有限。**在线翻译会把待译文字发送给当前服务。** 使用内置密钥时直接发给百度，首次使用也不弹窗确认。自配 API Key 可能产生费用。手工改译和原译对照不发送原文。
- “翻译并写入”会直接写入通过检查的译文。需要先审稿时，请用“翻译工作区”。交付前请对照原文核对设备编号、数值和单位。

## 历史版本

[同文 v3.0.1 原包](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v3.0.1) 与 3.0.2 共用群授权。[同文 v3.0.0 原包](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v3.0.0) 于 2027-01-01 发布，仍无需群授权码。经典版 v0.2.31 的第 2 批群授权码有效至 2027-01-20（北京时间，含当天）。

[同文 2 Preview v2.0.4 原包](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v2.0.4) · [2.x 历史帮助](https://fscad.xyz/products/dwg-translator/docs/getting-started/) · [1.x 历史说明](https://github.com/FsDiG/TongWen/tree/v1) · [全部发行版本](https://github.com/FeiSiPub/TongWenReleases/releases) · [发行记录与校验](docs/ReleaseLifecycle.md)

## 💬 社区与交流

加入我们的官方用户交流群，获取第一手更新资讯，或与其他开发者/工程师交流使用心得：

<div align="center">
  <img src="assets/qq_group_qr.png" alt="QQ Group QR Code" width="250">
  <br>
  <b>同文 (Tongwen) 翻译软件官方 QQ 群</b>: <code>1035193929</code>
</div>
