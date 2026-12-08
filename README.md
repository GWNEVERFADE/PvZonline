# PvZonline — 植物大战僵尸主机版官方对战独立版

> **闭源发行仓库**：本仓库仅提供项目说明与 **Windows 单文件版 / Android 独立版**（Releases）分发，**不包含任何源代码**。

[![Release](https://img.shields.io/github/v/release/GWNEVERFADE/PvZonline?label=Latest%20Release&color=brightgreen)](https://github.com/GWNEVERFADE/PvZonline/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20Android%20arm64--v8a-0078D6)](#运行环境与使用说明)
[![Mode](https://img.shields.io/badge/Modes-LAN%201v1%20%7C%20AI%20PVE%2FEVE%20%7C%205x%20Train-purple)](#游戏模式)

**PvZonline** 是一款支持 **Windows 与 Android（arm64-v8a，含 16 KB 页对齐）** 跨端体验的《植物大战僵尸》**主机版官方对战模式（Xbox 360 / Android TV Versus Mode）**独立版游戏。在高度还原主机版核心对战规则的基础上，扩展了 **9 vs 9 对等自由选卡**、**白天 → 黑夜两场连战**、**局域网自动广播联机**、**Gemini 4 neon 双层边打边学在线进化 AI（PVE / EVE / 5x 自动训练）**、**老虎机幸运抽奖（含白天僵王房车与飞贼彩蛋）** 以及 **最后一台小推车超级血月机制**。

---

## 快速下载

前往 **[Releases 最新版本页面](https://github.com/GWNEVERFADE/PvZonline/releases/latest)** 下载对应平台安装包：

- **自动版本检测**：程序启动后将自动比对 GitHub 最新版本，有新版时弹出更新提示。
- **当前最新版本**：`v1.1.0`

| 平台 | 文件名 | 大小 | SHA-256 校验值 |
| --- | --- | --- | --- |
| **Windows 10/11**（单文件免安装） | `PvZonline.exe` | 114.46 MB (`120,023,950` 字节) | `32EF3601B7A257CE34A4DA240B111B1E097B52CACDEE4BE48BFBA4DE7407D352` |
| **Android 7.0+**（arm64-v8a / 16KB 对齐） | `PvZonline-Android-v1.1.0.apk` | 99.18 MB (`104,000,925` 字节) | `FEA8C43320F8510D7DA0D00BE93CF29345EAD796C6A22839C6C53ECFDAD5F771` |

---

## 游戏模式

启动后自动进入 **PvZonline 对战大厅**，支持三种核心玩法：

### 1. 局域网联机（1v1 · 支持自动广播找房）
- **植物方（房主）**：点击「创建房间」自动通过 **UDP 27714** 广播房间信息，开战或关房自动下线广播。
- **僵尸方（加入）**：自动扫描局域网内可用房间，一键加入，也支持手动输入 IP 与端口（默认 `27713`）直连。
- **网络体检**：内置异步「连接测试」，实时查看双方阵营昵称与延迟（ms）。

### 2. AI 对战模式（PVE / EVE · Gemini 4 neon）
- **阵营自由组合**：支持人机对抗（PVE）与双 AI 自动观战（EVE），AI 与人类完全共用同一套阳光/脑光经济、冷却、红线与胜负规则。
- **唯一核心模型 `Gemini 4 neon`（v4.8）**：
  - 经 500+ 场 EVE 与真人 PVE 实战回放深度打磨，具备智能铲除腾位、气球防空锁存阳光、推车清路期不误炸、对手卡组感知、跨即时卡防叠炸、三线/寒冰/磁力/巨人/冰车协同等高阶战术。
  - **内置双层“边打边学”在线学习引擎（`PvAiLearner`）**：
    - **底层通用大脑在线进化（`AiBrain/weights.json`）**：28 维核心参数在 5x EVE 自博弈中持续优胜劣汰并实时落盘，HUD 顶栏实时展示当前进化代数 `GEN #N`。
    - **上层真人对手画像（`AiBrain/human_profile.json`）**：PVE 局内实时识别并在跨局记忆玩家套路（旗帜海啸、噬碑藤/小喷吃墓、贪双列向日葵、高频辣椒/樱桃、无防空等），动态针对性反制，且不污染 5x EVE 通用大脑。

### 3. 5x 自动训练模式（AI 挂机自博弈进化）
- 大厅「设置」旁提供一键 **「训练」** 按钮：5 倍速连续循环进行白天 ↔ 黑夜 EVE 对局，窗口切后台失焦不暂停，边打边自动进化权重，并将日志分目录保存至 `MatchLogs/Human` 与 `MatchLogs/EVE`。

---

## 核心玩法与特色机制

- **靶子倒地即刻判胜**：植物方击毁 4 个靶子僵尸在倒地瞬间立刻触发结算，拒绝多余等待。
- **紫卡独立规则**：老虎机抽出的免费紫卡植物不再消耗「排山倒海」次数，保留整列爆发机会。
- **9 vs 9 对等选卡 & 白天 → 黑夜两场连战**：僵尸可选全部 20 种陆地兵种；固定从第 1 场白天连战至第 2 场黑夜。
- **老虎机幸运抽奖 & 超级血月**：失车/失靶触发全屏抽奖（含白天僵王 2×3 房车空投与飞贼突袭）；仅剩最后 1 台小推车时进入超级血月，全场植物攻速提升至 1.5 倍。

---

## 运行环境与使用说明

- **Windows**：Windows 10 / 11，下载 `PvZonline.exe` 双击即玩（内置 VC++ / UCRT 运行库，无需安装）；可选 `PvZonline.exe --check-env` 自检。
- **Android**：Android 7.0+（`arm64-v8a`），支持 Android 15/16 16 KB 内存页设备，直接安装 APK 即可运行。
- **局域网端口**：TCP `27713`（联机）、UDP `27714`（局域网发现）。
- **杀毒软件误报说明**：Windows 版采用自解压单文件封装，如遇误报请核对上方 SHA-256 校验值后添加信任。

---

## 版权与免责声明

- 本项目**未开源**，仓库内不提供任何源代码，仅作个人技术学习与研究交流，严禁任何商业用途。
- 《植物大战僵尸》（Plants vs. Zombies）相关角色、美术与音乐商标版权归 PopCap Games / Electronic Arts 所有。
