# 小星星时间线

[下载最新客户端](https://github.com/gnodux/timeline-releases/releases/latest)

| 平台 | 文件 | 安装说明 |
| --- | --- | --- |
| Android | Timeline.apk | 请确认来源，按系统提示安装。 |
| macOS 12 及以上 | Timeline.dmg | 从 1.41.0 起，打开磁盘映像，将 Timeline 拖到 Applications。未经 Apple 公证，可能受系统限制。 |
| Windows x64 | Timeline-Setup.exe | 当前用户安装，未签名，可能受系统限制。 |
| Linux x64 | Timeline.AppImage | 需执行权限、GTK 3、libsecret、Secret Service 和 AppImage 运行环境。 |

## macOS 更新

- 已安装 1.40.0 的用户请从应用里的「我的设置」检查更新。Timeline.pkg 仅供这个版本原位升级，保留原应用标识和数据目录。
- 从 1.41.0 起，客户端会下载 Timeline.zip，Sparkle 验证签名后安装并重启。无需手动解压 ZIP，也不需要单独下载 appcast.xml 或 update.json。
- 安装前请保存编辑并同步所有服务器和账号。请勿卸载旧版、删除沙盒或清除本机数据。

首次使用需配置自己的服务器。原生客户端从 1.40.0 起会在启动和回到前台时检查更新。可在「我的设置」查看进度，下载后由你确认安装。更新清单带有数字签名，客户端会校验安装文件。请在安装前同步所有账号并保存编辑。

旧测试版需手动升级。Android 旧测试签名可能与正式包不兼容。如系统提示签名不匹配，请保留原应用，切勿卸载或清除本地数据。iPhone 和 iPad 暂无商店安装渠道。

本仓库仅提供客户端分发。请使用 Releases 内的平台安装包。GitHub 自动生成的仓库压缩包只包含分发说明。
