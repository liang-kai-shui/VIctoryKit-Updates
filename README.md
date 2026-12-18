# VIctoryKit · Windows x64 全量安装与更新

**[下载 VIctoryLauncher.exe](https://github.com/liang-kai-shui/VIctoryKit-Updates/releases/latest/download/VIctoryLauncher.exe)**　·　[版本说明和校验值](https://github.com/liang-kai-shui/VIctoryKit-Updates/releases/latest)

首次只需下载一个 EXE，无需 ZIP。安装内容包括 8 个运行时入口、依赖、字体和可选扩展，不含游戏文件。包含限成年人使用的 BBC Mods / VISF 扩展，默认关闭。

## 首次安装

1. 新建可写文件夹，把 VIctoryLauncher.exe 放进去，保留文件名。建议预留 4 GB 空间。
2. 打开启动器，点 **应用设置 → 一键安装 / 全量更新**。首次组件下载约 359 MiB，校验后自动安装。
3. 完成后重启启动器，在「游戏与存档」选择自己的游戏目录和存档。请先备份已有存档。

## 更新、修复和回退

- **Beta.15 起**，使用「一键安装 / 全量更新」。启动器自动比较文件，跳过相同内容，补齐缺件。断网后重新点击，可以复用已校验的完整资源块。
- **Beta.14**，先在「应用设置」检查在线更新，升级启动器并重启，再点一次全量更新。
- **更早版本**，建议新建目录安装，保留旧目录，按需选择原存档。
- 本地修改过的运行时和配置会保留。需要恢复某个官方文件时，先将它移出安装目录，再执行全量更新。旧文件备份见 .victory-update/backup-*。
- .vkb 和 .vku 由启动器读取。离线安装请将同一版本的全部资源块、EXE 和 full.vku 放进同一目录，在「从本地更新」中选择 full.vku。GitHub 自动附带的 Source code 压缩包只包含本仓库的说明。

第三方组件遵循各自的许可和署名。测试版的游戏内效果和硬件兼容性以实际运行结果为准。
