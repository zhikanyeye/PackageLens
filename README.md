# PackageLens · 包名查看+

[下载最新 Android 安装包](https://github.com/zhikanyeye/PackageLens/releases/latest)　·　[反馈问题](https://github.com/zhikanyeye/PackageLens/issues)　·　[作者 qinyun](https://github.com/zhikanyeye)

PackageLens 可以搜索、复制和导出 Android 应用包名，查看启动类、版本与签名证书指纹。长按应用可批量导出清单、图标和安装包。拆分安装包会保存为 ZIP 存档。

## 安装和使用

- 支持 Android 8.0 及以上。请在 Releases 中下载 APK，按需用同版本的 SHA256SUMS.txt 核对文件。
- 查看、复制和导出不需要 Shizuku。需要停用或恢复应用时，可按 [Shizuku 指南](https://shizuku.rikka.app/zh-hans/guide/setup/) 使用无线调试或 USB 调试启动 Shizuku 13+，再在 PackageLens 内授权。
- 停用可能中断通知和后台任务。请勿停用不熟悉的系统组件。卸载或清除数据前先通过「冻结记录」恢复所需应用。默认未启用和按需启用的应用不会被批量解冻。

## 离线搜索

从 v2.4.0 起，直接在搜索框输入应用名称、全拼、拼音首字母或包名，无需切换模式。例如查找「微信」时可以这样输入。

| 搜索方式 | 完整输入 | 部分输入 |
| --- | --- | --- |
| 中文名称 | `微信` | `微` |
| 全拼 | `weixin` | `xin` |
| 首字母 | `wx` | `w` |
| 包名 | `com.tencent.mm` | `tencent.m` |

英文不区分大小写，支持连续片段匹配。拼音索引在手机上生成，搜索无需联网或授权 Shizuku。各分类分别显示匹配数量，切换分类会保留批量选择。应用更名后可点「刷新」更新索引。部分生僻字和多音字的读音可能有偏差，遇到这种情况可用原名或包名搜索。

## 冻结规则

从 2.3.0 起，单个和批量操作使用相同的规则。可在「设置 → 冻结规则与保护名单」查看本机的保护项目和原因。

| 列表按钮 | 含义 |
| --- | --- |
| 保护 | 核心组件、当前桌面或输入法等关键角色，以及加入个人保护名单的应用。点按可查看原因。 |
| 慎冻 | 预装应用、共享 UID 或承担系统服务的应用可能影响关联功能。核对风险后可自行决定。 |
| 冻结 | 普通应用，确认后尝试停用。 |

在应用详情中勾选或取消「加入个人保护名单」。批量冻结时可逐项修改选择，或点「仅普通项」跳过提醒项。部分 Android 版本、厂商系统或设备管理策略仍可能拒绝停用。

## 更新与隐私

在「设置 → 检查更新」手动查询本仓库的最新正式版。请求发送至 GitHub，GitHub 可见 IP 等常规网络信息。应用不会上传应用列表、导出文件或操作记录。新版由用户选择下载及安装。提交反馈前请遮挡私人信息。

## 版权

© 2026 qinyun (@zhikanyeye). All rights reserved.

PackageLens 为闭源软件。本仓库仅用于发布安装包、使用说明和问题反馈。GitHub 自动生成的 Source code 压缩包仅含本仓库的公开资料。第三方组件遵循各自许可，详见 [Shizuku API 许可](SHIZUKU-LICENSE.txt) 和 [ICU 拼音数据许可](ICU-LICENSE.txt)。
