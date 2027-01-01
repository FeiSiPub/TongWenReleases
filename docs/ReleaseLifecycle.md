# Tongwen 发布与下载链路

本仓库只负责公开安装包分发，不构建产品，也不决定最低支持版本。

## 三仓库职责

| 仓库 | 职责 |
| --- | --- |
| [FsDiG/TongWen](https://github.com/FsDiG/TongWen) | 产品源码、contract、候选构建与验收、MSI、R2 原包镜像、内部保护符号 |
| [FeiSiPub/feisi-website](https://github.com/FeiSiPub/feisi-website) | 产品页、在线帮助、cn/global 静态托管与 stable 策略 |
| [FeiSiPub/TongWenReleases](https://github.com/FeiSiPub/TongWenReleases) | 同 Tag 公开 Release、用户 MSI 与 SHA256SUMS.txt |

源码 Release 默认生成受保护的内部候选。产品负责人明确授权 publish 后，流水线核对原
candidate 的 run ID、source commit、版本、大小、SHA256 和保护凭证，再原样发布该 MSI。
已验收的候选不重建、不重新保护；符号、PDB、Reactor 映射和凭据不进入公开资产。

同文 3.x 的源码 Release 与公开镜像标题均使用 `同文 vX.Y.Z`。同文 2 Preview 和经典版保留原有标题、Tag 和安装包。
公开说明置顶 R2 主下载、GitHub 备用下载，并附 `SHA256SUMS.txt` 核对说明与源码 Release 回链。
GitHub 自动生成的 Source code 压缩包仅包含分发仓库快照。安装请下载 MSI。

## 下载版本与原包摘要

| 版本 | 用途 | MSI 大小 | SHA256 |
| --- | --- | --- | --- |
| [v3.0.2](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v3.0.2) | 同文，推荐下载 | 43,208,956 bytes | `0721badef216e1849eaa120631962e68f7e3b011c32c5b02432d87ffae1703d1` |
| [v3.0.1](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v3.0.1) | 同文，官网在用 | 168,079,829 bytes | `5f6baf4f62f9369fec46f91fdf10e8cdca7dc1023ff7ab7fc968abee8c52b493` |
| [v3.0.0](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v3.0.0) | 同文，历史原包 | 167,571,925 bytes | `2b7f723719cd91cd8a1e32966fbe0a1431d55b4dc70d6fff9536677af4b300b3` |
| [v0.2.31](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v0.2.31) | 经典版，历史兼容入口 | 24,244,912 bytes | `fc1778616ee1caab01bd0b556b9fbd029b7016e1f0c898a1ec7478bb71e1f78d` |
| [v2.0.4](https://github.com/FeiSiPub/TongWenReleases/releases/tag/v2.0.4) | 同文 2 Preview，历史原包 | 163,717,440 bytes | `eb7d87798b89ef88259818f0b98236aedef57a5a3f462ec86fa6f5fea4a7a9c5` |

同文 3.0.2 的[候选运行 53162103939](https://github.com/FsDiG/TongWen/actions/runs/53162103939)对应源码提交 `81eb5da651a1ac8ae49e7377b86808a1a43cac97`，
[正式发布 53163324497](https://github.com/FsDiG/TongWen/actions/runs/53163324497)原样发布通过隔离安装验收的同一份 MSI。精简包保留四代插件，移除散线识别运行包和 AutoCAD 自带程序集。3.0.1 当期群码继续有效，原截止日不变。普通用户交互安装、实机 CAD 与在线翻译服务未验证。

同文 3.0.1 的[候选运行 53154429080](https://github.com/FsDiG/TongWen/actions/runs/53154429080)对应源码提交 `3a69d026c47cdc3a7071d12ec1432b7a3fed402a`，
[正式发布](https://github.com/FsDiG/TongWen/actions/runs/53156380606)复用原件。普通测试 2,193 项通过、0 失败、6 项跳过。
隔离 Windows 新装、LocalHost 握手和首次未授权、修复及卸载通过。另在隔离目录用同一 MSI 随包程序验证首期群码和重复输入不叠加。
普通用户交互安装、真实 CAD 图纸与 GUI、微信扫码入群、Studio 接续及在线翻译服务尚未验证。

同文 3.0.2 的安装包名为 `TongWen_Installer_v3.0.2.msi`。首次使用需入群免费领取同文 3.0 授权码，默认每两个自然月一期，同期共用截止日（北京时间，含当天）。到期前 7 天提醒，续期需输入新的有效授权码。完整授权码不随安装包、校验文件或公开说明分发。

**仅支持全新安装。** 先备份图纸和工作区，关闭相关程序，卸载 3.0.1、3.0.0、其他旧版或测试包。本版不支持直接升级或迁移旧工作区。

[产品页](https://fscad.xyz/products/dwg-translator/)主推同文 3.0.1，保留经典版 0.2.31 历史兼容下载。
两个入口均指定完整版本号，提供 R2 主下载和 GitHub 备用。发布日期按公开 Release 的北京时间显示。
下载版本独立于客户端更新策略。保留[同文 3.0 手册](https://fscad.xyz/products/dwg-translator/manual/getting-started/)和
[同文 2.x 历史帮助](https://fscad.xyz/products/dwg-translator/docs/getting-started/)各自的地址。

## 历史发行记录

同文 3.0.0 的[候选运行 53146707845](https://github.com/FsDiG/TongWen/actions/runs/53146707845)
对应源码提交 `3ef3089ff87331f7ded212d62615a02fc97121ee`，安装包名为 `TongWen_Installer_v3.0.0.msi`。
[正式发布](https://github.com/FsDiG/TongWen/actions/runs/53148252231)复用这份原件。普通测试 2,183 项通过、0 失败、6 项跳过。隔离 Windows 的新装、LocalHost 启动与握手、修复及卸载通过。
该版未验证普通用户交互安装、AutoCAD 实图与 GUI、Studio 接续或在线翻译服务。保留 3.0.0 原包和原有授权方式，不改指标签或替换附件。

经典版 0.2.27 保留原包供回退。0.2.31 发布时未完成真实 AutoCAD GUI、在线翻译服务与安装升级验收。

2.0.1 的业务源码提交为 `d255854b425d133de1ad0ff726e2d2e9d08a4b6b`，内部 candidate run
[37763677968](https://github.com/FsDiG/TongWen/actions/runs/37763677968) 已完成编译、普通 .NET
测试、Reactor 保护与 MSI 审计。[publish run 37768676552](https://github.com/FsDiG/TongWen/actions/runs/37768676552)
按产品负责人本次明确授权公开了同一份 MSI。真实 AutoCAD GUI、Provider、安装升级/卸载
与其他年份宿主仍未验证；不将发布授权或静态审计写成这些项目通过。

2.0.2 候选 run [37802883739](https://github.com/FsDiG/TongWen/actions/runs/37802883739)
来源为 `d927aae21be07298902cb34a3ea5bcf2a9606765`；publish run
[37804156655](https://github.com/FsDiG/TongWen/actions/runs/37804156655) 原样公开该受保护 MSI。
完整 Release 0 errors/100 warnings，普通测试 866 通过、1 项 Sentry smoke 跳过；401 项 File
表、ProductName 同文 2 Preview、ProductVersion 2.0.2、同数值覆盖关闭与 runtime 门禁均已核对。
2.0.2、2.0.1、0.2.27 公网 MSI 已匿名下载并核对摘要；2.0.1 与旧版原资产未替换。

2.0.4的source commit为`597804d1b0d73a4a3d76748645fab362cb01d59b`，candidate run
[39945726070](https://github.com/FsDiG/TongWen/actions/runs/39945726070)完成编译、
普通测试1087通过/1跳过、Reactor保护与1253项MSI File表审计；ProductName为“同文 2 Preview”、
ProductVersion为2.0.4、同数值覆盖关闭。publish run
[39946467421](https://github.com/FsDiG/TongWen/actions/runs/39946467421)发布同一候选，未重新构建。
真实GUI、Undo、Provider、安装及其他年份宿主仍未验收。

历史 0.2.30 增加印尼语与常用翻译方向入口，source commit 为
`3afae8d5eba5ff0bbf6733e4cc1c33599758e3c1`。candidate run
[41382025108](https://github.com/FsDiG/TongWen/actions/runs/41382025108) 完成三代 SDK 构建、
41 处部署保护、net8/net48 配置探针及 522 项 MSI File 表审计；下载候选后再次核对原包和全部封存文件。
publish run [41382558213](https://github.com/FsDiG/TongWen/actions/runs/41382558213) 复用同一份候选，
未重新构建。沿用 2026-11-21 业务截止日、2027-01-21 安装包期限与现有群码公钥；升级来源为 0.2.29。
本轮负责人明确授权安装包及官网发布、不等待网页缓存刷新；真实 CAD GUI、Provider、安装升级和扫码仍未验收。

历史 0.2.29 的 source commit 为 `f805449816b26cbb02e877476c3d3ccc632f7f94`，candidate run
[40290035664](https://github.com/FsDiG/TongWen/actions/runs/40290035664) 完成三代 SDK 构建、
双运行时保护配置检查和 MSI 审计；publish run
[40291418696](https://github.com/FsDiG/TongWen/actions/runs/40291418696) 于北京时间
2026-10-26 原样发布该候选，GitHub 与 R2 摘要一致。沿用仍有效的群授权码、公钥、
2026-11-21 群码截止日及 2027-01-21 安装包兜底日期，不按补丁发版重新累计期限。
本轮按负责人明确指令完成发布，不等待网页缓存自然失效；人工 CAD GUI、安装升级和扫码
尚未验收。下载入口更新不推进客户端升级策略，GitHub Latest 仍属于同文 2。

2026-10-12 仅将现有 2.0.2 与 0.2.27 原包镜像到独立 `tongwen-releases` bucket，自定义域名为
`tongwen-download.278848.xyz`，直接提供对象，不增加 Worker。每版只上传 MSI 与 SHA256SUMS.txt，
对象路径为 `releases/vX.Y.Z/`；附件保留原文件名，版本缓存不可变，错误响应不缓存。
四个下载地址已匿名验证 HEAD、Range、附件名称、完整大小和上述 SHA256；两渠道校验文件逐字节一致。
没有重编译、重打包、重新构建旧版或替换 GitHub 资产；其他历史版本保持原状。

## stable 策略发布顺序

1. 源码仓库明确 publish 原 candidate，完成正式 stable Release。
2. 镜像相同 Tag、说明、唯一匹配 MSI 与 SHA256SUMS.txt 到本仓库。
3. 核对两边资产大小/摘要一致，并确认公开链接可下载、Release 非 Draft/Pre-release。
4. 上传原 MSI 和校验文件到 R2，验证公网 HEAD、Range、校验文件与完整 SHA256 后更新置顶下载说明。
5. 官网下载卡片经独立审核后切换。3.x 发布默认关闭客户端策略同步。仅在另获授权并启用 `sync_website_policy` 时，
   官网复核公开 Release 和 R2 校验文件，更新版本、下载地址和修订号，保留原强制升级设置，并发布双站。
6. 部署后核对产品页、帮助和无参数公网 stable JSON。冷缓存探针不能代替最终公开地址验收。

仅已公开的数字 stable `vX.Y.Z` 自动镜像到 R2，内部候选和带后缀的 Beta 不纳入。
客户端的 GitHub 下载白名单及 `stable.json` 下载契约不变。

普通 stable 发布只提示更新，不自动下载、执行 MSI 或开启强制升级。2.0.4 发布时的策略为 revision 10、
latest 2.0.2、`enforcement_enabled=false`、minimum 0.0.0、grace 30 天；关闭时不启动宽限或停用。
未来开启 30 天普通宽限或 0 天紧急停用，必须取得产品负责人独立授权并提高 revision。
Beta、Draft、Pre-release 不推进 stable 策略。

2026-10-23的2.0.4发行明确关闭`sync_website_policy`：R2/GitHub原包核验后独立更新官网两个
下载卡片，客户端策略保持revision 10/latest 2.0.2。纯数字版本不改变Preview定位；旧后缀包
不改名重发。负责人授权编译与必要打包核验后直接发布，不等待PR CI或网页缓存自然过期。

## 历史基线

| 版本 | 当时的用途 | MSI SHA256 |
| --- | --- | --- |
| v0.2.22 | 首个策略客户端稳定基线 | `6b57352aab1f59f12c69eaaf863d5fdb151ed50f43a932d5b778d20695cc4dfb` |
| v0.2.23 | 首次升级与历史七天宽限验证 | `f62667e2c46e61ed5c0d514d0cc486f12a1e8a623000bcfd2c59cdcfb8e2f067` |
| v0.2.24 | 安装完成页产品链接修正 | `c773a9b178060cfad61479dc60038a014afca82ba62675455f0ebcfaf6e4b5c2` |

0.2.22/0.2.23 均由源码提交 `9a86100fa33314eb3941eb44b7960f3149c6930a` 构建，功能源码相同，
使用独立版本与 ProductCode 验证当时的升级关系；这些历史验证不代表同文 2 的安装验收。
以上为历史证据，不承诺对应公开镜像永久可下载；源码发行身份与摘要仍保留。

## 公开镜像保留与退休

维护入口为 [Release retention](https://github.com/FeiSiPub/TongWenReleases/actions/workflows/cleanup-releases.yml)，
详细契约见 [ReleaseRetention.md](ReleaseRetention.md)。默认两条线各保留至少 3 个正式版
（至少 30 天）、1 个预发布版（至少 14 天），并保护官网当前下载、线上策略指向版本、每条线
最新正式版、GitHub Latest 与手动保留项。一次最多清理 5 个 Release。

只有核对成功预览并在 24 小时内手动选择执行，才删除预览中的公开 Release、全部附件与本仓库
同名 Tag；孤立 Tag 只报告。它不修改源码仓库历史、R2、官网或升级策略，也不允许替换原包。
此处为正常保留策略下的退休操作，与下方发布故障恢复中“不删除重传、不删除包”的规则分开。
调整官网版本时需同步 `config/ReleaseRetention.json` 的保护集合；失败或保护源不可读时停止。

## 核对与维护

```powershell
Get-FileHash .\TongWen_Installer_v3.0.2.msi -Algorithm SHA256
```

- 每个镜像 Tag 恰好有一份对应版本 MSI 和一份 SHA256SUMS.txt。
- 标题、来源说明、stable/prerelease 状态、大小和 SHA256 与源 Release 一致；置顶下载区和
  唯一源码回链属于公开镜像的固定包装。
- 当前 MSI 没有 Authenticode 发布者签名；SHA256 只能确认下载完整性，不能替代发布者签名。
- 已有同 SHA256 的 GitHub/R2 对象复用，只补缺失文件；同名内容冲突立即停止，不删除重传。
- R2 失败保留 GitHub 下载，并阻止官网推进。修复后只运行源码仓库“恢复公开 R2 下载镜像”，
  输入已经发布的数字 Tag；不会构建或重建 Release，官网同步默认关闭，首次两个版本均保持关闭。
- R2 故障可把官网主按钮恢复为原 GitHub 地址；不删除安装包、不回退版本或更新策略。
- 镜像或网站通知失败时按同一 Tag 幂等重试，不虚构新版本。
- 回滚保留已经公开的资产；策略使用更高 revision 关闭 enforcement，并指向确认可用版本。
  若负责人另行决定回退推荐版本，先确认目标历史 Tag 的 R2 原包完整验证通过；缺失时使用
  恢复入口且保持 `sync_website=false`，或先把官网主按钮恢复为该版本 GitHub 下载。
  历史 Release 不代表已有 R2 镜像，自动官网同步仍拒绝旧版本回退。
  在线客户端刷新后解除限制；完全离线且已有到期缓存的客户端不会立即收到放宽策略。

相关入口：

- [源码发布运维](https://github.com/FsDiG/TongWen/blob/main/docs/guides/StableUpdateReleaseOperations.md)
- [普通更新与显式强制升级 ADR](https://github.com/FsDiG/TongWen/blob/main/docs/adr/0017-AdvisoryUpdatesAndExplicitEnforcement.md)
- [官网发布运维](https://github.com/FeiSiPub/feisi-website/blob/main/docs/tongwen-release-lifecycle.md)
- [公开 stable 策略](https://fscad.xyz/updates/tongwen/stable.json)
