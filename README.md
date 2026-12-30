# Nutty

<p align="center">
  <img src="logo.png" width="120px" alt="Nutty logo">
</p>

<p align="center">
  <b>A native terminal built with C/C++</b><br/>
  <i>Lightweight. Practical. Pure.</i>
</p>

Nutty 是一个使用 **C / C++** 构建的原生终端应用，支持 macOS、Windows 和 Linux。把本地 Shell、SSH、SFTP、串口和 Telnet 放在同一个工作区，保持轻量，专注日常终端工作。

[官方网站](https://nutty.net.cn) · [GitHub 下载](https://github.com/xiangjs6/Nutty/releases/latest) · [Gitee 下载](https://gitee.com/xiangjs/Nutty/releases/latest)

![Nutty 分屏工作区与终端图片预览](start.png)

## 终端与工作区

- 本地 Shell、多标签页、上下 / 左右分屏与拖拽重排，也可以通过终端右键菜单直接分屏。
- 标签页彩色标记、按颜色过滤，方便区分不同环境。
- 终端面板可以拖到标签栏，拆成独立标签页。
- 支持 UTF-8、Emoji、Grapheme Cluster、URL 打开和选区复制。
- 搜索终端输出，实时高亮并跳转到上一个 / 下一个匹配。
- **同步输入**：将输入发送到参与同步的终端，便于同时操作多个会话。
- **会话恢复**：可配置启动时恢复上次的标签页和分屏布局。
- **全局唤起**：通过可自定义的快捷键显示或隐藏 Nutty。

![Nutty：终端右键分屏](split-menu.png)

## 文本搜索

输入关键词即可高亮终端输出中的匹配内容，并在匹配结果之间跳转。

![Nutty：文本搜索与匹配高亮](search.png)

## 主机搜索

按主机名称或地址快速筛选已保存的连接，也可从同一入口打开本地 Shell 或进入主机管理。

![Nutty：主机搜索](host-search.png)

## SSH 连接

- SSH 支持密码、私钥、跳板机、TOTP 多因素认证和 X11 转发。
- 主机搜索、最近连接管理和会话复制。

![Nutty：SSH 连接配置](ssh.png)

## 串口与 Telnet

在主机管理中切换 SSH、串口与 Telnet，使用同一套终端工作区管理不同连接。

**串口**支持设备选择、波特率、数据位、停止位、校验位和流控配置，适合设备调试。

![Nutty：串口连接设置](serial.png)

**Telnet** 支持主机、端口与连接名称配置，适合需要 Telnet 的设备或测试环境。

![Nutty：Telnet 连接设置，使用示例地址](telnet.png)

## 终端图片与文件传输

- **Sixel / Kitty Graphics**：在终端内显示图片，便于命令行预览和远程查看。
- Sixel 图片随终端内容一起滚动。
- **SFTP**：浏览远程目录，支持上传、下载和服务器之间的 P2P 文件传输，可查看进度并取消传输任务。
- **Zmodem**：内置 `rz` / `sz` 文件传输，支持多层 SSH 跳板场景。

![Nutty：Sixel 终端图片预览](sixel.png)

![Nutty：SFTP 远程文件浏览器](sftp.png)

![Nutty：Zmodem 文件选择框与完整终端窗口](zmodem.png)

## SSH 隧道

通过 Tunnel 面板配置 SSH 本地转发与远程转发，设置监听地址和端口，并管理当前会话的转发规则，便于访问远程内网服务、数据库和开发服务。

![Nutty：SSH 隧道管理，使用本地示例地址](tunnel.png)

## 背景透明度

在终端设置中调整背景不透明度，让工作区在通透感与文字清晰度之间取得平衡。

![Nutty：背景不透明度设置](opacity.png)

![Nutty：背景透明度效果](opacity-effect.png)

## 外观与快捷键

- 中文 / 英文界面、默认 Shell、历史记录与会话恢复设置。
- 通用字体与 ANSI 字体分别配置，也可让 ANSI 字体跟随通用字体。
- 预设主题与自定义终端颜色。
- 快捷键可编辑，涵盖全局唤起、标签切换、复制粘贴、搜索、分屏、缩放等操作。
- 可配置拖拽终端、打开 URL 和复制选区等鼠标操作。

![Nutty：默认 Shell 与独立 ANSI 字体设置](config.png)

![Nutty：主题预览与 ANSI 调色板](theme.png)

![Nutty：自定义终端颜色编辑器](custom-theme.png)

![Nutty：全局唤起与快捷键编辑](keybinding.png)

## NCP：让 AI 工具协作操作终端

**连接 NCP 后，兼容的 AI 工具会自动获取 Nutty 内置的使用说明，学习如何使用 NCP。** 你只需连接并完成授权，就可以用自然语言让 AI 读取终端内容、执行命令或管理工作区，无需手动向它讲解协议和调用方式。

Nutty Control Protocol（NCP）为兼容的 AI 工具和自动化客户端提供终端访问能力：

- 枚举标签页与终端，读取终端文本和输出。
- 打开终端、切换焦点、发送输入。
- 支持关闭、跟随和后台操作模式。
- 在设置中查看连接状态、配置监听地址和端口，并撤销客户端授权。

使用前需要启用 NCP，并按实际需要配置客户端授权。

[观看 NCP 使用教学视频](https://www.bilibili.com/video/BV1fYuV68E6W/)

![Nutty：NCP 操作模式与客户端管理](ncp.png)

## 性能测试

每项测试运行 5 轮，表中列出中位数。

### 测试环境

| 项目 | 配置 |
| --- | --- |
| 设备与系统 | 联想 Legion Go，AMD Ryzen Z1 Extreme，SteamOS 3.10 |
| 显示 | KDE Plasma，2560 × 1600，60 Hz，150% 缩放。 |
| 供电与 CPU | 接通电源，功耗上限 30 W，CPU 频率上下限均设为 3.8 GHz，关闭 SMT |
| 终端文本区 | 120 列 × 40 行，1440 × 1200 px，每个字格 12 × 30 px |
| 字体与回滚 | Sarasa Term SC Nerd，回滚缓冲区 10,000 行 |

### 100 MiB 文本写入与字符火焰

- **文本写入**用 `dd` 向终端写入 100 MiB 文本。一组每 76 个字符换行，另一组不含换行符。写入耗时越短越好。
- **字符火焰**采用 [DOOM-fire-node](https://github.com/const-void/DOOM-fire-node/releases/tag/2022)，每轮运行 60 秒，统计程序每秒向终端输出的帧数（FPS），越高越好。

| 终端 | 测试版本 | 带换行（秒）↓ | 不带换行（秒）↓ | 字符火焰（FPS）↑ |
| --- | --- | ---: | ---: | ---: |
| Nutty | 1.10.0  | **0.752** | **0.236** | 310.66 |
| Alacritty | 0.17.0-1 | 1.432 | 1.268 | 272.84 |
| foot | 1.28.0-2 | 0.827 | 0.541 | 276.00 |
| Ghostty | 1.4.0-1 | 1.196 | 0.773 | 317.73 |
| kitty | 0.50.0 | 0.884 | 0.651 | **318.15** |
| Konsole | 26.08.2 | 6.024 | 5.426 | 200.32 |
| WezTerm | 20240203-110809-5046fc22 | 5.303 | 5.959 | 314.92 |
| WindTerm | 2.7.0 | 0.992 | 0.898 | 84.83 |

### vtebench

[vtebench](https://github.com/alacritty/vtebench) 0.3.1 测量每批数据写入伪终端（PTY）的耗时。每项每轮限时 10 秒，先取每轮的中位数，再取 5 轮的中位数。单位为毫秒，越低越好。

| 测试项目 | Nutty | Alacritty | foot | Ghostty | kitty | Konsole | WezTerm | WindTerm |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `cursor_motion` | **4** | 8 | 5 | 5 | 10 | 21 | 25 | 141 |
| `dense_cells` | **3** | 8 | 7 | 8 | 7 | 23 | 25 | 100 |
| `light_cells` | **2** | 7 | 5 | **2** | 4 | 25 | 73 | 7 |
| `medium_cells` | **4** | 9 | 7 | 6 | 10 | 86 | 71 | 126 |
| `sync_medium_cells` | **4** | 10 | 14 | 6 | 19 | 778 | 85 | 132 |
| `unicode` | **2** | 7 | 12 | **2** | 6 | 42 | 49 | 20 |
| `scrolling_fullscreen` | **6** | 17 | 10 | 11 | 12 | 62 | 48 | 10 |
| `scrolling` | **149** | 150 | 161 | 377 | 163 | 820 | 167 | 184 |
| `scrolling_bottom_region` | **148** | 149 | 157 | 158 | 161 | 184 | 168 | 185 |
| `scrolling_bottom_small_region` | **148** | **148** | 157 | 159 | 162 | 184 | 168.5 | 184 |
| `scrolling_top_region` | **148** | **148** | 157 | 158.5 | 162 | 184 | 169 | 186 |
| `scrolling_top_small_region` | **148** | 149 | 157 | 158 | 161 | 183 | 167 | 184 |

## 下载与交流

通过[官网](https://nutty.net.cn)选择下载源、查看购买入口。

QQ群：2159071971
