# VIctoryKit · 3.0.0-beta.17

## Windows x64 单文件启动器

只需下载 [VIctoryLauncher.exe](https://github.com/liang-kai-shui/VIctoryKit-Updates/releases/latest/download/VIctoryLauncher.exe)，放入独立可写目录。也可从 [Gitee 国内独立源](https://gitee.com/liangkaishui233/VIctoryKit-Updates/releases/download/stable/VIctoryLauncher.exe) 或 [GH-Proxy 备用线路](https://gh-proxy.com/https://github.com/liang-kai-shui/VIctoryKit-Updates/releases/latest/download/VIctoryLauncher.exe) 下载。需要 Windows 系统 curl.exe 和中文字体。游戏文件请自行提供。

打开组件中心，选择运行时和 Mod，点击「安装所选」，完成后重启。新安装的资源放入 Kit/。Beta.16 用户可点击「只更新启动器」，更早的版本请退出后替换同名 EXE。升级前建议备份存档。

## Beta.17

- 直接调用 VODKA 0.7.7 和 Clancy 1.9.9 的运行时程序。已下架的运行时仅保留本地兼容入口。
- 组件与主程序更新读取 Windows 手动系统代理。默认三路并行下载，逐块校验并解压，整批就绪后才安装。网络故障时会尝试 GH-Proxy 和 Gitee 独立源。使用 GH-Proxy 时会向第三方服务请求公开的 GitHub 文件。可在 EXE 旁放置 update-mirrors.txt，每行填写一个可信的 HTTPS 发行版目录。
- 可选 Meritline 1.7.0、Menyoo 4.3.2、ViceHook 0.18.0（电台和 DS5）、TrueKeys 0.6.2、Kerosene 0.13.5-alpha、方向盘和 DualSense 扳机增强。BBC 0.7.57 与 VISF 0.1.18-wip 仅供成年人，默认关闭。部分扩展要求已有的本地运行时。请只在离线故事模式启用单机 Mod。
- 下载管理可复用已完成分块。本地组件支持移至备份。取消勾选不会卸载组件。正常启动允许自行替换运行时，网络更新保留签名校验。

## 测试范围

已在 Wine 测试可选安装、修复、回滚、网络切换与命令行入口。完整测试仍有 14 项未通过，涉及系统辅助、报告、日志及本地恢复等。未完成原生 Windows、游戏内效果与外设实测。
