# 世界时钟 (WorldClock-Linux)

Linux 终端版世界时钟：通过 NTP 授时服务器校准显示时间，并同时列出 22 个城市的当前时间、日期、UTC 偏移与时区缩写，每秒刷新。

纯 C + POSIX 实现（termios / socket / pthread），**静态编译、零运行时依赖**，单个文件约 1.1 MB，任何 x86_64 Linux 直接运行。**不改动系统时间**，只在显示上校准。

```
本机时间  04:58:10   2026年12月12日 星期六   +08
已同步:中国 · 阿里云 · 本机时钟偏差 +3 ms · 延迟 20 ms · 更新于 04:58:10
 北京             04:58:10  12月12日 周六  UTC+08:00 CST
 东京             05:58:10  12月12日 周六  UTC+09:00 JST
 新德里           02:28:10  12月12日 周六  UTC+05:30 IST
 伦敦             20:58:10  12月11日 周五  UTC+00:00 GMT
 纽约             15:58:10  12月11日 周五  UTC-05:00 EST
 悉尼             07:58:10  12月12日 周六  UTC+11:00 AEDT
 ...
```

## 功能

- 本机时间大字显示（含时区偏移与日期、星期）
- NTP 网络校时：内置国内外多个授时服务器，自动依次尝试或手动指定，显示命中服务器、时钟偏差、网络延迟与更新时间
- 22 个城市：北京、东京、首尔、新加坡、曼谷、新德里、迪拜、莫斯科、伊斯坦布尔、开罗、约翰内斯堡、伦敦、巴黎、柏林、纽约、芝加哥、丹佛、洛杉矶、檀香山、圣保罗、悉尼、奥克兰
- 时区与夏令时直接读取系统 `/usr/share/zoneinfo`，自动跟随 DST（如悉尼 AEDT +11、奥克兰 NZDT +13）
- 每 10 分钟自动校时；断网时回退本机时间
- 终端 UI 自动适配窗口大小，支持滚动浏览

## 按键

| 键 | 作用 |
| --- | --- |
| `r` | 立即校时 |
| `s` / `S` | 切换时间源 |
| `a` | 恢复自动选择服务器 |
| `↑` `↓` `PgUp` `PgDn` | 滚动城市列表 |
| `q` | 退出 |

## 命令行选项

```bash
./worldclock            # 交互界面
./worldclock --once     # 校时后输出一次即退出
./worldclock --no-sync  # 不联网，只显示本机时间
./worldclock --server 3 # 指定第 3 个服务器
./worldclock --host ntp.aliyun.com --port 123
./worldclock --list     # 列出内置服务器
```

NTP 使用 UDP 123 端口，受限网络下可能需要放行或改用 `--no-sync`。

## 下载与运行

从 [Releases](../../releases) 下载 `WorldClock-2.0-Linux-x86_64.tar.gz`：

```bash
tar xzf WorldClock-2.0-Linux-x86_64.tar.gz
cd WorldClock-2.0
./worldclock
```

版本号与 Android 端统一为 **2.0**，`./worldclock --version` 可查看。

二进制为静态链接（`not a dynamic executable`），glibc 版本、发行版差异都不影响。

## 从源码构建

需要 gcc 与 glibc 静态库（`libc.a`，Debian/Ubuntu 上是 `libc6-dev`，Alpine 需 `gcompat` 或改用动态链接）：

```bash
cd src
./build.sh          # gcc -O2 -static -pthread -o worldclock worldclock.c && strip
```

其他架构（ARM、RISC-V 等）在本机执行同样的命令重新编译即可。

## 相关项目

- [WorldClock-Android](../WorldClock-Android)：Android 版（Java，versionName 2.0 / versionCode 3）
- [WorldClock-Windows](../WorldClock-Windows)：Windows 桌面版，纯 Win32 API 实现
- [WorldClock-iOS](../WorldClock-iOS)：iOS 版，SwiftUI

## 四平台汇总

Android / Windows / Linux / iOS 四个版本与下载入口：<https://hanyeguguang.github.io>

## 许可证

[MIT License](LICENSE)，Copyright (c) 2026 寒夜孤光 (HanYeGuGuang)。