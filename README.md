<p align="center">
  <img src="https://qingcast-updates.zhupeiliang.chatgpt.site/qingcast.png" alt="轻投" width="76" height="76">
</p>

<h1 align="center">轻投 · Mac 和 Windows 版</h1>

<p align="center">
  把网页或本地视频投到电视，也能在电脑上接收手机投屏、播放本地视频。
</p>

<p align="center">
  <strong><a href="https://github.com/HakunaMatata-CN/qingcast-releases/releases/latest">下载最新正式版</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/HakunaMatata-CN/qingcast-releases/releases">更新记录</a>
  &nbsp; · &nbsp;
  <a href="https://qingcast-updates.zhupeiliang.chatgpt.site/">备用下载站</a>
</p>

## 安装与更新

| 平台 | 下载文件 | 安装方法 |
| --- | --- | --- |
| macOS 13 及以上，Intel 或 Apple 芯片 | `QingCast_Mac_Update_*.tar.xz` | 在访达中解压，将 `QingCast.app` 拖到「应用程序」后打开。 |
| Windows 10 / 11，x64 | `QingCast_Windows_Update_*.zip` | 完整解压，双击 `QingCast.exe`，按提示安装。 |

- **已有旧版**　点击轻投控制面板右下角的版本号，检查并安装更新。手动替换 Mac 版前，请先从菜单栏退出轻投。
- **查看更新记录**　在软件更新窗口查看历次更新，或打开上方「更新记录」。备用下载站为每个平台保留最新版和最近三个历史版本。
- **网页投屏**　通过 Edge 或 Chrome 加载随应用提供的浏览器扩展。本地视频投屏和接收手机投屏可以直接使用。

从 v2.2.6 起，轻投优先通过 GitHub Releases 检查更新和下载完整安装包。连接失败时自动尝试备用下载站。两处下载均无需登录。

## 其他附件

`stable-v1.json` 和分平台的 `.index.json` 供应用自动校验更新。GitHub 生成的 `Source code` 压缩包仅包含公开说明文件。手动安装时，请选择上表中对应系统的安装包。

应用会验证更新清单的数字签名、文件大小和 SHA-256。手动下载后，可将安装包的 SHA-256 与发布页列出的校验值比对。
